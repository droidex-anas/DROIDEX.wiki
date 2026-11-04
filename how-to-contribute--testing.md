# Testing

The test landscape, what the project expects from tests, and when "no new tests" is the right answer. `AGENTS.md` carries the full rules; this page is the working summary.

## Frameworks and layout

Everything runs on Node's built-in `node:test` with `tsx` for TypeScript. There is no Jest or Vitest. Tests sit beside the modules they cover:

| Area | Command | Scope |
| --- | --- | --- |
| Renderer + tools | `npm run test` | `src/**/*.test.ts`, `tools/**/*.test.ts`, then Electron tests |
| Electron host | `npm run test:electron` | `electron/*.test.cjs`, run with plain `node --test` |
| Sidecar | `npm --prefix sidecar run test` | `sidecar/src/**/*.test.ts`, with `sidecar/src/testing/isolatedTestEnv.ts` loaded for isolation |
| Regression (held out) | `npm --prefix sidecar run test:regression` | `sidecar/regression/**/*.test.ts`, skipped by `npm test`, run by CI |
| Integration smoke | `npm run test:integration` and the `test:smoke:electron-*` scripts | Playwright configs for child sessions, canvas, and authenticated Droid flows |
| Performance | `npm run perf:replay -- --scenario <name>` | Deterministic replay harness in `sidecar/src/perf/` |

Coverage floors exist in `test:ci` (lines/branches/functions for both app and sidecar) as a floor, not a target. Never add a test to raise a number.

## What the project wants

- Tests protect meaningful behavior: data integrity, session targeting, ordering, cancellation, cleanup, security boundaries, and cross-process contracts. A nontrivial bug without existing coverage gets one focused test at the narrowest level that reproduces it.
- Deterministic coverage over cleverness: controlled promises, clocks, and faithful fakes for races. No sleeps, no wall-clock thresholds in unit tests; timing belongs to the perf replay harness (`npm run quality:perf-gates`). ESLint enforces this on `.test.*` and `.spec.*` files, including delayed resolving promises and promise-timer imports.
- One owner suite per contract, normally one suite per production module. The existing `SessionManager` topic suites (`background`, `children`, `compaction`, `turns` in `sidecar/src/SessionManager.*.test.ts`) are an exception for facade integration contracts, not a pattern for new splits. Do not create new `Module.<topic>.test.ts` splits.
- Test files cap at 800 lines excluding blanks and comments (about 60 lines per test is the readability guideline). Shared setup goes into the existing `sidecar/src/testing/` helpers rather than new fixtures.
- Extend an existing suite when the behavior belongs there. No new test framework, no exposing private helpers, no production indirection for testability.

## The held-out regression suite

`sidecar/regression/` holds regression contracts for history durability, child persistence, and session races. It is deliberately excluded from agent inventories, searches, and test audits:

- Only a human changes these tests. CI (`.github/workflows/regression-guard.yml`, `tools/check-regression-approval.mjs`) fails on any change unless a maintainer adds the `regression-approved` label for the current PR head and base; remove and re-add the label after either changes.
- `npm test` skips it; `npm run test:ci` runs it on every pull request.
- When it fails, fix the code, not the test.

## When a change breaks an existing test

Existing tests are the regression record: fix the code, not the test. Edit or delete an existing assertion only when the behavior change is intended, name each such test in the pull request, and expect `npm run quality:test-edits` to surface the edits for the reviewer.

## Throwaway work

Write as many probes and reproduction scripts as you need while working; they are tools, not deliverables. Before committing, keep only the tests whose ongoing protection is worth their maintenance. Never commit scaffolding to look thorough.
