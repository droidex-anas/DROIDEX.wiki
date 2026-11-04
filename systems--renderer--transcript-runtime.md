# Transcript runtime

Active contributors: Anas, anasibnanwar, Evi

## Purpose

The transcript runtime turns a continuous stream of bridge events into a virtualized chat feed that stays responsive across histories of tens of thousands of events. It does this with three cooperating ideas: an immutable chunked store with mutation provenance, an incremental feed projector that rebuilds only what changed, and a virtual list that preserves the reader's anchor under appends, prepends, and windowing. The authoritative long-form description is the "Renderer transcript runtime" section of `docs/architecture.md`; this page explains how the code implements it. For the wire that feeds it, see [Bridge protocol](systems--bridge-protocol); for the sidecar's persistence side, [Sidecar session core](systems--sidecar-session-core).

## Key abstractions

| Abstraction | File | Role |
| --- | --- | --- |
| Chunked store | `src/lib/transcriptStoreMemory.ts` | Per-`appSessionId` transcripts as immutable 128-event chunks; array-compatible reads, mutation rejected. |
| Ingestion | `src/lib/transcriptIngestion.ts` | Applies bridge events: interleaved deltas update their original item, snapshots replace item text, duplicates are dropped without advancing the revision. |
| Mutation lineage | `src/lib/transcriptMutation.ts` | Revision records: prior revision, prior length, first changed index; exact older-page inserts publish prepend provenance, anything uncertain publishes a reset. |
| Windowing | `src/lib/transcriptWindow.ts` | Cost/event budgets: `VIEWPORT_TRANSCRIPT_POLICY` (32 MB / 3,200 events high-water), `INACTIVE_TRANSCRIPT_POLICY` (8 MB / 800), `EMERGENCY_TRANSCRIPT_POLICY` (256 MB last resort). |
| History paging | `src/lib/transcriptHistory.ts` | Loads older history pages from the sidecar and reconciles them with the live suffix. |
| Feed builder | `src/components/chatFeedTurns.ts` | Canonical full builder: groups transcript events into `FeedItem` turns (user bubble, messages, tool cards, child cards). |
| Feed projector | `src/components/chatFeedProjector.ts` | Incremental projection: a proven append rebuilds only the earliest affected turn; prepends reuse the suffix; everything else falls back to the full builder. |
| Prepend projector | `src/components/chatFeedPrependProjector.ts` | Older-page insertion that keeps existing suffix chunks and row identities. |
| Text-tail projection | `src/components/chatFeedTextTail.ts` | Live-token path: reconciles only the streaming tail's text. |
| Feed extras | `src/components/chatFeedArtifacts.ts`, `src/components/chatFeedClean.ts` | Artifact/chip extraction and clean-feed options. |
| Virtual list rows | `src/components/messageFeedRows.tsx` | Row rendering, memoized per settled chunk; synchronous height reads only for new/changed rows. |
| List state | `src/components/messageFeedState.ts` | Find/anchor indexes, final-response key stability across appends. |
| Chat view | `src/components/ChatView.tsx` | Derives the visible primary or child transcript and applies the projector. |
| Message feed | `src/components/MessageFeed.tsx` | Windowed mount of feed items. |
| Streaming markdown | `src/lib/streamingMarkdown.ts` | Block-scanning markdown renderer for in-flight text (open fences, list continuation) that avoids re-parsing the whole reply per token. |

## How it works

```mermaid
flowchart TD
  Events[Bridge event batches] --> Ingest[transcriptIngestion.ts]
  Ingest -->|no change| Drop[duplicate: revision unchanged]
  Ingest --> Store[transcriptStoreMemory.ts<br/>immutable 128-event chunks]
  Store -->|revision + firstChangedIndex| Projector[chatFeedProjector.ts]
  Projector -->|append| Tail[rebuild earliest affected turn<br/>+ text tail]
  Projector -->|prepend| Prepend[chatFeedPrependProjector.ts<br/>reuse suffix chunks]
  Projector -->|reset / option change| Full[chatFeedTurns.ts full builder]
  Tail --> Feed[MessageFeed.tsx<br/>memoized chunks]
  Prepend --> Feed
  Full --> Feed
  Feed --> Rows[messageFeedRows.tsx<br/>ResizeObserver heights]
  Rows --> Anchor[messageFeedState.ts<br/>scroll anchor preserved]
  Store -.->|high-water| Window[transcriptWindow.ts<br/>release older events]
```

**Store.** Each session's transcript lives in `src/lib/transcriptStoreMemory.ts` as immutable chunks of 128 events. Streaming replaces only the bounded live chunk; settled chunks are shared across store revisions, history slices, feed projection, and inactive-session caching. The store publishes a mutation record per write — prior revision, prior length, and the first changed index — so downstream stages can tell "append after N" from "history replaced" without diffing.

