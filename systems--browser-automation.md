# Browser automation

Active contributors: Anas, anasibnanwar

## Purpose

Agents in DROIDEX drive a real Chromium browser the user can see. Pages live as `<webview>` guests owned by the Electron main process, are driven over CDP, and are exposed to agents as MCP tools by the sidecar. Main owns every page; the renderer only mounts it; the sidecar only asks main to act. That split gives the security model: one-time mount tokens, a page script that runs only in the preload's isolated world, trusted CDP input sent from main, and sensitive fields painted over before any image leaves main.

## Directory layout

Three processes cooperate:

- Sidecar (`sidecar/src/browser/`) — the MCP server agents call, session bookkeeping, and the private IPC channel to main.
- Electron main (`electron/nativeBrowser*.cjs`, `electron/browser*.cjs`) — page lifecycle, request routing, reads, input, screenshots, masking, waits, diagnostics, credentials, device emulation.
- Renderer (`src/components/browser/`, `src/lib/browserHost.ts`, `src/lib/browserTools.ts`, `src/lib/nativeBrowser.ts`, `src/features/tabs/`) — mounts pages, draws the pane and toolbar, renders transcript lines for browser tool calls. The picture-in-picture preview for Codex computer use lives in `src/components/computer-use/`.

## Key abstractions

| Abstraction | File | Role |
| --- | --- | --- |
| Browser session manager | `sidecar/src/browser/BrowserSessionManager.ts` | One browser per chat (`appSessionId`), state, viewport sizing, design references, restore; enforces "one size change at a time" |
| Browser runtime | `sidecar/src/browser/NativeBrowserRuntime.ts` | `BrowserRuntime` implemented as requests to main over the desktop channel |
| Desktop browser channel | `sidecar/src/browser/desktopBrowserChannel.ts` | Private IPC: each request under its own id, answered once on the same sidecar run, never resent; 12 s default timeout (`DROID_CONTROL_BROWSER_NATIVE_TIMEOUT_MS`) |
| MCP server | `sidecar/src/browser/browserMcpServer.ts` | The `droidex-browser` MCP server: `browser_open`, `browser_read_page`, `browser_read_text`, `browser_screenshot`, `browser_wait`, batch steps, and friends |
| Action tools | `sidecar/src/browser/browserActionTools.ts` | Shared shapes and one-line answers for the action tools and `browser_batch` (`MAX_BATCH_STEPS` cap) |
| Native browser manager | `electron/nativeBrowser.cjs` | One entry per browser session (URL, history, logs, design state); survives guest unmounts; drives whatever guest is bound |
| Mount tokens | `electron/browserGuests.cjs` | One-time `about:blank#droidex=<uuid>` tokens; main replaces guest webPreferences wholesale, claims and binds the guest |
| Request routing | `electron/nativeBrowserRequests.cjs` | Answers sidecar requests: wakes the page, orders turn-taking actions per page, checks liveness and sidecar-run end |
| Reading | `electron/browserReading.cjs`, `electron/browserFrames.cjs` | Accessibility-tree reads as `- button "Sign in" [ref=e3]` lines; cross-site frames via their own CDP debugger sessions |
| Actions | `electron/browserActions.cjs`, `electron/browserKeys.cjs` | Trusted CDP pointer/keyboard input from main; keys go to the frame that holds focus |
| Masking | `electron/browserMasking.cjs` | Fields whose type, autocomplete, name, id, label, placeholder, or saved login says sensitive read as `••••`; unchecked fields count as sensitive |
| Screenshots | `electron/browserScreenshot.cjs` | Viewport / full-page / ref / region capture at 1 px per CSS px capped at a 1568 px edge; masks painted over in main before the image leaves |
| Waits | `electron/browserWait.cjs` | `browser_wait` conditions re-checked in main on document change and every 500 ms; 15 s cap |
| Page script bridge | `electron/browserPageScript.cjs`, `electron/nativeBrowserPreload.cjs` | Main calls preload functions in isolated world 999, where page scripts can neither see nor call them |
| Credentials | `electron/nativeBrowserCredentials.cjs` | Strictly opt-in saved-login capture and `browser_fill_login`; a login reaches the page only to be typed, never returned to the agent |

## How it works

An agent action and a read, end to end:

```mermaid
sequenceDiagram
    participant A as Agent (MCP tool call)
    participant S as Sidecar (browserMcpServer)
    participant M as Electron main (nativeBrowserRequests)
    participant G as Webview guest (page)

    A->>S: browser_click(ref=e3)
    S->>S: BrowserSessionManager.requireSession(appSessionId)
    S->>M: browser.request {id, action: click, ref} (desktopBrowserChannel)
    M->>M: wake page, queue behind the page's current turn
    M->>G: CDP Input.dispatchMouseEvent (trusted, from main)
    G-->>M: navigation started / input landed
    M-->>S: browser.result {id, snapshot, text}
    S-->>A: "Clicked ... [Title · url]"
    A->>S: browser_read_page
    S->>M: browser.request {action: readPage}
    Note over M: reads run alongside turn-taking actions
    M->>G: Accessibility.getFullAXTree (per-frame CDP sessions)
    G-->>M: tree incl. cross-site frames
    M->>M: mask sensitive field values
    M-->>S: browser.result {text}
    S-->>A: one line per element with refs
```

