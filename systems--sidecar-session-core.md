# Sidecar session core

Active contributors: Anas, Evi, Nik

## Purpose

The session core is the part of the Node sidecar that owns every agent conversation while DROIDEX runs: opening and resuming provider runtimes, running turns, routing streamed output into the transcript, correlating permission requests, compacting context, managing child agents, and releasing idle provider processes. It sits between the bridge (`sidecar/src/bridgeServer.ts`) and the provider adapters (see [Provider adapters](systems--provider-adapters)), and it hands settled rows and summaries to [History persistence](systems--history-persistence).

The design is a set of single-owner modules, each holding one kind of mutable state, wired together by one composition root: `SessionManager` (`sidecar/src/SessionManager.ts`). The long-form authority is the "Sidecar session core", "Child runtime residency", and "Session runtime residency" sections of `docs/architecture.md`; this section explains how the code implements them. The identity rules these modules follow are described in [Session identity](primitives--session-identity).

This section has three sub-pages:

- [Sessions and lifecycle](systems--sidecar-session-core--sessions-and-lifecycle): create, resume, send, steers, Send now, interruption, close, and live settings changes.
- [Events, context, and compaction](systems--sidecar-session-core--events-context-and-compaction): stream normalization, the transcript timeline, context meters, compaction generations, and permission and question correlation.
- [Children and residency](systems--sidecar-session-core--children-and-residency): child sessions, the child runtime budget, idle retirement of child and session runtimes, warm-up, and restart adoption.

## Directory layout

All session-core modules live flat in `sidecar/src/`. There is no subdirectory; names group them.

```text
sidecar/src/
  index.ts                     sidecar entry: bridge, manager, shutdown wiring
  bridgeServer.ts              WebSocket transport, command validation, ordered event batches
  SessionManager.ts            composition root and public command dispatch
  SessionRegistry.ts           top-level live sessions and canonical summaries
  SessionLifecycle.ts          create/resume/send/steer/interrupt/close for primary sessions
  sessionOpening.ts            pure helpers that resolve a create or resume into a summary
  SessionCreateAdmission.ts    one create generation's ownership of first turn and writes
  SessionEventFlow.ts          normalized stream routing and terminal gating
  normalize.ts                 SDK event and notification -> bridge shapes
  SessionTimeline.ts           record-before-emit transcript path and history paging
  SessionContext.ts            context snapshots, polling, compaction generations
  SessionCompaction.ts         compaction limits, arming, automatic notifications, watchdogs
  sessionCompactionExecution.ts manual and historical compaction, provider swap
  compaction.ts                pure limit math and the runCompaction driver
  SessionInteractions.ts       approval and question correlation by requestId
  SessionModelSettings.ts      queued model/effort/window changes
  SessionForks.ts              fork and side-chat creation
  ChildSessions.ts             the single stateful owner of child sessions
  ChildSessionState.ts         child state shapes and pure transitions
  ChildHistoryWatch.ts         per-connection watch of a Droid Task transcript file
  childRuntimeBudget.ts        admission, eviction and queue decisions
  childRuntimeRetirement.ts    when an idle child runtime may be released
  childRuntimeOpen.ts          the open-attempt protocol for one child runtime
  MissionControlPolicy.ts      AGI Mission Control projection over children
  sessionRuntimeRetirement.ts  when an idle top-level runtime may be released
  sessionRuntimeWarmUp.ts      reopen a released runtime when its chat is selected
  sessionAdoption.ts           resurrect journalled sessions after a sidecar restart
  liveRuntimeJournal.ts        live-runtime-v2.json reader and writer
  shutdown.ts                  sidecar-wide shutdown stage ordering
```

## Key abstractions

