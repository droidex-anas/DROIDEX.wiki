# Cleanup opportunities

Real findings from a local scan of the worktree at
`/Users/anas/.factory/worktrees/c4a218de/droid-control` (no network commands,
no builds). Cleanup here is bounded by existing gates — see the note at the end.

## Untracked TODO/FIXME/HACK markers: none

`rg -n 'TODO|FIXME|HACK' src sidecar/src electron tools --glob '!*.test.*'`
returns only false positives: the phrase "unresolved TODOs" in automation
suggestion text
(`src/features/automations/suggestions.ts:36`)
and the tech-debt checker's own pattern
(`tools/check-tech-debt.mjs:12`).
That is by design: `npm run quality:tech-debt` (wired into the pre-commit hook)
rejects any `TODO`/`FIXME`/`HACK` marker that is not tied to an issue via
`TODO(PROJ-123)` or a link. There is no marker backlog to mine.

## Files over the 500-line production cap

Verified with `wc -l`. These are the largest production files and how far they
sit above the 500-line ceiling the pre-commit file-size gate enforces on new
work:

| File | Lines |
| --- | --- |
| `src/hooks/useStore.tsx` | 3490 |
| `src/components/PromptInput.tsx` | 2933 |
| `sidecar/src/SessionManager.ts` | 2606 |
| `sidecar/src/SessionLifecycle.ts` | 2265 |
| `sidecar/src/history.ts` | 1820 |
| `src/App.tsx` | 1398 |
| `sidecar/src/ChildSessions.ts` | 1377 |
| `src/components/ChatView.tsx` | 1021 |

All eight are acknowledged debt under the file-size policy: the cap gates new
files and growth, and any extraction should follow the AGENTS.md rule — pull out
a cohesive responsibility only when the current task touches it, not as a
standalone refactor. The biggest structural candidates, if a task ever lands in
them: the renderer store (`useStore.tsx`) and the two sidecar orchestration
files already have partial module splits (SessionCompaction, SessionContext,
SessionInteractions, SessionEventFlow) showing the accepted pattern.

## eslint-suppressions.json

`eslint-suppressions.json`
tracks 37 files and 243 suppressed issues. Notable entries:
`electron/nativeBrowserPreload.cjs` carries 42 `no-undef` suppressions
(preload globals), and three sidecar test files
(`ChildSessions.test.ts`, `SessionLifecycle.test.ts`,
`SessionTimeline.test.ts`) hold `max-lines` exceptions for exceeding the
800-line test cap. The list only shrinks: fixing old errors and pruning with
`npx eslint . --prune-suppressions` is the standing cleanup path.

## Dead code: unlikely, and gated

`npm run quality:deadcode` runs knip with `--max-issues 0` for both the root
and `sidecar/` directories (files, exports, types), so dead files, exports, and
types fail CI. Dead ends and unused exports are therefore unlikely to exist;
there is no dead-code cleanup backlog to work.

## Dependency freshness: not verified locally

Not reported. Package majors drift against current releases cannot be verified
without network access, and guessing would be worse than silence.

## What is already gated

File size (pre-commit and CI), tech-debt markers (pre-commit), dead code and
unused exports (knip at zero issues), lint backlog (`eslint-suppressions.json`
only shrinks), and test caps (lint `max-lines` on `.test.*`/`.spec.*` files).
Cleanup effort is best spent on the oversized-file extractions that a current
task justifies, and on pruning lint suppressions when touched files go clean.
