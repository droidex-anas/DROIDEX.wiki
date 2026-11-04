# Local projects

Active contributors: Anas, Evi, anasibnanwar

## Purpose

A Local Project is one conversation — the **lead** — that runs others. The lead
and every **thread** it starts are ordinary top-level sessions, not harness
subagents: each keeps its own history, settings, transcript, and runtime
identity, and each can be opened, steered, and reviewed like any other chat.
`sidecar/src/projects/ProjectService.ts` owns the project graph over those
sessions: membership, plans, holds, and tool authority. The authoritative
behavior spec is `docs/projects.md`; the architecture summary is the "Local
Projects" section of `docs/architecture.md`.

The project's memory is a local `projects.json` ledger (DROIDEX user-data
directory): who started whom, each thread's latest reply, messages waiting to
be delivered, threads waiting to start, the plan, the lead's to-dos, holds, and
unread flags. Writes are atomic replacements with private permissions;
`sidecar/src/projects/store.ts` bounds the ledger (6 MiB reply trimming, 8 MiB
refusal) and persists membership before a new session receives its first task.

## How it works

### Roles and authority

The lead owns the goal and the plan and is the only chat that talks to the
user. Every thread belongs to the chat that started it; threads can start
their own, up to three levels below the lead. Threads inherit their owner's
autonomy and can never exceed it. Messages from the lead or direct owner are
instructions within that ceiling; reports remain data. `thread_approve` works
only within the caller's own autonomy — anything beyond that asks the user one
question, and no approval raises autonomy or changes a sandbox. Permission
requests stay visible in the thread and wake the lead; they are never answered
away from the human. Authority checks live in `checkWithinAutonomy` in
`sidecar/src/projects/threadStart.ts` and the service's tool handlers.

### Waking and admission

`sidecar/src/projects/ProjectWakeQueue.ts` owns wake claims, admission
cancellation, and turn slots. A report, a thread's question or approval
request, a thread failure or rate limit, a due to-do, the last working thread
going idle, a user message, or Resume wakes the lead — nothing else. Admission
rotates fairly between projects of the same priority, resumes go before queued
spawns, and **at most two worker deliveries start turns at once**
(`MAX_ACTIVE = 2`), with sleeping leads in a separate lane that wakes before
new worker starts. Steering into a running turn needs no slot; a turn parked
on a question or a user-only permission request holds no slot. A delivery loop
above `max(60, 3 × threads)` in five minutes holds the project
(`LOOP_WINDOW_MS` / `LOOP_LIMIT`). The wake queue **reuses the
scheduled-delivery receipt** rather than inventing another runtime queue; see
[automations](features--automations) and [sidecar session core](systems--sidecar-session-core).
`SessionLifecycle` remains the sole runtime owner; automatic worker opens and
resumes share a limit of 20 runtimes.

### Turns, reports, and reads

`sidecar/src/projects/projectTurns.ts` reads each settled turn of a project
conversation, routes a thread's own question to the chat that started it
(options intact, answered with `thread_answer`), and writes one **bounded
report**: an excerpt of the final primary reply capped at 1,200 characters —
or the error, the stop, or the silence. **Thinking and tool output never enter
a report.** `thread_read` gives the owner the rest (up to 8,192 characters per
reply; `full: true` reads the latest settled reply from the transcript without
truncation). `sidecar/src/projects/activity.ts` keeps a bounded final reply and
the turn's last error, opening the turn on the streaming flag or first model
event so a reply that opened no turn is not reported as silence. Snapshots and
reply-specific unread acknowledgement live in `sidecar/src/projects/projectReads.ts`;
the unread flag is the safety net that survives lost pushes. The lead playbook
returned by `project_guide` is `sidecar/src/projects/projectLeadGuide.ts`.

### Inboxes, holds, and recovery

`sidecar/src/projects/projectInbox.ts` owns refusal recovery, retained reports
and questions, restart continuations, approval notices, and idle wakes. A
definitive provider refusal restores the batch under the same project's
ownership — even after lead Stop or project Pause — while an `unconfirmed`
outcome stays settled and is never replayed. `sidecar/src/projects/projectHolds.ts`
owns hold generations and the pause/resume interruption race: `project_pause`
interrupts active work and records it; `project_resume` continues exactly that
work and drains retained reports. **Restart semantics:** after a restart, a
sending claim made entirely of reports is dropped with its replies left
unread; reports without a reply identity return to the pending queue; any other
in-flight claim holds the project for review, and Resume discards it **without
resending** — automatic replay could duplicate work. Queued launches keep
their original task, checkout reservation, and position
(`sidecar/src/projects/threadLaunches.ts`); sessions correlation is
`sidecar/src/projects/sessions.ts`, and `sidecar/src/projects/bridge.ts` binds
membership durably before the first goal executes. Follow-ups are
`sidecar/src/projects/projectTodos.ts` (durable due times, one queued
reminder). Messages and spawn prompts are composed in
`sidecar/src/projects/projectMessages.ts`; the plan model in
`sidecar/src/projects/plan.ts` (`plan_set`, `brief`, stable step ids).

### Tools

