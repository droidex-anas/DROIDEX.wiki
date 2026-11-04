# Autonomy and modes

Active contributors: Anas

## Purpose

Autonomy is how much the agent may do without asking. DROIDEX has one canonical scale shared verbatim by the renderer, the bridge protocol, and the sidecar; each provider maps it onto its own native controls. Modes are a separate axis: how the user interacts, not how much freedom the agent has.

## The autonomy scale

| Level | Product name | Meaning |
| --- | --- | --- |
| `off` | Supervised | Ask before acting |
| `low` | Auto-accept edits | Accept verified workspace file changes, ask for commands |
| `medium` | Auto | Accept commands and file changes that pass provider checks |
| `high` | Full access | Provider-native maximum; still subject to provider safety checks |

Facts that trip up new code:

- Every `session.create` carries an explicit autonomy snapshot; the sidecar fails fast when it is missing instead of falling back to provider defaults (`sidecar/src/SessionCreateAdmission.ts`).
- The application default (Supervised on first run) is persisted by the renderer and edited in Settings; the composer drafts a per-session override that resets when the create target changes.
- Starting a Mission requires `high`; the composer blocks a lower draft behind an explicit choice to raise it, and autonomy is never elevated silently.
- Live changes go through `session.updateSettings` with a `requestId`; only the latest request settles the indicator, and a settlement landing after close or provider replacement is discarded.
- Downgrades revoke local callback and shared MCP permissions before native acknowledgement and stay at the safer level if the write fails. Escalations grant access only after native acceptance.
- Child sessions report their confirmed effective autonomy only while their runtime is live; it is read from the provider init result, never persisted, never inherited.
- Permission semantics revision 1 upgraded pre-parity stored state once (Claude low/medium → off, Codex low/medium → medium); stored levels carry revision markers so reconciliation cannot restore old meanings.

## Provider mappings

| Level | Droid | Claude Code | Codex |
| --- | --- | --- | --- |
| `off` | native Off | `default` | `untrusted` / `readOnly` |
| `low` | native Off (callback accepts only edit/create/patch batches) | `acceptEdits` | `untrusted` / `workspaceWrite` |
| `medium` | native Medium | `auto` (probed at session start; falls back to `default`) | `onRequest` / `workspaceWrite` |
| `high` | native High | `bypassPermissions` | `never` / `dangerFullAccess` |

Mapping lives in `sidecar/src/providers/sessionAutonomy.ts` and the adapters under `sidecar/src/providers/`. Notable details from `docs/architecture.md`:

- Droid maps `off` and `low` to native Off; the low callback reads current autonomy and accepts only batches consisting entirely of edit/create/patch requests. Medium and high retain native safety checks.
- Claude applies `setPermissionMode` to the live query; its tool callback also reads current autonomy while the control request is in flight, and automatic callback grants recheck the effective level after awaiting.
- Codex approval requests read current autonomy mid-turn; workspace checks exclude `.git`, `.codex`, `.agents`, outside paths, symlink escapes, and wider root grants. Downgrades below a running turn's effective containment level stop that turn when its policy bypasses callbacks; voice stays live on a downgrade.
- Codex's runtime cannot prove which settings bound a realtime voice handoff, so the adapter retains the highest autonomy that could have bound a handoff and interrupts turns when the effective policy would exceed the user's latest choice.

## Modes

`auto`, `spec`, and `agi` are interaction modes, independent of autonomy. `spec` produces a plan for approval before execution (see the spec components in `src/components/Spec*.tsx` and the Spec-to-Auto transition in `sidecar/src/SessionInteractions.ts`). `agi` selects Mission Control behavior, which is a separate layer over ordinary sessions (see [Agents and missions](features--agents-and-missions)).

`fastMode` and `contextWindowTokens` are per-chat preferences, also independent of autonomy and effort: fast mode asks Claude Code and Codex for priority routing (`app_sessions.fast_mode`), and the context window selects Claude's 200k or 1M token window (`app_sessions.context_window_tokens`). Both live on the summary row in the same statement as the rest of the session summary.

## Entry points for modification

Autonomy code paths are spread across `sidecar/src/providers/sessionAutonomy.ts`, the adapters, `sidecar/src/SessionModelSettings.ts` (combined autonomy + model updates), and the renderer composer (`src/components/AutonomySelector.tsx`, `src/lib/autonomy.ts`). When changing semantics, update the renderer labels, the bridge contract, and all three adapters in the same commit; the levels are shared verbatim by design.

See also [Session identity](primitives--session-identity) for the request-settlement rules these updates follow, and [Patterns and conventions](how-to-contribute--patterns-and-conventions) for why there is exactly one canonical scale.
