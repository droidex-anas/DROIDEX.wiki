# Design decisions

Active contributors: Anas, anasibnanwar

These entries summarize deliberate decisions recorded in
`docs/architecture.md` and
`AGENTS.md`. Each gives
the decision, the reason, where it lives, and what breaks when ignored.

## History persistence runs in worker threads behind a writer-generation lease

One writer worker thread owns the SQLite connection and executes each batch in a
single `BEGIN IMMEDIATE` transaction; a separate index worker owns provider-file
reconciliation and FTS5 updates. A transactional writer-generation lease rejects
work from a timed-out worker after its replacement starts, so a late termination
cannot overwrite recovered state or cross a durability checkpoint. The reason:
high-frequency transcript writes, file-tree walks, and text indexing would
otherwise stall the sidecar's orchestration event loop, and a zombie worker
could commit over recovered state. Lives in
`sidecar/src/historyPersistenceWorker.ts`
and `sidecar/src/history.ts`.
Ignore it and you get an unresponsive bridge during agent streams and split-brain
history after a worker timeout.

## The sidecar, not the renderer, owns canonical session state

Live canonical session state stays in the sidecar; the renderer projects it. The
renderer never calls the Droid SDK directly — it goes through preload APIs and
the bridge (`sidecar/src/SessionManager.ts`,
`sidecar/src/SessionRegistry.ts`).
The reason: provider processes, child runtimes, and turn settlement have one
authoritative owner, and remote browsers run the same renderer, so any state the
renderer "owned" would need a second sync path. Moving canonical state into the
renderer creates two sources of truth and makes session replacement races
unfixable.

## Electron main owns browser pages, not the renderer

The renderer mounts each chat's page as a `<webview>` only with a one-time token
main issues; main binds, hardens, and navigates it, and the sidecar's browser
tools reach main over a private IPC channel opened when main spawns the sidecar.
The reason: page binding, screenshot masking, accessibility reads, and trusted
CDP input are security-sensitive and must live in the privileged process — the
renderer and the agent must not be able to forge page access. Lives in
`electron/nativeBrowserRequests.cjs`,
`electron/browserScreenshot.cjs`,
and
`sidecar/src/browser/desktopBrowserChannel.ts`.
Bypass main and you strip masking, frame scoping, and the ordering guarantees
between actions and reads.

## Delete and archive tombstones live in renderer storage

Durable delete/archive tombstones are stored only in renderer storage so they
survive metadata caps and catalog omissions, keeping retained chats hidden. The
reason: the canonical catalog deliberately caps and prunes summaries; if
tombstones lived in the catalog, a pruned tombstone would resurrect a deleted
chat. Ignore this and deleted chats reappear after history compaction or a
missing-transcript window.

## The regression suite is held out with human-only approval

`sidecar/regression/` holds
regression contracts for history durability, child persistence, and session
races. `npm test` skips it; `test:ci` runs it; any change requires a maintainer's
`regression-approved` label bound to the exact PR head and base. The reason: the
suite is the record agents and reviewers cannot quietly weaken — agents are
excluded from its inventories, and only a human changes it. Treat it as
read-only-by-default; editing it without the approval flow fails CI.

## Idle retirement budgets for children and sessions

Child runtimes retire after 5 idle minutes, top-level sessions after 30, each
only when fully settled; `childRuntimeBudget` and `sessionRuntimeRetirement` own
the timers (`sidecar/src/ChildSessions.ts`,
`sidecar/src/sessionRuntimeRetirement.ts`).
The reason: each provider runtime is an operating-system process of roughly
350 MiB, the dominant memory cost in the app. The budgets differ because of
where the cost lands — a child reload hides behind its own loading state, while
a session reload charges the user's next prompt. Retirement writes nothing to
the transcript; a working child is never retired. Skip the settled checks and
you kill runtimes mid-turn.

## Two SQLite databases: canonical history vs derived search cache

`session-index.sqlite` is canonical durability; `session-search.sqlite` holds
cached file summaries and FTS5 state. A corrupt search database is never
auto-deleted, because retained summaries for unavailable transcripts cannot be
reconstructed from provider files. The reason: "derived" data is only
rebuildable when the source still exists; for retained-but-missing transcripts
the cache is the only copy, so DROIDEX fails visibly and asks for a backup
instead of silently destroying data. Lives in
`sidecar/src/history.ts`
and the index worker.

## Withdrawn steers use explicit withdrawal semantics

`session.withdrawSteer` carries `appSessionId`, `steerId`, and a `requestId`;
`session.steerWithdrawn` confirms with the full prompt text. The renderer keeps
a lost withdrawal marked and retries once per bridge reconnect; it never infers
withdrawal from the pending list. The reason: providers hold steers differently
(Claude needs `cancelAsyncMessage` confirmation that survives provider shutdown;
Codex and Droid cannot withdraw harness-held steers at all), so an inferred
"it's gone from pending, therefore withdrawn" can lie. Lifecycle retains the
latest 64 withdrawn/delivered outcomes per session so receipts replay — see
`sidecar/src/SessionLifecycle.ts`.
Infer instead of confirm and a withdrawn prompt silently reaches the model.

## Bridge batching with generation and sequence framing

A bounded write-behind queue sends lossless event rows and latest-wins
summary/child snapshots to the history worker in ordered transactions; batched
durability boundaries (session create, turn settlement, replacement, shutdown)
force a `synchronous=FULL` WAL checkpoint before publishing completion, while
owners revalidate the captured session or turn after every await. The reason:
streaming throughput and crash-safe settlement are different problems — most
writes can be cheap and ordered, the few that define durable state cannot. Lives
in
`sidecar/src/historyPersistenceQueue.ts`.
Drop the revalidation and a settled turn writes into a session that was replaced
mid-checkpoint.

## DROIDEX writes its own provider transcripts for Claude and Codex

App-owned Claude and Codex chats get DROIDEX-written transcript files
(`provider-sessions/<id>.jsonl`) admitted to history after their first durable
prompt — including interrupted first turns — while external Droid files require a
completed exchange. Stored provider and settings stay authoritative. The reason:
harness-owned files have different admission and durability semantics, and
DROIDEX needs a transcript it controls to survive interrupted turns, resume
app-owned chats, and keep titles and summaries when the provider file disappears.
Lives in
`sidecar/src/SessionTimeline.ts`.
Route app-owned chats through provider-owned files and interrupted first turns
vanish from history.
