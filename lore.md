# Lore

DROIDEX began on 2026-06-06 with a single commit titled "Initial Droid Control baseline" — a macOS Electron workspace for driving coding agents (Factory Droid, Claude Code, Codex) through one desktop shell. Five months and roughly 3,800 commits later, it ships as DROIDEX v1.6.1. This page traces the eras of that growth; the raw counts live in `by-the-numbers.md`, and the current shape of the app in `overview/index.md`.

## Eras

### The baseline (June 2026)

The first month (236 commits) laid down everything the app still rests on: the React renderer in `src/`, the Electron host in `electron/`, and the Node sidecar in `sidecar/src/`. The baseline commit already included browser plumbing — `sidecar/src/browser` traces to 2026-06-06, alongside commits like "browser: add mac chrome process and cdp client" — so the browser tool was a founding feature, not a later addition. The month closed with a hardening pass: strict lint, typecheck, and readiness gates merged on 2026-06-15/16 (PRs #44–#46).

### Refactor summer (July–August 2026)

July (243 commits) reads as a deliberate consolidation. A run of merges in late July — `refactor/mission-manager-baseline`, `refactor/session-naming-hard-cut`, `refactor/session-core-extraction`, `refactor/session-history-interactions`, `refactor/context-compaction`, `refactor/child-sessions-mission-control` (PRs #58–#65, 2026-07-25 to #65 on 2026-07-30) — carved the early monolith into the session and mission architecture the sidecar still uses. August (534 commits) brought the first public releases: v1.0.2 on 2026-08-05, then seven more tags through v1.1.6 within the month. Automations arrived at the end of the month (`src/features/automations` first appears 2026-08-30).

### Scale and projects (September 2026)

September more than doubled August's volume (1,179 commits) and the cadence never fell back. Projects landed (`src/features/projects`, 2026-09-18), and the release train sped up: v1.2.0 through v1.3.8 all date from this month. This appears to be when DROIDEX stopped being a chat shell and became a multi-session workspace.

### Canvas, design system, and remote (October 2026)

October is the busiest month in history (1,594 commits). The design system became a first-class spec (`docs/design-system` first appears 2026-10-11), followed by a remarkable two-week sweep: roughly twenty `thread/ui-ds-*` PRs merged between 2026-10-14 and 2026-10-16, moving the whole renderer onto the spec. The remote web client (`remote-web/`) appeared 2026-10-14, initially as a companion view and then, on 2026-10-16, running "the full DROIDEX renderer in the browser." Canvas arrived 2026-10-06 as a feature directory and culminated in the `canvas/integration` merge of 2026-10-31. Releases v1.4.0 through v1.6.1 all landed within the month.

### Hardening and the Threads panel (late October–November 2026)

The final week shows release discipline: v1.5.1 on 2026-10-24 as a history hotfix, v1.6.0 and v1.6.1 both on 2026-10-31, and early November devoted to review-followup polish — the Threads panel (PR #522, 2026-11-02) and the Background tab for agent-started processes (PR #523, 2026-11-04).

## Longest-standing features

- `sidecar/src/browser` and `src/components/ChatView.tsx` both trace to the 2026-06-06 baseline: browser control and the chat transcript are the oldest surviving core.
- `src/lib/time.ts` dates from 2026-06-27, likely from the July session-naming work.
- Compaction has been core since 2026-06-07 ("compaction token-limit settings, context meter + chat UI") and was refactored into its current shape in late July 2026.

## Deprecated features

Git's deletion log tells a story of repeated replacement rather than abandonment:

- The **native browser host** (`electron/nativeBrowserHost.cjs`, `src/lib/nativeBrowserAgent.ts`) was deleted after the sidecar browser runtime superseded it, likely during the September scale push.
- The **first remote-web client** (`remote-web/src/Remote.tsx`, `UsageScreen.tsx`, and the sidecar's `localBridge`/`profileUsage` modules) was deleted wholesale after the 2026-10-16 switch to running the full renderer in the browser — a complete rewrite within days of the first version shipping.
- Many deletions are design-system migrations: `buttonStyles.ts`, `HoverTooltip.tsx`, `Toaster.tsx`, and `Popover.tsx` under `src/components/` disappeared as `src/components/ui/` primitives replaced them in the October ui-ds sweep.

## Major rewrites

Two stand out. The July 2026 session-core extraction (PR #61, 2026-07-28) restructured the sidecar around session identity that the app still uses. And the October design-system sweep — about twenty focused PRs in three days, each migrating one surface — was effectively a renderer-wide rewrite done reviewably.

## Growth trajectory

Commits per month: 236 (Jun), 243 (Jul), 534 (Aug), 1,179 (Sep), 1,594 (Oct). Feature directories appeared in the order the product matured: browser (Jun), automations (Aug 30), projects (Sep 18), remote-web (Oct 14), design-system docs (Oct 11), canvas (Oct 6 as drafts, integrated Oct 31). About 10% of commits are bot- or agent-authored, consistent with a repo where the agents it hosts also work on it.