Lifecycle and ordering rules that make this safe:

- **Mount and wake.** The renderer asks main to reserve a page and gets a one-time token (`electron/browserGuests.cjs`); a guest without a reservation is closed. The `<webview>` is mounted once at the app root by `src/components/browser/BrowserHost.tsx` via `src/lib/browserHost.ts` — moving a webview destroys its page, so panes publish slots and the host lays the page over them. A page is awake while its pane shows it or an agent has work in flight on it; otherwise it is parked (frames stopped, timers throttled), and unloaded after 10 minutes asleep or beyond 3 live pages, keeping its URL in main for the next bind. Main keeps pages mounted and awake while it works on them, pane open or not.
- **Sessions.** One browser per chat. `BrowserSessionManager` keys everything by `appSessionId`, generates the `browserSessionId`, and keeps state, sent design references (50 per chat, 200 overall), and close/restore bookkeeping. `browser.restore` from the app cannot resurrect a browser closed in the same sidecar run.
- **Turn taking.** In `electron/nativeBrowserRequests.cjs`, actions that move a page (click, type, press, scroll, fill, navigation, wait, and a ref screenshot) run one at a time per page in arrival order; reads (`readPage`, `readText`, `inspect`, `network`, `console`) run alongside. A request whose caller has given up (sidecar timeout or expiry) never starts, and work from a sidecar run that ended never navigates or sends input. A page that just woke drops input until it paints again.
- **Viewport modes.** `fit` follows the user's pane; standard sizes (desktop 1440×900, laptop 1280×800, tablet 820×1180, mobile 390×844, at 2× scale) keep their own CSS size in the pane, drawn scaled down with a CSS transform so the user sees exactly what the agent reads. Tablet and mobile also make the page a touch device (`electron/browserDevice.cjs`); color scheme is per-page (`electron/nativeBrowserEmulation.cjs` holds the debugger one operation at a time).
- **Reads.** `browser_read_page` compacts Chromium's accessibility tree; refs name one DOM node in one document and are never reused (`electron/browserRefs.cjs`). `browser_read_text` (`electron/browserText.cjs`) renders light markdown without field values. `browser_find` and `browser_wait` are checked against the same reads. URLs shown to agents are redacted (`sidecar/src/browser/browserUrl.ts`, `electron/browserDiagnostics.cjs` for console and network).
- **Screenshots.** Captured at one image pixel per CSS pixel (capped at a 1568 px long edge, geometry stated so image points convert exactly). Sensitive fields are painted over in main before the image leaves (`electron/browserScreenshot.cjs`, `electron/browserMasking.cjs`); the capture fails rather than leak one, and a page that is not drawn (screen asleep/locked) reports that instead of timing out.
- **Coverage checks.** A click or hover by ref is refused when something covers the target, naming the cover (`electron/browserCover.cjs`). An action stops before sending input once a new document starts loading (`electron/browserNavigation.cjs`).
- **Dev tools.** `browser_evaluate` runs script only on an origin the user allowed by name, until the app quits (`electron/browserDevTools.cjs`), because script can read what the other tools mask.
- **Console and network.** Console text and request URLs are redacted before agents see them (`electron/browserDiagnostics.cjs`); the sidecar formats them via `sidecar/src/browser/browserDebugText.ts`.
- **Design mode.** Picks and marks come from the overlay in `electron/nativeBrowserPreload.cjs` (with `electron/browserDesignOverlay.cjs`); the sidecar keeps references and writes prompt packs (`sidecar/src/browser/designPromptPacks.ts`, `designPromptDisplay.ts`) under `<userData>/design-references/<appSessionId>/` (`sidecar/src/browser/browserPaths.ts`).
- **Keyboard chords.** A page with keyboard focus gets every key press, so app chords are intercepted and handed back to the renderer (`electron/nativeBrowserShortcuts.cjs`, kept in step with `src/lib/shortcuts.ts`).
- **Picture-in-picture.** A small live CDP screencast of the page runs only while the renderer watches it (`electron/browserPreview.cjs`); `src/components/computer-use/ComputerUsePictureInPicture.tsx` shows the focused conversation's preview, including Codex computer use.

## Integration points

