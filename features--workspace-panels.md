# Workspace panels

Active contributors: Anas, anasibnanwar, Nik

## Purpose

The panes around the chat — Review, terminals, browser, files, canvas, agents, threads, and background processes — share one panel structure on the right of the workspace. Each pane is a tab in that panel; terminals can be many, the rest are singletons per session.

## How it works

### Panel structure

`src/lib/utilityPanel.ts` defines the panel model. A session owns a list of `UtilityTab`s, each holding a tool plus its target (`terminalId`, `filePath`, `agentId`, `threadId`, `canvasId`). Singleton tools reuse their existing tab when opened again — opening Agents on a different agent re-points the open pane rather than adding a second one — while terminal tabs accumulate. Browser, canvas, agents, and side panes can expand to take the whole content row. `isExpandableTool` decides which. The panel state is stored per `appSessionId`, so switching chats switches panes.

`src/components/RightPanel.tsx` hosts the panel beside the chat, reading the session's Git environment, pull request, and GitHub setup to feed the Review and PR surfaces. The workspace's tab strip — moving, splitting, and tiling chats into grid tiles — lives in `src/features/tabs/` (`tabStrip.ts`, `tileGrid.ts`, `tileLayout.ts`, `tileDrag.ts`, `tabStorage.ts`).

### Terminals

Each terminal tab owns an instance from `src/lib/terminalInstances.ts`: a lazily loaded xterm frontend, its fit addon, and a status machine (starting/running/exited/error). The registry in `src/lib/terminalInstanceRegistry.ts` keeps instances alive across tab switches — the shell, not the visible surface, owns cleanup, and a sweep releases instances whose tabs are gone.

The PTY host is `electron/terminal.cjs`: it owns every node-pty instance, keeps a rolling 2 MiB replay buffer with sequence numbers so a late subscriber can render the recent past and detect dropped bytes, and caps capacity at four PTYs per session and eight app-wide. Data flows over per-subscription MessagePorts managed by `electron/terminalPort.cjs`, which batches output (4 ms windows, 32 KiB chunks) and applies byte backpressure. In the renderer, `src/lib/terminalOutputPump.ts` coalesces bursts into animation frames and, while a terminal is hidden, caps its buffer at 2 MiB by dropping the oldest whole UTF-8 characters and flagging truncation. `src/components/terminal/TerminalWorkspace.tsx` mounts the xterm host per tab; closing a running terminal asks for confirmation (`TerminalCloseConfirm.tsx`).

### Files and previews

The Files pane (`src/components/files/FilesWorkspace.tsx`) is a tree browser over the session's working directory, driven by authorized directory listings from the desktop bridge, with reveal-in-Finder and open-with-default actions. Selecting a file shows a preview in `FilePreviewPane.tsx`.

Preview classification is split: `src/lib/filePreview.ts` holds the renderer-side pure classification (text, markdown, json, csv, image, pdf, docx, xlsx, external) plus the docx sanitizers that strip active content and non-blob URLs from rendered documents; the authoritative table lives in `electron/files.cjs` and the two are kept in sync by paired tests. Anything unsupported resolves to `external` and falls back to the OS default application. `src/lib/filePresentation.ts` maps file names to a display kind and syntax-highlight language (with named tables for package, config, and doc files), and `src/lib/fileKind.ts` classifies attachment chips by extension and MIME for icons and subtitles.

### Background tab

The Background pane (`src/features/background/`) shows what a chat's commands left behind. `src/features/background/backgroundActivity.ts` merges two sources: processes still running, from the sidecar's process scan, and commands that finished, reconstructed from the transcript by correlating exec tool calls with their results. A call without a result is still running and stays in the transcript's live row; a command counts as finished only when no process it could have started (by name and `ps` start time, with second-granular tolerance) is still alive. Finished commands carry an outcome of succeeded, failed, or interrupted plus duration. `BackgroundWorkspace.tsx` renders both lists as `ProcessCard`s; each card offers a stop action for a live process, retried when a stop does not land, and a plain transcript line (`BackgroundLine.tsx`) records the state without a dot or spinner.

### Browser pane

The browser pane embeds DROIDEX's browser automation surface — the agent-controlled browser plus the page viewer — as a singleton, expandable tab. Its internals (session identity, snapshots, host protocol) are covered in [../systems/browser-automation.md](systems--browser-automation).

## Key source files

| File | Role |
| --- | --- |
| `src/lib/utilityPanel.ts` | Panel/tab model, singleton rules, expandable tools |
| `src/components/RightPanel.tsx` | Panel host beside the chat |
| `src/features/tabs/` | Workspace tab strip and tile grid |
| `src/lib/terminalInstances.ts` | xterm instance lifecycle per terminal tab |
| `electron/terminal.cjs` | node-pty host, replay buffer, capacity caps |
| `electron/terminalPort.cjs` | MessagePort data plane with backpressure |
| `src/components/files/FilesWorkspace.tsx` | File tree browser and preview host |
| `src/lib/filePreview.ts` | Renderer preview classification and docx sanitizing |
| `src/features/background/backgroundActivity.ts` | Running/finished command reconstruction |

## Integration points

- Review pane is the review surface described in [review-and-pull-requests.md](features--review-and-pull-requests); focus actions from the transcript land here.
- Terminals and files authorize through the Electron preload bridge ([../systems/electron-host.md](systems--electron-host)).
- The background process scan comes from the sidecar's live process reporting over the bridge; finished commands come from the same transcript the chat renders ([sessions-and-chat.md](features--sessions-and-chat)).
- Browser pane reuses the browser session identity and host protocol from [../systems/browser-automation.md](systems--browser-automation).
