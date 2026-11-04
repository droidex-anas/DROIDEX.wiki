# Review and pull requests

Active contributors: Anas, anasibnanwar

## Purpose

The Review tab shows every changed file with its diff, without leaving the chat. Around it sit the rest of the Git loop: live working-tree changes, worktree isolation for parallel chats, and GitHub pull requests — list, checks, review comments, merge — inside the app. Chats link themselves to the PRs they belong to, and the sidebar groups those chats by PR.

## How it works

### The Review tab and diff scopes

Review renders one scope of changes at a time, selected from a fixed chain defined in `src/lib/reviewScopes.ts`: Unstaged, Staged, Uncommitted, Last turn, Worktree, Branch, and Last commit. Each label maps to a concrete Git comparison (working tree vs index, index vs HEAD, everything since the base branch, and so on). When a user clicks a file in a chat's changes summary, the scope of that summary is the scope Review opens on, so both views list the same files.

A clicked file may drop out of its scope — the "last turn" baseline only covers the latest turn, so a newer turn or an app restart empties it. Focus requests then walk the scope chain (`last_turn → uncommitted → worktree → branch → commit`) via `nextReviewFocusScope` until the file appears. If every scope misses, `src/lib/reviewFocus.ts` falls back to the change captured from the transcript at click time, or a plain on-disk file preview loaded through the cancellation-safe request owner in `src/lib/reviewPreview.ts`.

Diffs arrive as raw `git diff` patches from `electron/git.cjs` and are parsed once into hunks and lines by `src/lib/unifiedDiff.ts`, which also builds split-view rows. The parser tracks per-hunk remaining line counts so a following file's `--- a/x` header is never consumed as a deletion. `src/lib/diff.ts` holds the transcript-side `FileChange` model and progressive disclosure: at most 50 diff cards mount at a time, with "show more" raising the mounted count.

Turn summaries in the chat itself (`src/components/TurnChangesPanel.tsx`) list the files a turn touched with `+`/`−` counts and open Review focused on the clicked file. `src/components/DiffView.tsx` renders the shared row styling used by both the transcript and the Review tab.

### Git operations

All Git runs through the Electron main process in `electron/git.cjs`: environment detection, branch and worktree listing, diff stats, and mutating actions (create branch/worktree, checkout, stage, commit, push). Commands run with `node:path`-built paths and the user's own environment, so hooks and aliases fire. Timeouts are per-class — six seconds for reads, 45 for push, 120 for commits that run pre-commit hooks. Turn baselines and untracked-file scans are cached per repository, capped at 64 repositories. The renderer wrapper `src/lib/git.ts` guards every call behind `isDesktop()` and resolves the preload bridge in one place.

### GitHub integration

GitHub work goes through the `gh` CLI, driven by `electron/github.cjs`, so the user's existing authentication is reused and every method degrades gracefully when `gh` is missing. `electron/githubSetup.cjs` owns installing the CLI via Homebrew and browser-based auth as a single managed setup process whose output never leaves main.

The pull-request workspace lives in `src/features/pull-requests/`: an inbox of PRs for the repository (`hooks/usePullRequestList.ts`, `lib/prInbox.ts`) and a detail view with description, diff, checks, and a compose box. The PR conversation — top-level comments, submitted reviews, and inline review threads with resolution state — is normalized into one chronological timeline by `electron/githubPrConversation.cjs`, which pages GraphQL review threads with explicit caps and reports truncation rather than presenting a missing verdict as unresolved. A PR can be merged from the detail view, and a "review with Droid" action seeds a chat from the PR (`lib/prChatSeed.ts`, `lib/prReview.ts`).

When a PR sheet or commit sheet can actually render — GitHub repo, `gh` ready, no PR yet, not detached — is decided by the pure rules in `src/lib/gitActionVisibility.ts`.

### Chats linked to PRs

`src/lib/chatPullRequests.ts` discovers which chats belong to which PRs: it groups chat targets by working directory, requires GitHub availability once, then runs `detectPullRequest` per directory with one in-flight operation per key and a ten-second deadline. Links are re-derived after provider work so a closed or moved chat cannot keep a stale link. `src/components/SidebarPullRequests.tsx` reads those links to group sessions under their PR, with unlinked sessions in their own section.

### Worktrees

When DROIDEX runs work in its own checkout — automation runs and project threads — `sidecar/src/gitWorktrees.ts` creates it under a fixed `<repo>/.worktrees/<name>/<repo>` shape, numbered past collisions, refusing paths that escape the repository through a symlink, and starting from an explicit base commit or HEAD. The renderer side maps worktrees to their linked chats by deepest-path match (`src/lib/worktreeSettings.ts`), and removal reanchors sessions away from the deleted checkout first (`src/lib/worktreeRemoval.ts`). A created worktree is announced in the transcript by `src/components/WorktreeCreatedCard.tsx`.

## Key source files

| File | Role |
| --- | --- |
| `src/lib/reviewScopes.ts` | Review scope options, labels, and the focus fallback chain |
| `src/lib/unifiedDiff.ts` | Parse `git diff` patches into hunks, lines, split rows |
| `src/lib/reviewFocus.ts` | Opening Review on a specific file and its fallbacks |
| `electron/git.cjs` | Git reads and mutations in the main process |
| `electron/github.cjs` | `gh` CLI wrapper for PR reads, comments, merge |
| `electron/githubPrConversation.cjs` | PR review-thread timeline via GraphQL |
| `src/features/pull-requests/` | PR inbox, detail, diff, timeline, compose UI |
| `src/lib/chatPullRequests.ts` | Chat-to-PR discovery with deadlines and dedupe |
| `sidecar/src/gitWorktrees.ts` | Worktree creation plumbing for isolated work |

## Integration points

- Chat transcript: turn summaries dispatch focus actions handled by the store slice that Review reads.
- Sidebar: PR grouping consumes chat metadata produced by chat-to-PR discovery (see [sessions-and-chat.md](features--sessions-and-chat)).
- Electron host: all Git and `gh` process spawning runs in main, exposed through the preload bridge ([../systems/electron-host.md](systems--electron-host)).
- Sidecar: worktree plumbing serves automation runs and project threads; the renderer only lists and removes worktrees through the Git bridge.
