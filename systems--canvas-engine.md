# Canvas engine

Active contributors: Anas

## Purpose

The canvas engine is the sidecar subsystem behind Design mode. In Design mode, Droid, Claude Code, and Codex work as design engineers: they create named, interactive frames on a board, write each frame as React/TSX source against a selected design system, and get a compiled live preview back in the same tool call. The repository stays read-only context unless the user asks for repository changes; generated UI lives on the canvas.

The engine owns everything canonical about a canvas: durable manifests, immutable source revisions, and owned image assets; the seven-tool `droidex-canvas` MCP server that agents call; turn leases that limit which canvas and frames an agent may change; the esbuild/Tailwind compiler; and versioned design-system kits. The renderer (`src/features/canvas/`) only projects that state. The Electron host (`electron/canvasPreview*.cjs`) hosts the sandboxed preview guests.

The product contract is `docs/superpowers/specs/2026-10-05-droidex-canvas-design.md`. Source comments cite it as "spec §N" (for example, §6 for the sandbox, §7 for persistence, and §10 for design systems). The cross-process summary is in `docs/architecture.md` under "Canvas storage and bridge" and "Canvas agent tools". For where the sidecar sits in the app as a whole, see [the architecture overview](overview--architecture).

## Directory layout

All engine code is under `sidecar/src/canvas/`: about 80 production modules (roughly 16,000 lines), with tests beside them as `*.test.ts`.

| Area | Modules |
| --- | --- |
| Workspace and storage | `sidecar/src/canvas/CanvasWorkspace.ts`, `sidecar/src/canvas/CanvasFrameCreation.ts`, `sidecar/src/canvas/CanvasFrameEdits.ts`, `sidecar/src/canvas/canvasFrames.ts`, `sidecar/src/canvas/canvasManifest.ts`, `sidecar/src/canvas/canvasFiles.ts`, `sidecar/src/canvas/canvasHeads.ts`, `sidecar/src/canvas/canvasCommits.ts`, `sidecar/src/canvas/canvasRevisionHistory.ts`, `sidecar/src/canvas/canvasRevisionMetadata.ts`, `sidecar/src/canvas/canvasAttachments.ts`, `sidecar/src/canvas/canvasSettings.ts`, `sidecar/src/canvas/canvasRemoval.ts`, `sidecar/src/canvas/canvasReceipts.ts`, `sidecar/src/canvas/canvasWriterLease.ts` |
| Builds | `sidecar/src/canvas/CanvasBuilds.ts`, `sidecar/src/canvas/canvasBuildCache.ts`, `sidecar/src/canvas/canvasBuildStates.ts`, `sidecar/src/canvas/canvasBuildHost.ts`, `sidecar/src/canvas/canvasBuildFailures.ts`, `sidecar/src/canvas/canvasCompilerProcesses.ts`, `sidecar/src/canvas/canvasCompilerExit.ts`, `sidecar/src/canvas/canvasDiagnostics.ts` |
| Compiler (forked process) | `sidecar/src/canvas/compiler.ts`, `sidecar/src/canvas/compilerWorker.ts`, `sidecar/src/canvas/compilerWorkerLoader.mjs`, `sidecar/src/canvas/canvasRuntime.ts`, `sidecar/src/canvas/designBundle.ts`, `sidecar/src/canvas/designStylesheet.ts`, `sidecar/src/canvas/designEntry.ts`, `sidecar/src/canvas/sourceElements.ts`, `sidecar/src/canvas/sourceElementEdits.ts`, `sidecar/src/canvas/sourceInstrumentationMap.ts`, `sidecar/src/canvas/styleEdits.ts`, `sidecar/src/canvas/unboundNames.ts` |
| Agent interface | `sidecar/src/canvas/canvasMcpServer.ts`, `sidecar/src/canvas/canvasMcpTransport.ts`, `sidecar/src/canvas/canvasMcpValidation.ts`, `sidecar/src/canvas/canvasMcpNames.ts`, `sidecar/src/canvas/canvasTurnContext.ts`, `sidecar/src/canvas/canvasLeases.ts`, `sidecar/src/canvas/canvasScopes.ts`, `sidecar/src/canvas/canvasAgentReport.ts`, `sidecar/src/canvas/canvasPreviewReports.ts`, `sidecar/src/canvas/canvasCaptures.ts`, `sidecar/src/canvas/canvasToolPresentation.ts`, `sidecar/src/canvas/canvasToolBindings.ts`, `sidecar/src/canvas/designSessionGuidance.ts`, `sidecar/src/canvas/canvasFramesPrompt.ts` |
| Annotations | `sidecar/src/canvas/CanvasAnnotations.ts`, `sidecar/src/canvas/canvasAnnotationSchema.ts`, `sidecar/src/canvas/canvasAnnotationReport.ts` |
| Pane bridge | `sidecar/src/canvas/canvasBridge.ts`, `sidecar/src/canvas/canvasCommandSchema.ts`, `sidecar/src/canvas/canvasWatches.ts`, `sidecar/src/canvas/canvasChangeFeed.ts`, `sidecar/src/canvas/canvasElementEdit.ts` |
| Design systems | `sidecar/src/canvas/designSystems.ts`, `sidecar/src/canvas/designSystemAdherence.ts`, `sidecar/src/canvas/designSystemBrief.ts`, `sidecar/src/canvas/designSystemCommands.ts`, `sidecar/src/canvas/designSystemExport.ts`, `sidecar/src/canvas/designSystemImport.ts`, `sidecar/src/canvas/designSystemSources.ts`, `sidecar/src/canvas/designSystemTokens.ts`, `sidecar/src/canvas/configLiterals.ts`, `sidecar/src/canvas/extractDesignSystem.ts`, `sidecar/src/canvas/applyDesignSystem.ts`, `sidecar/src/canvas/presets/` |
| Assets, library, export | `sidecar/src/canvas/canvasAssets.ts`, `sidecar/src/canvas/canvasFontAssets.ts`, `sidecar/src/canvas/canvasImageRoute.ts`, `sidecar/src/canvas/canvasCovers.ts`, `sidecar/src/canvas/canvasExport.ts`, `sidecar/src/canvas/canvasLibrary.ts`, `sidecar/src/canvas/canvasSeeds.ts`, `sidecar/src/canvas/canvasVariantPlacement.ts`, `sidecar/src/canvas/canvasSessionCreate.ts` |
| Wire contracts | `sidecar/src/canvas/protocol.ts`, `sidecar/src/canvas/schema.ts`, `sidecar/src/canvas/canvasError.ts` |

