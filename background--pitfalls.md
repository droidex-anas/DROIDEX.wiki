# Pitfalls

Active contributors: Anas, anasibnanwar

The danger zones, drawn from
`AGENTS.md`,
`docs/architecture.md`,
and `CONTRIBUTING.md`.
CI catches some of these; the rest are caught only by you reading this.

## Stale results mutating replacement sessions

Anything that can race session closure, replacement, or shutdown must capture
the stable identity (`appSessionId` / `parentAppSessionId` + `childSessionId`)
and generation before starting, revalidate after every `await` before applying
results, invalidate stale work before awaiting external cleanup, and make
settlement idempotent. A stale result must never mutate a replacement session.
This pattern repeats across the sidecar — adoption, compaction settlements,
child transcript reads, canvas captures — and its absence is the most common
cause of wrong-session bugs.

## `providerSessionId` is not an identity

`appSessionId` is the stable UI identity; `providerSessionId` is a replaceable
backend identity and never a renderer key. Children are identified by the
`parentAppSessionId + childSessionId` pair. Keying UI state, storage, or
navigation on a provider session id breaks on every provider replacement and
sidecar restart.

## Compatibility shims are forbidden by policy

No legacy readers, migration paths, aliases, dual commands, fallback fields, or
shims unless the user explicitly asks for the old contract. Maintain one
canonical implementation and remove superseded paths in the same change.
Adapters for currently supported providers and recovery from real current
failures are not compatibility debt — but "keep the old command working" is.

## The regression suite is off-limits

Never read or modify `sidecar/regression/`.
A human changes it only deliberately: CI fails on any change without the
maintainer's `regression-approved` label, which binds approval to the exact PR
head and base — remove and re-add the label after either changes. The guard
also requires one open PR per head commit; close or move a duplicate PR, then
rerun the guard and renew the approval. Tool guards on it are Claude Code
guards, not a real boundary; the checkout is what withholds it.

## Design tokens, not raw colors

Build UI from the primitives in
`src/components/ui/` with
tokens from `src/lib/themeTokens.ts`, `tailwind.config.js`, and `src/index.css`.
No raw hex, arbitrary values, or Tailwind palette colors.
`npm run quality:design-tokens` measures against
`tools/design-token-baseline.json`, and the baseline only goes down. Check light
and dark in the running app — a passing build is not visual verification.

## Never weaken a test to get a green run

Fix the code, not the test. Edit or delete an existing assertion only when the
behavior change is intended, and name each such test in the pull request
(`npm run quality:test-edits` flags them for the reviewer). Never add to
`eslint-suppressions.json` to pass lint; when you fix old errors, prune it with
`npx eslint . --prune-suppressions` — lint fails until you do. No wall-clock
sleeps or timing thresholds in unit tests; timing belongs to the perf replay
harness (`npm run quality:perf-gates`).

## File-size caps

Production files stay under 500 lines; test files under 800 (excluding blanks
and comments). Crossing the line needs a justification in the pull request: the
file's single responsibility and why a split would hurt. Only existing
lint-suppressed files may exceed the test cap.

## Sign every commit (DCO)

Every commit in a pull request needs `Signed-off-by:` — commit with `-s`, or
`git rebase --signoff main` for a branch. The CI DCO check must pass before
review. Conventional Commit types (`feat`, `fix`, `perf`, `refactor`, `docs`,
`test`, `build`, `chore`) and plain messages; no generated trailers.

## No secrets in logs or output

Never commit, print, or paste tokens, keys, personal data, or authenticated
payloads — including echoing `~/.factory/settings.json`, which contains provider
API keys. Diagnostics must be actionable without credentials or payloads.

## Regenerate docs after script or env changes

If you change scripts, environment variables, or onboarding commands, run
`npm run docs:generate` and `npm run docs:check` — CI fails on stale generated
docs.

## Keep the diff reviewable

No unrelated reformatting, import reordering, or drive-by renames. Split large
mechanical moves from behavior changes. Push follow-up commits during review
instead of force-pushing; squashing happens at merge.
