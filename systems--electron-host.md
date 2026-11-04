# Electron host

Active contributors: Anas, anasibnanwar, Evi

## Purpose

The Electron host (`electron/*.cjs`) is the main process of the DROIDEX desktop app. It owns everything the renderer must not do itself: the main window, the sidecar process, utility-pane terminals, git and GitHub operations, files and attachments, canvas preview hosting, downloads and image saving, app updates, notifications, diagnostics, and telemetry. The renderer talks to it only through the narrow `window.droidex` API built in the preload; the renderer never touches the Droid SDK, the filesystem, or a shell directly.

## Directory layout

All host code lives in `electron/` at the repository root, as CommonJS `.cjs` modules. `electron/main.cjs` (~1,600 lines) is the composition root that requires and wires nearly every other module. Tests sit beside their modules as `*.test.cjs` and run under plain Node with injected fakes; most production modules deliberately avoid `require('electron')` at load so they stay testable. `electron/vendor/` and `electron/assets/` hold bundled support files. Browser automation internals (`nativeBrowser*.cjs`, `browser*.cjs`) live in the same directory but are a separate concern, documented on [browser-automation.md](systems--browser-automation): in short, main owns every browser page as a hardened `<webview>` guest, reads pages through Chromium's accessibility tree, sends trusted CDP input, masks sensitive fields before screenshots, and serves the sidecar's browser tools over a private IPC channel opened when the sidecar is spawned.

## Key abstractions

| Abstraction | File | Role |
| --- | --- | --- |
| Sidecar supervisor | `electron/sidecar.cjs` | Spawns and supervises the Node sidecar as a child of the Electron executable running as plain Node (`ELECTRON_RUN_AS_NODE=1`) |
| Desktop API | `electron/desktopApi.cjs`, `electron/desktopIpc.cjs` | The `window.droidex` method table, written once and served over both the preload's IPC and a paired Remote browser sender |
| Preload boundary | `electron/preload.cjs` | `contextBridge` exposure of the desktop API plus canvas, terminal-port, and dropped-file-path helpers |
| Terminal manager | `electron/terminal.cjs`, `electron/terminalPort.cjs` | node-pty host with a 2 MiB rolling replay buffer; per-subscription MessagePort data plane with byte backpressure |
| Git surface | `electron/git.cjs` | Context-panel git: status, branches, worktrees, diff stats, stage/commit/push via the user's `git` and their hooks/aliases |
| GitHub surface | `electron/github.cjs`, `electron/githubPrConversation.cjs`, `electron/githubSetup.cjs` | `gh`-CLI-driven PR listing, conversation timeline (comments, reviews, resolved threads via GraphQL), and one-at-a-time `gh` install/auth setup reusing the user's GitHub CLI login |
| Root-bound files | `electron/files.cjs` | Files-domain helpers that refuse absolute paths, traversal, out-of-root targets, and symlink escapes |
| Attachments and images | `electron/attachments.cjs`, `electron/localImages.cjs`, `electron/imageSave.cjs`, `electron/favicons.cjs` | Paste/drop attachment persistence in a 0o700 temp dir; `droidex-img://` scheme for transcript images; main-side image download; SSRF-guarded `droidex-favicon://` site icons |
| Canvas preview | `electron/canvasPreview.cjs`, `electron/canvasPreviewHosts.cjs`, `electron/canvasPreviewAssets.cjs`, `electron/canvasImageImport.cjs`, `electron/canvasImageSave.cjs`, `electron/canvasSourceExport.cjs` | Sandboxed preview guest document, guest registry with watchdogs and compositor capture, HMAC'd asset URLs, image import/save, design-source export |
| App updater | `electron/appUpdater.cjs` | Update hint over `electron-updater` or Sparkle (`native/sparkle-updater`); Sparkle owns presentation, signatures, download, and install |
| Platform behavior | `electron/powerTier.cjs`, `electron/hardwareAcceleration.cjs`, `electron/rendererOomRecovery.cjs`, `electron/notifications.cjs` | `interactive`/`hidden`/`low-power` tier gating maintenance work; hardware-acceleration preference read before app ready; bounded renderer OOM reload; retained-click notification handling |
| Remote pairing | `electron/remoteAccess.cjs`, `electron/remoteDesktop.cjs` | Keychain-encrypted remote access secret; Remote browser sender that runs the same desktop handlers — see [remote-stack.md](systems--remote-stack) |
| Diagnostics and analytics | `electron/diagnostics.cjs`, `electron/usageAnalytics.cjs`, `electron/preferenceFile.cjs` | Opt-out Sentry crash reporting; anonymous random-UUID install counting surfaced to Datadog RUM; atomic consent files |
| Child environment | `electron/childEnv.cjs` | Strips the app's private variables (`BRIDGE_TOKEN`, `CANVAS_ASSET_SECRET`, ...) from every environment handed to a user-typable shell or user tool |

