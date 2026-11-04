# Renderer

Active contributors: Anas, anasibnanwar, Evi

## Purpose

The renderer is the React 19 process the user actually sees: the session list, the chat transcript, the composer, settings, and the feature surfaces (canvas, terminal, browser, agents, automations). It never talks to an agent SDK. Every provider fact arrives as a bridge event over the WebSocket from the sidecar, and every user action leaves as a bridge command; desktop-only capabilities (file dialogs, window chrome, native menus) go through the Electron preload API. The transport itself is covered in [Bridge protocol](systems--bridge-protocol) and the process split in [Architecture](overview--architecture).

Two sub-pages go deep on the hardest parts:

- [Transcript runtime](systems--renderer--transcript-runtime): the chunked transcript store, feed projection, and virtualized message list.
- [Composer](systems--renderer--composer): the prompt input, its 51 satellite modules, the prompt queue, and model/autonomy controls.

## Directory layout

```text
src/
  main.tsx                    React root and error boundary
  App.tsx                     top-level layout: sidebar, chat, utility panel, overlays
  hooks/useStore.tsx          root store: reducer, context, selectors (~3,500 lines)
  lib/bridge.ts               bridge client: socket, reconnect, command queue
  lib/bridgeWireValidation.ts dev-mode wire-shape validation of server events
  lib/desktop.ts              preload API surface (typed window.droidex)
  lib/theme.ts                theme loading/switching, custom theme presets
  lib/themeTokens.ts          design token values (the only source of color/spacing)
  lib/lazySurfaces.tsx        lazy loaders for every heavy route-level surface
  lib/rendererPerf.ts         startup phases, event-path marks, feed projection timing
  components/                 ChatView, MessageFeed, PromptInput, SettingsPanel, ui/ primitives
  components/composer/        the composer's satellite modules
  features/                   self-contained surfaces: canvas, voice, tabs, projects, ...
  hooks/                      store-adjacent hooks and persisted preferences
```

## Key abstractions

| Abstraction | File | Role |
| --- | --- | --- |
| Root store | `src/hooks/useStore.tsx` | One reducer over `AppState`; transcripts, sessions, tab strip, drafts, preferences. Exposes `useStoreSelector`, `useStoreDispatch`, `useStoreApi`. |
| Transcript slice | `src/lib/transcriptStoreMemory.ts` | Array-compatible view over immutable 128-event chunks, per-session revision records, window release. See [Transcript runtime](systems--renderer--transcript-runtime). |
| Bridge client | `src/lib/bridge.ts` | Single `Bridge` class: connect, backoff reconnect, up to 256 queued commands while disconnected, ordered batch dispatch, runtime-replacement detection. |
| Wire validation | `src/lib/bridgeWireValidation.ts` | Lazily imported; in development, validates server event shapes at the boundary so protocol drift fails loudly. |
| Chat view | `src/components/ChatView.tsx` | Derives the visible primary-or-child transcript, scroll window, timeline, and composes `MessageFeed` with the composer. |
| Message feed | `src/components/MessageFeed.tsx` | Virtualized feed; memoizes settled chunks so a live token reconciles only current rows. |
| Composer | `src/components/PromptInput.tsx` | The input surface and its state machine. See [Composer](systems--renderer--composer). |
| Settings | `src/components/SettingsPanel.tsx` | Lazy-loaded settings: providers, models, autonomy default, themes, updates. |
| Theming | `src/lib/theme.ts`, `src/lib/themeTokens.ts` | Token values plus light/dark/custom-preset loading; `npm run quality:design-tokens` enforces token-only styling. |
| Lazy surfaces | `src/lib/lazySurfaces.tsx` | Named `import()` loaders with skeletons for settings, canvas, terminal, browser, agents, PRs, automations, and more. |
| Perf marks | `src/lib/rendererPerf.ts` | `noteBridgeEventReceived`, `noteFeedProjection`, startup phase timings; consumed by the replay harness (`npm run perf:replay`). |

## How it works

