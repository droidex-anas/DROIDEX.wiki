# Events, context, and compaction

Active contributors: Anas, Evi, Nik

## Purpose

This page covers a session's output once its runtime runs: how provider events become transcript rows, how rows are recorded before anyone sees them, how the context meter survives compactions, how compaction runs, and how approvals and questions are correlated with the renderer's answers. It continues [Sessions and lifecycle](systems--sidecar-session-core--sessions-and-lifecycle) and belongs to the [Sidecar session core](systems--sidecar-session-core). The durable side of recording is described in [History persistence](systems--history-persistence), and the provider-specific streams are described in [Provider adapters](systems--provider-adapters).

## Directory layout

```text
sidecar/src/
  normalize.ts                   SDK stream events and notifications -> NormalizedEvent
  SessionEventFlow.ts            routing, child ownership, terminal gating, side effects
  SessionTimeline.ts             record-before-emit, streaming coalescing, history pages
  SessionContext.ts              context meter, polling, compaction generations
  SessionCompaction.ts           limits, arming, automatic notifications, watchdogs
  autoCompactionWatchdog.ts      watchdog timeouts for a stuck automatic compaction
  sessionCompactionExecution.ts  manual and historical compaction, provider swap
  compaction.ts                  limit math and the runCompaction driver
  SessionInteractions.ts         approvals, questions, grants, Spec exit
  permissionOutcomes.ts          outcome normalization
```

## Key abstractions

| Abstraction | File | Role |
| --- | --- | --- |
| `NormalizedEvent` | `sidecar/src/normalize.ts` | Provider-neutral shape: optional `transcript` row, `tokens`, `done`, `childOwner`, and side-effect fields |
| `normalizeStreamEvent`, `normalizeNotification` | `sidecar/src/normalize.ts` | Convert Droid SDK stream events and raw notifications into `NormalizedEvent` |
| `SessionEventFlow.apply` | `sidecar/src/SessionEventFlow.ts` | The one routing step every normalized event goes through |
| `SessionTimeline` | `sidecar/src/SessionTimeline.ts` | Owns `recordAndEmit`, the streaming coalescer, and history page loading |
| `SessionContext` | `sidecar/src/SessionContext.ts` | Context meter per session and child, compaction generations, poll cadence, on-screen report |
| `SessionCompaction` | `sidecar/src/SessionCompaction.ts` | Trigger limits, daemon arming, automatic compaction notifications and watchdogs |
| `SessionCompactionExecution` | `sidecar/src/sessionCompactionExecution.ts` | Manual compaction of a live or historical session, including provider swap |
| `runCompaction`, `CompactionOutcome` | `sidecar/src/compaction.ts` | Single in-place compaction driver; outcome is `completed`, `noop`, `failed`, or `stale` |
| `SessionInteractions` | `sidecar/src/SessionInteractions.ts` | Pending permissions, pending questions, and "always allow" grants per `appSessionId` |

## How it works

### From provider event to transcript row

```mermaid
flowchart LR
    SDK[Provider stream or notification]
    Norm[normalize.ts]
    Flow[SessionEventFlow.apply]
    Children[ChildSessions ownership]
    Timeline[SessionTimeline]
    History[HistoryPersistence and transcript file]
    Bridge[emit event.appended]
    Context[SessionContext.recordUsage]
    Manager[SessionManager.applyEventSideEffects]
    SDK --> Norm --> Flow
    Flow -->|childOwner| Children
    Flow -->|transcript| Timeline
    Timeline -->|record first| History
    Timeline -->|then| Bridge
    Flow -->|tokens| Context
    Flow -->|side effects| Manager
```

Droid's provider session streams events that `normalize.ts` has already shaped; SDK-shaped callbacks reach the same code through `SessionEventFlow.applyStreamEvent` and `applyNotification`. Everything ends in `SessionEventFlow.apply` (`sidecar/src/SessionEventFlow.ts:108-164`), which does five things in order:

