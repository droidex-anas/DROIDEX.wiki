# Provider adapters

Active contributors: Anas, anasibnanwar

## Purpose

One seam in the sidecar translates DROIDEX's provider-neutral session contract
into the native vocabulary of three agent harnesses — Factory Droid
(`@factory/droid-sdk`), Claude Code (`@anthropic-ai/claude-agent-sdk`), and the
Codex CLI's `app-server`. Everything above the seam (renderer, bridge,
SessionManager) speaks only in DROIDEX terms: `Autonomy`, normalized events,
steer requests, usage meters. Each adapter below it owns one process (or
processes) per session and keeps that translation honest, including approval
cardiology, mid-turn autonomy changes, and crash-of-runtime races.

Who calls these adapters — open, resume, queueing, retirement — is covered in
[systems/sidecar-session-core/index.md](sidecar-session-core/index.md); the wider picture is
in [overview/architecture.md](overview--architecture).

## Directory layout

- `sidecar/src/providers/` — the seam itself: `session.ts` types, lazy loading,
  probes, autonomy state machine, usage, transcripts.
- `sidecar/src/providers/droid/` — Droid `Provider`/`ProviderSession`
  implementations (`DroidProvider.ts`, `DroidProviderSession.ts`,
  `droidInteractions.ts`, `droidModels.ts`, `droidLaunch.ts`, `droidErrors.ts`,
  `factoryUsage.ts`).
- `sidecar/src/providers/claude/` — Claude Code adapter, one CLI process per
  session through the agent SDK's streaming-input mode.
- `sidecar/src/providers/codex/` — Codex adapter over a line-framed JSON-RPC
  `app-server` stdio process.
- `sidecar/src/DroidRuntime.ts`, `DroidTransport.ts`, `DroidTurn.ts`,
  `DroidModelCatalog.ts`, `DroidCliCatalog.ts`, `DroidMcpConfiguration.ts` — the
  FactoryRuntime adapter and its transport, turn tracker, and model catalog
  (top-level because SessionManager and history also use them).
- `sidecar/src/providers/harnessCli.ts` plus `sidecar/src/CliInstaller.ts`,
  `Environment.ts`, `droidProfiles.ts` — CLI discovery, install, and updates.
- `sidecar/src/droidproxy/` — DroidProxy install, provider accounts, and the
  Factory settings write that exposes proxy models to Droid.

## Key abstractions

| Abstraction | File | Role |
| --- | --- | --- |
| `Provider` / `ProviderSession` | `sidecar/src/providers/session.ts` | The contract: `create`/`resume`/`fork`/`readUsage`; a live session's `stream()`, `steer()`, `setAutonomy()`, `setModel()`, `voice`, `usage` |
| `ProviderKind` | `sidecar/src/providers/providerKind.ts` | `'droid' \| 'claude' \| 'codex'`, bound at session create, never changed |
| `LazyProvider` | `sidecar/src/providers/lazyProvider.ts` | Defers the Claude SDK's 60 ms module parse to first use |
| `ProviderInteractions` | `sidecar/src/providers/interactions.ts` | Approvals and questions expressed once, for all providers; mints request ids |
| `SessionAutonomy` | `sidecar/src/providers/sessionAutonomy.ts` | One writer per session for native autonomy writes: coalescing, retry-once, revoke-before-grant, interrupt unsafe runtimes |
| `ProviderProbes` | `sidecar/src/providers/providerProbes.ts` | On-demand, remembered, abortable readiness probes per harness |
| `providerStatuses` | `sidecar/src/providers/providerStatus.ts` | Pure readiness snapshot ordered by `PROVIDER_KINDS`; unprobed = "still checking" |
| `AccountUsage` | `sidecar/src/providers/accountUsage.ts` | Per-account usage windows: turn-driven reads, 5-minute refresh, `retry-after` backoff |
| `UsageLimitError` | `sidecar/src/providers/usageLimit.ts` | The one error kind adapters classify; carries `resetsAt` in millis |
| `ProviderTranscriptFile` | `sidecar/src/providers/ProviderTranscriptFile.ts` | App-owned JSONL transcripts for providers that keep no session file (Claude, Codex) |
| `ProviderTranscriptAnchors` | `sidecar/src/providers/ProviderTranscriptAnchors.ts` | Maps native message ids back to transcript line anchors for steers |
| `SessionVoice` | `sidecar/src/providers/SessionVoice.ts` | Session-level voice plumbing; the renderer negotiates WebRTC directly with the provider's service — audio never reaches the sidecar |
| `FactoryRuntime` / `DroidRuntime` | `sidecar/src/DroidRuntime.ts` | The SDK-facing runtime: client ownership, process tracking, turn lifecycle, interaction-mode/autonomy/effort mapping |

