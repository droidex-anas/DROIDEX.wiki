# Deployment

DROIDEX ships as a macOS Electron app. Source lives in this repository; installers and update files live in the separate, public, artifact-only `droidex-anas/droidex-releases` repository so the app only ever consumes verified release assets. These two pages cover how a release is produced and what the app reports after it is installed.

- [Release pipeline](deployment--release-pipeline) — how a tagged `main` commit becomes two signed DMGs, two ZIPs, two Sparkle appcasts, binary deltas, and a `SHA256SUMS` manifest published immutably by `.github/workflows/release-macos.yml`, plus the manual recovery path and the post-publish update smoke test.
- [Observability](deployment--observability) — what a packaged build reports and why: Sentry crash and feedback intake with `RPT-`/`USR-` identifiers, Datadog RUM installation counting, the privacy boundaries both operate under, and the local `/perf/metrics` endpoint used for hot-path diagnosis.

For the human release checklist, see `docs/releasing.md` and `docs/deployment-observability.md`; for incident procedures, `docs/runbooks.md`.
