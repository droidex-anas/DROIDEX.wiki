# Bridge protocol

Active contributors: Anas, anasibnanwar, Evi

## Purpose

The bridge is the only channel between the renderer and the sidecar. The renderer never calls the Factory Droid SDK directly; every command goes over an authenticated localhost WebSocket and every piece of sidecar state arrives as an ordered event on the same socket. The protocol's job is to make that stream lossless and resumable: process generations and sequence numbers order every event, bounded batches keep streaming cheap, a same-generation replay buffer covers reconnects, and a compact snapshot covers everything the buffer cannot. The shared contract lives in `sidecar/src/protocol.ts`, with a mirror at `src/types/bridge.ts` that must be kept in sync; the full command and event catalog is tabulated separately in [../../api/bridge-commands-and-events.md](api--bridge-commands-and-events).

## How it works

```mermaid
flowchart TB
  subgraph Sidecar
    SM[SessionManager and modules] -->|"ServerEvent"| B[BridgeEventBatcher]
    B -->|"assigns seq, collapses replaceable telemetry"| RB[BridgeReplayBuffer]
    B -->|"one serialized batch"| WS[BridgeServer WebSocket fan-out]
  end
  subgraph Renderer
    C[src/lib/bridge.ts client] -->|"commands + pageId + resume cursor"| WS
    WS -->|"ServerEventBatch"| V[bridgeWireValidation]
    V -->|"one batch = one ordered store transition"| S[App store]
  end
  RB -.->|"same-generation replay after reconnect"| WS
  WS -->|"new generation or gap: bridge.snapshot"| C
  WS -->|"invalid resume cursor: bridge.reset"| C
```

### Ordering: generations and sequence numbers

`BridgeEventBatcher` (`sidecar/src/bridgeEventBatcher.ts`) is the single outbound boundary. It assigns each event a monotonically increasing sequence number within the current process generation and groups ordinary events into short bounded batches (16 ms window, 32 ms under backpressure, ceilings of 512 pending events / 512 KiB). Only replaceable session/context telemetry may collapse, and never across a non-replaceable event; sequence gaps inside a batch are intentional, left where a collapsed event used to sit. A fixed `IMMEDIATE_EVENT_TYPES` set — approvals, questions, sidebar requests, errors, lifecycle boundaries, history and search responses, turn settlement — bypasses the window and flushes at once. Each event is serialized exactly once at enqueue; byte accounting, batch assembly, and replay all reuse that snapshot.

### Batching before the bridge

Streaming token deltas are coalesced one layer earlier. `sidecar/src/streamingDeltaCoalescer.ts` buffers consecutive deltas per source (a primary session or one child agent — a shared buffer would be flushed by every sibling exactly when the machine is busiest), concatenating text/thinking runs and collapsing tool-call partials per `toolUseId`. Its merge mirrors the renderer's delta merging in `src/lib/transcriptIngest.ts`; the two must change together or live rendering and replay drift.

### The server

`sidecar/src/bridgeServer.ts` owns the authenticated WebSocket fan-out on `127.0.0.1` and the token-gated HTTP routes: canvas image import, canvas and design-system source export (per-process token), the authenticated profile usage snapshot, `/health`, and `GET /perf/metrics?token=<BRIDGE_TOKEN>` for the hot-path snapshot from `sidecar/src/telemetry/hotPathMetrics.ts`. Client socket buffers are policed with a soft 512 KiB pressure signal and a hard 8 MiB ceiling; commands sent before a reconnecting client is caught up are bounded by count and size. Commands are validated by `sidecar/src/bridgeCommandValidation.ts` before dispatch, and each carries the sending page's `pageId` so per-page owners (canvas watches, child-history subscriptions) can release state when the socket goes away.

### Reconnect and resume

`src/lib/bridge.ts` applies one wire batch as one ordered store transition and tracks the last processed generation and sequence. On reconnect it sends `bridgeProtocol: 9`, its stable `pageId`, and `resumeGeneration`/`resumeSeq` as query params. `BridgeReplayBuffer` (`sidecar/src/bridgeReplayBuffer.ts`) retains up to 4,096 batches / 32 MiB in contiguous sequence order; a same-generation reconnect replays exactly the batches after the client's cursor. A new process generation or a gap past the retained window delivers a compact `bridge.snapshot` (live sessions, runtime state, the authoritative agent-process map) instead of a hard resync; `bridge.reset` is reserved for an invalid resume cursor. Invalid batch envelopes or ordering force a fresh cursor; within an otherwise valid batch, invalid events are dropped with payload-free warnings while valid events still apply and the cursor advances through the whole batch. Clients on another protocol version are rejected outright — there is no compatibility path. Wire-level validation on the renderer side lives in `src/lib/bridgeWireValidation.ts`.

### Page identity and voice

Each renderer page sends a stable page ID across socket reconnects. Voice sessions owned by a disconnected page stop after a ten-second reclaim window (`sidecar/src/voiceConnectionOwners.ts`); a reload mints a new ID because its WebRTC peer is gone.

## Integration points

- Every session, child, canvas, usage, MCP, automation, and browser behavior in [sidecar-session-core/index.md](sidecar-session-core/index.md) reaches the renderer only through this transport.
- Electron supervises sidecar health and restarts; the renderer's reconnect/resume path is what makes a restart survivable. See [electron-host.md](systems--electron-host).
- The Remote web client's peer sessions open bridge sockets with the same `bridgeProtocol`, `pageId`, and resume params (`sidecar/src/remote/peerSession.ts`) — see [remote-stack.md](systems--remote-stack).
- Adding a command or event means updating `sidecar/src/protocol.ts` and `src/types/bridge.ts` in the same change, plus the catalog in [../../api/bridge-commands-and-events.md](api--bridge-commands-and-events).

## Key source files

| File | Responsibility |
| --- | --- |
| `sidecar/src/protocol.ts` | Shared command/event types and `BRIDGE_PROTOCOL_VERSION`; mirrored at `src/types/bridge.ts` |
| `sidecar/src/bridgeServer.ts` | WebSocket fan-out, token-gated HTTP routes (`/perf/metrics`, `/health`), client buffer limits, page-gone notification |
| `sidecar/src/bridgeEventBatcher.ts` | Sequence assignment, bounded batching, collapse rules, immediate-flush set |
| `sidecar/src/bridgeReplayBuffer.ts` | Contiguous same-generation replay window with byte and batch ceilings |
| `sidecar/src/bridgeCommandValidation.ts` | Structural validation of inbound client commands |
| `sidecar/src/streamingDeltaCoalescer.ts` | Per-source coalescing of provider stream deltas before batching |
| `src/lib/bridge.ts` | Renderer client: connect, ordered batch application, snapshot/reset handling, resume cursor and page ID |
| `src/lib/bridgeWireValidation.ts` | Renderer-side wire validation of batches and events |
| `sidecar/src/telemetry/hotPathMetrics.ts` | Stage histograms and transport gauges served on `/perf/metrics` |