- **MCP tool catalog**: every tool agents see is listed in [../api/agent-tools.md](api--agent-tools); the server itself is built with `createSdkMcpServer` in `sidecar/src/browser/browserMcpServer.ts`.
- **Electron host**: the private sidecar channel, guest hardening, and process ownership are described from the host's side in [electron-host.md](systems--electron-host); see also [../overview/architecture.md](overview--architecture) for the "Data and control boundaries" contract.
- **Security**: token mount, isolated world, main-trusted input, masking, URL redaction, and the dev-tools opt-in are the enforcement points; the policy is stated in [../security.md](security).
- **Renderer**: `src/components/browser/` (pane, toolbar, viewport menu, transcript references), `src/features/tabs/` (tiles that host the pane), and `src/lib/browserTools.ts` (how calls read in the transcript) are covered on the renderer page.
- **Protocol**: `BrowserNativeRequest` / `BrowserNativeResult` shapes live in `sidecar/src/protocol.ts` and must change with every consumer in the same commit.

## Entry points for modification

- Add or change an agent-facing tool: `sidecar/src/browser/browserMcpServer.ts` (schema and wording), `sidecar/src/browser/browserActionTools.ts` if it acts, then the action name in `electron/nativeBrowserRequests.cjs` (`ACTIONS`, `agentAction`) and its implementation in `electron/browserActions.cjs` / `browserReading.cjs`.
- Change page lifecycle or guest hardening: `electron/browserGuests.cjs` and `electron/nativeBrowser.cjs`; keep `src/lib/browserHost.ts` in step for mount, wake, and unload.
- Change turn-taking or liveness rules: `electron/nativeBrowserRequests.cjs` and `electron/nativeBrowserEmulation.cjs`.
- Change what agents may read: `electron/browserReading.cjs` and `electron/browserFrames.cjs`; anything about secrets also touches `electron/browserMasking.cjs` and `electron/browserDiagnostics.cjs`.
- Change standard viewport sizes: `STANDARD_VIEWPORTS` in `sidecar/src/browser/BrowserSessionManager.ts` and the renderer's matching list in `src/components/browser/browserViewport.ts`.

## Key source files

| File | What it holds |
| --- | --- |
| `sidecar/src/browser/BrowserSessionManager.ts` | Per-chat browser sessions, state, sizing, design references, restore |
| `sidecar/src/browser/NativeBrowserRuntime.ts` | `BrowserRuntime` as requests to main |
| `sidecar/src/browser/desktopBrowserChannel.ts` | Request/response IPC with per-request ids and timeouts |
| `sidecar/src/browser/browserMcpServer.ts` | The `droidex-browser` MCP server agents call |
| `sidecar/src/browser/browserActionTools.ts` | Shared action shapes and batch answers |
| `sidecar/src/browser/browserUrl.ts` | URL normalization and agent-facing redaction |
| `sidecar/src/browser/browserPaths.ts` | Design-reference storage paths |
| `sidecar/src/browser/designPromptPacks.ts`, `designPromptDisplay.ts` | Design prompt packs and their transcript display |
| `sidecar/src/browser/types.ts` | Runtime, state, reference, and outcome types |
| `electron/nativeBrowser.cjs` | Composition: entries, binding, loads, restore-after-unmount |
| `electron/nativeBrowserView.cjs` | Guest wiring into entries: URL, history, console, load state |
| `electron/nativeBrowserPage.cjs` | Page-level operations on a bound guest |
| `electron/nativeBrowserRequests.cjs` | Sidecar request routing, wake, per-page ordering |
| `electron/browserGuests.cjs` | One-time tokens, guest claiming and binding |
| `electron/browserActions.cjs`, `browserKeys.cjs` | Trusted input and typing |
| `electron/browserReading.cjs`, `browserFrames.cjs` | Accessibility reads incl. cross-site frames |
| `electron/browserScreenshot.cjs`, `browserMasking.cjs` | Capture with in-main masking |
| `electron/browserWait.cjs` | Waits checked in main |
| `electron/browserText.cjs` | Markdown text reads |
| `electron/browserNavigation.cjs` | Navigation observation for action answers |
| `electron/browserCover.cjs` | Covered-ref refusal |
| `electron/browserDevice.cjs` | Touch device and scheme emulation |
| `electron/browserDiagnostics.cjs` | Console/URL redaction |
| `electron/browserDevTools.cjs` | Opt-in origin-scoped script evaluation |
| `electron/browserPreview.cjs` | Screencast for picture-in-picture |
| `electron/browserPageScript.cjs`, `nativeBrowserPreload.cjs` | Isolated-world page bridge and the design overlay |
| `electron/nativeBrowserCredentials.cjs` | Opt-in saved-login capture and fill |
| `electron/nativeBrowserEmulation.cjs` | One-debugger-operation-at-a-time and scheme |
| `electron/nativeBrowserUrls.cjs` | URL policy (rejects host-app URLs, validates) |
| `electron/nativeBrowserShortcuts.cjs` | App chord interception from pages |
| `src/lib/browserHost.ts` | Root-mounted pages, wake, unload timers |
| `src/components/browser/BrowserHost.tsx` | Host component laying pages over pane slots |
| `src/lib/nativeBrowser.ts` | Renderer types for page, design, and preview events |
| `src/components/computer-use/ComputerUsePictureInPicture.tsx` | Live preview window incl. Codex computer use |
