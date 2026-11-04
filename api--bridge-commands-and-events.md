# Bridge commands and events
Active contributors: Anas, Nik, Evi

Every message between the React renderer and the Node sidecar is defined by one file: `sidecar/src/protocol.ts` (versioned as `BRIDGE_PROTOCOL_VERSION`). This page catalogs that contract by domain. For the transport under it — the token-gated WebSocket, resume, replay, and batching internals — see [../../systems/bridge-protocol.md](systems--bridge-protocol).

## Wire shape

There is no generic request envelope. A command is a tagged object: a `type` string discriminator plus its own fields. Correlation is by convention:

- `requestId` — the renderer mints one for any command that expects a matching reply event (`canvas.result`, `automations.result`, `session.markdownExported`, …). The `error` event echoes it, and failures echo `clientRef` or `appSessionId` so a requester can tell its own failure from a foreign command's.
- `clientRef` — a renderer-chosen identity for a session it is creating (`session.create`, `session.fork`); the `session.created`/`session.forked` reply carries it back.

Server-to-client messages are one of four shapes (the `ServerWireMessage` union): an `events.batch` carrying sequenced events, `bridge.snapshot`, `bridge.reset`, or a direct `error`. Each sequenced event carries a monotonically increasing `seq`; each batch, snapshot, and reset names the bridge `generation`. A renderer reconnects with `resumeGeneration` and `resumeSeq` query parameters (`src/lib/bridge.ts`); if the generation changed or replay is unavailable, the sidecar answers with `bridge.snapshot` (a full `BridgeRuntimeSnapshot`) or `bridge.reset` rather than a gap.

## Command families

### Session lifecycle and turns

Owned by `sidecar/src/SessionLifecycle.ts` through `sidecar/src/SessionManager.ts`.

| Command | Purpose |
| --- | --- |
| `session.create` | Open a session: provider, model, autonomy, canvas attachment, worker/validator settings, first prompt's mentions |
| `session.send` / `session.sendNow` | Prompt, or steer a running turn under a renderer-chosen `steerId`; `sendNow` interrupts so the steer goes first |
| `session.withdrawSteer` | Pull back a prompt the model has not taken in; answered by `session.steerWithdrawn` |
| `session.updateSettings` | Model, reasoning effort, autonomy, interaction mode; each change settled by an event echoing the command's `requestId` |
| `session.fork` | Copy a conversation (`session.forked`), optionally cut at `forkPointId` |
| `session.resume`, `session.interrupt`, `session.close`, `session.rename` | Lifecycle controls |
| `session.compact` | Manual compaction (`SessionCompaction.ts`) |
| `session.exportMarkdown` | Full-transcript export, answered by `session.markdownExported` |
| `session.rewindInfo` / `session.rewind` | Transcript rewind (`SessionTimeline.ts`) |
| `session.loadHistory` | Page older transcript (`olderCursor`/`hasMore`) |
| `sessions.list`, `sessions.reanchorCwd`, `session.repairApp` | List, move sessions after a folder rename, repair a broken app |

### Child sessions

Workers and validators are parent-owned children (`ChildSessions.ts`): `child.open`, `child.send`, `child.interrupt`, `child.loadHistory`, `child.updateSettings`, and `child.watchHistory` (a watch registered per WebSocket, used by the Projects UI). Replies arrive as `child.updated`/`child.error` plus `session.child` upserts; the stable-identity rules (`parentAppSessionId`, `childSessionId`, replaceable `providerSessionId`) are the contract's backbone.

### History and search

`history.list` and `history.page` walk persisted sessions (`history.ts`); `sessions.search` is answered by `sessions.searchResults` with an `indexingIncomplete` flag (`sessionSearch.ts`, `historySearchIndex.ts`); `history.indexingIdle` tells the sidecar when the renderer is quiet.

### Interactions

`approval.respond` and `question.respond` settle the sidecar's `approval.requested` / `question.requested` events by `requestId` (`SessionInteractions.ts`). `interaction.cancelled` removes an abandoned request; `question.answered` reports that another chat answered.

### Canvas