## How it works

```mermaid
flowchart TB
    SM[SessionManager and primaryTurn runner] --> PS[ProviderSession contract\nproviders/session.ts]
    PS --> LP[LazyProvider] --> D[DroidProvider]\nDroidProviderSession
    LP --> C[ClaudeProvider]\nClaudeSession
    LP --> X[CodexProvider]\nCodexSession
    D --> RT[DroidRuntime / FactoryRuntime adapter]\nDroidTransport -> droid CLI process
    C --> SDK[claude-agent-sdk streaming query]\nclaude CLI process
    X --> AS[codex app-server stdio\nAppServerClient]
    D & C & X --> INT[ProviderInteractions\napprovals and questions]
    D & C & X --> SA[SessionAutonomy\none native writer per session]
    D & C & X --> NV[NormalizedEvent stream]
    SA --> RT & SDK & AS
```

The session layer never sees a harness type. `runPrimaryTurn`
(`sidecar/src/providers/primaryTurn.ts`) drives whichever `ProviderSession` the
manager holds, settling written deliveries, turn failures, and usage-limit
summaries generically. Adapters emit `NormalizedEvent`s and answer through
`ProviderInteractions`; autonomy changes funnel through one `SessionAutonomy`
per session so writes cannot interleave.

**Droid.** `DroidRuntime` (`sidecar/src/DroidRuntime.ts`) implements
`FactoryRuntime`: it spawns the CLI via `createDroidTransport`
(`sidecar/src/DroidTransport.ts`), which wraps the SDK's `ProcessTransport`
with an *exact* environment (every inherited variable not explicitly set is
`undefined`, so the app's own env cannot leak into agent shells), normalizes
older CLIs' script-batched permission requests into per-call confirmations, and
keeps the child's pid answerable after the SDK drops its reference. Sessions are
`initializeSession`/`loadSession` RPCs; `createInitializeSessionParams` maps
DROIDEX's interaction modes (`auto`/`spec`/`agi`) and autonomy onto the SDK's
enums, and rejects the Codex-only `ultra` effort rather than coercing it. One
app turn can span several Droid loops: `DroidTurn` (`sidecar/src/DroidTurn.ts`)
tracks loop idles the SDK's stream drops, buffers the tail after the main loop,
and owns steering — a steer is `client.addUserMessage({ text, messageId })`
with a minted `steer-`-prefixed `messageId`; delivery is confirmed only when
Droid echoes the message and works a loop on it (`SteerOutcome` true, false,
`withdrawn`, `unconfirmed`). The model catalog
(`sidecar/src/DroidModelCatalog.ts`) prefers the live `availableModels` a
session reports on init, falls back to parsing `droid exec --help`
(`DroidCliCatalog.ts`), and caches per CLI path in
`~/.factory/droidex/model-catalog.json`; Factory settings changes invalidate it
so the next refresh reopens a catalog session. MCP servers are registered
out-of-band through `DroidMcpConfiguration` (`sidecar/src/DroidMcpConfiguration.ts`)
running `droid mcp add/remove`.

**Claude Code.** One CLI process per session
(`sidecar/src/providers/claude/claudeSession.ts`) driven through the agent SDK's
streaming-input mode: the prompt is a live async iterable, so turns reuse the
process and permission mode and model change mid-run
(`claudePermissionModes.ts`). Spec mode and autonomy share the CLI's single
permission mode — `plan` wins while Spec is on; `ClaudePermissionModes` probes
`auto` support at start and falls back to `default` with one status notice.
`claudeOptions.ts` builds SDK `Options`: `fastMode` is always stated explicitly
(so the user's saved CLI preference never leaks in), `EnterPlanMode` is
disallowed (the Spec toggle owns plan mode), subagent text is forwarded
(`claudeSubagents.ts` maps task_started/task_progress, including workflow agent
snapshots the SDK does not declare, into child-session events), and a
PreToolUse hook (`claudePermissions.ts`, `claudeCanvasHook.ts`) binds Canvas
reads to the live turn's lease. Transcripts are DROIDEX-owned: Claude has no
session file the app can read back, so `ProviderTranscriptFile` writes the
JSONL the sidebar and scrollback replay, and
`providerSessionSettings.ts` writes `<appSessionId>.settings.json` so model
changes outlive the app.

**Codex.** One `codex app-server` process per session holding one thread
(`sidecar/src/providers/codex/codexSession.ts`); turns are `turn/start` on that
thread, with model, effort, and autonomy riding each start
(`codexTurn.ts`). `AppServerClient` (`appServer.ts`) owns the line-framed
JSON-RPC stdio protocol: 64 MB line cap, stderr tail for diagnostics, graceful
staged shutdown. `CodexChildThreads.ts` gives child threads their own item
correlation and turn lifecycle on the *parent's* connection — their rows never
enter the parent turn, and recovery replays held notifications in order.
Approvals (`codexApprovals.ts`) map `exec`/`edit`/`create` requests to cards,
distinguishing `decline` (redirect) from `cancel` (end turn); workspace-edit
verification (`codexEditPermissions.ts`) excludes `.git`, `.codex`, `.agents`,
outside paths, symlink escapes, and wider roots. Voice (`codexVoice.ts`) runs
realtime v3 on the same thread: a spoken request becomes an ordinary turn with
the chat's model, tools, and approvals, so containment needs the handoff
ceiling described under Autonomy below.

## Autonomy mapping

The canonical levels are `off`, `low`, `medium`, `high`
(see [primitives/autonomy-and-modes.md](primitives--autonomy-and-modes)).
Each adapter owns the translation and the safety checks around it:

| Level | Droid (`mapAutonomy`, `DroidRuntime.ts`) | Claude (`claudePermissions.ts`) | Codex (`codexApprovals.ts`) |
| --- | --- | --- | --- |
| off | native `Off` | `default` (ask) | `untrusted` + `read-only` sandbox |
| low | native `Off`; callback accepts only pure edit/create/patch batches | `acceptEdits` | `untrusted` + `workspace-write` |
| medium | native `Medium` | `auto` (probed; `default` + notice when unavailable) | `on-request` + `workspace-write` |
| high | native `High` | `bypassPermissions` | `never` + `danger-full-access` |

Revocations apply immediately (callbacks use the lower of latest and confirmed
level); grants apply only after the native write accepts. `SessionAutonomy`
coalesces pending choices, retries a current refusal once, and interrupts — or
retires — a runtime running above the confirmed level. Codex adds a ceiling: a
realtime voice handoff exposes no bound approval policy, so the adapter retains
the highest autonomy that could have bound one and treats every running turn at
the more permissive of its recorded policy and that ceiling; clearing
containment requires reopening the runtime.

## Harness CLI management

`sidecar/src/Environment.ts` resolves the Droid CLI
(`DROID_PATH`, then `~/.factory/bin`, `~/.local/bin`, Homebrew paths, then
PATH), reports the install environment, and routes Windows `.cmd` shims through
`cmd.exe`. `childEnv()` (in `sidecar/src/childEnv.ts`, mirrored by
`electron/childEnv.cjs`) strips the app's private variables — bridge tokens,
profile dirs, `ELECTRON_*` — from everything spawned; a `FACTORY_API_KEY` set
in DROIDEX's Settings is passed deliberately by `DroidRuntime.factoryApiKey()`
and never read from the CLI's own login. `sidecar/src/CliInstaller.ts` builds
install/update commands for the script/brew/npm channels (downloading to a temp
file before `sh` runs, so a failed curl cannot masquerade as success).
`sidecar/src/providers/harnessCli.ts` updates the Claude and Codex CLIs through
whichever installer owns the resolved binary — ChatGPT.app copies update
themselves, Homebrew via `brew upgrade`, npm via `npm install --global
<pkg>@latest`, otherwise `<cli> update` — and runs the updater detached, in its
own process group, writing to a log file, because a package manager must
survive DROIDEX quitting mid-upgrade. `sidecar/src/droidProfiles.ts` guards the
Alt Droid profile: a separate home and Factory login, verified never to share
Main's auth files.

## DroidProxy

`sidecar/src/droidproxy/droidProxyInstall.ts` downloads the DroidProxy macOS
app on demand from Settings, verifying the SHA-256 from the release's checksum
file (hex-validated so a proxy error page cannot pass), size-capping the zip,
deliberately setting the macOS quarantine attribute so Gatekeeper still applies
to a Node-downloaded bundle, and expanding with `ditto`. `droidProxy.ts` tracks
provider accounts, launch resolution (port 8317, so duplicate installations do
not open the wrong copy), and status. `droidProxyFactoryModels.ts` applies
enabled proxy models as Factory custom-model entries pointing at
`localhost:8317`, mirroring DroidProxy's own Apply behavior: a timestamped
backup first (`COPYFILE_EXCL`), stale-entry cleanup, then a write-beside and
`renameSync` so `~/.factory/settings.json` is replaced atomically. Applying
invalidates the cached Droid model catalog so the picker reopens a fresh
catalog session.

## Integration points

- **Session core**: `SessionManager` and the turn runner call `Provider` /
  `ProviderSession` exclusively; see
  [systems/sidecar-session-core/index.md](sidecar-session-core/index.md).
- **Bridge protocol**: readiness events, `harness.cli.*` events, voice
  commands, and usage meters flow to the renderer unchanged by provider.
- **History**: `ProviderTranscriptFile`'s JSONL shapes are the contract
  `history.ts`, `sessionFileHead.ts`, and `sessionTranscriptParser.ts` read;
  changing them silently empties restored sessions.
- **Usage surfacing**: `AccountUsage` and `UsageLimitError` feed the account
  panels described in [features/usage-and-profile.md](features--usage-and-profile).
- **Electron host**: `electron/childEnv.cjs` must stay identical to
  `sidecar/src/childEnv.ts` (`electron/terminal.test.cjs` enforces it).

## Entry points for modification

- **Add a provider**: extend `ProviderKind` and wire a new `Provider` +
  `ProviderSession` into the seam; the session layer needs no other change.
- **Change autonomy semantics**: edit the per-provider mapping table's
  adapter-side files and `SessionAutonomy` only after reading the Autonomy
  section of `docs/architecture.md` — revocation ordering and the Codex voice
  ceiling are load-bearing.
- **New mid-turn control**: add it to `ProviderSession` in
  `sidecar/src/providers/session.ts` and implement per adapter; keep the
  renderer provider-neutral.
- **Model catalog changes**: `DroidModelCatalog` / `claudeModels.ts` /
  `codexModels.ts`; remember the disk cache versioning.

## Key source files

| File | What it holds |
| --- | --- |
| `sidecar/src/providers/session.ts` | `Provider`, `ProviderSession`, steer/voice/usage contracts |
| `sidecar/src/providers/sessionAutonomy.ts` | Coalescing autonomy writer with revocation safety |
| `sidecar/src/providers/interactions.ts` | Provider-neutral approvals and questions |
| `sidecar/src/DroidRuntime.ts` | FactoryRuntime adapter, create/resume params, enum mapping |
| `sidecar/src/DroidTransport.ts` | Exact-env spawn, permission normalization, pid tracking |
| `sidecar/src/DroidTurn.ts` | Multi-loop turns and `add_user_message` steering |
| `sidecar/src/DroidModelCatalog.ts` | Live/help catalog merge and `~/.factory/droidex/model-catalog.json` cache |
| `sidecar/src/providers/claude/claudeSession.ts` | Streaming-input SDK session, steer queue, model switching |
| `sidecar/src/providers/claude/claudePermissionModes.ts` | Shared Spec/autonomy permission-mode writer |
| `sidecar/src/providers/codex/codexSession.ts` | Thread/turn lifecycle on one app-server process |
| `sidecar/src/providers/codex/appServer.ts` | stdio JSON-RPC client for `codex app-server` |
| `sidecar/src/providers/codex/codexApprovals.ts` | Autonomy → approval policy/sandbox map, approval cards |
| `sidecar/src/providers/codex/codexChildThreads.ts` | Parent-connection child threads |
| `sidecar/src/providers/codex/codexVoice.ts` | Realtime v3 voice with handoff containment |
| `sidecar/src/providers/harnessCli.ts` | Install-source-aware CLI updater |
| `sidecar/src/Environment.ts` | Droid CLI resolution and environment report |
| `sidecar/src/droidproxy/droidProxyInstall.ts` | Verified, quarantined DroidProxy install |
| `sidecar/src/droidproxy/droidProxyFactoryModels.ts` | Atomic Factory settings write for proxy models |