**Ingestion and windowing.** `src/lib/transcriptIngestion.ts` owns identity: native text and thinking deltas carry their item ID, so interleaved deltas update the original message rather than appending fragments, and snapshots replace that item's text. Duplicate events do not advance the revision. The runtime keeps persistent indexes (event IDs, text-item positions, first user pointer, latest child activity per source) so these checks do not scan retained history. `src/lib/transcriptWindow.ts` bounds memory: normal viewport release keeps 3,200 events hot after a turn settles; switching away drops to the inactive budget; the 256 MB emergency policy exists only to survive a pathological turn without an OOM, and the complete transcript stays authoritative on disk for rehydration.

**Projection.** `ChatView` derives the visible primary or child transcript and hands it to `src/components/chatFeedProjector.ts`. A proven append rebuilds only the earliest affected user turn — expanding backward when tool-call/result correlation crosses the boundary — and reconciles the streaming text through the tail path. Reset, a missed revision, a selection change, or a feed-option change falls back to the canonical full builder in `src/components/chatFeedTurns.ts`. Settled feed chunks retain reference identity, so `src/components/MessageFeed.tsx` can memoize them: a live token re-renders current rows, not every historical row element. The projector keeps at most two inactive feed projections, and only while the session is under 1,600 events and below the inactive cost budget.

**Virtual list.** `src/components/messageFeedRows.tsx` and `src/components/messageFeedState.ts` maintain find/anchor lookup incrementally from the projection's changed suffix; resets and prepends rebuild the indexes. Heights come from synchronous reads of new DOM rows only, with ResizeObservers for later intrinsic changes and width-settle remeasures that keep offscreen sizes. Scroll snapshots restore by stable tail row identity, so history prepends and warm conversation switches preserve where the reader was.

**Streaming markdown.** `src/lib/streamingMarkdown.ts` renders in-flight text with a line-scanning block model (`src/lib/markdownBlockScan.ts`) that knows about open code fences and list continuation, so a half-streamed fence does not flash as prose.

## Integration points

- **Bridge batches**: ordered event batches from `src/lib/bridge.ts`; every non-transcript action in a batch acts as an ordering barrier.
- **Child navigation**: child or sibling output that is invisible to the selected conversation advances provenance without replacing the visible feed; see "Renderer child navigation" in `docs/architecture.md` and [Session identity](primitives--session-identity).
- **History**: `src/lib/transcriptHistory.ts` and the reload snapshot (newest 40 non-transient events before the byte budget) come from the sidecar's timeline; the reader's 5 MB window budget bounds lazy page expansion.
- **Perf gates**: `src/lib/rendererPerf.ts` marks each projection; the replay harness (`npm run perf:replay -- --scenario streaming|long-history|session-switch`) is how changes here are validated.

## Entry points for modification

- **New transcript event kind**: handle it in `src/lib/transcriptIngestion.ts` first, then its feed grouping in `src/components/chatFeedTurns.ts`; the incremental projector picks up turn-level changes through the mutation lineage automatically.
- **Feed item presentation**: start in `src/components/chatFeedTurns.ts` and the row components in `src/components/messageFeedRows.tsx`; preserve reference identity for settled chunks or memoization breaks.
- **Memory budgets**: the three policies in `src/lib/transcriptWindow.ts` are the only knobs; changing them requires a replay-harness comparison against `origin/main`.
- **Scroll behavior**: anchoring lives in `src/components/messageFeedState.ts` and `src/hooks/conversationViewportAnchor.ts`; any change must keep prepend and resize anchors stable.

## Key source files

| File | What it owns |
| --- | --- |
| `src/lib/transcriptStoreMemory.ts` | Chunked store, revision records, window release |
| `src/lib/transcriptIngestion.ts` | Event identity, delta/snapshot reconciliation |
| `src/lib/transcriptMutation.ts` | Mutation lineage types |
| `src/lib/transcriptWindow.ts` | Cost/event budget policies |
| `src/lib/transcriptHistory.ts` | Older-history paging and reconciliation |
| `src/components/chatFeedProjector.ts` | Incremental projection and warm cache |
| `src/components/chatFeedPrependProjector.ts` | Prepend projection with suffix reuse |
| `src/components/chatFeedTurns.ts` | Canonical grouped-feed builder |
| `src/components/MessageFeed.tsx` | Virtualized, chunk-memoized list |
| `src/components/messageFeedRows.tsx`, `src/components/messageFeedState.ts` | Rows, heights, anchors |
| `src/lib/streamingMarkdown.ts` | Streaming-safe markdown rendering |
| `src/components/ChatView.tsx` | Visible-transcript derivation and wiring |

Back to [Renderer](systems--renderer).