The largest family, defined in `sidecar/src/canvas/protocol.ts`: reads (`canvas.list`, `canvas.attachment`, `canvas.listRevisions`, `canvas.readArtifact`, `canvas.readSource`, design-system and library reads), mutations (`canvas.create`, `canvas.write`, `canvas.editElement`, `canvas.arrange`, `canvas.remove`, `canvas.undoRemoval`, `canvas.renameFrame`, `canvas.annotate`), attachment control (`canvas.attach`/`detach`), and capture/preview reports. All request/reply through `canvas.result`; live updates flow as `canvas.snapshot`, `canvas.change`, and `canvas.captureRequest`. Every mutation is authorized by a `CanvasScope` — a turn lease pinned to a generation, or a user/pane scope.

### Projects and automations

`projects.list`, `project.create`, `project.pause` (`sidecar/src/projects/types.ts`), answered by `projects.snapshot` and `project.result`. Automations CRUD — `automations.list/create/update/delete/setEnabled/runNow/confirmProposal` (`sidecar/src/automations/types.ts`) — answered by `automations.snapshot` and `automations.result`.

### Catalog, usage, settings

`catalog.models/tools/skills`, `provider.refresh`, `usage.refresh` (answered by `usage.updated`), `settings.defaults`, `settings.agent.update`, `settings.compaction.update`. These feed the model picker, the usage panel (`usage/`), and per-agent model settings (`SessionModelSettings.ts`).

### Browser pane

`browser.open/close/reload/restore/resizeViewport` plus design-mode prompts (`browser.design.addReference`, `removeReferences`, `sendPrompt`), owned by `sidecar/src/browser/`. State streams as `browser.updated`.

### Harness CLIs, environment, remote profiles

`env.detect`, `cli.install`/`cli.update`, `harness.cli.check`/`harness.cli.update`, and the `droidproxy.*` family (status, launch, login, install, account enable, `factoryModels.apply`) manage the CLIs DROIDEX drives and the proxy accounts they log into (`droidproxy/`). Reports flow back as `env.report`, `harness.cli.report`, `droidproxy.report`, and progress events.

### MCP settings

`mcp.list/add/remove/toggle/authenticate` (`sidecar/src/McpSettings.ts`), answered by `mcp.catalog`, `mcp.authRequested`, `mcp.error`. See [agent-tools.md](api--agent-tools).

### Sidebar round-trip

The one command that flows renderer-ward in spirit: the sidecar emits `sidebar.request` (rows or a mark, with an `expiresAt` deadline) and the renderer answers with the `sidebar.result` command. The window neither answers nor acts in the last second before the deadline.

## Event families

- **Session lifecycle**: `session.created`, `session.updated`, `session.closed`, `session.forked`, `sessions.list`, `session.processes`/`sessions.processes`.
- **Transcript streaming**: `event.appended` (one `TranscriptEvent` at a time — text deltas, tool calls, results, notices), plus `session.history` pages in `replace`/`prepend`/`refresh` modes.
- **Settlements**: `session.model_update_applied` and `session.autonomy_update_applied` echo the originating command's `requestId`, including on failure, so the settings UI never waits forever.
- **Approvals and questions**: `approval.requested`, `question.requested`, `interaction.cancelled`, `question.answered` — each keyed by `requestId`.
- **Canvas, projects, automations, MCP**: the `snapshot`/`result`/`change` events listed above.
- **Voice**: `voice.answer/state/transcript/voices/error` for the voice sessions (`voiceConnectionOwners.ts`).
- **Missions and specs**: `mission.features`, `mission.progress`, `spec.content`.

## Renderer-side validation

Nothing the socket delivers is trusted blindly. `src/lib/bridgeWireValidation.ts` hand-validates every wire message before it reaches the store: `serverWireMessage()` picks apart batches, snapshots, and resets; `isServerEvent()` discriminates each event type and checks the fields the renderer actually reads, delegating to per-type guards (`isSessionSummary`, `isTranscriptEvent`, `isSidebarRequest`, …). Commands leaving the renderer are checked symmetrically by the sidecar in `sidecar/src/bridgeCommandValidation.ts`, and `src/lib/bridge.ts` owns the client half: offline queuing (up to 256 commands), resume URLs, and request-id bookkeeping.

Related pages: [../../systems/bridge-protocol.md](systems--bridge-protocol) for transport, [../../systems/browser-automation.md](systems--browser-automation), [../../systems/canvas-engine.md](systems--canvas-engine), [../../features/local-projects.md](features--local-projects), [../../features/automations.md](features--automations).