1. **Terminal gating.** A `done` event clears the source's tool state and adds the source's provider session id to `terminalSources`. Later text, thinking, or tool rows from that source in the same turn are dropped (`isPostTerminalGeneration`), because a late delta after the turn's end would otherwise attach to a finished answer. `beginTurn` resets the gate for the next turn.
2. **Child ownership.** A row whose `childOwner` names a subagent spawn is resolved through `ChildSessions` (`childScopeForSpawn` or the provider-specific lookup). If the spawn is known, the row takes the child's scope and never falls back to the parent's feed. If no child has been admitted for that spawn yet, the result is `'unadmitted'` and the row is dropped, with one warning per spawn (`warnUnadmitted`). An ambiguous owner stays with the parent.
3. **Transcript.** Surviving rows go to `appendProjected`, which applies the Canvas tool presentation and hands the row to `SessionTimeline`.
4. **Usage.** `tokens` go to `SessionContext.recordUsage`.
5. **Side effects.** If the event carries side effects (mission state, harness model changes, child observations), the source's buffered transcript is flushed first, so the effect cannot overtake the text that preceded it. Then `SessionManager.applyEventSideEffects` routes them to `MissionControlPolicy.apply`, `SessionModelSettings.adoptHarnessModel`, and `ChildSessions.admitChildObservation`. A flush failure returns quietly here: persistence failures are already reported and are owned by turn settlement.

### Record before emit

`SessionTimeline.recordAndEmit` (`sidecar/src/SessionTimeline.ts:427-437`) calls `history.recordEvent(event)` and `transcripts.append(event)` before it emits `event.appended`. A row the renderer has seen is therefore always a row history has accepted. A transcript write failure becomes a recoverable `error` event.

Streaming deltas do not go straight through. `appendStreaming` feeds a coalescer that merges a source's deltas for up to 40 ms or 64 KB (`DEFAULT_STREAMING_COALESCE_MS`, `DEFAULT_STREAMING_COALESCE_MAX_BYTES`) and then delivers the merged run through `recordAndEmit`. The ordering rules are:

- `append` (status lines, compaction dividers, replay) flushes the same source's buffered run first, so a non-streaming row never overtakes its own deltas.
- `settleStreaming` ends the source's turn in the coalescer and, for the primary source only, flushes the stored transcript message. A child's turn settling does not split the parent's message. A delivery failure during the turn is remembered per source and rethrown here, so the turn settles as failed.
- `flushStreaming` (all sources) is used only at shutdown.

The notice helpers differ in what they store:

| Method | Stored | Used for |
| --- | --- | --- |
| `appendStatus` | Yes | Conversation status rows, including compaction status |
| `appendProgress` | No (`transient: true`) | States that are only true now, such as a CLI booting |
| `appendError` | Yes | Error rows in the transcript |
| `appendPrompt` | Yes | A parent agent's brief to a child, drawn as a user bubble in the child pane |
| `announcePrompt` | Yes, via `recordPrompt` | A prompt nobody typed in this chat (automation, project thread, steer when taken) |
| `appendCompaction` | Yes | The compaction divider, keyed by `summaryId` |

History reads go through the same owner: `load` and `loadProviderPage` page standard history (capped at `MAX_HISTORY_PAGE_EVENTS = 1600` per page), `loadChildHistory` reads a child's rows, and `tail` returns a session's most recent events for other sidecar callers.

### Context meter and generations

`SessionContext` keeps one context reading per resource (the primary session, or a parent and child pair). Its rules:

- **Compaction count doubles as a staleness generation.** `recordCompaction` increments the resource's count. A context poll that started before the increment cannot publish over the reset meter. For the primary, the new count is also written to the summary as `autoCompactions`, together with `contextTokens: 0`.
- **Pending reset.** After a primary compaction, the resource is added to `pendingCompactionResets`. `recordUsage` then updates cumulative `tokensIn` and `tokensOut` but does not publish context tokens, because usage events queued before the compaction carry pre-compaction numbers. The reset is cleared only in `beginTurn`, when no pre-compaction event can still arrive.
- **Idempotent completion.** `recordCompaction` takes the `compactionId` and remembers which generation it produced. A retry with the same id reuses that generation and only retries persistence, so the meter cannot double-increment.
- **Usage baselines.** Some daemons keep reporting cumulative usage after a compaction, so a reading can exceed the window. `normalizeProviderWindowSnapshot` then captures a baseline for the current generation and reports usage relative to it; a reading within the window clears the baseline.
- **Primary owns context telemetry.** Child usage contributes to cumulative totals, but only the primary source publishes context tokens on the parent summary. Children publish their own refreshes.
- **Repeat suppression.** Providers repeat identical usage many times per turn; an unchanged reading returns early instead of persisting and broadcasting a no-op summary update. A reading of zero context tokens is never marked `exact`.
- **Poll cadence.** `startPolling` and `stopPolling` manage one poller per target. The interval comes from `contextPollIntervalMs` and depends on whether the session is focused or on screen, which the renderer reports through `app.backgroundWork` (`setBackgroundWork`). Before the first report, `onScreenSessions()` is `null`.

