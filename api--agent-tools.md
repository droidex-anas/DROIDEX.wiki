# Agent tools and HTTP endpoints
Active contributors: Anas, anasibnanwar

Agents running inside DROIDEX — Droid, Claude Code, Codex — get their DROIDEX-specific powers through in-app MCP servers, not through the bridge. The bridge is renderer-only. This page catalogs the tool surface agents see, the policy around it, and the HTTP endpoints that exist beside the WebSocket.

## In-app MCP servers

Each server is created with the SDK's `createSdkMcpServer` and mounted per session:

| Server | Tools | Source |
| --- | --- | --- |
| `droidex-sessions` | 21 thread/project/sidebar-chat tools | `sidecar/src/sessionsMcpServer.ts` |
| `droidex-browser` | 18 browser tools | `sidecar/src/browser/browserMcpServer.ts` |
| `droidex-canvas` | `canvas_read`, `canvas_create`, `canvas_write`, `canvas_inspect`, `canvas_arrange`, `canvas_annotate`, `canvas_theme` | `sidecar/src/canvas/canvasMcpServer.ts` |
| `droidex-automations` | `automation_propose`, `automation_list`, `automation_create`, `automation_update`, `automation_set_enabled`, `automation_run_now`, `automation_delete` | `sidecar/src/automations/automationMcpServer.ts`, `automationMcpTools.ts` |

The shared MCP vocabulary — server info, status, sources (`org`/`runtime`/`user`/`project`/`folder`/`dynamic`/`builtin`) — is defined in `sidecar/src/mcpProtocol.ts` and mirrored in `src/types/mcp.ts`.

One server carries all 21 session tools deliberately (`sessionsMcpServer.ts`): each in-app server costs one listener per session, so splitting thread tools from sidebar tools would double that. The tool set is `threadTools(...)` from `sidecar/src/projects/threadMcpTools.ts` plus `sidebarTools(...)` from `sidecar/src/sidebar/sidebarMcpTools.ts`.

### The session tools

`docs/session-tools.md` is the authority; read it before touching policy. The shape in brief:

- **Thread tools** — `thread_spawn` (with `reportBack: true`, a project thread up to three levels down; without, a plain sidebar chat), `thread_send` (steer/interrupt/queue), `thread_answer`, `thread_approve`, `thread_read`, `thread_list`, `thread_configure`, `thread_stop`.
- **Project tools** — `project_read`, `project_guide`, `project_pause`, `project_resume`, `project_done`, `plan_set`, plus the lead's durable to-dos `todo_add` / `todo_done`.
- **Sidebar chat tools** — `session_list`, `session_read`, `session_send`, `session_stop`, `session_mark`.

Only an ordinary chat gets them. Unattended automation runs, missions, and design sessions never do — none of them may call the tools, and nothing in the server runs until a tool is called.

### Approval policy and grants

`sidecar/src/sessionsMcpPolicy.ts` decides who asks: seventeen tools always run (reading and steering the chat's own threads, plan and to-do writes); the four that spend real work or act on the user's chats (`thread_spawn`, `session_send`, `session_stop`, `session_mark`) ask unless the caller runs at High autonomy, and never in unattended runs.

"Always allow" is scoped by `sidecar/src/mcpGrant.ts`: allowing thread starts covers one kind (threads or chats), an allow for messaging or stopping one chat covers exactly that chat, and a mark covers exactly the chats it named. Grant keys keep provider spelling (`server___tool`) and store only a bounded SHA-256 digest of argument values, never the values — arguments can carry secrets. Automation mutation tools earn grants only per exact argument digest.

### Codex deferred tools

Codex has no local MCP listener. Instead it declares the session and automation tools as deferred dynamic tools in the `droidex_sessions` and `droidex_automations` namespaces when a thread starts (`threadMcpTools.ts` and the automations tools build them), loading each tool on demand through the same handlers and approval rules. Declarations are restored on resume but cannot attach to a Codex chat started before the feature existed.

### The sidebar round-trip

Sidebar-chat tools do not read the store directly: the sidecar only knows what the window shows. Each call sends an unbatched `sidebar.request` (rows, or a mark with the activity time the sidecar saw) and takes the first valid `sidebar.result` within three seconds; the request carries an `expiresAt`, and the window neither answers nor acts in the last second before it (`sidecar/src/sidebar/protocol.ts`). The app root answers from one read of the store, so it works with the sidebar collapsed. When the window does not answer — during a reload — the tool fails rather than guess.

## User-configured MCP servers

Beyond the in-app servers, DROIDEX manages ordinary MCP servers for chats. `mcp.add`/`mcp.remove` shell out to the Droid CLI (`sidecar/src/DroidMcpConfiguration.ts`); server definitions load from `.factory/mcp.json` files found in every ancestor of the working directory, nearer folders overriding farther ones, then the user's own (`sidecar/src/FactoryMcpConfig.ts`). `sidecar/src/McpSettings.ts` owns the `mcp.*` bridge commands, toggling, and OAuth-style authentication (`mcp.authRequested`), and the renderer half of the vocabulary is `src/lib/mcpConfig.ts`.

## HTTP endpoints

Two HTTP surfaces sit beside the WebSocket, both thin.

### Bridge: `/perf/metrics`

The sidecar's HTTP listener serves exactly one route (`sidecar/src/bridgeServer.ts`): `GET /perf/metrics?token=<bridge token>` returns hot-path metrics as JSON (`generation`, `lastSeq`, event-loop delay). Missing or wrong token is a 401; anything but GET is 405. The perf replay harness polls it (`sidecar/src/perf/runner.ts`), and `eventLoop=1` opts the process into the 10 ms event-loop sampler for support use.

### Relay: the public handle API

The Cloudflare Worker in `relay/` exposes the remote-pairing surface documented in `relay/README.md`:

| Route | Purpose |
| --- | --- |
| `POST /v1/handles/:handle/challenge` | One-use claim challenge, valid 60 seconds |
| `POST /v1/handles/:handle/claim` | Laptop proves ownership with `claimProof(handle, challenge)` signature; atomic, repeatable only by the owner |
| `POST /v1/handles/:handle/profile-challenge` | Owner-signed nonce returns a fresh challenge for one profile mutation |
| `POST /v1/handles/:handle/profile` | Publish/update a signed profile snapshot; mutation proofs bind handle, challenge, current and next payload |
| `DELETE /v1/handles/:handle/profile` | Revoke the exact current payload |
| `GET /v1/handles/:handle/profile` | Public read of the signed bundle (or 404); no laptop contact |
| `GET /v1/handles/:handle/socket` | WebSocket upgrade; `{type:"relay-ready", ...}` greeting, then host auth and E2E-encrypted forwarding |

The relay never sees plaintext: frames between laptop and browser are end-to-end encrypted with keys pinned at pairing, and the relay stores only owner keys, signed profiles, and bounded socket metadata. Rate and size limits per `relay/README.md` bound abuse.

Related pages: [bridge-commands-and-events.md](api--bridge-commands-and-events), [../../systems/browser-automation.md](systems--browser-automation), [../../systems/canvas-engine.md](systems--canvas-engine), [../../features/local-projects.md](features--local-projects), [../../features/automations.md](features--automations), [../../systems/remote-stack.md](systems--remote-stack).
