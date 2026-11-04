# Sessions and chat

Active contributors: Anas, anasibnanwar, Nik

## Purpose

This page walks the chat experience the way a user meets it: starting a chat,
finding it again in the sidebar, composing a prompt, watching the turn unfold,
and the per-chat features around it (fast mode, context window, compaction,
forks, worktrees, Mission Control). Each stop names the code that owns it. The
session-identity vocabulary (`appSessionId`, `parentAppSessionId +
childSessionId`, `providerSessionId`) is defined in
[session identity](primitives--session-identity); the sidecar machinery
underneath is covered in
[sidecar session core](systems--sidecar-session-core). Agents and
Missions get their own page: [agents-and-missions.md](features--agents-and-missions).

## How it works

### Starting a chat

A new chat begins on the home screen (`src/components/NewChatHome.tsx`) with an
empty composer draft. The draft's folder decides the chat's workspace: a chosen
folder passes through to Factory unchanged, while a folder-less chat stays
`workspaceKind: 'none'` and runs in an app-owned `chats/` directory — never the
user's home. `resolveNewChatCwd` in `src/lib/workspaces.ts` picks the next
draft's folder from the active session, and
`prepareChatWorkingDirectory` in `src/lib/chatWorkspace.ts` provisions a chat
worktree when one is called for.

The composer's per-session choices ride on the create: model and reasoning
effort (`src/components/useModelPicker.ts` and the sliders under
`src/components/effortSlider/`), an autonomy draft
(`src/components/AutonomySelector.tsx`; levels `off`/`low`/`medium`/`high`, see
[autonomy and modes](primitives--autonomy-and-modes)), and, where offered,
fast mode. Every `session.create` carries an explicit autonomy snapshot; the
sidecar fails fast if it is missing rather than guessing a default.

### Finding chats: the sidebar

The sidebar (`src/components/Sidebar.tsx`) offers views over the same session
set. The Activity view groups chats by attention state rather than recency
alone. `src/lib/sidebarActivity.ts` reduces each chat to one status — Needs
approval, Needs input, Working, Plan waiting, Failed, Interrupted, Awaiting
your reply, Needs review, Uncommitted changes, Recent, Settled — with the first
matching rule winning (`sessionActivityStatus`), then groups those statuses
into "Needs you", "Working", "To ship", "Recent", and "Settled" filters
(`ACTIVITY_GROUPS`). Idle chats age out of the Activity view (7–30 days by
status) so old sessions never flood it; they stay reachable from the Workspaces
view, which groups chats by repository folder and linked worktrees
(`buildWorkspaceSections` in `src/lib/workspaces.ts`, rendered by
`src/components/SidebarSessionList.tsx` and `src/components/SidebarSessionRow.tsx`).

A chat reads as unread when the model's last activity is newer than the last
time the user opened it (`sessionIsUnread` in `src/lib/sessions.ts`); the
active chat and chats with a live turn never show unread. `sessionIsLive` in
the same file is the single rule for "a turn is in flight", shared by the
composer's queue drain and the sidebar.

Archive and delete are renderer-owned: `src/lib/chatMetadata.ts` stamps
`archivedAt` / `deletedAt` tombstones that survive history metadata caps and
catalog omissions, so a deleted chat stays hidden even if the sidecar later
omits it. Archived chats are listed and restorable in
`src/components/ArchivedChatsSettings.tsx`. Titles are editable from the
session context menu (`src/components/SessionContextMenu.tsx`), and notes with
`@tag` chips (`@bug`, `@next`, `@idea`, `@constraint`) live in
`src/lib/notesTags.ts`, rendered by `src/components/NotesSection.tsx`; a note's
raw text seeds the composer so the model sees the context.

### The composer

`src/components/PromptInput.tsx` orchestrates the composer; its visual and
interactive pieces live in `src/components/composer/` (`ComposerDock`,
`ComposerEditor`, `ComposerFrame`, chips, `QueuedPrompts`, `UsagePanel`).
Attachments and mentions are staged as catalog rows (`composerCatalog.ts`,
`useComposerReferences.ts`) and appended as an `@path` block by
`src/lib/composePrompt.ts`; `src/lib/promptMentions.ts` inverts that block on
replay so a restored message shows file chips instead of a wall of paths.

