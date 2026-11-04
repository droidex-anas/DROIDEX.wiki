# Voice

Active contributors: Anas

## Purpose

Voice mode lets you talk to the agent. You speak; the words become a turn on the chat like any typed prompt, and the assistant's reply is spoken back while its transcript rows appear in the chat. The conversation follows the chat it belongs to, not the window: it keeps running while you read another chat, and shows itself as a small bar until you come back.

## How it works

### Where voice exists

Only Codex implements a realtime voice thread, so `src/features/voice/voiceAvailability.ts` offers the voice control on Codex chats and hides it elsewhere rather than showing a control that cannot connect.

### One conversation, several surfaces

`src/features/voice/useVoice.ts` owns one voice conversation and where it is shown. The view is `off`, `full` (the whole window), `dock` (over the composer of the chat it belongs to), or `mini` (a bar out of the way while another chat is on screen). The view follows the conversation: it opens docked over the chat's composer, and it closes itself when the conversation ends for any reason, including failure. Reading another chat changes nothing — placement reads `mini` until the owning chat is back on screen. Changing the voice mid-conversation reconnects: the surface stays and the new voice takes over.

`src/features/voice/VoiceProvider.tsx` mounts the surfaces lazily — the mini bar, the full `VoiceSurface`, and `VoiceCall` load with the first conversation rather than in every window's first bundle, and a chunk that fails to load ends that conversation instead of the window. The provider exposes `VoiceControls` (view, working, owning chat) to composers deliberately without the transcript, which changes with every spoken word and would put voice on the app's hot path.

### The call and the transcript

`src/features/voice/useVoiceSession.ts` owns one negotiation attempt. The renderer negotiates WebRTC directly with the provider's realtime service: the microphone goes out over the peer connection and the reply plays through a local audio sink — only the handshake travels through the sidecar, so a spoken request lands on the chat's model as an ordinary turn. Everything an attempt creates (peer connection, audio element, offer state) is torn down on stop, failure, handoff to another chat, or unmount. ICE gathering is given three seconds; an answer twenty.

Live lines live in `src/features/voice/voiceSessions.ts`: a per-chat reducer keyed by `appSessionId` holding status (idle, connecting, live, closed), the pending SDP answer (named by attempt so only its own negotiation takes it), voice list, and the ephemeral transcript, capped at its last 200 lines. `src/features/voice/useVoiceTranscript.ts` paces that feed to surfaces: more words on a line still being spoken are batched at 100 ms, while line opens, finishes, and clears show immediately. `src/features/voice/useMicStream.ts` supplies the microphone; `src/features/voice/voiceStatus.ts` turns the state into the one line every surface shows ("Listening…", "Speaking…", "Working…", "Muted", or the harness's own failure words), each claimed only while true.

### The sidecar's role

`sidecar/src/providers/SessionVoice.ts` handles `voice.start`, `voice.stop`, and `voice.voices` commands: it reopens a chat that idle retirement released, re-checking after every await that the user still wants the conversation, and forwards the provider's handshake and transcript events to the renderer. Finished utterances go through `SessionTimeline` as spoken chat rows, and the provider's transcript files retain the speaker, a spoken mark, and any corrected text under one stable row id, so a spoken exchange survives reload and paging like any other row. A spoken request then runs as an ordinary turn — the chat's own live state is what "working" means.

### Ownership and reconnects

`sidecar/src/voiceConnectionOwners.ts` ties a call to the renderer page that started it, not to a socket. A disconnected page can reclaim its call after a transport reconnect within a ten-second window; a reloaded page gets a new page ID because its WebRTC peer is gone, and the orphaned call is stopped. Only the newest start on a chat can take a call; older starts were replaced. A voice stop that misses its deadline retires the runtime.

### Autonomy

Voice stays live across autonomy downgrades: Codex keeps turn permissions until the turn ends, but a conversation in progress is never interrupted by a containment change — the next prompt starts at the new level.

## Key source files

| File | Role |
| --- | --- |
| `src/features/voice/useVoice.ts` | One conversation, its placement, view lifecycle |
| `src/features/voice/useVoiceSession.ts` | WebRTC negotiation attempt, mic and reply streams |
| `src/features/voice/voiceSessions.ts` | Per-chat ephemeral state reducer |
| `src/features/voice/VoiceProvider.tsx` | Lazy surfaces and composer controls |
| `sidecar/src/providers/SessionVoice.ts` | Command handling, provider events, spoken chat rows |
| `sidecar/src/voiceConnectionOwners.ts` | Page-owned calls and the ten-second reclaim |

## Integration points

- Spoken utterances become ordinary turns on the chat's session ([sessions-and-chat.md](features--sessions-and-chat)); `working` reads the chat's live state, not a voice-specific flag.
- The handshake crosses the sidecar bridge; the audio never does (see [../systems/sidecar-session-core/index.md](systems--sidecar-session-core)).
- Autonomy behavior on downgrades follows the Codex adapter rules in [../systems/provider-adapters.md](systems--provider-adapters).
