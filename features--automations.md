# Automations

Active contributors: Anas

## Purpose

Automations run work when the user is not sitting in the composer. One kind
opens a new chat on a schedule (one-time, hourly, daily, weekdays, weekly, or a
five-field cron expression); the other is the **scheduled prompt** — a one-time
message delivered into an existing top-level conversation at a chosen time. Both
are managed from the **Automations** sidebar view, and the authoritative
behavior spec is `docs/automations.md`.

An automation definition is a prompt plus a schedule plus a target: either
`{ kind: 'new-session' }` with workspace, model, reasoning effort, autonomy,
execution mode (local or worktree), and timezone, or
`{ kind: 'existing-session', appSessionId }` bound to one exact top-level
conversation. Child conversations are never targets.

## How it works

### Store and parsing

Everything durable lives in one `automations.json` under the DROIDEX user-data
directory. `AutomationStoreFile` in `sidecar/src/automations/automationStore.ts`
reads it, writes it by atomic replacement, and `trimAutomationStore` bounds run
history and session origins. The store shape lives in
`sidecar/src/automations/types.ts`: `automations`, `runs`, `proposals`, and
`sessionOrigins` (which run started which chat). Validation of the raw file —
tolerant parsing of untrusted persisted data — is
`sidecar/src/automations/automationStoreParsing.ts`; the schema for bridge
commands is `sidecar/src/automations/automationSchemas.ts`.

`AutomationManager` in `sidecar/src/automations/AutomationManager.ts` is the
single durable writer. It composes the specialist owners and serializes every
mutation through one tail promise, so persistence never interleaves. It is a
process singleton (`configureAutomationManager` / `getAutomationManager`), and
`isUnattendedAutomationSession` answers whether a session was started by an
automation run — failing closed (treating the origin as unknown = unattended)
when automation state cannot be loaded.

### Scheduling and runs

`sidecar/src/automations/schedule.ts` computes next-run times for all six
schedule kinds; `sidecar/src/automations/automationScheduler.ts` owns wake
timing for **both** target kinds (a scheduled prompt and a new-chat task use the
same scheduler). `sidecar/src/automations/automationRuns.ts` owns the run
queue: new-chat runs execute one at a time, a run's chat launch is retried a
bounded number of times, and three consecutive failed runs pause the
automation's schedule (`MAX_CONSECUTIVE_FAILURES`). Turn timers live in
`sidecar/src/automations/automationRunTimers.ts`; the per-run record and its
`SessionCreateCommand` seam in `sidecar/src/automations/automationRunRecord.ts`;
workspace provisioning (local folder vs. isolated Git worktree) in
`sidecar/src/automations/workspace.ts`. The model catalog check is
`sidecar/src/automations/automationCatalog.ts` and input normalization
(defaults resolved before storage) is
`sidecar/src/automations/automationInput.ts`.

### Delivery to an existing conversation

A scheduled prompt is delivered by borrowing the target session by stable
`appSessionId` — the coordinator adds no ownership or cleanup hooks to the
borrowed conversation. `sidecar/src/automations/automationDeliveries.ts` holds
the queue and retry logic: a busy target (streaming, compacting, pending
approval, settings change, queued sends) waits on durable
`busy`/`retryOn: 'target' | 'capacity'` receipts and rearms from lifecycle
availability events rather than a renderer polling loop. The actual handoff is
`deliverScheduledMessage` in `sidecar/src/sessionAutomationDelivery.ts`, which
reuses the **scheduled-delivery receipt** machinery: it persists starting state
before dispatch, validates the captured runtime after asynchronous resume
(provider session identity must match), and waits for genuine runtime
acknowledgement — not merely a reserved turn — before reporting `accepted`. An
interrupted delivery with an unknown outcome is surfaced for review, never
automatically replayed, because the runtime may have consumed the prompt.
"Delivered" means the runtime acknowledged the prompt, not that the model
succeeded.

Attachments are copied into private automation storage at save time (16 files /
100 MiB per schedule, 512 MiB shared budget) by
`sidecar/src/automations/automationAttachments.ts`; copies are reclaimed when
no definition, proposal, run history, or active delivery references them.
Session context for existing-conversation targets (settings, workspace,
permissions at delivery time) is cached by
`sidecar/src/automations/sessionContexts.ts`.

### Proposals, tools, and the permission policy

Automations can be created from chat: `sidecar/src/automations/automationProposals.ts`
holds the confirm-before-create flow, surfaced in the renderer by
`src/features/automations/AutomationProposalCard.tsx` and
`src/features/automations/proposalCardState.ts` (proposal JSON is parsed
strictly — no recovery from malformed JSON or Markdown fences). The tools
themselves (`automation_propose`, `automation_list`, `automation_create`,
`automation_update`, `automation_set_enabled`, `automation_run_now`,
`automation_delete`) are served by the in-app `droidex-automations` MCP server:
`sidecar/src/automations/automationMcpServer.ts` and
`sidecar/src/automations/automationMcpTools.ts`.

