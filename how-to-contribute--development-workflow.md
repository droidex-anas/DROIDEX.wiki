# Development workflow

The branch-to-merge cycle. `CONTRIBUTING.md` states the policy; this page walks the same loop with the repository's real commands.

## Branch

Branch from `main`, named for the work: `fix/stale-session-results`, `feat/codex-tool-events`. Inspect the worktree before editing; preserve unrelated changes and the intended base. Do not switch to `origin/main` on your own.

A separate worktree helps when isolating risky work, but it is a judgment call, not a ritual. Second instances need their own port and profile directory (see [Getting started](overview--getting-started)).

## Code

Read before editing: the implementation, its callers, the types it depends on, and the existing tests. Read `docs/architecture.md` when a change crosses the renderer, Electron, or sidecar boundary, and change cross-process protocol definitions and all their consumers in the same commit. Search with `rg` for an existing helper, hook, or type before adding one.

While you work, write as many throwaway probes and reproduction scripts as you need; delete them before committing. Keep commits focused, buildable, and honestly named.

## Validate

Run the checks that match the files you touched. For broad changes:

```bash
npm run format:check
npm run typecheck
npm run sidecar:typecheck
npm run electron:check
npm run test
npm --prefix sidecar run test
npm run docs:check
npm run build
```

Add `npm run quality:design-tokens` for UI, and validate performance-sensitive changes with the replay harness rather than intuition (`npm run perf:replay -- --scenario streaming`, then `npm run perf:compare`, `npm run perf:gates`). Details in [Testing](how-to-contribute--testing) and [Tooling](how-to-contribute--tooling).

The pre-commit hook runs lint-staged plus file-size, tech-debt, design-token, and typecheck gates. `npm run lint` blocks CI on new errors; when you fix old ones, prune the suppression list with `npx eslint . --prune-suppressions`.

If you changed scripts, environment variables, or onboarding commands, regenerate the generated docs: `npm run docs:generate && npm run docs:check`.

## Pull request

1. Push and open a pull request against `main` in the code repository.
2. Fill in the template: what changed, why, and which checks you actually ran. Never claim a check you did not run.
3. Include screenshots or a short recording for anything visual.
4. Every commit carries a DCO sign-off (`git commit -s`); CI checks it. Forgot one? `git commit --amend -s --no-edit` for the last commit, or `git rebase --signoff main` for a branch.

Keep the diff reviewable. If a mechanical move and a behavior change are both large, split them into separate commits so a reviewer is not hunting for logic inside a rename. Name any existing test you had to edit, and why; `npm run quality:test-edits` flags those edits for the reviewer.

## Review and merge

A maintainer reviews every pull request. CI must be green and the DCO check must pass first. Expect questions about naming, state ownership, failure handling, and whether a simpler version exists. Push follow-up commits rather than force-pushing during review; squashing happens at merge. If a pull request goes quiet, a polite ping after a week is welcome.

Held-out regression changes have an extra gate: only a human changes `sidecar/regression/`, and only after a maintainer adds the `regression-approved` label for the current PR head and base. See [Testing](how-to-contribute--testing).
