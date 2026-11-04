# APIs

DROIDEX has three contract surfaces worth knowing apart: the WebSocket bridge between the renderer and the Node sidecar, the in-app MCP tool servers that coding agents call, and a handful of HTTP endpoints. This section catalogs the first two and the HTTP routes that sit beside them.

- [Bridge commands and events](api--bridge-commands-and-events) — the wire contract defined in `sidecar/src/protocol.ts`: every command family the renderer sends (sessions, children, canvas, automations, projects, history, harness CLIs, remote profiles), every event family the sidecar streams back, the request/batch/generation framing, and how the renderer validates what arrives. Transport mechanics — the token gate, sockets, replay — live in [../systems/bridge-protocol.md](systems--bridge-protocol); this page is about the surface itself.

- [Agent tools and HTTP endpoints](api--agent-tools) — the tool surface an agent actually sees: the `droidex-sessions` MCP server with its twenty-one thread and sidebar-chat tools, the browser, canvas, and automations servers, deferred dynamic tools for Codex, Always-allow grant scoping, and the HTTP endpoints that bracket the WebSocket: the bridge's token-gated `/perf/metrics` and the relay's public handle/profile API in `relay/README.md`.
