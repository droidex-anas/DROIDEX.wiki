# Children and residency

Active contributors: Anas, Evi, Nik

## Purpose

This page covers two related concerns of the [Sidecar session core](systems--sidecar-session-core). The first is child sessions: the workers, validators, and subagents a parent agent starts, tracked as parent-owned sessions rather than top-level chats. The second is runtime residency: which provider processes stay alive, since each holds hundreds of MiB. That includes child admission and retirement, top-level retirement, warm-up, and restart adoption.

The identity rules (`parentAppSessionId`, `childSessionId`, replaceable `providerSessionId`) are defined in [Session identity](primitives--session-identity). The renderer side of child panes and Mission Control is described in [Agents and missions](features--agents-and-missions).

## Directory layout

```text
sidecar/src/
  ChildSessions.ts             single stateful owner of child sessions
  ChildSessionState.ts         ParentChildSessions, ChildSessionState, pure transitions
  ChildSessionsTypes.ts        dependency and command types for ChildSessions
  childRuntimeOpen.ts          open-attempt protocol for one child runtime
  childRuntimeBudget.ts        admit / queue / reject and eviction decisions
  childRuntimeRetirement.ts    when an idle child runtime may be released
  childProviderCleanup.ts      closing provider-side children of a closed parent
  childWaveWake.ts             wake prompt when every agent of a wave has settled
  ChildHistoryWatch.ts         per-connection watch of a Droid Task transcript file
  MissionControlPolicy.ts      AGI Mission Control projection over children
  runtimeRetirementTimer.ts    one timer per retirement owner
  sessionRuntimeRetirement.ts  when an idle top-level runtime may be released
  sessionRuntimeWarmUp.ts      reopen a released runtime when its chat is selected
  sessionAdoption.ts           resurrect journalled sessions after a restart
  liveRuntimeJournal.ts        live-runtime-v2.json reader and writer
```

## Key abstractions

| Abstraction | File | Role |
| --- | --- | --- |
| `ChildSessions` | `sidecar/src/ChildSessions.ts` | Parent attachment, child admission from observations, open, send, interrupt, settings, close, retirement |
| `ParentChildSessions` | `sidecar/src/ChildSessionState.ts` | Per-parent state: `generation`, `lease`, `children`, `spawnChildren`, `settledSinceWake`, `pendingSpawns`, `openAttempts`, `reservedOpenSlots`, `runtimeQueue`, `closing` |
| `ChildSessionState` | `sidecar/src/ChildSessionState.ts` | One child: identity, role, status, settings, optional `runtime`, `turn` state, `mutationTail`, `retiredProviderSessionIds` |
| `installChildRuntime` | `sidecar/src/childRuntimeOpen.ts` | Opens one child runtime under a cancellable open attempt |
| `decideChildRuntimeCapacity` | `sidecar/src/childRuntimeBudget.ts` | Returns `reserve`, `evict`, `queue`, or `reject` for a requested child runtime |
| `retirableChildRuntimes` | `sidecar/src/childRuntimeRetirement.ts` | Child runtimes settled and idle past `CHILD_RUNTIME_IDLE_RETIREMENT_MS` |
| `MissionControlPolicy` | `sidecar/src/MissionControlPolicy.ts` | Features, progress, and phase for `mission-control` sessions; worker correlation |
| `ChildHistoryWatch` | `sidecar/src/ChildHistoryWatch.ts` | Watches the transcript file of a Droid Task child for the pane that selected it |
| `SessionRuntimeRetirement` | `sidecar/src/sessionRuntimeRetirement.ts` | Releases idle off-screen top-level runtimes |
| `SessionRuntimeWarmUp` | `sidecar/src/sessionRuntimeWarmUp.ts` | Resumes a released session shortly after it is selected |
| `SessionAdoption`, `LiveRuntimeJournal` | `sidecar/src/sessionAdoption.ts`, `sidecar/src/liveRuntimeJournal.ts` | Journal of live sessions, children, and processes; resurrection on boot |

## How it works

### Child membership and identity

`ChildSessions.attachParent` (`sidecar/src/ChildSessions.ts:106-132`) runs when a parent session opens. It requires the live parent in the registry, creates a `ParentChildSessions` with a fresh `generation`, and loads the parent's persisted child records from history. Every later child operation checks `isCurrentParent`, so work started against a closed or replaced parent stops.

Children are discovered from the parent's stream. `SessionEventFlow` passes child observations (spawn calls, provider session ids, completion) to `SessionManager.applyEventSideEffects`, which calls `admitChildObservation` (`sidecar/src/ChildSessions.ts:219-340`):

