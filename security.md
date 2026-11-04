# Security

Active contributors: Anas

DROIDEX runs real agent CLIs against your real files, so its security posture is about boundaries: between the renderer and the Electron main process, between the host and the sidecar, between the app and the web pages agents browse, and between the app and anything downstream of it. `SECURITY.md` defines the in-scope boundaries (renderer sandbox escape, the bridge WebSocket, path traversal in previews and attachments, command injection through session parameters, credential exposure, cross-profile transcript access, update integrity) and what is out of scope (agents doing what the user approved, agent-CLI bugs, and attackers who already run code as the same user).

## Bridge token gating

The Electron host talks to the Node sidecar over a local WebSocket. `electron/sidecar.cjs` mints a fresh 32-byte random token per run and passes it as `BRIDGE_TOKEN` to the sidecar; the renderer obtains connection info only through the authenticated preload bridge. Packaged builds force `BRIDGE_ALLOW_LOCAL_NO_TOKEN=0` — they always require the token. Development builds may set `BRIDGE_ALLOW_LOCAL_NO_TOKEN=1` to accept unauthenticated local connections, a dev convenience that must never reach a packaged build. There is no unauthenticated local mode in production.

## Renderer security

The renderer loads with `contextIsolation: true` (set in `electron/main.cjs`, enforced again for browser guests in `electron/browserGuests.cjs`) and a narrow preload that exposes only the bridge surface. `electron/rendererSecurity.cjs` installs the navigation guard: the renderer may only navigate to its own entry URL, window opens are denied, and external http(s) links are handed to the OS to open outside the app. Packaged builds do not expose Developer Tools.

## Browser page isolation

Agent-driven browsing keeps web content away from app privileges:

- Each browser page mounts through a **one-time webview mount token**: main issues a random token per browser session, the guest's `src` carries it, and main deletes the reservation on first use (`electron/browserGuests.cjs`). Main navigates the guest itself; nothing else can claim a mount.
- The page script injected for reading runs in an isolated world, and input is delivered through main-trusted CDP, so page scripts cannot forge agent input or read app state.
- Screenshot and DOM capture mask sensitive fields (`electron/browserMasking.cjs`): password-type and otherwise masked fields are hidden before any read, including their values in selects, options, and refs inside masked fields.
- Using stored credentials is opt-in, not automatic.
- URLs and console output are redacted (`redactBrowserPageUrl` in `electron/browserDiagnostics.cjs`) so diagnostics and links never carry secrets or query tokens.

## Sidecar environment hygiene

The sidecar owns child-process environment shaping. `sidecar/src/childEnv.ts` (mirrored by `electron/childEnv.cjs`, with a test keeping the two lists identical) strips app-only keys — `BRIDGE_TOKEN`, `BRIDGE_PORT`, `CANVAS_ASSET_SECRET`, `CANVAS_EXPORT_TOKEN`, `DROIDEX_HISTORY_DIR`, `ELECTRON_RUN_AS_NODE`, and the rest of `APP_ONLY_ENV_KEYS` — from every spawned harness, shell, and tool. Harnesses and terminals never inherit the app's private variables. `sidecar/src/DroidRuntime.ts` additionally removes `FACTORY_API_KEY` from child environments unless a key is explicitly configured (an alt profile never inherits it at all).

## Secrets policy

Never commit, print, or paste secrets — including `~/.factory/settings.json`, which contains provider API keys. `src/lib/sensitiveLogRedaction.ts` redacts bearer tokens and key assignments (`FACTORY_API_KEY`, `BRIDGE_TOKEN`, `AUTH_TOKEN`, …) from anything headed for logs or diagnostics. An optional `FACTORY_API_KEY` may be supplied for Droid child processes; it is passed explicitly through the runtime environment only when configured, never logged. Sentry reports and release secrets stay in their private services; crash material and `RPT-…` report contents never go into the public releases repository.

## Remote stack

The remote pairing feature (use DROIDEX from a browser on another device) is end-to-end encrypted: agents, keys, history, and files stay on the machine running the app, and the relay only sees ciphertext. See `../systems/remote-stack.md` for the pairing and crypto details, and `../features/remote.md` for the user-facing behavior.

## DroidProxy downloads

DroidProxy setup runs on demand from Settings. The sidecar (`sidecar/src/droidproxy/droidProxyInstall.ts`) verifies the downloaded macOS app's SHA-256 checksum before accepting it and applies a `com.apple.quarantine` attribute to the staged bundle so macOS treats it as a downloaded app, then applies proxy-model settings through an atomic Factory settings write with a unique backup.

## Update safety

Updates ship as Sparkle appcasts and ZIPs signed with DROIDEX's EdDSA key; the public key is embedded in the app and verification checks both feed and archive signatures (see `deployment/release-pipeline.md`). DROIDEX may check for updates in the background, but nothing downloads or installs without the user choosing the update action. A failed signature, a substituted build, or a modified bundle fails the update or falls back to a full signed ZIP — GitHub source archives are never update payloads.

## Reporting

Report vulnerabilities privately through GitHub security advisories (linked from `SECURITY.md`), not public issues. Include the impact, a proof of concept, and the DROIDEX/macOS/architecture versions. Expect acknowledgement within 72 hours and an assessment within a week; security fixes land on `main` and ship in the next release — only the latest released version is supported. For what DROIDEX sends where, see the privacy boundaries in `deployment/observability.md`.
