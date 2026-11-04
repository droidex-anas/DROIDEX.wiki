# Architecture

DROIDEX is split into three runtime surfaces: the React renderer, the Electron host, and the Node sidecar. Dedicated Node worker threads isolate high-frequency history persistence, transcript parsing, and full-text indexing from agent orchestration. The long-form authority is `docs/architecture.md`; this page summarizes it and links to the deep dives.

## Runtime flow

```mermaid
flowchart LR
    User[User] --> Renderer[React renderer]
    Renderer --> Preload[Electron preload API]
    Preload --> Main[Electron main process]
    Main --> Sidecar[Node sidecar WebSocket bridge]
    Sidecar -. browser requests over private IPC .-> Main
    Main --> Pages[Browser pages in webview guests]
    Sidecar --> DroidSDK[Factory Droid SDK]
    Sidecar --> DroidCLI[Droid CLI child processes]
    Sidecar --> HistoryWriter[History persistence worker]
    HistoryWriter --> CanonicalHistory[(Canonical SQLite history)]
    Sidecar --> Claude[Claude Code agent SDK]
    Sidecar --> Codex[Codex CLI app-server]
```

| Area | Path | Responsibility |
| --- | --- | --- |
| Renderer | `src/` | React UI, store, settings, session and Mission Control views |
| UI primitives | `src/components/ui/` | Shared controls built on design tokens; the spec is `docs/design-system/` |
| Electron main | `electron/main.cjs` | Window lifecycle, sidecar process management, browser pages, downloads, updates |
| Sidecar | `sidecar/src/` | WebSocket bridge, agent session lifecycle, history, automations, projects, canvas |
| History workers | `sidecar/src/historyPersistenceWorker.ts` | Writer and index worker threads for durability, reconciliation, and FTS5 |
| Remote stack | `remote-web/`, `relay/`, `sidecar/src/remote/` | Encrypted phone access and signed public profiles |

The renderer is TypeScript with React 19, Vite, and Tailwind; the sidecar is TypeScript bundled by esbuild; the Electron host is plain CommonJS `.cjs` files. TypeScript dominates the repo: roughly 780 renderer source files, 370 sidecar files, and 70 Electron host modules, plus a small Cloudflare Worker and a native Sparkle updater addon in `native/sparkle-updater`.

## Data and control boundaries

- The renderer never calls an agent SDK directly. It goes through preload APIs, the Electron main process, and the sidecar bridge (`src/lib/bridge.ts`, `sidecar/src/bridgeServer.ts`).
- The Electron main process owns local process lifecycle, every browser page, and the bridge token injected into the sidecar.
- The sidecar owns agent SDK calls and child process environment shaping. Live canonical session state stays in the sidecar; a bounded write-behind queue sends event rows and snapshots to the history workers.
- Main owns browser pages as `<webview>` guests. The sidecar's browser tools reach main over a private IPC channel opened when main spawns it (`sidecar/src/browser/desktopBrowserChannel.ts`, `electron/nativeBrowserRequests.cjs`).
- Packaged builds require a bridge token; development builds may allow local no-token access with `BRIDGE_ALLOW_LOCAL_NO_TOKEN=1`.

## Session core

The sidecar's session core is a set of single-owner modules coordinated by `SessionManager` (`sidecar/src/SessionManager.ts`), the composition root: `SessionRegistry` for top-level sessions, `ChildSessions` for parent-child membership, and `SessionLifecycle`, `SessionTimeline`, `SessionContext`, `SessionCompaction`, `SessionInteractions`, and `SessionEventFlow` for their respective concerns. See [Sidecar session core](systems--sidecar-session-core) and the identity model in [Session identity](primitives--session-identity).

## History persistence

Two databases under the user data directory: `session-index.sqlite` for canonical summaries and `session-search.sqlite` for the FTS5 trigram search cache. A writer worker thread owns the SQLite connection; a separate index worker reconciles provider transcript files and updates search. See [History persistence](systems--history-persistence).

## Process residency

Every live provider runtime is an operating-system process (roughly 350 MiB each). The sidecar budgets how many stay live and retires idle ones: child runtimes after 5 idle minutes, top-level session runtimes after 30 minutes off-screen, capped and re-checked before each close. A sidecar restart adopts recorded live sessions from `live-runtime-v2.json` when they are worth resurrecting. See [Sidecar session core](systems--sidecar-session-core).

## Remote and profiles

The laptop sidecar exposes a remote host (`sidecar/src/remote/host.ts`). A phone pairs through an authenticator and laptop approval, then talks to a Cloudflare Worker relay (`relay/src/`) that forwards end-to-end-encrypted frames without seeing their content. The same relay stores opt-in signed public profiles served by the web client. See [Remote access](features--remote) and [Remote stack](systems--remote-stack).

## Build and update path

`npm run build` produces the renderer bundle, the sidecar esbuild bundles, and syntax-checks the Electron host. Release builds go through electron-builder with Sparkle appcasts for updates; the pipeline is documented in `docs/releasing.md` and covered in [Release pipeline](deployment--release-pipeline).