- An observation without a provider session id is remembered as pending under its spawn link, or completes a known child if it reports `done`.
- A provider session id the child has retired (`retiredProviderSessionIds`) is ignored, so a late event from a replaced backend cannot recreate the child.
- Harness-managed children (Claude Code, Codex) keep their native identity. A child that needs exact launch settings reads them from its Droid launch file (`readLaunchSettings`); until a model is known, the observation stays pending.
- Otherwise the child is matched by spawn link or provider id, or created by `createChild`, which mints `child-<uuid>` and resolves role defaults. A changed backend retires the previous provider id and closes the old runtime.
- Updates that must follow an earlier mutation chain on `child.mutationTail`. A new brief from the parent is appended to the child pane as a prompt bubble, unless the provider transcript already opens with it.

`childScopeForSpawn` and `childScopeForProvider` answer the event flow's ownership questions, returning `'ambiguous'` when several children share one spawn (see [Events, context, and compaction](systems--sidecar-session-core--events-context-and-compaction)).

### Opening a child runtime

```mermaid
sequenceDiagram
    participant R as Renderer
    participant C as ChildSessions.openFor
    participant O as installChildRuntime
    participant B as childRuntimeBudget
    participant P as FactoryRuntime
    R->>C: child.open
    C->>C: record lookup, provider and status check
    alt non-Droid parent or finished child
        C-->>R: history only (access: history)
    else live Droid child
        C->>O: install
        O->>O: loadChildHistory (paint first)
        O->>B: reserveCapacity
        B-->>O: reserve / evict / queue / reject
        O->>P: loadSession (no Canvas MCP)
        O->>O: resolveLimit, arm compaction
        O->>O: runtime generation++, subscribe notifications
        O-->>R: child.updated ready
    end
```

`openFor` (`sidecar/src/ChildSessions.ts:678-772`) handles the cheap cases first. A child of a non-Droid parent, or one that completed or failed, opens as history only through `openChildHistory`. A child that already has a runtime reports ready, a queued child records the new request id, and a concurrent open waits on the existing attempt.

`installChildRuntime` (`sidecar/src/childRuntimeOpen.ts:199-273`) then:

1. Starts an open attempt that `closeParent` can cancel. Each awaited step goes through `awaitOpenStep`, which races the step against cancellation and closes a session that loads after cancellation.
2. Paints persisted history immediately, without waiting for it.
3. Reserves capacity. A queued child returns here and is opened later by `admitNextQueued`.
4. Loads the provider session with the parent's cwd, profile, and MCP servers, minus the Canvas server, because a child has no turn lease of its own.
5. Resolves and arms the compaction limit, increments `child.runtimeGeneration`, takes autonomy from the loaded session's init result, starts tracking the process under the parent, subscribes to notifications, persists, publishes, seeds context, and drives any queued send.

Opening a runtime only observes a child. A child the harness is still running keeps status `running`; only a turn DROIDEX drives, an interrupt, or a settlement changes it.

### Driving child turns

`drive` (`sidecar/src/ChildSessions.ts:828-866`) increments `child.turn.generation`, streams through `eventFlow.applyStreamEvent`, and stops applying events once `isCurrentTurn` fails. `settleTurn` flushes this source's buffered rows, stops context polling, refreshes context, then either closes the runtime (`closeWhenIdle`), hands off to automatic compaction, drives the next queued send, or marks the child `paused`. A paused child whose parent has other children queued for capacity closes its runtime so a queued child can run.

### Agent waves

A harness does not tell an idle parent that its background agents finished. DROIDEX does it itself (`sidecar/src/childWaveWake.ts`). When a child reaches `completed` or `failed`, `noteWaveSettlement` records it in `settledSinceWake` and calls `retryAgentWave`, which:

- returns while any sibling is `pending`, `running`, or queued;
- builds one entry per settled agent (name, status, last reported step);
- calls `lifecycle.wakeForSettledAgents` with `agentWakePrompt(agents)` and the notice `AGENT_WAKE_NOTICE` ("Agents finished; continuing").

`wakeForSettledAgents` (`sidecar/src/SessionLifecycle.ts:1144-1154`) refuses while the parent is interrupting or compacting, so the wave is retained and retried later. It accepts without a new turn for Mission Control sessions and when a turn is already running or queued. Otherwise it starts a turn with `continueTurn`, which shows only the notice.

### Child runtime budget

Limits are read in `sidecar/src/SessionManager.ts:237-254`:

| Setting | Default | Range |
| --- | --- | --- |
| `DROID_CONTROL_MAX_OPEN_CHILD_SESSIONS` | 4 | 1 to 24 |
| `DROID_CONTROL_MAX_LIVE_CHILD_RUNTIMES` | the open-session limit | 1 to the open-session limit |
| `DROID_CONTROL_MAX_QUEUED_CHILD_RUNTIMES` | 16 | 0 to 64 |

`childRuntimeLimits` sets `maxLive` to the smaller of the first two. The budget applies per parent. `decideChildRuntimeCapacity` (`sidecar/src/childRuntimeBudget.ts`) counts live runtimes plus reserved open slots:

- under `maxLive`: `reserve`;
- at `maxLive` with an idle child runtime (idle turn, not compacting, no pending sends): `evict` the least recently used one;
- otherwise, if the queue has room: `queue`;
- else `reject`.

`takeNextQueuedChild` pops the queue only while a slot is free.

### Idle child retirement

`retirableChildRuntimes` (`sidecar/src/childRuntimeRetirement.ts`) releases a child runtime once it has been settled and unused for `CHILD_RUNTIME_IDLE_RETIREMENT_MS` (5 minutes). Settled means: status `paused`, idle turn, not auto-compacting, no pending sends, not interrupting, not marked `closeWhenIdle`, not queued, no `mutationTail`, no open attempt, no result awaiting durability, and the parent not closing. The child, its transcript, and its history survive; opening it again reloads the provider session (about 3 seconds) and paints history first.

`parentHasUnsettledChildren` is the related check used by top-level retirement: a parent with pending spawns, open attempts, reserved slots, queued runtimes, or a child with work in flight cannot be retired, because retiring a parent closes its whole subtree.

Both child and session retirement use `RuntimeRetirementTimer` (`sidecar/src/runtimeRetirementTimer.ts`): a single `unref`'d timer per owner, armed for the earliest due time and cancelled when nothing is retirable.

### Closing and shutdown

`closeWhenIdle` closes the child now if its turn is idle, otherwise at `settleTurn`. `closeParent` (`sidecar/src/ChildSessions.ts:617-633`) marks the parent `closing`, cancels open attempts, closes every child runtime, clears its queues, and lets `ChildProviderCleanup` (`sidecar/src/childProviderCleanup.ts`) close provider-side children. `shutdown` closes every parent.

### Child history watch

Droid's autonomous Task process writes its own transcript file, which another SDK process could not subscribe to, so the selected pane watches the file. `ChildHistoryWatch` (`sidecar/src/ChildHistoryWatch.ts`) holds one selection per bridge connection and coalesces a write burst into one read after `WRITE_SETTLE_MS` (100 ms). `parentClosing` unbinds but keeps the selection, so a pane rebinds when the parent reopens.

### Mission Control projection

`MissionControlPolicy.apply` (`sidecar/src/MissionControlPolicy.ts:51-85`) acts only on `mission-control` sessions. It persists and emits `mission.features`, emits `mission.progress`, maps mission state onto the session phase, and correlates worker events to children through `admitChildObservation`. `resolveDefaultSettings` supplies worker and validator model defaults.

### Top-level session retirement

```mermaid
flowchart TD
    Facts[SessionRetirementFacts per live session]
    Eligible{isRetirableSession}
    Cap{more than 3 eligible?}
    Due{idle 30 min?}
    Recheck[re-decide before each close]
    Close[lifecycle.close preserve-pending]
    Facts --> Eligible
    Eligible -->|no| Keep[stay live]
    Eligible -->|yes| Cap
    Cap -->|oldest beyond 3| Recheck
    Cap -->|within 3| Due
    Due -->|yes| Recheck
    Due -->|no| Keep
    Recheck --> Close
```

`SessionRuntimeRetirement` (`sidecar/src/sessionRuntimeRetirement.ts`) keeps at most three settled off-screen runtimes, and releases any of them once idle for `SESSION_RUNTIME_IDLE_RETIREMENT_MS` (30 minutes). A session is retirable only when none of these holds: it is on screen; its phase is unanswered (`intake`, `awaiting_plan_approval`, `awaiting_run_start`, `initializing`); it is streaming, compacting, interrupting, or closing; it has queued sends, unsettled children, an open browser, pending settings, agent-started processes, or a live voice session.

Details that matter when changing it:

- `idleSince` is the later of `summary.updatedAt` and the time the session left the screen, so a chat read for twenty minutes does not count as idle for those minutes.
- Nothing is retirable until the renderer first reports what is on screen.
- Each release awaits, so `sweepOnce` decides again just before each close.
- A failed release sets a 5-minute cool-down (`SESSION_RUNTIME_RELEASE_RETRY_MS`) and emits an error once instead of on every pass.
- `releaseOldestForCapacity` releases the longest-idle retirable session immediately when a delivery needs a runtime.
- Retiring runs `lifecycle.close(id, 'preserve-pending')`, the same close as an explicit close. The transcript, history, and sidebar entry survive, and nothing is written to the chat.

### Warm-up

`SessionRuntimeWarmUp` (`sidecar/src/sessionRuntimeWarmUp.ts`) resumes a released or never-opened session when the renderer reports it as selected, so the CLI boots while the user types. A selection must hold for `SELECTION_SETTLED_MS` (250 ms) so arrowing through the sidebar does not spawn processes. Warm-ups run one at a time and wait for boot reconciliation (`ready`). A warm-up is skipped if the selection changed, the session is already live, or it cannot be resumed. A warm-up starts no turn and writes no transcript row. `flush` runs a pending warm-up immediately.

