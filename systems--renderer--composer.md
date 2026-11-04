# Composer

Active contributors: Anas, anasibnanwar, Evi

## Purpose

The composer is the prompt input at the bottom of every conversation: text editing with live markdown, attachments, `/` commands and `@` mentions, queued prompts, and the per-chat controls for model, effort, autonomy, fast mode, and context window. Its state machine lives in one large component, `src/components/PromptInput.tsx` (~2,900 lines, the largest component in the repo), with 51 satellite modules in `src/components/composer/` that own individual concerns. The autonomy semantics it drives are described in [Autonomy and modes](primitives--autonomy-and-modes); the wire commands it sends are in [Bridge protocol](systems--bridge-protocol).

## Key abstractions

| Abstraction | File | Role |
| --- | --- | --- |
| Composer component | `src/components/PromptInput.tsx` | Draft state, send/steer/interrupt paths, child targets, design and canvas intents, attachment wiring. |
| Composer dock | `src/components/composer/ComposerDock.tsx`, `ComposerFrame.tsx`, `ComposerTab.tsx`, `CompactComposer.tsx` | Layout and placement of the input surface, including the compact variant. |
| Editor | `src/components/composer/ComposerEditor.tsx`, `composerEditorSync.ts`, `ComposerHeight.tsx` | The textarea/contentEditable surface, caret sync for menus, auto-height. |
| Live markdown | `src/components/composer/liveMarkdown.ts`, `liveMarkdownDecorations.ts`, `liveMarkdownTable.ts`, `liveMarkdownTheme.ts` | In-editor markdown preview decorations while typing. |
| Menus | `src/components/composer/menuItems.ts`, `AddMenu.tsx`, `SelectionMenu.tsx`, `src/lib/composerMenuRanking.ts` | `/` command, `@` file, and catalog rows; trigger detection at the caret; ranked candidates. |
| Attachments | `src/components/composer/ImageChip.tsx`, `FileChip.tsx`, `CanvasImageChip.tsx`, `CropOverlay.tsx`, `ImageViewerModal.tsx`, `src/hooks/useImageAttachments.ts`, `useFileAttachments.ts` | Image and file chips, paste/drop, canvas image references, crop. |
| Mentions | `src/lib/promptMentions.ts`, `src/lib/composePrompt.ts` | Distinguishes a real attachment path from prose like a sign-off; composes the final prompt text with mentions. |
| Prompt queue | `src/lib/promptQueue.ts`, `src/components/composer/QueuedPrompts.tsx`, `useQueuedPromptDelivery.ts`, `queuedPromptPreview.ts` | Prompts typed while a turn runs; serialized delivery with one guard; previews restore chips on edit. |
| Model picker | `src/components/useModelPicker.ts` | Store-facing half of the picker: catalog, effective model/effort per scope (chat, draft agent, exact child), update paths. |
| Effort and fast mode | `src/lib/reasoningEffort.ts`, `src/hooks/useFastMode.ts`, `src/lib/fastMode.ts` | Reasoning-effort options per model; fast-mode toggle and its blocked reasons. |
| Context window | `src/hooks/useContextWindow.ts`, `src/lib/contextWindow.ts` | Claude 200k/1M choice; a change waits for the turn and reopens the runtime. |
| Draft selections | `src/components/composer/DraftSelections.tsx`, `useDraftSelections.ts`, `useDraftEditing.ts` | Editing a previously sent prompt as a new draft. |
| Usage | `src/components/composer/UsagePanel.tsx`, `UsageTabs.tsx`, `UsageLimitTab.tsx`, `useActiveUsageLimit.ts` | Token/cost readouts above the input. |
| Plan steps | `src/components/composer/PlanSteps.tsx` | Spec-plan step chips when drafting a plan prompt. |
| Reasoning panel | `src/components/composer/ReasoningChip.tsx`, `ReasoningPanel.tsx` | Effort display and quick adjustment. |
| Transcript side | `src/components/composer/composerTranscript.ts`, `PendingPromptPreview.tsx` | How the composer reads pending state and previews from the transcript. |

## How it works

```mermaid
flowchart TD
  Editor[ComposerEditor<br/>live markdown decorations] --> Trigger[menuItems.ts<br/>slash/at trigger at caret]
  Trigger --> Menu[ranked command / file / catalog rows]
  Menu -->|row runs| Draft[draft state in PromptInput.tsx]
  Paste[drop / paste] --> Attach[useImageAttachments / useFileAttachments]
  Attach --> Chips[ImageChip / FileChip / CanvasImageChip]
  Draft --> Queue[promptQueue.ts<br/>queued while a turn runs]
  Queue -->|serialized by delivery guard| Send[sendToSession / sendToChild]
  Controls[model picker · effort · autonomy · fast mode · context window] --> SettingsCmd[session.updateSettings]
  Send --> Bridge[bridge commands]
  SettingsCmd --> Bridge
```