```mermaid
flowchart LR
  subgraph Electron
    preload[Preload API<br/>src/lib/desktop.ts]
  end
  subgraph Sidecar
    bridgeSrv[Bridge server]
  end
  WS[WebSocket] --> Bridge[Bridge client<br/>src/lib/bridge.ts]
  Bridge -->|validated batches| Store[Root store reducer<br/>src/hooks/useStore.tsx]
  Store --> Transcripts[Transcript slice<br/>src/lib/transcriptStoreMemory.ts]
  Transcripts --> Projector[Feed projector]
  Projector --> Feed[MessageFeed<br/>virtualized]
  Feed --> ChatView[ChatView]
  ChatView --> Composer[PromptInput + composer/]
  Composer -->|commands| Bridge
  Bridge --> WS
  preload --> Store
```

Startup is staged and measured: `src/lib/rendererPerf.ts` records HTML load, first meaningful shell paint, composer interactive, sidecar connected, and session list ready. Heavy surfaces are code-split through `src/lib/lazySurfaces.tsx`, so opening DROIDEX never loads the canvas or terminal bundles until the user opens them.

State is centralized but read selectively. `useStore.tsx` owns the whole `AppState` in one reducer, but components subscribe through `useStoreSelector` with narrow selectors (and `shallowEqual` where a slice is derived), so a streaming token re-renders only the rows that changed. The store is the renderer's single source of truth for sessions, transcripts, tab strip, drafts, voice, and persisted preferences; nothing else keeps a copy.

## Integration points

- **Bridge protocol**: every command and event crosses `src/lib/bridge.ts`; the contract is [Bridge protocol](systems--bridge-protocol), and the sidecar end is [Sidecar session core](systems--sidecar-session-core).
- **Electron host**: `src/lib/desktop.ts` types the preload surface (file dialogs, window controls, bridge info, update channel). See [Electron host](systems--electron-host).
- **Design system**: `docs/design-system/` is the spec; `src/components/ui/` (`Button`, `Badge`, `Field`, `Menu`, `Popover`, `Tooltip`, `Toaster`) are the primitives every surface builds from. Token discipline is enforced by `npm run quality:design-tokens`.
- **Features**: `src/features/` holds self-contained surfaces (`canvas`, `voice`, `tabs`, `projects`, `automations`, `pull-requests`, `remote`, `profile`, `usage`, `background`, `providers`, `transcript-reach`). Each owns its own state modules and reduces into the root store only where state is genuinely shared.

## Entry points for modification

- **New top-level surface**: add a lazy loader in `src/lib/lazySurfaces.tsx`, mount it in `App.tsx` or the utility panel, and keep its state under `src/features/<name>/`.
- **New bridge event or command**: extend `src/types/bridge.ts`, handle it in the store reducer in `src/hooks/useStore.tsx`, and verify the sidecar side in the same commit — cross-process contracts change together.
- **Visual change**: read `docs/design-system/rules.md`, use `src/components/ui/` primitives and tokens from `src/lib/themeTokens.ts`, and check light and dark in the running app.
- **Perf-sensitive change**: validate with `npm run perf:replay -- --scenario <scenario>` rather than intuition; the marks in `src/lib/rendererPerf.ts` are what the gates read.

## Key source files

| File | Lines (approx.) | What it owns |
| --- | --- | --- |
| `src/hooks/useStore.tsx` | 3,500 | Root reducer, context, selectors, transcript slice wiring |
| `src/components/PromptInput.tsx` | 2,900 | Composer state machine (see [Composer](systems--renderer--composer)) |
| `src/components/ChatView.tsx` | 1,000 | Visible-transcript derivation, scroll window, timeline |
| `src/components/MessageFeed.tsx` | 450 | Virtualized, chunk-memoized feed |
| `src/lib/bridge.ts` | 430 | Bridge client and reconnect/queue policy |
| `src/lib/transcriptStoreMemory.ts` | 470 | Chunked transcripts and window release |
| `src/lib/themeTokens.ts` | — | Design token values |
| `src/lib/lazySurfaces.tsx` | 150 | Lazy surface loaders |
| `src/lib/rendererPerf.ts` | — | Perf marks and startup phases |

Next: [Transcript runtime](systems--renderer--transcript-runtime) and [Composer](systems--renderer--composer). For user-facing behavior, see [Sessions and chat](features--sessions-and-chat) and [Patterns and conventions](how-to-contribute--patterns-and-conventions).