On disk, `canvasDir()` in `sidecar/src/droidexPaths.ts` resolves to `<profile>/canvases`. Each canvas has its own directory containing:

- an atomically replaced `manifest.json`;
- `revisions/<revisionId>/`, with `files/` and `revision.json`;
- a derived `builds/` cache.

Kits live under `<profile>/canvases/design-systems`, and saved library items under `<profile>/canvas-library/<itemId>/`.

## Key abstractions

| Abstraction | File | Role |
| --- | --- | --- |
| Workspace | `sidecar/src/canvas/CanvasWorkspace.ts` | The single durable owner of frames, source, attachments, and retries. It stages revisions before publishing the manifest and enqueues a build once a revision is durable. |
| Commit queue | `sidecar/src/canvas/canvasCommits.ts` | Admits every mutation so close can drain, runs one commit at a time per workspace, and publishes the change after the lock moves on. |
| Heads | `sidecar/src/canvas/canvasHeads.ts` | Tracks the current manifest per canvas, chat-to-canvas attachments, and damaged or outdated canvases. Makes a replacement durable before it is visible. |
| Manifest | `sidecar/src/canvas/canvasManifest.ts` | Zod schema for persisted canvas state. Treated as untrusted and revalidated on every load. Also holds the mutation ledger, tombstones, and projections to `CanvasFrame`/`CanvasSnapshot`. |
| Files | `sidecar/src/canvas/canvasFiles.ts` | The on-disk layout. Opens files with `O_NOFOLLOW`, writes through staging and atomic renames, and flushes directories. Takes an injectable `CanvasFileSystem` for fault tests. |
| Writer lease | `sidecar/src/canvas/canvasWriterLease.ts` | A SQLite `BEGIN IMMEDIATE` lease on the canvas root, so only one sidecar writes it. |
| Receipts | `sidecar/src/canvas/canvasReceipts.ts` | Answers a retried `mutationId` from the ledger instead of redoing the work. |
| Turn leases | `sidecar/src/canvas/canvasTurnContext.ts`, `sidecar/src/canvas/canvasScopes.ts`, `sidecar/src/canvas/canvasLeases.ts` | `CanvasTurns` mints a `scopeId` per turn from the prompt's pinned references and revokes it when the turn settles. `CanvasScopes` is the registry the workspace checks. |
| Build registry | `sidecar/src/canvas/CanvasBuilds.ts` | Two build slots shared by every canvas (`CANVAS_LIMITS.buildSlots`). A newer revision supersedes a queued or running job. Each slot owns its own compiler process, and each build has a 15 s deadline. |
| Build cache | `sidecar/src/canvas/canvasBuildCache.ts`, `sidecar/src/canvas/canvasBuildStates.ts` | A derived, rebuildable artifact store and in-memory per-design state with a generation counter that only increases. |
| Compiler client | `sidecar/src/canvas/compiler.ts` | `CompilerWorker` forks `sidecar/src/canvas/compilerWorker.ts` as a child process and correlates `compile`, `edit`, and `cancel` messages. |
| Compile pipeline | `sidecar/src/canvas/compilerWorker.ts` | `compileDesign`: entry check, JSX instrumentation, esbuild bundle, unbound-name check, adherence check, Tailwind stylesheet, then one inline HTML document. |
| MCP server | `sidecar/src/canvas/canvasMcpServer.ts`, `sidecar/src/canvas/canvasMcpTransport.ts` | `createCanvasMcpServer` defines `canvas_read`, `canvas_create`, `canvas_write`, `canvas_inspect`, `canvas_arrange`, `canvas_annotate`, and `canvas_theme`. They are served over a loopback Streamable HTTP listener. |
| Pane bridge | `sidecar/src/canvas/canvasBridge.ts` | `createCanvasCommandHandler` validates `canvas.*` commands from the renderer, mints user scopes, deduplicates request IDs, and forwards changes to pages watching the canvas. |
| Design system | `sidecar/src/canvas/designSystems.ts` | An immutable, versioned kit containing tokens, React primitives, guidance, and examples. Built-ins: Auto, DROIDEX, OpenAI-inspired, and Claude-inspired (`sidecar/src/canvas/presets/`). |