A failed usage write still updates the in-memory summary and emits `session.updated`; the next reading retries persistence.

### Compaction limits and arming

`SessionCompaction.resolveLimit` computes the trigger limit from the model, the user's compaction settings, Factory defaults, and the model's context window (`effectiveCompactionTriggerLimit` in `sidecar/src/compaction.ts`). `arm` sends `daemonCompactionSettings(limit)` to the provider session. If arming fails while the session is still current, it emits a recoverable error: an unarmed session grows past its window silently and wedges when the provider rejects oversized requests. `retuneAll` re-arms every live primary and child when settings change, rechecking currency after each `await`. A global `epoch` invalidates all in-flight work on `clearAll`.

### Automatic compaction

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Compacting: started notification
    Compacting --> Compacting: watchdog armed (5 min)
    Compacting --> Recorded: completed notification with summaryId
    Compacting --> Idle: watchdog expired
    Recorded --> Idle: settleAutomatic (if not streaming)
```

The daemon announces automatic compaction through notifications. `handleAutomaticNotification` (`sidecar/src/SessionCompaction.ts:305-350`) handles them:

- **Started:** marks the target `autoCompacting`, arms a watchdog (`AUTO_COMPACTION_WATCHDOG_MS`, 5 minutes, in `sidecar/src/autoCompactionWatchdog.ts`), and appends a "Compacting conversation..." status.
- **Completed:** requires a `summaryId`; a completion without one is ignored, because a replay would double-count the generation and the divider. Progress per summary is tracked as `timelineRecorded` and `contextRecorded`, so a repeated notification only performs the step that has not run yet. It appends the divider, calls `context.recordCompaction`, and refreshes context.
- **Settlement:** when `autoCompacting` turns off and the target is not streaming or manually compacting, `settleAutomatic` runs. For a primary session this reaches `SessionLifecycle.settleAfterCompaction`, which drains queued work. A child settlement carries its parent, runtime, turn, and configuration generations, and `ChildSessions` applies it only when they all still match (`matchesChildGenerationSnapshot`).
- **Watchdog:** if no completion arrives, `onWatchdogExpired` logs a warning and settles the target, so a lost notification cannot leave a session stuck in "compacting".

### Manual compaction

`SessionManager.compactSession` (`sidecar/src/SessionManager.ts:1961`) captures close admission, refuses with a progress row while the session is still opening or is streaming or compacting, then calls `SessionCompaction.compact` (which runs `SessionCompactionExecution.compact`) and settles through `lifecycle.settleAfterCompaction`.

For a live session, `compactLiveSession` (`sidecar/src/sessionCompactionExecution.ts:81-148`) sets `compacting`, then runs `runCompaction` with a sink whose callbacks each check `isCurrent()` first:

- **In place:** the provider keeps its session id. `refresh` calls `context.recordCompaction`, whose generation bump keeps in-flight polls from republishing old usage.
- **Swap:** the daemon returns a new backing session id. `reload` calls `adoptProvider`, which loads the new id through `runtime.loadSession`, wraps it in a new `DroidProviderSession`, reapplies autonomy, and replaces the provider in the registry with the previous token counts carried over. The old provider stays alive until its children have been discovered under the new one, because closing it first would orphan unobserved children.
- **Stale:** the swap reload failed. `recoverStaleProvider` tries `adoptProvider` once more; if that also fails, it persists the daemon's new provider id and the Manager closes the session and resumes it on that id.

`runCompaction` never throws. Every path ends with a terminal status line, because the "Compacting conversation..." row drives an in-progress shimmer that only clears when a later status replaces it. A session with no live runtime goes through `compactHistoricalSession` instead.

### Approvals and questions

`SessionInteractions` keeps one scope per `appSessionId` with `pendingPermissions`, `pendingQuestions`, and `permissionGrants`. Providers receive a `ProviderInteractions` object from `interactionsFor(ref)`.

`decideApproval` (`sidecar/src/SessionInteractions.ts:100-173`):

1. Auto-approves (`proceed_once`) when every requested MCP tool is an automation, sessions, or Canvas tool allowed at the current autonomy. The check re-reads the live session and provider and refuses after an abort or close. Tools that are only safe interactively are approved only after confirming the session is not an unattended automation, and the identity check runs again after that `await`.
2. Returns `proceed_always` immediately when the request can be always-allowed (it needs both `canAlwaysAllow` and a signature) and the signature is already granted.
3. Otherwise stores the resolver under the request id, updates the phase for `propose_mission` (`awaiting_plan_approval`) and `start_mission_run` (`awaiting_run_start`), and emits `approval.requested`.

`respondToApproval` (`sidecar/src/SessionInteractions.ts:192-239`) marks the pending request `responding` so a second click is ignored. It normalizes the outcome; an invalid one becomes `cancel` and emits `permission.invalid_outcome`. An "always" outcome records the grant only if the request allowed it, and is otherwise downgraded to `proceed_once`. Approving a Spec plan first calls `prepareSpecExitForRun`, which moves the provider from Spec to Auto. If that fails, the plan is declined (`cancel`) instead of approved into a session still planning. Settling emits `interaction.cancelled`, skips sessions replaced in the meantime, and calls `onSessionAvailable` when nothing else is pending, which lets automations deliver queued messages.

`askQuestion` mints a request id and emits `question.requested`; `respondToQuestion` returns `false` when nothing was waiting. When a turn settles, `cancelPending` cancels every pending approval and question and emits `interaction.cancelled` for each, so the next turn does not start under a prompt nobody can answer. `forgetSession` drops the scope on close.

## Integration points

- **Lifecycle:** turn begin and settlement call into the event flow, context, timeline, and interactions (see [Sessions and lifecycle](systems--sidecar-session-core--sessions-and-lifecycle)).
- **Children:** `ChildSessions` resolves spawn ownership and supplies child compaction targets (see [Children and residency](systems--sidecar-session-core--children-and-residency)).
- **History:** `SessionTimeline` is the only writer of transcript events into `HistoryPersistence` and the session transcript files (see [History persistence](systems--history-persistence)).
- **Bridge:** this page's owners emit `event.appended`, `session.updated`, `approval.requested`, `question.requested`, `interaction.cancelled`, and `error` (see [Bridge commands and events](api--bridge-commands-and-events)).
- **Mission Control:** `MissionControlPolicy.apply` receives mission side effects from the event flow (see [Agents and missions](features--agents-and-missions)).

## Entry points for modification

- **A new SDK event or notification:** map it in `sidecar/src/normalize.ts`. If it changes state outside the transcript, add a side-effect field and route it in `SessionManager.applyEventSideEffects`.
- **A new transcript notice:** add a method next to `appendStatus` in `sidecar/src/SessionTimeline.ts` and decide whether it is stored or transient.
- **Context meter behavior:** change `sidecar/src/SessionContext.ts`; keep every reset tied to a generation so stale polls stay inert.
- **Compaction trigger rules:** change the pure functions in `sidecar/src/compaction.ts`; `SessionCompaction.retuneAll` applies them to live sessions.
- **A new auto-approved tool family:** add a predicate next to `shouldAutoApproveCanvasTool` and include it in `decideApproval`'s `autoApproved` check.

## Key source files

| File | Lines | Role |
| --- | --- | --- |
| `sidecar/src/normalize.ts` | ~685 | Event and notification normalization, permission classification |
| `sidecar/src/SessionEventFlow.ts` | ~335 | Event routing and terminal gating |
| `sidecar/src/SessionTimeline.ts` | ~630 | Record-before-emit, coalescing, history pages |
| `sidecar/src/SessionContext.ts` | ~630 | Context meter and generations |
| `sidecar/src/SessionCompaction.ts` | ~515 | Limits, arming, automatic compaction |
| `sidecar/src/sessionCompactionExecution.ts` | ~380 | Manual compaction and provider swap |
| `sidecar/src/compaction.ts` | ~235 | Limit math and `runCompaction` |
| `sidecar/src/autoCompactionWatchdog.ts` | ~60 | Watchdog timeouts |
| `sidecar/src/SessionInteractions.ts` | ~380 | Approval and question correlation |
| `sidecar/src/permissionOutcomes.ts` | ~35 | Outcome normalization |