While a turn runs, a send becomes a steer; prompts typed meanwhile queue
client-side (`QueuedPrompt` in `src/lib/promptQueue.ts`, shown by
`src/components/composer/QueuedPrompts.tsx`) and drain when the session settles
(`sessionIsLive` going false). The transcript lists pending steers with
`canWithdraw` (`src/components/transcript/PendingSteers.tsx`): Send now
dispatches `session.sendNow` for a listed steer, and take-back dispatches
`session.withdrawSteer` (`src/lib/commands.ts`). A confirmed withdrawal means
the model never sees the prompt; a lost one is retried once per bridge
reconnect and never inferred from the pending list. The settlement semantics
live in the sidecar (see
[sidecar session core](systems--sidecar-session-core)).

Fast mode (`src/components/FastModeToggle.tsx`, `src/lib/fastMode.ts`) is a
per-chat "1.5x speed, uses your limits faster" request — offered on Claude Code
and Codex, never Droid — persisted on the session summary. The context window
menu (`src/components/ContextWindowMenu.tsx`) offers Claude's 200k/1M windows;
a change waits for the active turn and relaunches the runtime on the next
prompt. Both are independent of reasoning effort.

```mermaid
flowchart TD
  Home[New chat home] --> Draft[Composer draft:<br/>folder, model, effort, autonomy]
  Draft --> Send[Send]
  Send -->|session idle| Turn[Turn runs]
  Send -->|turn live| Steer[Steer queued as pending]
  Steer -->|Send now| Turn
  Steer -->|Withdraw| Gone[Prompt never reaches the model]
  Turn --> Working[Tool activity, approvals,<br/>questions, plan review]
  Working --> Final[Final response + unread marker]
  Final --> Sidebar[Sidebar attention state]
  Sidebar --> Draft
```

### The conversation

`src/components/ChatView.tsx` owns the conversation surface: it derives the
visible primary or child transcript and its grouped feed through a bounded
projector (`src/components/chatFeedProjector.ts`), renders
`src/components/MessageFeed.tsx` inside a virtualized list, and lazily pages
older history as the reader scrolls (`useConversationTimeline`,
`useConversationScrollWindow`). Tool activity renders as collapsible summaries
whose density (compact / balanced / detailed) and inline-diff default come from
`src/lib/toolActivity.ts` and the rendering helpers in `src/lib/tools.tsx`.

Requests that need the user land inline: permission approvals
(`src/components/PermissionInline.tsx`), questions
(`src/components/AskUserInline.tsx`), plan approvals
(`src/components/PlanApprovalInline.tsx`), all routed through
`src/components/InlineInteractions.tsx`. Each request carries a stable
`requestId`; the renderer settles only the matching id and shows the first
pending request. Spec mode writes a plan through `src/components/SpecModal.tsx`
and tracks its outline in `src/components/SpecOutline.tsx`. Final-response
markers and the unread filter actions
(`src/components/UnreadFilterActions.tsx`) help the reader jump to what changed.

Mission Control chats get their orchestration surface in
`src/components/MissionControl.tsx`; what a Mission is and how children are
supervised is [agents-and-missions.md](features--agents-and-missions) territory.

### Per-chat extras

Compaction limits (global and per-model) are configured in Settings and pushed
to the sidecar only when the user actually chose them —
`src/lib/compactionSettings.ts` keeps display-only seeds from Factory CLI
defaults distinct from explicit overrides. Forks copy a settled chat, whole or
through a chosen answer, into a new session (`src/hooks/useForkChat.ts` sending
`session.fork`); a fork of an open chat reads the source transcript through the
same write queue, so the copy is a consistent snapshot. Chats that provisioned
a worktree announce it with `src/components/WorktreeCreatedCard.tsx`, and
`src/components/WorktreesSettings.tsx` manages cleanup; idle chats' old
worktrees stay cleanable because only genuinely active cwds are pinned
(`activeSessionCwds` in `src/lib/sessions.ts`).

### History and search