## How it works

### A turn from prompt to preview

```mermaid
sequenceDiagram
    participant U as User prompt
    participant L as SessionLifecycle.runTurn
    participant T as CanvasTurns
    participant M as droidex-canvas MCP
    participant W as CanvasWorkspace
    participant B as CanvasBuilds
    participant C as compilerWorker (forked)
    participant R as Renderer pane
    participant P as Preview guest (Electron)
    U->>L: prompt + pinned canvasContext
    L->>T: beginTurn() mints scopeId
    M->>T: canvas_read (no scopeId) -> active scope + design-system brief
    M->>W: canvas_create / canvas_write(scopeId, files)
    W->>W: stageRevision -> commits.publish -> heads.install
    W->>B: enqueue(canvasId, designId, revisionId)
    B->>C: compile(files, kit, adherence)
    C-->>B: html artifact + diagnostics + element map
    B->>W: commitBuild (gated on generation)
    W-->>R: CanvasChangeFeed -> canvas.change event
    R->>P: canvas.readArtifact -> load signed artifact in webview
    P-->>R: ready / runtime error report
    R-->>M: preview report (CanvasPreviewReports)
    M-->>U: canvas_write reply with build + render outcome
```

1. **Lease.** `SessionLifecycle.runTurn` (`sidecar/src/SessionLifecycle.ts`) calls `canvasTurns.beginTurn(appSessionId, prompt.canvasContext)`. The lease records the pinned designs, elements, images, and design-system ref. A prompt with no pinned references runs under Auto on the whole canvas. The agent's first call is `canvas_read` with no arguments, which returns that `scopeId`. Its reply also carries `designSystemBrief` (`sidecar/src/canvas/designSystemBrief.ts`) so the agent does not have to fetch the kit separately.
2. **Dispatch.** The `dispatch` helper in `sidecar/src/canvas/canvasMcpServer.ts` resolves the scope for the chat that owns this endpoint; no tool argument can name another chat. It rejects expired scopes, runs the handler, and returns JSON text, adding a PNG for screenshots. `validateCanvasTool` (`sidecar/src/canvas/canvasMcpValidation.ts`) parses raw arguments strictly and turns Zod failures into safe `invalid_input` or `invalid_source_path` errors.
3. **Write.** `CanvasWorkspace.write` checks the lease, looks for a recorded receipt, and checks `expectedRevisionId` (compare-and-swap). It then stages an immutable revision tree through `stageRevision` (`sidecar/src/canvas/canvasFrames.ts`). Inside `commits.publish` it re-reads the live head, applies the change to a clone, records the mutation and revision metadata, and installs the new head behind a gate that rechecks the lease. Only then does it call `builds.enqueue`. `CanvasFrameCreation` and `CanvasFrameEdits` follow the same queue and manifest for creates, arranges, renames, removals, and undo. A create under an unattached lease also creates the canvas and attaches the chat in the same commit.
4. **Build.** `CanvasBuilds` keeps one queued build per design and runs at most two at a time. `CompilerProcesses` forks a slot's compiler on the first build that needs it. The compiler is a forked process rather than a worker thread so that esbuild's service child gets reaped (see the header of `sidecar/src/canvas/compiler.ts`). `compileDesign` never executes the design's source. It works through these steps:
   - `designEntryDiagnostic` requires `main.tsx`;
   - `instrumentSource` tags each JSX element with `data-droidex-element` and builds the element map used for selection and direct edits;
   - `bundleDesign` runs esbuild over a virtual file tree with an import allowlist (`react`, `lucide-react`, `recharts`, `@droidex/design-system`);
   - `unboundNameDiagnostics` catches undeclared components;
   - `checkDesignSystemAdherence` applies the canvas's `off`/`guide`/`strict` rule;
   - `buildDesignStylesheet` produces Tailwind preflight and utilities plus the kit's CSS.

   esbuild, Tailwind, and React come from the staged runtime that `sidecar/src/canvas/canvasRuntime.ts` verifies.
