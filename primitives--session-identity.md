# Session identity

Active contributors: Anas, Nik, Evi

## Purpose

Four identifiers anchor every session operation in DROIDEX. Getting them wrong is the classic source of bugs here: a stale result applied to a replacement session, a child keyed by a provider id that the provider later recycles, or a top-level navigation entry created for what is really a child. The contract is stated in `AGENTS.md` and enforced by convention across the codebase.

## The identifiers

| Identifier | Stability | Scope | Defined in |
| --- | --- | --- | --- |
| `appSessionId` | Stable for the chat's lifetime, including restarts and provider replacement | Top-level session; the renderer and history key | `sidecar/src/SessionRegistry.ts` |
| `parentAppSessionId` | Same as `appSessionId` | Owning top-level identity for a child | `sidecar/src/ChildSessions.ts` |
| `childSessionId` | Stable logical identity within its parent | One child of one parent; the pair `parentAppSessionId + childSessionId` is the child key | `sidecar/src/ChildSessionsTypes.ts`, `sidecar/src/protocol.ts` |
| `providerSessionId` | Replaceable; changes when a runtime is recreated or resumed | Backend session only (Droid session id, Claude session id, Codex thread id) | provider adapters under `sidecar/src/providers/` |

Rules that follow from the table:

- `providerSessionId` is never a renderer key and never stored as a child identity. Adapters own it; everything above the adapter seam uses the app identities.
- Children never enter `SessionRegistry` or `sessions.list`; the left navigation contains parent sessions only. Child summaries are projected onto their parent.
- Provider aliases (a provider session id resolving to an app session) live in the registry and in history, so provider-file reconciliation can map external transcripts back to their app sessions.
- Tombstones for delete/archive live only in renderer storage, so retained chats stay hidden regardless of what the history catalog later omits.

## Races: capture, revalidate, invalidate

Work that can race session closure, replacement, or shutdown follows one pattern, repeated across the session core:

1. **Capture** the stable identity and the relevant generation (turn counter, runtime generation, compaction generation, configuration generation) before starting the work.
2. **Revalidate** after every `await`, before applying a result: is this still the same session, the same runtime, the same turn?
3. **Invalidate** stale work before awaiting external cleanup, so a late reply cannot resurrect it.
4. Make settlement and cleanup **idempotent**, and release owned timers, subscriptions, queues, waiters, and provisional resources.

Concrete examples: child automatic compaction settlements validate the captured parent, runtime, turn, and configuration generations before publishing (`sidecar/src/SessionCompaction.ts`); a model-preference relaunch counts Stops and discarding closes so a Stop can take back a prompt that was accepted but not yet turned (`sidecar/src/SessionLifecycle.ts`); the renderer's transcript runtime publishes revision records so an older history page cannot overwrite a newer live suffix (`src/lib/transcriptStoreMemory.ts`).

## Where identities are minted and resolved

```mermaid
graph LR
    Renderer -- "session.create / child target" --> Bridge
    Bridge -- dispatch --> SessionManager
    SessionManager --> Registry[SessionRegistry]
    SessionManager --> Children[ChildSessions]
    Registry -- "appSessionId + provider alias" --> History[History persistence]
    Children -- "parentAppSessionId + childSessionId" --> History
    Adapters[Provider adapters] -- "providerSessionId (replaceable)" --> Registry
```

- `session.create` carries an explicit autonomy snapshot and fails fast without one; identity plus settings are decided at creation, not inferred later.
- Resume maps a stored `appSessionId` to a fresh provider session; the provider id changes, the app identity does not.
- `SessionAdoption` (`sidecar/src/sessionAdoption.ts`) resurrects sessions recorded in `live-runtime-v2.json` after a sidecar restart, keyed by app identity.

## Entry points for modification

Anything that adds a cross-process command or a background operation: decide up front which identity it targets, capture generations alongside it, and revalidate before applying results. If you find yourself keying a map by `providerSessionId` above the adapter seam, stop; that is the bug the contract exists to prevent.

See also [Agents and missions](features--agents-and-missions) for child semantics, and [Sidecar session core](systems--sidecar-session-core) for the modules that enforce this contract.