Droid and Claude Code receive the `droidex-sessions` in-app MCP server; Codex
receives the same tools as deferred dynamic tools in `droidex_sessions` (a
Codex chat started before the tools existed resumes without them — start a new
chat). The sixteen project tools (`thread_spawn`, `thread_send`,
`thread_list`, `thread_read`, `thread_configure`, `thread_stop`,
`thread_answer`, `thread_approve`, `project_guide`, `project_read`,
`project_pause`, `project_resume`, `plan_set`, `project_done`, `todo_add`,
`todo_done`) are implemented in `sidecar/src/projects/threadMcpTools.ts` and
`sidecar/src/projects/threadSpawnTool.ts`; thread launch, checkout, worktree
isolation at `<repo>/.worktrees/thread-<name>/<repo>`, and model-name
resolution in `sidecar/src/projects/threadStart.ts` and
`sidecar/src/projects/threadWorkspace.ts`. Chats started with
`reportBack: false` are ordinary sidebar chats tracked by
`sidecar/src/projects/spawnedChats.ts`. Tool details are on
[agent tools](api--agent-tools); the other five session tools belong to
[agents and missions](features--agents-and-missions). Unattended automation runs
receive none of these tools.

### Renderer

`src/features/projects/ProjectsRoute.tsx` renders the Projects view (list,
plan, threads, held state with Resume); `src/features/projects/ThreadList.tsx`
and `src/features/projects/ThreadRow.tsx` render thread states from the
snapshot (queued positions, slot waits, approvals); the read-only thread
transcript pane is `src/features/projects/ThreadDetail.tsx`. The chat-side
Threads panel is `src/features/projects/ThreadsWorkspace.tsx` with
`src/features/projects/ProjectPlan.tsx` and
`src/features/projects/ThreadsWaiting.tsx`; inline thread lines in the main
chat are `src/features/projects/ThreadSpawnLine.tsx`. The renderer keeps one
validated snapshot in its app store (`src/features/projects/validation.ts`,
`src/features/projects/types.ts`, client in `src/features/projects/client.ts`)
and reuses the ordinary chat and composer rather than reimplementing them.

```mermaid
flowchart TD
  L[Lead chat - ordinary session] -->|thread_spawn| ST[threadStart.ts + checkout]
  ST --> T[Thread - ordinary session]
  T -- settled turn --> PT[projectTurns.ts - bounded report, no thinking/tool output]
  PT --> WQ[ProjectWakeQueue - claims, 2-turn limit, receipts]
  WQ -->|steer or new turn| L
  WQ -->|refusal / unknown| IN[projectInbox.ts - retain or hold for review]
  IN -->|room opens| WQ
  SVC[ProjectService] --- ST & PT & WQ
  SVC --> STORE[store.ts - projects.json ledger]
  TOOLS[threadMcpTools.ts - droidex-sessions MCP / Codex dynamic tools] --> SVC
  UI[src/features/projects] -->|snapshot| SVC
```

## Key source files

| File | Role |
| --- | --- |
| `sidecar/src/projects/ProjectService.ts` | Project graph: membership, plans, holds, tool authority |
| `sidecar/src/projects/ProjectWakeQueue.ts` | Wake claims, admission, two-turn concurrency limit |
| `sidecar/src/projects/projectTurns.ts` | Settled-turn reads, question routing, bounded reports |
| `sidecar/src/projects/projectInbox.ts` | Refusal recovery, retained reports, restart continuation |
| `sidecar/src/projects/store.ts` | `projects.json` ledger, size limits |
| `sidecar/src/projects/threadMcpTools.ts` | The sixteen project tools |
| `src/features/projects/ProjectsRoute.tsx` | Projects view and Threads panel UI |

## Integration points

- Threads are ordinary sessions: [sessions-and-chat.md](features--sessions-and-chat)
  covers the runtime and residency model underneath.
- Wake admission reuses the scheduled-delivery receipt shared with
  [automations](features--automations); `SessionLifecycle` stays the only runtime
  owner ([sidecar session core](systems--sidecar-session-core)).
- The in-app MCP/dynamic-tool seam is described in
  [agent tools](api--agent-tools); child agents and missions are a
  separate mechanism ([agents-and-missions.md](features--agents-and-missions)).
- Architecture context: `docs/architecture.md` "Local Projects".

## Entry points for modification

- New project tool: `sidecar/src/projects/threadMcpTools.ts` plus the
  renderer's `src/features/projects/threadToolNames.ts` in the same commit.
- Admission or concurrency rules: `sidecar/src/projects/ProjectWakeQueue.ts`.
- Report content and bounds: `sidecar/src/projects/projectTurns.ts` and
  `sidecar/src/projects/activity.ts`.
- Ledger shape: `sidecar/src/projects/types.ts`, `sidecar/src/projects/store.ts`,
  and `src/features/projects/validation.ts` together (cross-process contract).

## Current limitations

Projects ships in beta. Automatic integration of thread branches (DROIDEX
opens the branch, it does not merge it) and per-thread diff attribution in a
shared checkout are not implemented; review uses the ordinary conversation and
workspace facilities. DROIDEX must remain running to coordinate — it cannot
wake a sleeping computer. Threads may ask questions and wait, but no model
polls another; coordination is push (reports and wakes) plus durable to-dos
instead of `thread_read` loops.
