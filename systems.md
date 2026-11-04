# Systems

DROIDEX runs as three cooperating processes — a React renderer, an Electron host, and a Node sidecar — plus a usage worker, a remote host bundle, a web client, and a Cloudflare relay. Each page below explains one system's purpose, its key abstractions, and where it touches the others. Start from [../overview/architecture.md](overview--architecture) for the process boundaries and data flow, then read the page that owns the behavior you are changing.

- [renderer/index.md](renderer/index.md) — the React application: store shape, bridge client, session and Mission Control views, feed projection, and the design-system primitives it is built from.
- [electron-host.md](systems--electron-host) — the Electron main process: window lifecycle, sidecar supervision and health, browser pages and the native browser IPC channel, downloads, updates, and the preload boundary.
- [sidecar-session-core/index.md](sidecar-session-core/index.md) — the sidecar's session orchestration: `SessionManager`, `SessionRegistry`, `ChildSessions`, lifecycle, interactions, compaction, context, and the SDK seams behind Droid, Claude Code, and Codex.
- [bridge-protocol.md](systems--bridge-protocol) — the ordered transport between sidecar and renderer: the command/event catalog, authenticated WebSocket fan-out, bounded event batches, process generations and sequence numbers, reconnect/resume, and replay.
- [history-persistence.md](systems--history-persistence) — canonical history: the write-behind queue, the SQLite writer and index worker threads, provider transcript files, full-text search, and durability boundaries.
- [provider-adapters.md](systems--provider-adapters) — the per-provider adapters that normalize Droid, Claude Code, and Codex into one session model, including steers, approvals, questions, and child transcripts.
- [browser-automation.md](systems--browser-automation) — embedded browser pages: webview mounting, accessibility-tree reading, masked screenshots, trusted CDP input, and per-page action serialization.
- [canvas-engine.md](systems--canvas-engine) — the Canvas workspace: durable manifests and commits, the writer lease, the pinned design compiler runtime, and design-system kits.
- [usage-ledger.md](systems--usage-ledger) — the local usage ledger: incremental ingestion of Claude/Codex JSONL, Droid settings, and OpenCode databases into `usage.sqlite`, versioned pricing, bounded snapshots, and public profiles.
- [remote-stack.md](systems--remote-stack) — remote access: the remote host bundle, per-browser peer sessions, the encrypted tunnel, the Cloudflare relay with its Durable Objects, and the web client that reuses the renderer.

Cross-cutting references: the full bridge command and event catalog lives in [../../api/bridge-commands-and-events.md](api--bridge-commands-and-events); user-facing Remote and Profile behavior lives in [../../features/remote.md](features--remote) and [../../features/usage-and-profile.md](features--usage-and-profile).
