# Agents and missions

Active contributors: Anas, anasibnanwar, Evi

## Purpose

This page describes the user-facing experience of subagents and AGI Mission
Control: what a child session is, how the Agents pane presents it, how the
three providers differ, how completed "waves" wake the parent, and what a
Mission adds on top of an ordinary session. For session basics see
[sessions-and-chat.md](features--sessions-and-chat); for the identity vocabulary see
[session identity](primitives--session-identity) and
[autonomy and modes](primitives--autonomy-and-modes).

## What a child session is

When an agent spawns subagents — Droid workers, Claude subagents, Codex native
threads, or Mission workers and validators — DROIDEX models each one as a
parent-owned child session keyed by the stable pair `parentAppSessionId +
childSessionId`. Children never enter the left navigation or `sessions.list`;
they appear only under their parent, in the right context panel and the Agents
utility pane. A child's provider runtime identity (`providerSessionId`) is
replaceable and is never used as a renderer key.

Key properties:

- **Stable identity.** `childSessionId` survives provider replacement, runtime
  retirement, and reload. Historical or unavailable children stay selectable
  for transcript review while mutating actions (send, Stop, interrupt) stay
  disabled.
- **Admission into history.** Routed non-Droid child output is written to its
  own transcript file `provider-sessions/<childSessionId>.jsonl` through the
  same provider transcript writer the parent uses. The child header records its
  parent, keeping it out of top-level history; child replay resolves the stable
  identity back to that file, so a child's transcript survives restarts and
  sidecar adoption.
- **Capacity and queueing.** Every live child runtime is an OS process
  (~350 MiB resident), so at most **4 child runtimes** are live concurrently.
  `childRuntimeBudget` decides admission and eviction under pressure;
  `childRuntimeRetirement` releases an idle runtime after 5 minutes, but only
  once the child is fully settled. A child doing work is never retired. Spawns
  beyond the budget are queued (shown as "Queued"), and a queued child's sends
  wait in its pending list until a runtime is admitted.
- **Child settings.** Task children keep their custom-agent label and the
  effective model/reasoning effort from that exact provider-session launch as
  separate metadata. The renderer never derives a child's model from its label
  or from the parent. Children report their confirmed effective autonomy only
  while their runtime is live; historical or unopened children report none and
  the renderer labels them "provider managed".
- **Not background processes.** Background servers and commands the agent
  started are a different surface — see
[workspace panels](features--workspace-panels).

## The agents pane

Two surfaces cooperate:

- **Subagents rollup** — `src/components/SubagentsPanel.tsx` renders one
  fixed-height summary line in the right context panel: stacked pixel-creature
  avatars (up to 4, then `+N`) beside a "N working · M done" rollup. Opening
  the popover lists every agent with its label, effective model and effort,
  and status (Working / Starting / Idle / Done / Failed / Queued). The
  section's height never depends on agent count, so spawning a wave never
  reflows the Context panel.
- **Agents utility pane** — selecting a child opens its detail pane, which
  owns a child-history subscription (`child.loadHistory` in
  `src/lib/commands.ts`) on the bridge connection. Only the selected child is
  read; sibling changes do no transcript work, and reads coalesce while one is
  pending. The pane renders the chat's existing `MessageFeed`
  (`src/components/MessageFeed.tsx`) with retry and earlier-message paging
  controls. Streaming follows the latest messages until the reader scrolls
  back; earlier pages and resized rows preserve the reader's anchor. Streaming
  children show live events from their runtime; historical children are
  read-only. Leaving the pane releases the inactive transcript window unless
  that child is still selected in the chat (`src/lib/transcriptStoreMemory.ts`,
  `src/hooks/storeChildSession.ts`).

Selection, readiness, transcript filtering, settings, send, steer, Stop, and
interrupt all resolve through one visible target keyed by
`parentAppSessionId + childSessionId` (`src/lib/childSessions.ts`).

## Provider differences