### Restart adoption

`SessionAdoption` (`sidecar/src/sessionAdoption.ts`) keeps the journal current through `persistLiveSet`, which runs when the live set or children change and when a session's streaming flag flips (`observeSummary`). The journal records each live session's provider id, phase, streaming flag, and last activity; live children; and agent-spawned processes with their start times.

On boot, `adoptOnce`:

1. Treats the journal as foreign when its owner pid is alive, is not this process, and its recorded boot time is within 60 seconds of this machine's boot time (`SAME_BOOT_TOLERANCE_MS`). A foreign journal is left untouched, and writes are skipped until that sidecar exits.
2. Reaps processes the previous run left behind, matched by start time so a recycled pid is never signalled.
3. Waits for history to be ready.
4. Skips sessions that `retirableSessions` would release immediately, using `adoptedSessionFacts`, so boot does not spawn runtimes the first sweep would close.
5. Resumes each remaining session. One that was streaming continues with `RESTART_CONTINUE_PROMPT`. One that cannot be resumed is persisted as interrupted (phase `paused` if it was streaming) with a status row.
6. Records running children as interrupted, and writes the journal again.

The interrupted records reach reconnecting renderers through `SessionManager.runtimeSnapshot()`.

## Integration points

- **Lifecycle:** `SessionLifecycle` calls `attachParent` on open and `closeParent` on close, and provides `wakeForSettledAgents`, `continueTurn`, `resume`, and `close` (see [Sessions and lifecycle](systems--sidecar-session-core--sessions-and-lifecycle)).
- **Event flow and compaction:** child ownership of stream rows, child compaction targets carrying parent, runtime, turn, and configuration generations (see [Events, context, and compaction](systems--sidecar-session-core--events-context-and-compaction)).
- **Providers:** child runtimes load through Droid's `FactoryRuntime.loadSession`; harness-managed children of Claude Code and Codex keep native identities (see [Provider adapters](systems--provider-adapters)).
- **History:** child records are upserted and read through `HistoryPersistence` (see [History persistence](systems--history-persistence)).
- **Bridge:** `child.open`, `child.send`, `child.interrupt`, `child.updateSettings`, `child.loadHistory`, and `child.watchHistory` commands; `child.updated`, `child.error`, `mission.features`, and `mission.progress` events (see [Bridge commands and events](api--bridge-commands-and-events)).

## Entry points for modification

- **Child admission rules:** `admitChildObservation` in `sidecar/src/ChildSessions.ts`, plus the pure helpers in `sidecar/src/ChildSessionState.ts`.
- **Child runtime limits:** the environment-backed constants in `sidecar/src/SessionManager.ts` and the decisions in `sidecar/src/childRuntimeBudget.ts`.
- **What keeps a child or session live:** `isSettled` in `sidecar/src/childRuntimeRetirement.ts` or `SessionRetirementFacts` in `sidecar/src/sessionRuntimeRetirement.ts`. Re-arm the owner's timer wherever the new fact can change.
- **Wake prompt wording:** `agentWakePrompt` in `sidecar/src/childWaveWake.ts`.
- **Journal contents:** `LiveRuntimeIdentities` in `sidecar/src/liveRuntimeJournal.ts` and `persistLiveSet` in `sidecar/src/sessionAdoption.ts`.

## Key source files

| File | Lines | Role |
| --- | --- | --- |
| `sidecar/src/ChildSessions.ts` | ~1380 | Child session owner |
| `sidecar/src/ChildSessionState.ts` | ~465 | Child state shapes and transitions |
| `sidecar/src/childRuntimeOpen.ts` | ~375 | Open-attempt protocol |
| `sidecar/src/childRuntimeBudget.ts` | ~125 | Capacity decisions |
| `sidecar/src/childRuntimeRetirement.ts` | ~90 | Child idle retirement rules |
| `sidecar/src/childWaveWake.ts` | ~40 | Wave wake prompt |
| `sidecar/src/ChildHistoryWatch.ts` | ~180 | Task transcript watch |
| `sidecar/src/MissionControlPolicy.ts` | ~225 | Mission Control projection |
| `sidecar/src/sessionRuntimeRetirement.ts` | ~320 | Session idle retirement |
| `sidecar/src/sessionRuntimeWarmUp.ts` | ~95 | Selection warm-up |
| `sidecar/src/sessionAdoption.ts` | ~255 | Restart adoption |
| `sidecar/src/liveRuntimeJournal.ts` | ~175 | Journal file |
| `sidecar/src/runtimeRetirementTimer.ts` | ~40 | Shared retirement timer |