5. **Publish.** The result is pinned to `{revisionId, generation}`. `commitBuild` publishes on the workspace queue only while the frame still wants that attempt, so stale builds never land. `lastWorkingRevisionId` records the fallback revision that the pane shows behind a failed build.
6. **Project.** `CanvasChangeFeed` notifies `sidecar/src/canvas/canvasBridge.ts`, which emits `canvas.change` only to pages that `CanvasWatches` says are watching that canvas. The renderer applies the change in sequence (`src/features/canvas/applyCanvasChange.ts`). `src/features/canvas/DesignPreview.tsx` then requests `canvas.readArtifact`; asset URLs are HMAC-signed by `signAssetUrls`.
7. **Report back.** `canvas_write` waits a bounded time for its build and then for a pane's render report. `settledFrame` and `renderedPreview` in `sidecar/src/canvas/canvasAgentReport.ts` do the waiting, with `BUILD_WAIT_MS` of the 15 s deadline plus 5 s. An agent that broke its design therefore sees the file and line in the same call. `canvas_inspect` with `kind: 'screenshot'` asks a watching page to capture the live guest (`sidecar/src/canvas/canvasCaptures.ts`).

### Concurrency and durability rules

- Every mutation carries a `mutationId`. A retry with the same fingerprint returns the original receipt; reusing the ID with different arguments is refused.
- Revisions are immutable. `switchRevision` only moves a frame's pointer, and `sidecar/src/canvas/canvasRevisionHistory.ts` pages through the commit index.
- Annotations have their own `annotationsVersion`, so a sketch never conflicts with a frame move. Agents may change only annotations their own chat drew (`sidecar/src/canvas/CanvasAnnotations.ts`).
- Build state is derived. On restart, `CanvasBuildCache.restoreStates` restores whatever outcomes the cache can prove. A frame whose artifact is missing becomes `pending` and rebuilds when a reader asks for it.
- Closing the last pane on a canvas cancels its builds only when no turn lease holds that canvas (`docs/architecture.md`).
- `CanvasCommandError` (`sidecar/src/canvas/canvasError.ts`) is the only error type storage throws. Its message names the recovery step and never includes a path, stack trace, or payload.

### Design systems

A kit is identified by `{id, version, mode}`, and a published version never changes, so saved designs keep compiling the way they were designed. User kits come from three sources:

- **Import:** a pasted DESIGN.md, CSS variables, or a Tailwind config (`sidecar/src/canvas/designSystemImport.ts`, `sidecar/src/canvas/designSystemSources.ts`, `sidecar/src/canvas/designSystemTokens.ts`). Config files are read as literals only (`sidecar/src/canvas/configLiterals.ts`), never executed.
- **Extraction** from a frame's source overrides (`sidecar/src/canvas/extractDesignSystem.ts`).
- **Saving** through `canvas_theme`.

`sidecar/src/canvas/applyDesignSystem.ts` re-pins a frame by performing an ordinary source write. Fonts are embedded by content ID (`sidecar/src/canvas/canvasFontAssets.ts`). The Manage design systems dialog uses `sidecar/src/canvas/designSystemCommands.ts`, which needs no canvas or scope.

## Integration points

- **Sidecar composition.** `sidecar/src/index.ts` constructs `CanvasScopes`, `CanvasTurns`, `CanvasBuilds`, `CanvasWorkspace.open(canvasDir(), ...)`, and `createCanvasCommandHandler`, then passes them to `SessionManager`.
- **Session lifecycle.** `SessionManager.startLocalMcpServers` (`sidecar/src/SessionManager.ts`) creates one canvas MCP server per chat. For Codex it is an in-app server; for the other harnesses it is a started resource. `shouldAutoApproveCanvasTool` (`sidecar/src/canvas/canvasMcpNames.ts`) is used in `sidecar/src/SessionInteractions.ts` so canvas tools never raise approval cards. `prepareSessionFirstTurn` (`sidecar/src/canvas/canvasSessionCreate.ts`) handles creating or attaching a canvas from `session.create`. See [sessions and chat](features--sessions-and-chat).
- **Provider guidance.** `DESIGN_SESSION_GUIDANCE` (`sidecar/src/canvas/designSessionGuidance.ts`) is appended as native instructions for `sessionPurpose: 'design'` in `sidecar/src/providers/droid/DroidProvider.ts`, `sidecar/src/providers/claude/claudeOptions.ts`, `sidecar/src/providers/codex/codexSession.ts`, and `sidecar/src/sessionCompactionExecution.ts`.
- **Transcript.** `CanvasToolPresentation` turns canvas tool calls into `CanvasActivity` rows in `sidecar/src/SessionEventFlow.ts`, `sidecar/src/sessionTranscript.ts`, and `sidecar/src/sessionSearch.ts`. `sidecar/src/canvas/canvasToolBindings.ts` keeps a per-chat JSONL under `<profile>/canvas-tool-bindings/` so replay can relink activity rows to frames.
- **HTTP routes.** `sidecar/src/bridgeServer.ts` mounts `serveCanvasImageImport`, `serveCanvasSourceExport`, and `serveDesignSystemExport` behind secrets that only Electron main holds.
- **Renderer.** `src/features/canvas/` (about 150 entries) projects sidecar state. `src/features/canvas/canvasClient.ts` is the single shared client. `src/features/canvas/protocol.ts` hand-mirrors `sidecar/src/canvas/protocol.ts`; `sidecar/src/canvas/schema.test.ts` stops compiling when they drift, and `src/features/canvas/wireValidation.ts` checks inbound events. The board is `src/features/canvas/CanvasBoard.tsx`. Live previews are `src/features/canvas/DesignPreview.tsx`, `src/features/canvas/previewRuntime.ts`, and `src/features/canvas/previewSlots.ts`, capped at four slots. Element edits, annotations, and the source drawer are `src/features/canvas/useElementEditor.ts`, `src/features/canvas/AnnotationLayer.tsx`, and `src/features/canvas/canvasSourceStore.ts`.
- **Electron preview hosting.** `electron/canvasPreview.cjs` is the trusted intermediate document. It holds the design in an `about:srcdoc` iframe with `sandbox="allow-scripts"`. `electron/canvasPreviewHosts.cjs` owns the guest registry, watchdogs, and compositor capture; `electron/canvasPreviewReporter.cjs` is the in-frame reporter; `electron/canvasPreviewAssets.cjs` serves images and fonts; `electron/canvasImageImport.cjs`, `electron/canvasImageSave.cjs`, and `electron/canvasSourceExport.cjs` handle image import, PNG save, and source export. See [the Electron host page](systems--electron-host).
- **Agent tool contract.** For the full argument and reply shapes of the seven tools, see [agent tools](api--agent-tools).

## Entry points for modification

