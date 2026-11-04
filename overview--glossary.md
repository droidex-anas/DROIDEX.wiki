# Glossary

Domain vocabulary used across the renderer, Electron host, and sidecar. These terms have precise meanings in the code; when a name appears in a type, it means exactly what it says here.

## Identity

| Term | Meaning |
| --- | --- |
| `appSessionId` | Stable top-level DROIDEX session identity. The key the renderer and history use for a chat. |
| `parentAppSessionId` | Owning top-level identity for a child session. |
| `childSessionId` | Stable logical child identity within its parent. Children are keyed by `parentAppSessionId + childSessionId`, never by provider identity. |
| `providerSessionId` | Replaceable backend identity (a Droid session id, Claude session id, Codex thread id). Never used as a UI key. |
| Provider | A coding-agent backend: Droid, Claude Code, or Codex. Also called a harness. |

## Session concepts

| Term | Meaning |
| --- | --- |
| Session | Universal runtime and UI concept: one conversation with one provider. |
| Mission | AGI Mission Control behavior only (workers, validators, phases). Missions require High autonomy. |
| Steer | A user message queued onto a running turn, delivered without interrupting it. Withdrawable before delivery. |
| Send now | Resolves which pending prompt the harness should take next without waiting for the queue. |
| Compaction | Summarizing a session's transcript to reclaim context. Owned by `SessionCompaction`; armed by the provider, with automatic and manual paths. |
| Adoption | Sidecar restart resurrecting live sessions recorded in `live-runtime-v2.json` (`sidecar/src/sessionAdoption.ts`). |
| Retirement | Releasing an idle provider runtime (child after 5 minutes, top-level session after 30 off-screen minutes) while keeping the session, transcript, and history. |
| Warm-up | Background reload of a retired session's provider runtime when the user selects it (`sidecar/src/sessionRuntimeWarmUp.ts`). |
| Mode | Interaction modes: `auto`, `spec`, `agi`. Independent of autonomy. |
| Autonomy | Canonical levels `off`, `low`, `medium`, `high`, shared verbatim by renderer, bridge protocol, and sidecar. Product names: Supervised, Auto-accept edits, Auto, Full access. |
| Fast mode | Per-chat Claude Code / Codex preference for priority routing. Stored on `app_sessions` as `fast_mode`. |
| Context window tokens | Per-chat Claude context window choice (200k or 1M), stored as `context_window_tokens`. |
| Wake queue | Projects' admission and concurrency owner for waking thread chats (`sidecar/src/projects/ProjectWakeQueue.ts`). |

## Processes

| Term | Meaning |
| --- | --- |
| Renderer | React app in `src/`, loaded into the Electron window. |
| Host / main | The Electron main process in `electron/`. |
| Sidecar | Node process in `sidecar/src/` that owns agent SDKs, sessions, and history. |
| Bridge | Token-gated WebSocket protocol between renderer and sidecar (`sidecar/src/protocol.ts`). |
| History worker | Writer worker thread owning the SQLite connection; plus an index worker for provider-file reconciliation and FTS5. |
| Provider transcript | JSONL file a provider writes (or DROIDEX writes on its behalf) under the user data directory. |
| Child runtime | Operating-system process behind one live child agent, roughly 350 MiB resident. |

## Surfaces and features

| Term | Meaning |
| --- | --- |
| Canvas / Design mode | The frame-based design surface where agents build interactive interfaces (`sidecar/src/canvas/`). |
| Frame | A named interactive unit on the canvas, with revisions, builds, and source export. |
| Design system | Token set applied to canvas frames; shipped presets and extractable from a repo. |
| Automation | Stored prompt + schedule that starts or continues chats (`sidecar/src/automations/`). |
| Project / thread | Local Projects: a lead chat coordinating thread chats over the `droidex-sessions` MCP tools (`sidecar/src/projects/`). |
| Review | The diff surface showing every file an agent changed. |
| Utility panel / tabs | Right-hand panes: Review, Terminal, Browser, Background, Agents. |
| Background processes | Processes a session started, shown in the Background tab. |
| Remote | Phone access to the laptop app over an encrypted tunnel via the relay. |
| Relay | Cloudflare Worker in `relay/` routing encrypted frames, one Durable Object per handle. |
| Public profile | Opt-in signed aggregate (token activity, streaks, rankings) served at `droidex.vercel.app/public/<username>`. |
| DroidProxy | Local app that connects subscription accounts and adds their models to Droid's picker (`sidecar/src/droidproxy/`). |
| Voice mode | Speak to the agent; live speech is transcribed and utterances join the transcript. |
| Computer use | Codex tool family driving screenshots; previewed in the picture-in-picture view. |

## Infrastructure

| Term | Meaning |
| --- | --- |
| Bridge generation / sequence | Process-generation numbering and per-generation sequence numbers that make bridge batches ordered and resumable. |
| Replay buffer | Retained bridge events allowing same-generation reconnects to replay without a resync. |
| FTS5 | SQLite full-text search (trigram) backing session search in `session-search.sqlite`. |
| Regression suite | Held-out tests in `sidecar/regression/` excluded from agent edits; CI fails on changes without maintainer approval. |
| Perf replay harness | Deterministic event replay for performance validation (`sidecar/src/perf/`). |
| Design tokens | The only color/spacing vocabulary allowed in UI code; defined in `src/lib/themeTokens.ts` and enforced by `npm run quality:design-tokens`. |
| Sparkle | macOS update framework used for signed appcasts (`native/sparkle-updater`, `electron/appUpdater.cjs`). |
| DCO | Developer Certificate of Origin sign-off required on every commit, checked by CI. |