`sidecar/src/automations/permissionPolicy.ts` is the trust boundary. Read-only
tools (`automation_propose`, `automation_list`) are always safe; mutation tools
auto-approve only in a High-autonomy attended chat. **Unattended runs get no
tools at all**: `shouldAttachAutomationMcp` refuses to attach the server to any
session started by an automation run (`automation:` client-ref prefix), so an
automation cannot create more automations. The policy also normalizes the
server name so a lookalike server cannot inherit its trust, and
`mcpPermissionTargets` refuses to auto-approve a request that bundles an MCP
call with a command or edit.

### The renderer

`src/features/automations/AutomationsRoute.tsx` mounts the view;
`src/features/automations/AutomationsView.tsx` renders the list with its
**Scheduled prompts** filter and virtualization
(`src/features/automations/selectVirtualization.ts`). Rows are
`src/features/automations/AutomationRow.tsx`; creation and editing go through
`src/features/automations/AutomationEditor.tsx`,
`src/features/automations/AutomationModelPicker.tsx`,
`src/features/automations/ScheduleControls.tsx` and
`src/features/automations/TimeFields.tsx`. The composer's **Schedule prompt**
popover is `src/features/automations/SchedulePromptPopover.tsx`, and saved
prompts show above the target's composer in
`src/features/automations/ScheduledPrompts.tsx`, beside the optimistic steers of
`src/lib/localSteers.ts`. The renderer consumes validated snapshots only
(`src/features/automations/wireValidation.ts`, protocol in
`src/features/automations/protocol.ts`, client in
`src/features/automations/client.ts`); mutations fail while disconnected rather
than replaying from an offline queue.

```mermaid
flowchart LR
  subgraph Renderer
    UI[AutomationsView + editor] -->|validated commands| C[client.ts]
  end
  C --> M[AutomationManager - single durable writer]
  M --> ST[automationStore.ts + parsing - automations.json]
  M --> Sched[automationScheduler.ts + schedule.ts]
  Sched -->|new chat| R[automationRuns.ts - one at a time, worktrees]
  Sched -->|existing chat| D[automationDeliveries.ts]
  D --> SD[sessionAutomationDelivery.ts]
  SD --> SL[SessionLifecycle - receipt: accepted / busy / cancelled / unknown]
  M -.->|no tools on run chats| P[permissionPolicy.ts]
```

## Key source files

| File | Role |
| --- | --- |
| `sidecar/src/automations/AutomationManager.ts` | Singleton writer composing all owners |
| `sidecar/src/automations/automationStore.ts` | `automations.json` persistence, trimming, snapshots |
| `sidecar/src/automations/automationStoreParsing.ts` | Tolerant validation of persisted store |
| `sidecar/src/automations/automationRuns.ts` | New-chat run queue, retries, pause-after-failures |
| `sidecar/src/automations/automationDeliveries.ts` | Existing-session delivery queue and rearms |
| `sidecar/src/sessionAutomationDelivery.ts` | Receipt-based handoff into a live session |
| `sidecar/src/automations/permissionPolicy.ts` | MCP trust boundary, unattended lockout |
| `src/features/automations/AutomationsView.tsx` | Management list UI |

## Integration points

- Reuses `SessionLifecycle` for runtime open/resume/close; there is no second
  session registry (see [sidecar session core](systems--sidecar-session-core)).
- Existing-session deliveries share the scheduled-turn capacity rules (two
  active scheduled turns, one per target; eight resident runtimes) with the
  rest of the scheduler.
- `sessionOrigins` lets the sidebar badge chats an automation started
  (`src/features/automations/AutomationSessionBadge.tsx`).
- Sessions page covers the conversation model these borrow
  ([sessions-and-chat.md](features--sessions-and-chat)); the in-app MCP pattern is
  shared with Projects ([local-projects.md](features--local-projects) and
  [agent tools](api--agent-tools)).

## Entry points for modification

- New schedule kind: `sidecar/src/automations/schedule.ts` (both sides:
  `src/features/automations/schedule.ts` mirrors the renderer forms).
- Delivery semantics: `sidecar/src/sessionAutomationDelivery.ts` plus the
  retry receipts in `sidecar/src/automations/automationDeliveries.ts`.
- Tool surface or approval rules: `sidecar/src/automations/automationMcpTools.ts`
  and `sidecar/src/automations/permissionPolicy.ts` must change together.
- Store format: bump through `sidecar/src/automations/automationStoreParsing.ts`
  in the same commit as `types.ts`.