## How it works

```mermaid
flowchart TD
  Renderer[React renderer src/] -- "window.droidex (preload.cjs)" --> Main[electron/main.cjs]
  Main -- "spawn + BRIDGE_TOKEN/env injection" --> SidecarSup[sidecar.cjs supervisor]
  SidecarSup -- "stdout ready line: port" --> BridgeInfo[bridgeInfo port+token]
  Renderer -- "bridgeInfo over WebSocket + token" --> Sidecar[sidecar/src/ bridge]
  Sidecar -- "browser requests, private 'ipc' channel" --> NativeReq[nativeBrowserRequests.cjs]
  NativeReq --> BrowserPages[Hardened webview guests]
  Main -- node-pty --> Ptys[terminal.cjs]
  Main -- "gh / git CLIs" --> Vcs[git.cjs, github.cjs]
  Main -- Sparkle / electron-updater --> Updates[appUpdater.cjs]
  Main -- Sentry / Datadog config --> Telem[diagnostics.cjs, usageAnalytics.cjs]
```

Boot order matters. `electron/main.cjs` sets the app name, registers the privileged `droidex-img://` and `droidex-favicon://` schemes before the app is ready, acquires the single-instance lock (a second instance without its own `DROIDEX_USER_DATA_DIR` profile quits and focuses the first), creates the main window, and starts the sidecar supervisor. The supervisor spawns the sidecar as `process.execPath` (the Electron binary) with `ELECTRON_RUN_AS_NODE=1` and `stdio` including an `'ipc'` channel. Each run mints a fresh 32-byte `BRIDGE_TOKEN`, a canvas export token, and passes `CANVAS_ASSET_SECRET`; the sidecar prints a ready line with its chosen port, which the supervisor parses (validating the port) and hands to the renderer as `bridgeInfo`. The renderer then opens the WebSocket bridge itself, authenticating with the token. Answers on the private IPC channel go back only to the run that asked; nothing is replayed after a restart. An unexpected exit is reported to Sentry and the supervisor restarts with backoff up to a bounded attempt count, after which it enters `recovery-required` and stops trying.

Update flow: `electron/appUpdater.cjs` only drives the sidebar hint. In `sparkle` install mode the appcast read is informational; Sparkle itself presents, verifies, downloads, and installs. `downloadAndInstall()` first calls `prepareToInstall`, which stops the sidecar supervisor, then quits and installs in the non-Sparkle path.

## Integration points

- **Renderer**: `electron/preload.cjs` exposes `createDesktopApi` from `electron/desktopApi.cjs` plus canvas and terminal helpers. Terminal output flows over a `MessageChannel` port (`terminal-subscribe`), with the preload-side wrapper capping queued bytes at 2 MiB and input at 32 KiB.
- **Sidecar**: spawned per above; `electron/childEnv.cjs` mirrors `sidecar/src/childEnv.ts` (a drift check in `electron/terminal.test.cjs` keeps the key lists identical) so no bridge or canvas secret reaches a shell.
- **Browser automation**: the sidecar's browser tools call main through `electron/nativeBrowserRequests.cjs` on the sidecar's private IPC channel; details on [browser-automation.md](systems--browser-automation).
- **Security posture**: `electron/rendererSecurity.cjs` blocks navigation away from the trusted entry URL and denies window opens (external http/https goes to the OS browser); IPC handlers assert the sender is the main window's renderer; browser and canvas `<webview>` guests are claimed in the `web-contents-created` dispatch with one-time tokens main issues; canvas previews run in a non-persistent partition behind a dead proxy with `<-loopback>` so the generated frame has no network at all.
- **Dev launcher**: `electron/dev.cjs` starts Vite, waits for `/@vite/client`, then spawns `electron/main.cjs` with `ELECTRON_START_URL`.
- **Packaging and signing**: the update pipeline, Sparkle framework, and appcast generation are covered in [../deployment/release-pipeline.md](deployment--release-pipeline); the overall three-process split is in [../overview/architecture.md](overview--architecture).

