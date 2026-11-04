# Debugging

Where the diagnostics live and how to troubleshoot the common failures. The operational runbooks are `docs/runbooks.md`; the release-specific ones are `docs/releasing.md` and `docs/deployment-observability.md`.

## Diagnostics in the app

- `/bug` and `/feedback` in a chat produce a copyable `RPT-…` report ID sent to the private Sentry project; triage searches Sentry by `report_id` (`docs/runbooks.md`).
- Settings → Diagnostics surfaces renderer diagnostics built by `electron/diagnostics.cjs` and `src/lib/rendererDiagnostics.ts`: versions, CLI discovery results, bridge state, storage paths.
- `src/lib/historyHealth.ts` carries history-storage failure causes and repair instructions to a banner and toast, including on connect and snapshot recovery.
- Crash reporting is opt-out per setting; anonymous install analytics (Datadog RUM) count installations only, and the app sends no product interaction events.

## Logs and state

- The Electron log reports the dynamically assigned bridge port at sidecar spawn; there is no unauthenticated local mode to inspect instead.
- History state lives under `~/.factory/droidex` by default (`DROIDEX_HISTORY_DIR` overrides): `session-index.sqlite` is canonical and must never be deleted as derived state; `session-search.sqlite` can be repaired from provider transcripts but retains summaries of chats whose transcripts are gone, so back it up before repairing.
- A bare sidecar for debugging: run it with `DROIDEX_HISTORY_DIR` pointing at an isolated directory so it does not compete for the main writer lease.

## Common failures

**App does not start in development.** Confirm `npm install` and `npm ci --prefix sidecar`, confirm Vite is reachable at the URL in `ELECTRON_START_URL`, then run `npm run electron:check` and `npm run sidecar:build`. A blank renderer usually means the dev server URL is wrong in `.env`.

**Sidecar bridge unreachable.** The renderer must obtain short-lived connection information through the authenticated preload bridge. Run `npm --prefix sidecar run test` and `npm run sidecar:typecheck`; rebuild with `npm run sidecar:build` in development.

**Canonical history cannot open or has an incompatible schema.** The sidecar stays running with history disabled rather than publishing an empty catalog; a persistent banner reports the failure. Quit DROIDEX, back up the history directory including SQLite WAL/SHM files, repair or restore, restart. Do not delete `session-index.sqlite`.

**Droid CLI not found.** Run `droid --version` in the shell that starts the app; set `DROID_PATH` to an absolute path if PATH discovery is unreliable, and clear stale values after the binary moves.

**Provider API key problems.** Prefer onboarding key entry; for local debugging set `FACTORY_API_KEY` in `.env`. Never commit keys or paste them into logs; the sidecar strips the key from child environments unless explicitly configured.

**Build or CI failure.** Reproduce with the same command from `.github/workflows/ci.yml`; for broad changes run the full validation set. Stale generated docs are a common cause: `npm run docs:generate` and commit the result.

**Child navigation without Factory auth.** `npm run test:smoke:electron-child-sessions` runs the real Electron main process, preload, and built renderer against a local fixture sidecar with `FACTORY_API_KEY` and `DROID_PATH` stripped.

## Performance problems

Do not reason about performance from a profiler screenshot alone. Reproduce with the replay harness (`npm run perf:replay -- --scenario streaming`), compare against `origin/main` (`npm run perf:compare`), and check the always-on hot-path metrics at `GET /perf/metrics?token=<BRIDGE_TOKEN>` (stage timings from provider event to next paint, transport byte rates, event-loop delay, resource gauges). See [Tooling](how-to-contribute--tooling).
