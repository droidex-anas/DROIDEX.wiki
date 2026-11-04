# Configuration

Active contributors: Anas, anasibnanwar

DROIDEX is configured almost entirely through environment variables, all documented in `.env.example` at the repository root. Copy it to `.env` and override only what you need; the packaged app reads none of the dev knobs. For how these pieces fit together at runtime, see `../overview/architecture.md`.

## Dev server and bridge

| Variable | Default | Purpose |
| --- | --- | --- |
| `ELECTRON_START_URL` | `http://127.0.0.1:1420` | URL the Electron dev shell loads (Vite's port for this app). |
| `BRIDGE_PORT` | generated | Optional fixed port for the sidecar's WebSocket bridge. Control, asset, and Canvas export tokens are generated per sidecar process and are not configurable. |
| `SIDECAR_ENTRY` | empty | Optional development override of the sidecar entry module. |

`docs/architecture.md` also documents `BRIDGE_ALLOW_LOCAL_NO_TOKEN=1`: packaged builds require a bridge token, while development builds may allow local no-token access with this flag.

## CLI discovery

| Variable | Purpose |
| --- | --- |
| `DROID_PATH` | Optional Droid CLI override; blank means PATH discovery. |
| `CLAUDE_PATH` | Optional Claude Code CLI override; blank means PATH discovery. |
| `CLAUDE_CONFIG_DIR` | Claude Code's own config directory, read for the default model a new Claude chat starts on. |
| `CODEX_PATH` | Optional Codex CLI override; blank means PATH discovery. |
| `CODEX_HOME` | Codex's own home, read for the `config.toml` a Codex chat's default model comes from. |
| `FACTORY_API_KEY` | Optional Factory API key for local Droid child processes. Never commit a real key — this is a local dev knob, not a CI secret. |

`PATH` (and `PATHEXT`/`ComSpec` on Windows, `XDG_DATA_HOME` on Linux) are inherited from the shell for discovery.

## Profiles and history

| Variable | Purpose |
| --- | --- |
| `DROIDEX_USER_DATA_DIR` | Electron profile directory override so a second dev instance can run beside the main one, with its own localStorage, settings, and history state (its sidecar gets an isolated `<profile>/history` writer lease). |
| `DROIDEX_HISTORY_DIR` | Explicit history state directory for a bare sidecar running beside the main app; Electron derives it from `DROIDEX_USER_DATA_DIR` automatically. |

## Runtime budgets

| Variable | Default | Purpose |
| --- | --- | --- |
| `DROID_CONTROL_MAX_OPEN_CHILD_SESSIONS` | `4` | Hard cap on open child sessions. |
| `DROID_CONTROL_MAX_LIVE_CHILD_RUNTIMES` | `4` | Live provider runtimes; matches the open max so four children run concurrently, extras queue. |
| `DROID_CONTROL_MAX_QUEUED_CHILD_RUNTIMES` | `16` | Queue depth for children waiting on a runtime. |
| `DROID_CONTROL_BROWSER_NATIVE_TIMEOUT_MS` | `12000` | Timeout for native browser automation calls. |
| `DROID_MEMORY_PRESSURE_RSS_BYTES` | `1610612736` (1.5 GiB) | RSS threshold that triggers memory-pressure eviction of cold views and inactive transcripts. |

## Packaging and signing

Local `npm run dist:mac` builds are unsigned unless a Developer ID identity is available. Production CI sets `DROIDEX_RELEASE_BUILD=1` and fails closed unless both signing and notarization credentials are present. `APPLE_SIGNING_IDENTITY` (or `CSC_LINK` + `CSC_KEY_PASSWORD`) cover the identity; `APPLE_ID`/`APPLE_APP_SPECIFIC_PASSWORD`/`APPLE_TEAM_ID` or `APPLE_API_KEY`/`APPLE_API_KEY_ID`/`APPLE_API_ISSUER` cover notarization. `SENTRY_DSN` is the public client DSN embedded into signed release builds — Sentry auth tokens are CI-only secrets and must never be embedded in the app.

## Telemetry

Datadog RUM counts installations of packaged release builds only; it is off in development unless `app.isPackaged`. `DATADOG_APPLICATION_ID`, `DATADOG_CLIENT_TOKEN`, and `DATADOG_SITE` are client-side credentials embedded in the build — a Datadog API key is never used by the app and must never be set here. `DROIDEX_DISTRIBUTION_CHANNEL` is set to `release` only by the release workflow (local packaged builds report `local` so maintainer machines never count as installations). `DROIDEX_DISABLE_USAGE_ANALYTICS=1` in an installed copy opts that installation out entirely.

## Remote hosting origins

`DROIDEX_REMOTE_RELAY_URL` and `DROIDEX_REMOTE_CLIENT_URL` are origin-only settings (no credentials), also enterable in Settings → Remote. `VITE_REMOTE_RELAY_URL` is the static client build target, set in the Vercel project before `remote:build`. See `../systems/remote-stack.md`.

## Where user settings live

Most user-facing settings are not environment variables. Renderer preferences and onboarding state — including `harnessCliAutoUpdate` (`src/lib/onboarding.ts`, surfaced in `src/components/SettingsPanel.tsx`) — persist in the Electron profile's localStorage. Data lives under `~/.factory/droidex`, with per-profile history state under `<profile>/history` and the cached model catalog at `~/.factory/droidex/model-catalog.json`.

## Secrets discipline

CI-only secrets: `CSC_*`, `APPLE_*` signing and notarization credentials, Sentry auth tokens. Local dev knobs: everything else above, including `FACTORY_API_KEY`. Never echo `~/.factory/settings.json`; it holds provider API keys. Never commit a `.env` with real credentials.