- **Add or change an agent tool.** Edit `sidecar/src/canvas/canvasMcpServer.ts`. Add the name to `CANVAS_TOOL_NAMES` in `sidecar/src/canvas/canvasMcpNames.ts`, update the action and verb maps in `sidecar/src/canvas/canvasToolPresentation.ts` and `sidecar/src/canvas/canvasToolBindings.ts`, and update both guidance strings in `sidecar/src/canvas/designSessionGuidance.ts`. Mutations must go through a `CanvasWorkspace` method so they get lease checks, CAS, and receipts.
- **Add a pane command.** Add it to the `CanvasCommand` union in `sidecar/src/canvas/protocol.ts` and the Zod union in `sidecar/src/canvas/canvasCommandSchema.ts`. Handle it in `CanvasDispatch.answer` (`sidecar/src/canvas/canvasBridge.ts`), add it to `CHANGES_SUMMARIES` if it changes the canvas list, and mirror it in `src/features/canvas/protocol.ts`. Change all consumers in the same commit.
- **Change a manifest field.** Update `canvasManifestSchema` in `sidecar/src/canvas/canvasManifest.ts`. The manifest is validated strictly, and there is no migration path unless the user asks for one (see the compatibility policy in `AGENTS.md` at the repository root).
- **Change compilation.** Edit `compileDesign` in `sidecar/src/canvas/compilerWorker.ts`. Allowed imports are in `SUPPORTED_IMPORTS` in `sidecar/src/canvas/designBundle.ts` and must also be listed in `RUNTIME_SPECIFIERS` in `sidecar/src/canvas/canvasRuntime.ts` and staged by `tools/stage-canvas-runtime.mjs`. Product limits live in `CANVAS_LIMITS` in `sidecar/src/canvas/schema.ts`.
- **Change scheduling or deadlines.** Edit `sidecar/src/canvas/CanvasBuilds.ts`. Keep the `canPublish` predicate and the generation gate intact.
- **Add a direct-edit style property.** Edit `STYLE_PROPERTIES` in `sidecar/src/canvas/styleEdits.ts` together with `src/features/canvas/styleProperties.ts`; `sidecar/src/canvas/styleEdits.test.ts` fails when they drift.
- **Add a built-in kit.** Add a module under `sidecar/src/canvas/presets/` and register it in `BUILT_IN_DESIGN_SYSTEMS` in `sidecar/src/canvas/designSystems.ts`.
- **Tests.** Shared harnesses are in `sidecar/src/testing/`: `sidecar/src/testing/canvasMcpSupport.ts`, `sidecar/src/testing/canvasBridgeSupport.ts`, `sidecar/src/testing/canvasBuildSupport.ts`, and `sidecar/src/testing/canvasStorageSupport.ts`. They provide fake compilers, deadlines, and file systems.

## Key source files

| File | Why read it |
| --- | --- |
| `sidecar/src/canvas/CanvasWorkspace.ts` | The write, switch, and build-commit paths; shows the staging → publish → install → enqueue order |
| `sidecar/src/canvas/canvasMcpServer.ts` | All seven agent tools and the scope dispatch |
| `sidecar/src/canvas/CanvasBuilds.ts` | Slots, supersession, deadlines, and the publish predicate |
| `sidecar/src/canvas/compilerWorker.ts` | The compile pipeline end to end |
| `sidecar/src/canvas/designBundle.ts` | esbuild virtual tree, import allowlist, and sandboxing notes |
| `sidecar/src/canvas/canvasFiles.ts` | On-disk layout and link-refusing atomic writes |
| `sidecar/src/canvas/canvasManifest.ts` | Persisted schema, mutation ledger, and frame projection |
| `sidecar/src/canvas/canvasBridge.ts` | Renderer command boundary and change fan-out |
| `sidecar/src/canvas/designSystems.ts` | Kit schema, built-ins, versioned storage |
| `sidecar/src/canvas/protocol.ts`, `sidecar/src/canvas/schema.ts` | Wire DTOs and product limits |
| `src/features/canvas/DesignPreview.tsx` | Renderer side of one live preview |
| `electron/canvasPreview.cjs` | Sandboxed preview intermediate and guest registry |
| `docs/superpowers/specs/2026-10-05-droidex-canvas-design.md` | The specification behind the "spec §N" references |