- **Droid, managed children** keep their own runtime and event stream; the
  pane subscribes to live child events through the sidecar's `ChildSessions`.
- **Droid, autonomous Task children** have no managed runtime: their
  transcripts are read from the saved provider file. The provider-file watcher
  refreshes the selected child's history after its path index reconciles; a
  runtime close only invalidates pending reads, and the reopened parent
  rebinds the open pane.
- **Claude subagents** are surfaced by requesting the SDK's full subagent
  conversation with `forwardSubagentText`. Tagged child rows use background
  ingress during and after the parent's turn; native message IDs assemble
  streamed chunks without repeating them on replay; the child's own frames
  supply its model, and admission waits for exact metadata instead of showing
  the parent's model.
- **Codex native child threads** — `sidecar/src/providers/codex/codexChildThreads.ts`
  observes native
  children through the parent's app-server connection. Each thread owns its
  item correlation and turn lifecycle; transcript events resolve the native
  thread ID to the parent's stable logical child ID. Children keep streaming
  after the parent turn settles, while late rows after child settlement or
  parent closure are rejected. Opening a Codex child reads its conversation
  without creating a Droid runtime. The parent's own native thread is never
  admitted as a child.

Adapter internals live in [provider adapters](systems--provider-adapters);
the sidecar ownership rules in
[sidecar session core](systems--sidecar-session-core).

## Waves and wake semantics

When a parent spawns a wave of children, each child settles independently, but
the results are delivered to the parent as one wake:

- Completed child waves **retain their result previews** until the parent
  accepts them (`sidecar/src/childWaveWake.ts` builds the wake prompt from
  each settled agent's name, status, and last reported step).
- **Pending or running siblings block delivery.** The wake fires only when no
  child of the parent is pending, running, or queued; manual and automatic
  compaction retry delivery on settlement.
- **Stop and Send never accept a wake.** A user Stop or a Send-now on the
  parent drops the pending wake rather than injecting it; accepted wakes use
  the ordinary background-turn error owner.

## Mission control

A **mission** is not a session. Per `AGENTS.md`, `session` is the universal
runtime and UI concept; `mission` is AGI Mission Control behavior only — a
`mission-control` session purpose layer that runs over a parent session. The
user-facing surface is `src/components/MissionControl.tsx`: an objective
prompt, a features board, worker/validator progress, and a mission transcript
rendered with the same `MessageFeed`.

- **High autonomy required.** Missions run unattended, so starting one below
  High autonomy is blocked until the user explicitly chooses High
  (`missionStartAllowed` in `src/lib/autonomy.ts`); the app never elevates
  silently.
- **Workers and validators** are ordinary parent-owned child sessions whose
  default settings resolve through
  `MissionControlPolicy.resolveDefaultSettings()` — role model/effort, else
  parent settings, else the catalog default.
- **Policy lives in the sidecar.** `sidecar/src/MissionControlPolicy.ts` owns
  only Mission policy and projection: features, progress entries, worker
  spawn correlation (provider session ↔ spawn ID ↔ stable child ID, with
  retired providers excluded), Mission phase mapping, and completion. It may
  call `ChildSessions`; `ChildSessions` never imports Mission Control.
- **Features** (`sidecar/src/missionFeatures.ts`) are the mission's feature
  tree — id, status (pending / in_progress / completed / cancelled),
  preconditions, expected behavior, verification steps. Both sources (SDK
  mission events and `features.json` on disk) are untrusted, so validation
  lives in that one construction path.
- **Progress projection** attaches `workerChildSessionId` to progress entries
  by correlating `worker_started`/completion events, so the Mission view can
  open the exact worker's transcript from a progress row.

## How it works

```mermaid
flowchart TD
    A[Parent spawns child] --> B{Runtime capacity?}
    B -- "4 live allowed" --> C[Admit child runtime]
    B -- over budget --> Q[Queue child 'Queued']
    Q -- slot frees --> C
    C --> S[Stream events to Agents pane]
    S --> T[Child settles completed or failed]
    T --> W{Siblings pending / running / queued?}
    W -- yes --> R[Retain result preview<br/>retry on settlement]
    W -- no --> P[Parent accepts wave wake]
    R --> P
    T --> H[Persist to provider-sessions childSessionId.jsonl]
    P --> X[Idle retirement after 5 min<br/>transcript and identity survive]
```

## Key source files

| File | Role |
| --- | --- |
| `sidecar/src/ChildSessions.ts` | Stateful owner of parent-child membership, canonical identity, admission, capacity, queues, turns, settings, cleanup, and child persistence/hydration |
| `sidecar/src/ChildSessionState.ts` | Child settings derivation and parent lease types |
| `sidecar/src/childRuntimeBudget.ts` | Live-child budget (4), admission, and queue take-off |
| `sidecar/src/childWaveWake.ts` | Settled-agent collection and the wake prompt the parent accepts |
| `sidecar/src/MissionControlPolicy.ts` | Mission policy: features, progress projection, worker/validator spawn correlation, phase, completion |
| `sidecar/src/missionFeatures.ts` | Single validated construction path for `BridgeFeature` from untrusted sources |
| `src/components/SubagentsPanel.tsx` | Fixed-height Subagents rollup and per-agent popover in the context panel |
| `src/components/MissionControl.tsx` | Mission Control surface: objective, features board, progress, mission transcript |
| `src/lib/childSessions.ts` | Renderer helpers: ordering, labels, metadata, visible-target resolution |
| `src/hooks/storeChildSession.ts` | Child store slice: selection, runtime state, transcript windows |
| `src/lib/commands.ts` | `child.loadHistory` and other child bridge commands |

## Integration points

- **Session timeline** (`sidecar/src/SessionTimeline.ts`): child replay,
  record-before-emit for live child events, and the per-child transcript
  writer. See [sidecar session core](systems--sidecar-session-core).
- **Session registry**: children never enter `SessionRegistry` or
  `sessions.list`; the registry owns parents only.
- **Compaction**: parent and child context targets stay isolated by
  `appSessionId` or the exact `parentAppSessionId + childSessionId` pair;
  child automatic settlements validate captured generations before publishing.
- **Runtime residency**: child runtime retirement (5 min idle) and session
  runtime retirement (30 min) share the same close semantics — transcript,
  history, and identity survive; see
  [sidecar session core](systems--sidecar-session-core).
- **Renderer navigation**: the utility pane reuses `MessageFeed` and the
  shared transcript window policy rather than a child-specific viewer.

## Entry points for modification

- **Admission, capacity, or queueing behavior**: `sidecar/src/ChildSessions.ts`
  and `sidecar/src/childRuntimeBudget.ts`; keep `ChildSessions` free of
  Mission imports.
- **Wake semantics** (previews, blocking, Stop/Send refusal):
  `sidecar/src/childWaveWake.ts` plus the delivery gate in `ChildSessions`
  (`settledSinceWake`).
- **Agents pane presentation**: `src/components/SubagentsPanel.tsx` for the
  rollup; the utility pane's loading and paging flow through
  `src/hooks/storeChildSession.ts` and `src/lib/childSessions.ts`.
- **Provider child transcripts**: Droid managed (runtime events), Droid Task
  (provider-file reads), Claude (`forwardSubagentText`), Codex
  (`sidecar/src/providers/codex/codexChildThreads.ts`). Adapter internals and cross-process protocol changes
  belong in [provider adapters](systems--provider-adapters).
- **Mission policy or projection**: `sidecar/src/MissionControlPolicy.ts` and
  `sidecar/src/missionFeatures.ts`; the autonomy gate for starting a mission
  is `missionStartAllowed` in `src/lib/autonomy.ts`.
- **Cross-process contracts** (`child.*` bridge commands, `ServerEvent`
  child payloads): change the sidecar protocol definitions and all consumers
  in the same commit.