A chat enters durable history after a completed user/assistant exchange
(external Droid files) or its first durable prompt including interrupted first
turns (app-owned Claude and Codex chats). Until then it is visible only live.
Sidebar search (`src/components/SidebarSearch.tsx`) sends a `requestId`-tagged
query to the sidecar; queries of three or more characters run against the FTS5
trigram index with snippets built by `sidecar/src/sessionSearch.ts`. Results
resolve provider aliases to canonical app sessions and remain useful while
backfill is partial. See
[sidecar session core](systems--sidecar-session-core) for the
persistence and indexing machinery.

## Key source files

| File | Responsibility |
| --- | --- |
| `src/components/PromptInput.tsx` | Composer orchestration: drafts, attachments, queueing, steers, per-chat settings |
| `src/components/composer/` | Composer surfaces: dock, editor, chips, queued-prompt list, model/effort panels |
| `src/components/ChatView.tsx` | Conversation surface: transcript derivation, feed projection, history paging |
| `src/components/MessageFeed.tsx` | Virtualized, memoized feed rows |
| `src/components/Sidebar.tsx` | Sidebar shell and view switching |
| `src/components/SidebarSessionList.tsx`, `src/components/SidebarSessionRow.tsx` | Grouped session lists and per-row status |
| `src/lib/sidebarActivity.ts` | Attention-state rules, groups, aging, sidebar preferences |
| `src/lib/sessions.ts` | `sessionIsLive` / `sessionIsUnread` / active-cwd pinning |
| `src/lib/chatMetadata.ts` | Titles, archive/delete tombstones, hidden-chat rules |
| `src/lib/notesTags.ts` | Note `@tag` parsing and chips |
| `src/lib/promptQueue.ts` | Queued prompt shape and serialized delivery |
| `src/lib/promptMentions.ts` | Attachment round-trip between composed text and chips |
| `src/lib/toolActivity.ts` | Tool-activity density and inline-diff settings |
| `src/lib/fastMode.ts`, `src/lib/compactionSettings.ts`, `src/lib/contextWindow.ts` | Per-chat preference rules |
| `src/lib/workspaces.ts` | Workspace grouping, scopes, draft-folder resolution |
| `src/components/transcript/PendingSteers.tsx` | Pending steer list with Send now and take-back |
| `src/hooks/useForkChat.ts` | Fork-a-chat flow |
| `sidecar/src/sessionSearch.ts` | Search slice reads, snippets, fingerprints |

## Integration points

- **Bridge protocol**: sends (`session.create`, `session.send`, steers,
  `session.sendNow`, `session.withdrawSteer`, `session.fork`,
  `session.updateSettings`) and their settlements are defined in
  `src/types/bridge.ts`; the sidecar side is
  [sidecar session core](systems--sidecar-session-core).
- **Renderer store**: one canonical chunked transcript per `appSessionId`; the
  feed projection and revision lineage are described in
  [renderer systems](systems--renderer).
- **Identity**: nothing in the UI keys off `providerSessionId`; children are
  addressed by `parentAppSessionId + childSessionId`
  ([session identity](primitives--session-identity)).
- **Panels**: tool output, reviews, and diffs open in the workspace panels
  covered by [workspace-panels.md](features--workspace-panels).

## Entry points for modification

- Change which statuses the sidebar groups or how long idle chats stay
  visible: `sessionActivityStatus`, `ACTIVITY_GROUPS`, and `inActivityScope`
  in `src/lib/sidebarActivity.ts` — all rules are pure functions with tests.
- Add a composer attachment type or mention behavior: staging in
  `src/components/composer/composerCatalog.ts`, composition in
  `src/lib/composePrompt.ts`, replay split in `src/lib/promptMentions.ts`.
- Adjust pending-steer affordances (Send now / take-back visibility):
  `src/components/transcript/PendingSteers.tsx` plus the `canWithdraw` contract
  in the sidecar.
- Change tool-activity rendering density or diff folding defaults:
  `src/lib/toolActivity.ts` and `src/lib/tools.tsx`.
- Add a per-chat preference: follow `fastMode` end to end — `src/lib/fastMode.ts`,
  the toggle component, the session summary column, and the sidecar apply path
  documented in [sidecar session core](systems--sidecar-session-core).
