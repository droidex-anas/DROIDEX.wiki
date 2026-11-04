# Remote stack

Active contributors: Anas

## Purpose

Remote lets a paired browser run the same DROIDEX renderer as the Electron window, over an end-to-end-encrypted tunnel to the laptop, with no cloud agent runtime: agents, files, authenticator verification, and device trust stay on the laptop. The stack has five pieces: the remote host bundle (`sidecar/src/remote/`, shipped as `sidecar/dist/remoteHost.mjs`), the shared crypto/tunnel package (`packages/remote/src/`), the Cloudflare relay (`relay/`), the web client (`remote-web/`), and the Electron seams (`electron/remoteAccess.cjs`, `electron/remoteDesktop.cjs`). This page covers the architecture; pairing, revocation, push, and the Settings flow are user-facing and live in [../../features/remote.md](features--remote).

## How it works

```mermaid
flowchart TB
  subgraph Laptop
    E[Electron main] -->|"identity in OS keychain, keep-awake"| RH[Remote host\nsidecar/src/remote/host.ts]
    RH -->|"bridge sockets, terminals, desktop calls"| PS[PeerSession per browser]
    PS -->|"as the window does"| SB[Local sidecar bridge]
    RH --> RD[electron/remoteDesktop.cjs → desktopApi.cjs]
  end
  subgraph Browser
    W[remote-web client] -->|"installs window.droidex from remoteDesktopApi"| R[Renderer src/App]
  end
  RH <-->|"outbound WSS, encrypted frames"| REL
  W <-->|"outbound WSS"| REL[Cloudflare Worker relay\none Durable Object per handle]
```

### Relay (`relay/`)

The Worker assigns one Durable Object per lowercase handle. It forwards encrypted application frames directly and never records their content; durable storage holds only the public handle owner key, the opt-in signed public profile, and short-lived claim challenges. Claiming uses a one-use 60-second challenge and an owner-signed `claimProof(handle, challenge)`; only the existing owner can repeat a claim, and there is deliberately no password reset or ownership transfer. Every valid handle gets the same `relay-ready` socket greeting (no username existence lookup); the laptop authenticates as host with a signed `hostProof` within 30 seconds. Forwarded frames carry `deliveryId`s acknowledged by `received` receipts; the host authorizes a browser with `authorize-peer` only after device authentication, unapproved connections expire after two minutes, and host disconnect closes all browsers so reconnects always establish fresh channel keys. Bounds: 64 KiB per frame (46 KB plaintext), per-socket rate and outstanding-frame limits, at most 33 sockets per room, and per-IP edge rate limits.

### Crypto

Application payloads begin with a signed host ECDH handshake pinned to the laptop fingerprint from the pairing URL fragment — the fragment is never sent to the relay. P-256 ECDH with transcript-bound HKDF-SHA256 derives separate AES-256-GCM direction keys per connection; strict counters reject reflection, reordering, and replay. A device signs the fresh channel challenge with its non-extractable browser key (persisted in IndexedDB). TOTP verification, trust expiry, laptop approval, revocation, and command authorization belong exclusively to the laptop; the relay sees only routing IDs, roles, limits, and receipt counts.

### Remote host (`sidecar/src/remote/`)

`host.ts` is the orchestrator: it loads persisted state (`hostState.ts`, with identity import and URL validation), connects outbound through `relayConnection.ts`, and manages peers — up to 8 authorized, 8 pending authentications, and 16 not-yet-authorized waiting sockets. `authentication.ts` owns authenticator setup and device verification; `push.ts` sends generic-text Web Push directly from the laptop with local VAPID keys; `profilePublication.ts` publishes, updates, and revokes the owner-signed public profile aggregate against the relay's mutation-proof protocol. Each authorized browser gets a `PeerSession` (`peerSession.ts`) that owns exactly three things: bridge sockets it opens to the local sidecar with the same `bridgeProtocol`, `pageId`, and resume params the window uses (at most 4, pausing when 8 MiB awaits the relay), terminal ports (16), and desktop API calls (64 in flight). Closing the session releases all of them.

### Web client and Electron seams

`remote-web/` pairs the browser, installs `window.droidex` from its `remoteDesktopApi.ts` (standing in for the Electron preload), then imports the ordinary `src/App`. Inside the encrypted channel, `packages/remote/src/tunnel.ts` chunks and compresses messages. Desktop calls reach Electron's own handlers through `electron/remoteDesktop.cjs`, which binds the method table in `electron/desktopApi.cjs` to a per-browser sender; `REMOTE_DESKTOP_METHODS` in `packages/remote/src/application.ts` is the allowlist, and methods that drive the laptop's own window — native dialogs and browser panes, updates, relaunch, Remote pairing — are excluded. `electron/remoteAccess.cjs` owns the opt-in host lifecycle, keychain-encrypted identity/TOTP/device state, and the keep-awake lease. The renderer side of the Settings surface lives in `src/features/remote/`. The client also serves public profiles: the viewer fetches the signed bundle from the relay, verifies the owner signature, and never contacts the laptop. Shared storage keys (`renderer-storage-read`, `shared-storage-write`) keep projects and settings one list across the window and every browser.

## Integration points

- A trusted browser speaks the same bridge protocol as the window; see [bridge-protocol.md](systems--bridge-protocol) for generations, sequence numbers, and resume.
- Public profiles and the authenticated Remote snapshot are bounded aggregates from the usage ledger (see [usage-ledger.md](systems--usage-ledger)).
- The host's bridge sockets land on the sidecar's session core exactly like the window's (see [sidecar-session-core/index.md](sidecar-session-core/index.md)); the laptop window must be open because the browser starts from the window's stored projects and settings.
- Electron owns host supervision and the single-instance lock (see [electron-host.md](systems--electron-host)).
- Renderer transport differences stop at the `window.droidex` boundary (see [renderer/index.md](renderer/index.md)).

## Key source files

| File | Responsibility |
| --- | --- |
| `sidecar/src/remote/host.ts` | Remote host orchestrator: peers, authentications, budgets, state changes |
| `sidecar/src/remote/hostState.ts` | Persisted host settings, identity import, URL validation |
| `sidecar/src/remote/peerSession.ts` | Per-browser bridge sockets, terminals, desktop calls |
| `sidecar/src/remote/push.ts` | Owner-side Web Push with local VAPID keys |
| `sidecar/src/remote/relayConnection.ts` | Outbound relay WebSocket and raw-frame helpers |
| `sidecar/src/remote/authentication.ts` | Authenticator setup and device code verification |
| `sidecar/src/remote/profilePublication.ts` | Owner-signed public profile publish/update/revoke |
| `packages/remote/src/` | Shared crypto: ECDH handshakes, HKDF, AES-GCM channels, tunnel, method allowlist |
| `relay/` | Cloudflare Worker and Durable Objects: claim, greeting, forwarding, bounds |
| `remote-web/` | Web client: pairing, `remoteDesktopApi` preload stand-in, public profiles |
| `electron/remoteAccess.cjs` | Host lifecycle, keychain state, keep-awake lease |
| `electron/remoteDesktop.cjs` | Per-browser binding of the desktop API method table |
| `src/features/remote/` | Renderer Settings surface for Remote |