**Draft and menus.** `src/components/composer/menuItems.ts` detects a `/` or `@` token the caret is inside and ranks candidates (app commands, harness catalog rows, files) with `src/lib/composerMenuRanking.ts`. Running a row replaces the token in the draft. `@` mentions are classified by `src/lib/promptMentions.ts`: a token with a path separator or a file extension is an attachment; `@anas` as a sign-off stays prose. `src/lib/composePrompt.ts` assembles the final text with catalog mentions sent as rows beside it rather than inside the text.

**Attachments.** Files and images come from pickers, drag-drop, and paste (`src/hooks/useComposerFileDrop.ts`, `useImageAttachments.ts`, `useFileAttachments.ts`), render as chips, and can be cropped (`CropOverlay.tsx`) or inspected (`ImageViewerModal.tsx`). Canvas frames pin to a request when queued so late canvas changes do not rewrite what was sent.

**Prompt queue and Send now.** Prompts typed while a turn runs enter the queue (`src/lib/promptQueue.ts`). Each queued prompt captures its skills, files, mentions, canvas context, and design references as they were when queued. Delivery is serialized by a single guard (`createPromptQueueDeliveryGuard`): deliveries coalesce, a failure is rethrown after the drain, and Send now bypasses the queue. Editing a queued prompt restores its chips from the recorded row keys. Queued prompts survive a Stop only if not yet accepted; see [Sessions and lifecycle](systems--sidecar-session-core--sessions-and-lifecycle) for the sidecar's Stop semantics.

**Model, effort, and mode controls.** `src/components/useModelPicker.ts` is the store-facing half of the picker: it reads the active harness's catalog and the effective model/effort for its scope — chat session, draft agent config, or exact child target — and dispatches the right update path. Presentation stays with the popover. Model and effort change together through one `requestId`-tracked command, so the composer shows the choice immediately and only the matching settlement (`session.model_update_applied` / `_failed`) resolves it. Fast mode (`src/hooks/useFastMode.ts`) is a per-chat shortcut with visible blocked reasons; the Claude context-window choice (`src/hooks/useContextWindow.ts`) waits for the active turn and relaunches the runtime with the new preference, with the accepted-but-unstarted prompt list owned by the relaunch. The autonomy selector drafts a per-session override from the app default; it resets when the create target changes, and a Mission blocks a lower draft behind an explicit raise.

## Integration points

- **Store**: the composer subscribes narrowly through `useStoreSelector` and dispatches into the root reducer in `src/hooks/useStore.tsx` (drafts, queue, per-session settings drafts).
- **Bridge**: sends, steers, interrupts, and settings updates leave through `src/lib/commands.ts` helpers over `src/lib/bridge.ts`.
- **Transcript**: pending state and previews come from the transcript runtime (see [Transcript runtime](systems--renderer--transcript-runtime)) via `src/components/composer/composerTranscript.ts`; `PendingPromptPreview.tsx` renders accepted-but-unstarted prompts.
- **Design system**: chips, menus, and panels build on `src/components/ui/` primitives and tokens from `src/lib/themeTokens.ts`.

## Entry points for modification

- **New `/` command or menu row kind**: extend `MenuItem` in `src/components/composer/menuItems.ts` and its rendering in the composer menu; keep ranking in `src/lib/composerMenuRanking.ts`.
- **New attachment kind**: follow `ImageChip`/`FileChip` — one chip component, one reference-capture hook, and a mention path in `src/lib/promptMentions.ts` / `src/lib/composePrompt.ts`.
- **New per-chat setting control**: read it through `src/components/useModelPicker.ts` or a sibling hook, dispatch the settings command with a `requestId`, and show the pending choice immediately.
- **Queue behavior**: the delivery contract lives in `src/lib/promptQueue.ts`; anything that must survive a relaunch (context-window change) follows the relaunch-owned list described in `docs/architecture.md` under "Autonomy".

## Key source files

| File | What it owns |
| --- | --- |
| `src/components/PromptInput.tsx` | Composer state machine and send paths |
| `src/components/composer/menuItems.ts` | Trigger detection and menu rows |
| `src/lib/promptMentions.ts`, `src/lib/composePrompt.ts` | Mention classification and prompt composition |
| `src/lib/promptQueue.ts` | Queue types and serialized delivery guard |
| `src/components/useModelPicker.ts` | Model/effort state and update paths |
| `src/hooks/useFastMode.ts`, `src/hooks/useContextWindow.ts` | Fast mode and context-window controls |
| `src/components/composer/QueuedPrompts.tsx` | Queue presentation and editing |
| `src/components/composer/ComposerEditor.tsx` | Editing surface and caret sync |

Back to [Renderer](systems--renderer).
