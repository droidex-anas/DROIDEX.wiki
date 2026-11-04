# Tooling

The build system, linters, quality gates, and CI. Everything is an npm script in `package.json` or `sidecar/package.json`; the generated command reference is `docs/generated/project-reference.md`, refreshed with `npm run docs:generate` and checked by `npm run docs:check`.

## Build

- Renderer: Vite (`npm run dev`, `npm run build` runs `tsc` then `vite build`). Bundle analysis with `npm run analyze:bundle`.
- Sidecar: esbuild bundles four entry points — the main sidecar, the history persistence worker, the canvas compiler worker, and the usage worker (`sidecar/package.json` `build:*` scripts) — plus the remote host. Output lands in `sidecar/dist/`.
- Electron host: plain CommonJS; `npm run electron:check` syntax-checks every `electron/*.cjs` with `node --check`.
- Full app: `npm run electron` (build sidecar + launch via `electron/dev.cjs`), `npm run dist:mac` for packaged builds through electron-builder with Sparkle appcast generation (`tools/prepare-sparkle.mjs`, `tools/generate-sparkle-appcast.mjs`).

## Lint and format

- ESLint 9 flat config in `eslint.config.js` with custom rules under `tools/eslint/` (including the test-file cap and promise-timer bans). `npm run lint` blocks CI on new errors; the existing backlog lives in `eslint-suppressions.json` and only shrinks (`npx eslint . --prune-suppressions` after fixing).
- Prettier via `npm run format` / `format:check`; lint-staged runs it with ESLint on commit.
- Boundaries: dependency-cruiser (`npm run quality:boundaries`, config `.dependency-cruiser.cjs`) over `src`, `sidecar/src`, and `electron`.
- Dead code and dependencies: knip (`npm run quality:deadcode`, `quality:deps`, config `knip.json`), duplication: jscpd (`npm run quality:duplicates`, config `.jscpd.json`).

## Quality gates

| Script | Gate |
| --- | --- |
| `npm run quality:file-size` | Production files under 500 lines (`tools/check-file-size.mjs`) |
| `npm run quality:tech-debt` | Tech-debt markers (`tools/check-tech-debt.mjs`) |
| `npm run quality:design-tokens` | UI uses design tokens only, against `tools/design-token-baseline.json`; the baseline only goes down |
| `npm run quality:bundle-budgets` | Bundle size budgets (`tools/check-bundle-budgets.mjs`) |
| `npm run quality:test-edits` | Flags edits to existing tests for review (`tools/check-test-edits.mjs`) |
| `npm run quality:perf-gates` | Performance invariants via the replay harness |

The pre-commit hook (`precommit` script, husky + lint-staged) chains lint-staged, file-size, tech-debt, design-tokens when `.tsx` files are staged, and both typechecks.

## Performance harness

Performance changes are validated with the deterministic replay harness in `sidecar/src/perf/` (`npm run perf:replay -- --scenario <smoke|idle|streaming|multi-agent|agents-4|agents-16|agents-27|long-history|long-tail|session-switch|soak>`), not intuition. Artifacts land in `reports/perf/`. Compare against `origin/main` with `npm run perf:compare` and `npm run perf:report`; gates are enforced with `npm run perf:gates`. Budgets live in `docs/performance-budgets.md`.

Related tooling: A/B probes (`npm run perf:ab-probes`, `src/lib/perfAbProbes.ts`), the sidecar profiler (`npm run profile:sidecar`, output in `reports/profiles/`), and the GUI bench (`npm run gui-bench:seed` / `gui-bench:run`, `tools/gui-bench-*.ts`) driving the real app over CDP. Hot-path metrics are always on in the sidecar (`sidecar/src/telemetry/hotPathMetrics.ts`), served at `GET /perf/metrics?token=<BRIDGE_TOKEN>` on the bridge.

## CI

`.github/workflows/`:

- `ci.yml` — the main pipeline: lint, format, typechecks, tests with coverage floors (`test:ci` on both trees, including the regression suite), quality gates, build, docs check.
- `release-macos.yml` — signed, notarized release builds with Sparkle deltas; fails closed without credentials (`DROIDEX_RELEASE_BUILD=1`).
- `regression-guard.yml` — enforces the held-out regression suite approval label (`tools/check-regression-approval.mjs`).
- `dco.yml` — Developer Certificate of Origin sign-off on every commit.
- `security-review.yml`, `icon-library.yml` — security review routing and icon usage checks.

Release verification tooling: `tools/check-release-environment.mjs`, `tools/check-unsigned-release.mjs`, `tools/verify-macos-release.mjs`, and `tools/electron-boot-smoke.mjs` for boot smoke tests.

## Docs tooling

`tools/generate-docs.mjs` regenerates `docs/generated/project-reference.md` from `package.json` scripts; `tools/check-agents-md.mjs` validates `AGENTS.md` structure. If you change scripts, environment variables, or onboarding commands, run `npm run docs:generate && npm run docs:check`.
