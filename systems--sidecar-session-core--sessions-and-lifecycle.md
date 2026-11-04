# Sessions and lifecycle

Active contributors: Anas, Evi, Nik

## Purpose

This page covers how a top-level session is opened, how prompts become turns, how steers and Send now work, how Stop interrupts a turn, and how a session closes. `SessionLifecycle` (`sidecar/src/SessionLifecycle.ts`) is the single runtime owner of primary sessions; `SessionRegistry` (`sidecar/src/SessionRegistry.ts`) holds them. For the overall structure see the [session core overview](systems--sidecar-session-core); for the identity contract see [Session identity](primitives--session-identity).

## Directory layout

| File | Responsibility |
| --- | --- |
| `sidecar/src/SessionLifecycle.ts` | `LiveSession` state, create, resume, send, steer, withdraw, Send now, interrupt, relaunch, close |
| `sidecar/src/SessionRegistry.ts` | Live top-level map, provider aliases, canonical summary reads and strict writes |
| `sidecar/src/sessionOpening.ts` | Pure resolution of a create command or a stored record into settings and a summary |
| `sidecar/src/SessionCreateAdmission.ts` | Ownership of a newly created session until its first turn is admitted |
| `sidecar/src/providers/primaryTurn.ts` | `runPrimaryTurn`: one turn from prompt row to settled summary |
| `sidecar/src/sessionAutomationDelivery.ts` | `deliverScheduledMessage` for automations and projects |
| `sidecar/src/SessionModelSettings.ts` | Queued model, effort, fast-mode and context-window changes |
| `sidecar/src/SessionForks.ts` | Forks and side chats |

## Key abstractions

| Abstraction | File | Notes |
| --- | --- | --- |
| `LiveSession` | `sidecar/src/SessionLifecycle.ts` | `summary`, `session: ProviderSession`, optional `droid: FactorySession`, `streaming`, `pendingSends`, `steers`, `turnPromise`, `closeMode`, `closePromise`, `createAdmission` |
| `SessionPrompt` | `sidecar/src/SessionLifecycle.ts` | Text, mentions, optional `steerId`, `order`, `announce`, `isCurrent` guard, Canvas context, `delivery` receipt |
| `SessionCloseMode` | `sidecar/src/SessionLifecycle.ts` | `discard-pending` (user close, shutdown) or `preserve-pending` (retirement, provider death, relaunch) |
| `SteerOutcome` | `sidecar/src/providers/session.ts` | `true`, `false`, `'withdrawn'`, or `'unconfirmed'`; only `false` allows replay |
| `SessionCreateAdmission` | `sidecar/src/SessionCreateAdmission.ts` | `ready`, `isCurrent`, `admit`, `cancel`, `commit`, `drain`, `canChangeProvider` |
| `SessionSummaryPatch` | `sidecar/src/SessionRegistry.ts` | A summary patch type that cannot touch identity fields |

## How it works

### Registry rules

`SessionRegistry.register` accepts only `primary` or `user` roles and throws otherwise, so a child can never enter `sessions.list`. It persists the summary strictly before inserting, then re-checks that nothing replaced the entry during that await. `getLive(id)` resolves either an `appSessionId` or a provider alias. `updateSummary` moves `updatedAt` only for user-visible activity: telemetry patches pass `touchActivity: false` so the sidebar order and unread marker do not jump. `replaceProvider` rebinds a live session to a new `providerSessionId` after compaction without moving `updatedAt`. `unregister` flushes queued transcript and summary state before Lifecycle emits `session.closed`.

### Create

`SessionLifecycle.create` (`sidecar/src/SessionLifecycle.ts:342-522`) runs in this order:

1. Validate before slow work: `requireAutonomyForCommand` (every `session.create` must carry autonomy), provider kind, Droid-only and Claude-only options.
2. Resolve defaults, interaction mode, model defaults, Mission agent defaults, and the compaction limit (`sidecar/src/sessionOpening.ts`).
3. Resolve the runtime directory. A folder-less chat runs in `<DROIDEX_USER_DATA_DIR>/chats`, never the home directory.
4. Start local MCP servers, then `provider.create(...)`, then arm automatic compaction for Droid. `requireOpenAdmission()` runs between each step so shutdown aborts the open.
5. Build the summary, create the `LiveSession`, attach a `SessionCreateAdmission`, and `registry.register`.
6. Subscribe catalog, provider-closure, and background events; open the provider transcript; track the provider process; `childSessions.attachParent`.
7. Run `beforeFirstTurn` (Projects and Canvas bind ownership here), emit `session.created`, `admission.admit()`, and only then drive the first prompt in the background.