| Abstraction | File | What it owns |
| --- | --- | --- |
| `SessionManager` | `sidecar/src/SessionManager.ts` | Constructs every owner, dispatches `ClientCommand`s, routes the few cross-module policies, and orders shutdown |
| `SessionRegistry<LiveSession>` | `sidecar/src/SessionRegistry.ts` | Live top-level sessions keyed by `appSessionId`, provider aliases, canonical and historical summaries, strict summary persistence |
| `LiveSession` | `sidecar/src/SessionLifecycle.ts` | One open top-level session: its summary, current `ProviderSession`, turn state, queues, and close state |
| `SessionLifecycle` | `sidecar/src/SessionLifecycle.ts` | Primary-session create, resume, send queue, steers, Send now, interrupt, relaunch, ordered close |
| `SessionEventFlow` | `sidecar/src/SessionEventFlow.ts` | Normalized events into the transcript, per-source terminal gating, side effects back to Manager |
| `SessionTimeline` | `sidecar/src/SessionTimeline.ts` | Recording each transcript event before it is emitted, streaming coalescing, history pages |
| `SessionContext` | `sidecar/src/SessionContext.ts` | Context meters, poll cadence, compaction generations, on-screen session report |
| `SessionCompaction` | `sidecar/src/SessionCompaction.ts` | Compaction trigger limits, automatic compaction notifications and watchdogs, manual compaction |
| `SessionInteractions` | `sidecar/src/SessionInteractions.ts` | Pending approvals and questions per session, grant signatures, the Spec-to-Auto exit |
| `ChildSessions` | `sidecar/src/ChildSessions.ts` | Parent-child membership, child identity, runtimes, queues, turns, settings, persistence |
| `SessionRuntimeRetirement` | `sidecar/src/sessionRuntimeRetirement.ts` | The rules and the one timer that release idle top-level runtimes |
| `SessionAdoption` | `sidecar/src/sessionAdoption.ts` | The live-runtime journal and boot-time resurrection |

## How it works

### Composition root

`SessionManager`'s constructor builds every owner in dependency order and passes each one a small dependency object of callbacks rather than references to whole modules (`sidecar/src/SessionManager.ts:390-946`). For example, `SessionLifecycle` receives `forgetInteractions`, `forgetEventFlow`, `closeBrowserSession`, and `releaseRuntimeForCapacity` as functions; it never imports `SessionInteractions` or `SessionRuntimeRetirement`. That keeps each owner testable on its own and keeps the direction of knowledge explicit: `ChildSessions` can call `SessionTimeline`, but `ChildSessions` never imports `MissionControlPolicy`.

Several callbacks reference owners constructed later (`this.lifecycle`, `this.runtimeRetirement`, `this.adoption`). That is safe because they are only invoked after construction finishes.

```mermaid
flowchart TD
    Manager[SessionManager]
    Registry[SessionRegistry]
    Lifecycle[SessionLifecycle]
    Timeline[SessionTimeline]
    EventFlow[SessionEventFlow]
    Context[SessionContext]
    Compaction[SessionCompaction]
    Interactions[SessionInteractions]
    Children[ChildSessions]
    Mission[MissionControlPolicy]
    Retire[SessionRuntimeRetirement]
    Adopt[SessionAdoption]
    Manager --> Lifecycle
    Manager --> Children
    Manager --> Mission
    Manager --> Retire
    Manager --> Adopt
    Lifecycle --> Registry
    Lifecycle --> Compaction
    Lifecycle --> Children
    Lifecycle --> EventFlow
    Children --> Timeline
    Children --> EventFlow
    Children --> Context
    Children --> Compaction
    EventFlow --> Timeline
    Compaction --> Context
    Compaction --> Timeline
    Mission --> Children
    Registry -->|onSummaryUpdated| Retire
    Registry -->|onLiveSetChanged| Adopt
```

