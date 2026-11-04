# Remote

Active contributors: Anas

Remote opens the full DROIDEX app in a browser on another computer, tablet, or
phone, while agents, keys, history, and files stay on your laptop. The browser
loads a static web client; a Cloudflare Worker relay forwards encrypted
messages. No account, VPN, or inbound laptop port is required. The authoritative
source is `docs/remote.md`;
see also [usage-and-profile](features--usage-and-profile) for the public profile this
same machinery enables, and the [remote stack](systems--remote-stack) page
for architecture.

## What it does

After pairing, a browser shows the same app as the laptop window: projects,
chats, settings, and theme. You can start and steer agents at any autonomy,
answer permission requests, review diffs, use Git and GitHub, and open
terminals — everything runs on the laptop. A trusted browser has the same
control as the laptop window, so approve only browsers you own and keep trust
durations short on shared machines. A few features that drive the laptop's own
screen stay there: native browser panes, Design live previews, native file
dialogs, app updates and relaunch, and Remote pairing settings.

The relay sees only ciphertext and traffic metadata. Desktop keys, the
authenticator, and trusted devices are encrypted with the OS keychain in
`remote-access.bin` under the Electron profile. The laptop must stay on, awake,
and running DROIDEX with its window open; **Keep laptop awake** prevents
application suspension while Remote is enabled.

## Setup flow

1. Open **Settings → Remote** (or the Remote card in the sidebar) and choose
   **Get started** — renderer UI in
   `src/components/RemoteSettings.tsx`
   and `RemoteOnboarding.tsx`.
2. **Claim a username**: enter your name and a public username. The official
   client and relay are preconfigured; self-hosted addresses go under
   **Self-host Remote**.
3. **Link an authenticator**: scan the QR with an authenticator app and enter
   its current code. The laptop claims the username before showing the QR, and
   the QR is generated locally — neither the authenticator secret nor the
   identity pin goes to any QR service.
4. **Pair a device**: scan the pairing code or open the pairing link on the
   other device, enter a fresh authenticator code, then choose **Approve** in
   the laptop card. The pairing link's fragment pins the laptop identity, so a
   username alone cannot pair a new browser.
5. **Choose a trust expiry**: 1 day, 7 days, 30 days, or **Ask every time**
   (current connection only). Existing devices keep the expiry they were
   approved with.

Revocation is immediate: **Revoke** removes a device at once, **Disconnect**
drops an ask-every-time browser, and turning Remote off disconnects phones
immediately. **Reset pairing** disables Remote, revokes all devices, and
replaces the authenticator while preserving the laptop identity that owns the
username. There is no account recovery for a lost laptop key. Five incorrect
authenticator codes lock new pairing for fifteen minutes; trusted browsers
still unlock. Browser signing keys are non-extractable and stored in
IndexedDB — if browser storage is cleared, scan and approve again. All pairing
logic runs in the sidecar's remote host:
`sidecar/src/remote/authentication.ts`
and `host.ts`, with the renderer's launch card and journey in
`src/features/remote/`.

## iPhone and Web Push approvals

On iPhone, add the web client to the home screen, pair a trusted device, then
choose **Enable approval notifications**. Web Push carries a generic notice
only; the app reconnects to the laptop before displaying any details. Push
services belong to the browser platform and do not execute agents or store app
history. When the laptop goes offline, paired browsers say so and reconnect by
themselves; the laptop checks its relay connection every 30 seconds and
reconnects after sleep. Push delivery lives in
`sidecar/src/remote/push.ts`.

## The public profile

The same username and relay also enable an opt-in public profile: **Share →
Copy link** publishes a signed aggregate snapshot (chosen name, username,
aggregate activity, model/harness names — never prompts, paths, session IDs,
costs, or keys) at `https://droidex.vercel.app/public/yourname`. The laptop
signs it with the username-owner key; the relay stores it so the link works
while the laptop is offline; the web client verifies the signature before
rendering. Publishing, updating, and revoking are explicit owner-signed actions.
Details on [usage-and-profile](features--usage-and-profile).

## Self-hosting

Deploy the relay (`relay/README.md`)
and the static client
(`remote-web/README.md`)
under origins you control: set the relay's `WEB_ORIGIN` to the exact client
origin, the client's `VITE_REMOTE_RELAY_URL` to the relay's WSS origin, and
enter both in the desktop's self-host fields. Secure the hosting account with
2FA — compromised web-host JavaScript can read the browser view, which is the
main reason self-hosting exists.

## Relay bounds and protocol, briefly

The relay assigns one Durable Object per handle; both laptop and browser
connect outbound, and it forwards encrypted frames without recording content.
Claiming a handle is an atomic signed proof; application payloads start with a
signed ECDH handshake pinned to the laptop's key from the pairing URL
fragment, deriving separate AES-256-GCM direction keys with strict counters
against replay. Frames are capped at 64 KiB, with per-socket receipt windows,
per-IP connection and profile-read rate limits, a 16-socket shared pool for
unidentified peers, and no offline queue or ciphertext persistence. TOTP
verification, trust expiry, approval, and revocation belong exclusively to the
laptop. The full protocol and bound tables are in
`relay/README.md`.