## Entry points for modification

- **New renderer-facing capability**: add the method to `electron/desktopApi.cjs` and the handler in `electron/main.cjs` via `desktopIpc.handle`. Keep the module Electron-free when it does real work (the pattern in `electron/files.cjs`).
- **Sidecar startup or restart behavior**: `electron/sidecar.cjs` (`spawnSidecar`, `concludeRun`, `scheduleRestart`, heartbeat). Bridge/token/env injection all happen there.
- **Git or GitHub operations**: `electron/git.cjs` (note the longer timeouts for commits and pushes, and repo-keyed caches capped at 64); GitHub conversation shape in `electron/githubPrConversation.cjs`; setup/install flow in `electron/githubSetup.cjs`.
- **Terminal behavior**: `electron/terminal.cjs` (PTY limits: 4 per session, 8 app-wide) and `electron/terminalPort.cjs` (batching and backpressure).
- **Canvas preview sandboxing or capture**: `electron/canvasPreview.cjs` (CSP, partition, proxy) and `electron/canvasPreviewHosts.cjs` (watchdogs, 6 s compositor capture deadline).
- **Update behavior**: `electron/appUpdater.cjs`; `prepareToInstall` wiring is in `electron/main.cjs`.
- **Telemetry consent**: both diagnostics and usage analytics persist opt-out through `electron/preferenceFile.cjs` atomic boolean files.

## Key source files

| File | Responsibility |
| --- | --- |
| `electron/main.cjs` | Composition root: window lifecycle, single-instance lock, privileged schemes, IPC wiring, power monitoring, sidecar supervision hookup |
| `electron/dev.cjs` | Development launcher: Vite + Electron with `ELECTRON_START_URL` |
| `electron/preload.cjs` | `contextBridge` renderer API, terminal port wrapper, canvas image pick/drop |
| `electron/desktopApi.cjs` / `electron/desktopIpc.cjs` | Shared desktop API surface and its channel-serving handlers |
| `electron/mainIpcEval.cjs` / `electron/mainBootEval.cjs` | Test harness that boots `main.cjs` under an Electron stub to exercise IPC guards |
| `electron/sidecar.cjs` | Sidecar spawn, token/env injection, ready-line handshake, heartbeat, restart backoff |
| `electron/terminal.cjs` / `electron/terminalPort.cjs` | node-pty manager and MessagePort subscription registry |
| `electron/git.cjs` | The git operations surface (65 KB): status, branches, worktrees, diffs, staging, commits, pushes |
| `electron/github.cjs` / `electron/githubPrConversation.cjs` / `electron/githubSetup.cjs` | GitHub via the user's `gh` CLI login: PRs, conversation timeline, setup |
| `electron/files.cjs` / `electron/attachments.cjs` / `electron/localImages.cjs` / `electron/imageSave.cjs` / `electron/favicons.cjs` | Root-bound file access, attachments, transcript images, downloads, site icons |
| `electron/canvasPreview.cjs` and `canvas*` modules | Sandboxed Canvas preview hosting, assets, import/save, source export |
| `electron/appUpdater.cjs` | Update checks over Sparkle (`native/sparkle-updater`) or `electron-updater` |
| `electron/powerTier.cjs` / `electron/hardwareAcceleration.cjs` / `electron/rendererOomRecovery.cjs` / `electron/notifications.cjs` | Power tiering, GPU preference, OOM reload, notifications |
| `electron/remoteAccess.cjs` / `electron/remoteDesktop.cjs` | Remote pairing secret and Remote sender (see [remote-stack.md](systems--remote-stack)) |
| `electron/usageAnalytics.cjs` / `electron/diagnostics.cjs` | Anonymous install counting (Datadog) and opt-out crash reports (Sentry) |
| `electron/editorApps.cjs` / `electron/projectLauncher.cjs` / `electron/executable.cjs` | Editor discovery with real bundle icons, project/diff handoff, CLI resolution |