The Manager keeps only policy that genuinely spans owners: `applyEventSideEffects` (Mission Control projection, harness model switches, and child admission from a parent's stream), `compactSession` (close admission, idle checks, then settlement through Lifecycle), `setAutonomy` and `applyAutonomy` (per-session serialized autonomy writes), and `performShutdown`.

### Command flow

```mermaid
sequenceDiagram
    participant R as Renderer
    participant B as bridgeServer
    participant I as index.ts onCommand
    participant M as SessionManager.handle
    participant O as Owner module
    R->>B: JSON ClientCommand over WebSocket
    B->>B: assertValidBridgeCommand
    B->>I: onCommand(command, pageId)
    I->>I: projects, canvas, automations get first refusal
    I->>M: manager.handle(command)
    M->>O: lifecycle / childSessions / interactions / ...
    O-->>M: emit(ServerEvent)
    M-->>B: emit callback from index.ts
    B-->>R: ordered, batched ServerEvent stream
```

1. `bridgeServer.ts` parses and validates each frame (`assertValidBridgeCommand`), handles `child.watchHistory` and voice-ownership commands itself, and passes the rest to `options.onCommand` (`sidecar/src/bridgeServer.ts:314-335`). A thrown error is sent back to that socket only, as an `error` event.
2. `sidecar/src/index.ts` gives the project, Canvas, and automation handlers a chance to claim the command first, then calls `manager.handle(command)`. A `session.interrupt` or `session.close` also tells Projects that the user stopped, without waiting on disk.
3. `SessionManager.handle` (`sidecar/src/SessionManager.ts:1073-1385`) is one `switch` over the command type. Most cases forward to one owner: `session.send` goes to `lifecycle.send`, `approval.respond` to `interactions.respondToApproval`, `child.open` to `childSessions.open`, and so on. An unknown type emits `bridge.unsupported_command` with the command's `requestId`, so a renderer newer than the sidecar fails visibly.
4. Owners publish results through the `emit` callback passed to the Manager's constructor. `index.ts` observes these events for usage, projects, and automations before the bridge's `BridgeEventBatcher` delivers them in order to every connected client. See [Bridge commands and events](api--bridge-commands-and-events).

Some commands produce a correlated reply instead of a fire-and-forget event: `session.withdrawSteer` emits `session.steerWithdrawn` with the same `requestId`, `session.updateSettings` emits `session.model_update_applied` or `session.autonomy_update_applied` (or the matching `_failed` error), and `sessions.reanchorCwd` emits `sessions.cwdReanchored`.

### Revalidation after every await

Every asynchronous operation in the core captures the identity it started against and checks it again after each `await` before applying a result. The pattern is an `isCurrent` closure built from the captured values:

```ts
const isCurrent = () =>
  !this.shutdownPromise &&
  this.registry.getLive(appSessionId) === liveSession &&
  liveSession.session === session &&
  !hasSessionCloseStarted(liveSession) &&
  !session.isClosed;
```

That one is from `applyAutonomy` (`sidecar/src/SessionManager.ts:2111-2116`). The same shape appears in `SessionLifecycle.steer`, `interrupt`, `observeProviderClosure`, `SessionInteractions.decideApproval`, and `runPrimaryTurn` (`sidecar/src/providers/primaryTurn.ts`). Child operations compare numeric generations instead: parent generation, runtime generation, turn generation, and configuration generation (see [Children and residency](systems--sidecar-session-core--children-and-residency)). Lifecycle also keeps two counters that outlive a `LiveSession`: a per-chat stop count and a global close generation, so a Stop or close takes back work even when no runtime exists yet (see [Sessions and lifecycle](systems--sidecar-session-core--sessions-and-lifecycle)).

### Shutdown ordering

Sidecar shutdown starts in `sidecar/src/index.ts`, which calls `shutdownSidecar` (`sidecar/src/shutdown.ts`) under a five-second force-exit timer. Canvas admission, session shutdown, and Canvas cleanup start together; automations persist after sessions settle, then usage, metrics, and finally the bridge close. Each stage runs even if an earlier one failed, and the first error is rethrown at the end.

`SessionManager.shutdown()` is idempotent: it stores one `shutdownPromise`, after which `handle` rejects every command and every `isShutdownStarted()` check in the owners turns false. `performShutdown` (`sidecar/src/SessionManager.ts:2384-2427`) then:

1. Stops sources of new work: child history watches, the history `onDurable` retry hook, history queries, sidebar requests, the retirement and warm-up timers, provider probes, and account usage.
2. Runs `lifecycle.closeAll()` while concurrently closing session-file serving. `closeAll` first kills every session's agent processes in one parallel pass (paying the kill grace once, not per session), then closes each session in the `discard-pending` mode.
3. Shuts down `ChildSessions`, then disposes the agent process monitor, clears Mission Control, context, and compaction state, closes browsers, flushes buffered streaming rows, and finally closes history.

The flush of streaming rows before `history.close()` is what keeps the last coalesced deltas of a turn from being lost on quit.

## Integration points

- **Bridge:** `sidecar/src/bridgeServer.ts` delivers commands and replays ordered event batches on reconnect; `SessionManager.runtimeSnapshot()` supplies the snapshot a reconnecting renderer receives, including live sessions, children, agent processes, persistence health, and sessions adoption marked interrupted.
- **Providers:** `SessionLifecycle` and `ChildSessions` call `Provider.create`, `ProviderSession.stream`, `steer`, `withdrawSteer`, `interrupt`, `setAutonomy`, and Droid's `FactoryRuntime.loadSession`. See [Provider adapters](systems--provider-adapters).
- **History:** `SessionRegistry` writes canonical summaries, `SessionTimeline` records transcript events, and `ChildSessions` upserts child records, all through `HistoryPersistence`. See [History persistence](systems--history-persistence).
- **Automations and Projects:** `deliverScheduledMessage`, `steerRunningTurn`, `createAutomaticSession`, and `onSessionAvailable` are the Manager's public methods for unattended delivery.
- **Renderer behavior:** child panes and Mission Control are described in [Agents and missions](features--agents-and-missions).

## Entry points for modification

- **A new bridge command:** add it to `sidecar/src/protocol.ts` and `sidecar/src/bridgeCommandValidation.ts`, add a `case` in `SessionManager.handle` that forwards to the owner, and update the renderer consumer in the same commit.
- **A new owner module:** construct it in the `SessionManager` constructor, give it a narrow dependency interface of callbacks, add its `forget*` hook to `SessionLifecycle.closeSessionResources` if it holds per-session state, and add its cleanup to `performShutdown`.
- **A new reason a session must stay live:** add a fact to `SessionRetirementFacts` in `sidecar/src/sessionRuntimeRetirement.ts` and call `runtimeRetirement.arm()` wherever that fact can change.
- **Any new async path:** capture identity before the first `await` and check an `isCurrent` closure after each one; never apply results to whatever `registry.getLive(id)` returns later.

## Key source files

| File | Lines | Role |
| --- | --- | --- |
| `sidecar/src/SessionManager.ts` | ~2600 | Composition root, `handle` dispatch, autonomy writes, compaction coordination, shutdown |
| `sidecar/src/SessionLifecycle.ts` | ~2270 | Primary session lifecycle and turn queue |
| `sidecar/src/ChildSessions.ts` | ~1380 | Child session owner |
| `sidecar/src/SessionRegistry.ts` | ~500 | Top-level live map and summaries |
| `sidecar/src/SessionTimeline.ts` | ~630 | Transcript recording and paging |
| `sidecar/src/SessionContext.ts` | ~630 | Context meters and generations |
| `sidecar/src/SessionCompaction.ts` | ~520 | Compaction policy |
| `sidecar/src/SessionInteractions.ts` | ~380 | Approval and question correlation |
| `sidecar/src/SessionEventFlow.ts` | ~335 | Event routing |
| `sidecar/src/bridgeServer.ts` | ~510 | Transport and dispatch surface |
| `sidecar/src/index.ts` | ~355 | Process wiring and shutdown stages |
| `sidecar/src/shutdown.ts` | ~80 | Shutdown stage ordering |