Any failure runs `cleanupFailedOpen`, which closes whatever was already started in reverse and emits `session.create_failed` with the command's `clientRef`.

### Resume

`resume(id)` captures a close-admission predicate first (`captureCloseAdmission`), waits for boot history reconciliation so the stable identity can be resolved, and maps a provider id to its `appSessionId` through the canonical summary. Concurrent resumes of one chat share one `resumeOperations` promise. A resume that finds the session already live re-emits `session.created` with a `resume:` client ref and refreshes context. `prepareTurn` calls resume lazily, so sending to a released chat reopens it.

### Turns and the send queue

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Streaming: drive / runTurn
    Streaming --> Streaming: send queues in pendingSends
    Streaming --> Streaming: steer delivered into turn
    Streaming --> Settling: stream ends or Stop
    Settling --> Streaming: next pendingSend
    Settling --> Idle: queue empty
    Settling --> AutoCompacting: autoCompacting set
    AutoCompacting --> Settling: settleAfterCompaction
    Idle --> Closing: close
    Streaming --> Closing: close
    Closing --> [*]
```

`send` builds a `SessionPrompt` and calls `admitPrompt`, which may return the live session, `'held'` (the chat is relaunching on a new context window and the prompt joins that list), or nothing (a Stop or the sender took it back). `handOver` then delivers it: as a steer when it carries a `steerId` and a turn is streaming, onto `pendingSends` behind a running turn, or through `drive` as the next turn.

`runTurn` marks the session streaming and publishes `phase: running` before the first yield, so a send arriving meanwhile queues. It calls the Manager's `runPrimaryTurn`, which writes the prompt row (or an announced row for prompts nobody typed), starts context polling, and iterates `providerSession.stream(...)` through `SessionEventFlow`. In `finally`, the turn's Canvas lease is revoked first, a terminal `done` is applied to the primary source, a pending Send now interrupt is awaited, and `settleTypedTurn` advances the queue only if this turn is still the last owner. Provider-started (delegated) turns, such as Droid follow-on loops or Codex turns, are tracked by `delegatedTurns` and `delegatedTurnSettled` so the two settlement paths never both drain the queue.

### Steers

A steer is a prompt typed while a turn runs, carrying a renderer-minted `steerId`. `steer()` pushes it onto `liveSession.steers`, publishes the pending list, and awaits `session.steer(text, mentions, steerId)`:

| Outcome | Meaning | Lifecycle action |
| --- | --- | --- |
| `true` | The model took it in | Remove from queues, record `delivered`, add a Canvas steer, append the steered prompt row |
| `false` | Provider refused it definitively | Fall back to `pendingSends` behind the turn, or the next turn |
| `'withdrawn'` | Confirmed take-back | Record `withdrawn`; no row, no requeue |
| `'unconfirmed'` | Consumption could not be established | Treated as handed off; never replayed |

Each step after the await re-checks the live session, provider session, turn promise, delegated turn count, stop count, and whether the prompt was withdrawn.

`withdrawSteer` (bridge `session.withdrawSteer`) answers with the prompt's text when the model can no longer see it. A prompt that is only on the app's `pendingSends` is removed immediately. A harness-held steer requires `session.withdrawSteer(steerId)` to return true (Claude confirms through `cancelAsyncMessage`; Codex and Droid return false). The latest 64 outcomes per live session are remembered (`MAX_RECENT_STEER_OUTCOMES`) so a repeated request replays its receipt rather than guessing from the pending list.

### Send now

`sendNow(appSessionId, steerId)` reorders `pendingSends` so the chosen prompt is first and every other held or queued prompt follows by `order`. If nothing is streaming it drives the prompt immediately. Otherwise it sets `interruptingToSend`, revokes the turn's Canvas lease, appends a live "Stopping the turn to send now..." progress row, and calls `session.interrupt()`. The wait is capped at `SEND_NOW_INTERRUPT_WAIT_MS` (5 seconds) so a harness that never answers cannot hold the chat busy. The interrupted turn's settlement then runs the front of the queue. Compaction is never cut short by Send now.

### Interrupt

`interrupt` first increments the chat's stop count and empties any relaunch queue, then clears `pendingSends` and `steers` (the harness drops held steers on Stop). During manual compaction it only publishes the cleared queue. Otherwise it sets `interrupting`, revokes the Canvas lease before awaiting, calls `session.interrupt()`, and after the await checks that the same live session and provider session are still current and that no newer turn started. It then publishes `phase: paused` and retries any child wave that was held back during the Stop.

The stop count is what lets a Stop cancel a prompt that has been accepted but has not started: `admitPrompt`, `sendPrompt`, `drive`, and `steer` all compare the count they captured with the current one.

### Close

`close(id, mode)` records a close generation for the chat (used by `captureCloseAdmission` to reject resumes that started earlier), and in `discard-pending` mode also bumps the stop count and drops any relaunch queue. `beginClose` cancels the create admission and Canvas leases before any await, sets `closeMode`, and creates one deferred close per `LiveSession` so repeated closes share it. `closeSessionResources` then runs in a fixed order:

1. Drain an in-flight Canvas commit, then stop voice.
2. Kill the session's agent processes while the provider is still their parent.
3. `childSessions.closeParent`, stop context polling, cancel and forget compaction, unsubscribe notifications.
4. Close MCP servers, close the provider session, untrack its process, close the browser session.
5. Forget context, release the provider transcript, and `registry.unregister`.
6. Only if unregistered: forget Mission Control and pending settings, emit `session.closed`, forget interactions and event flow.
7. Finalize the closed provider's file for the session list.

Every step runs even if an earlier one threw; the first error is rethrown. `forgetSession` hooks discard module-owned state without resolving callbacks or emitting events.

When a provider process dies on its own, `observeProviderClosure` waits for any running turn, appends an error row if no turn reported the failure, and closes in `preserve-pending` mode with retry on failure, so queued sends wait for a reopen instead of reusing a dead runtime.

### Live settings: autonomy and model

`session.updateSettings` starts the model change and the autonomy change together (`Promise.all`), because a permission decision must not wait for a model change to finish a turn. Interaction mode follows afterward.

- **Autonomy:** `setAutonomy` chains changes per session on `autonomyMutationTails`. `applyAutonomy` calls `session.setAutonomy`, publishes the provider's current level to the summary before the native acknowledgement so a downgrade is visible immediately, then re-checks `isCurrent` and emits `session.autonomy_update_applied` with the `requestId`, or `session.autonomy_update_failed`. Provider-specific ordering and revocation rules are in the "Autonomy" section of `docs/architecture.md`.
- **Model and effort:** `SessionModelSettings.update` serializes changes per session and echoes `session.model_update_applied` or `session.model_update_failed`. Claude turns wait on `waitForSettingsMutations` before starting. A Claude context-window change sets `restartBeforeNextTurn`; the next typed prompt triggers `relaunch`, which closes in `preserve-pending`, resumes, preserves usage, and runs the waiting prompts in order.

### Forks

`SessionForks.fork` copies a settled chat natively when the provider stays the same and no turn is streaming, and otherwise branches from the Markdown transcript into a new `create`. Missions cannot be forked. `beginForkOpen` and `endForkOpen` let a close of the announced copy cancel its first open.

## Integration points

- [Events, context, and compaction](systems--sidecar-session-core--events-context-and-compaction) receives the stream that `runPrimaryTurn` reads.
- `ChildSessions.attachParent`, `closeParent`, and `retryAgentWave` are the Lifecycle's only child calls; see [Children and residency](systems--sidecar-session-core--children-and-residency).
- `releaseRuntimeForCapacity` lets automatic deliveries release the longest-idle runtime when `MAX_AUTOMATIC_SESSION_RUNTIMES` (20) is reached.
- Provider-specific steer, interrupt, and autonomy behavior lives in [Provider adapters](systems--provider-adapters).

## Entry points for modification

- **A new reason to refuse a turn:** add it to `prepareTurn` or `drive` and re-check after each await; if it is also a reason to stay resident, add it to retirement facts.
- **A new per-session resource:** acquire it in `create` or `resumeOnce`, release it in `closeSessionResources` and `cleanupFailedOpen`, in the same order position relative to the provider close.
- **A new prompt source:** build a `SessionPrompt` with `announce: true` when the chat has not drawn it, and an `isCurrent` guard when the sender can withdraw it.

## Key source files

| File | Read first |
| --- | --- |
| `sidecar/src/SessionLifecycle.ts` | `create`, `resume`, `handOver`, `steer`, `withdrawSteer`, `sendNow`, `interrupt`, `drive`, `runTurn`, `settleTypedTurn`, `closeSessionResources` |
| `sidecar/src/providers/primaryTurn.ts` | `runPrimaryTurn` |
| `sidecar/src/SessionRegistry.ts` | `register`, `getLive`, `updateSummary`, `replaceProvider`, `unregister` |
| `sidecar/src/SessionCreateAdmission.ts` | The whole class |
| `sidecar/src/SessionManager.ts` | `handle` cases for `session.*`, `setAutonomy`, `applyAutonomy`, `updatePrimaryModel` |
| `sidecar/src/sessionOpening.ts` | `requireAutonomyForCommand`, `buildCreatedSessionSummary`, `buildResumedSession` |
