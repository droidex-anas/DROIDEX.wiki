# Release pipeline

Active contributors: Anas, anasibnanwar

DROIDEX ships as macOS DMGs for Apple silicon and Intel from the separate public `droidex-anas/droidex-releases` repository, with Sparkle appcasts and binary deltas for in-app updates. The source repository never hosts installers; the app consumes only verified release assets, never GitHub source archives. The authorities for everything here are `docs/releasing.md` and `docs/deployment-observability.md`; this page summarizes them.

```mermaid
flowchart LR
  tag[vX.Y.Z tag on merged main] --> wf[release-macos.yml]
  wf --> gates[Release gates]
  gates --> cert[Import pinned self-signed cert]
  cert --> build[dist:mac, both architectures]
  build --> sparkle[Sign appcasts + deltas]
  sparkle --> verify[Verify + SHA256SUMS + preflight]
  verify --> draft[Draft release in droidex-releases]
  draft --> publish[Verify digests, publish immutable]
```

## Version and source readiness

- Pick a new version on a `release/vX.Y.Z` branch from current `main` (`npm version X.Y.Z --no-git-tag-version`, then `npm run docs:generate`). Published releases are immutable: never reuse a version or replace an asset.
- The full gate list runs before merge: `format:check`, `docs:check`, both typechecks, `electron:check`, both test suites, the `quality:*` gates, `security:audit-report`, `build`, `quality:bundle-budgets`, and `quality:perf-gates`, with the latest `reports/perf/compare.md` attached.
- After the version PR merges, tag that exact commit as `v` + `package.json` version. Pushing the tag starts `.github/workflows/release-macos.yml`. A merge to `main` alone never publishes.
- The workflow validates release identity first: tag name equals the package version, `docs/releases/vX.Y.Z.md` notes exist, and the tagged commit is an ancestor of `origin/main`.

## The protected `macos-release` environment

The workflow's `environment: macos-release` holds `SENTRY_DSN`, `SPARKLE_PRIVATE_KEY`, `DROIDEX_RELEASE_TOKEN`, and the self-signed signing certificate secrets (`DROIDEX_SIGNING_CERT_P12_BASE64`, `DROIDEX_SIGNING_CERT_PASSWORD`). Its deployment policy admits `v*` tags only, with no administrator bypass; configure a required environment reviewer before pushing tags.

There are two build configurations, and both fail closed:

- `DROIDEX_RELEASE_BUILD=1` — the future Developer ID path (signed, notarized, electron-updater `latest-mac.yml`). Not used today.
- `DROIDEX_UNSIGNED_RELEASE_BUILD=1` — the current free website path: self-signed (or ad-hoc) code signing, no notarization, Sparkle updates.

For the free path, `tools/create-self-signed-signing-cert.sh` performs the one-time setup: it creates a 10-year RSA certificate named `DROIDEX Self-Signed`, writes the `.p12`, base64, and password under mode `0700` outside the checkout, and prints the `gh secret set` commands plus the public SHA-256 fingerprint pinned in repository variable `DROIDEX_SIGNING_CERT_SHA256`. CI imports the certificate into a temporary Keychain, checks it against the pin, and fails on a missing, replaced, or mismatched certificate — restore the original certificate rather than changing the pin. Ad-hoc releases require the explicit `DROIDEX_ALLOW_AD_HOC_RELEASE=true` opt-in and warn that macOS permissions may be requested again; invalid complete credentials never silently fall back.

## Build, sign, and verify

`npm run dist:mac` (via `electron-builder.config.cjs`) produces the two-architecture packages: `droidex-arm64.dmg`/`.zip` and `droidex-x64.dmg`/`.zip`. The build also embeds the Sentry DSN and Datadog client-side values, and sets `DROIDEX_DISTRIBUTION_CHANNEL=release` so only workflow-built artifacts count in installation analytics.

Sparkle update feeds and deltas:

- `tools/prepare-sparkle.mjs` stages the pinned Sparkle 2.9.5 framework (SHA-256-verified during the build) under `native/sparkle-updater`.
- `tools/generate-sparkle-appcast.mjs` (`npm run sparkle:appcast`) produces the per-architecture `appcast-arm64.xml` and `appcast-x64.xml`, each EdDSA-signed with `SPARKLE_PRIVATE_KEY`, plus binary deltas from the last three published releases' ZIPs (`SPARKLE_PREVIOUS_RELEASES_DIR`). Each delta is signed like the ZIP, and Sparkle checks before/after bundle hashes when applying one; users further behind fall back to the full ZIP. `electron/appUpdater.cjs` consumes the feeds in-app — background checks are allowed, but nothing downloads or installs without the user choosing the update action.

Verification, in workflow order:

- `tools/verify-macos-release.mjs` (`npm run release:verify:mac -- release --write-checksums`) checks signatures against the embedded public key and writes `SHA256SUMS`.
- `tools/check-unsigned-release.mjs` and `tools/check-release-environment.mjs` back `npm run release:preflight:unsigned`: both repository identities and visibility, immutable releases enabled, version and tag discipline, architecture-specific signed feeds, checksums, DMGs, packaged native modules, and the SQLite runtime.

## Publish and prove the update

The workflow uploads exactly two DMGs, two ZIPs, two appcasts, the `*.delta` files, and `SHA256SUMS` to `droidex-releases`, compares every remote GitHub asset digest byte-for-byte with the local file, publishes the immutable release, and verifies GitHub's asset attestations. A failure deletes the workflow-owned draft. Blockmaps, `latest-mac.yml`, source maps, certificates, environment files, and source archives are never attached. `docs/runbooks.md` "Publish a macOS release" carries the manual recovery path, which follows the same upload-and-verify contract.

A release is not done until it works end to end (the N-1-to-N update smoke from the runbook): install the previous public version on a clean account, run **DROIDEX → Check for Updates…**, confirm the architecture-matched appcast is found, approve, **Install and Relaunch**, confirm the new version reports, confirm the update icon disappears, and submit a private `/bug` report recording only its `RPT-…` ID.

## Assets that ship with every build

- `tools/render-brand-assets.mjs` renders the brand assets (icons and related artwork) into the package.
- `tools/stage-canvas-runtime.mjs` stages the canvas runtime that packaged builds ship for canvas previews, so the renderer never downloads it at runtime.

## Related

- `index.md` — deployment overview.
- `observability.md` — what the release embeds for crash reporting and install counting.
- `../overview/getting-started.md` — installing and first launch.
- `../systems/electron-host.md` — the Electron host that wraps these artifacts.
