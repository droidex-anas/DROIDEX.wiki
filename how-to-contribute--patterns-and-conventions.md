# Patterns and conventions

`AGENTS.md` is the authoritative engineering guide; this page summarizes the patterns that recur across the codebase so the rest of this wiki can reference them without repeating them.

## One owner per concern

Each module owns one concern and exposes it plainly. In the sidecar session core this is explicit: `SessionRegistry` owns top-level sessions, `ChildSessions` owns parent-child membership, `SessionLifecycle` owns create/resume/send/interrupt, `SessionTimeline` owns history listing and restore, `SessionCompaction` owns compaction policy, `SessionInteractions` owns permission and question correlation, `SessionEventFlow` owns stream normalization. `SessionManager` (`sidecar/src/SessionManager.ts`) is the composition root that routes between them. When you add behavior, find its owner; if there is none, decide whether the behavior justifies one instead of parking it in the coordinator.

Mutable state gets one authoritative home and everything else derives from it. The renderer keeps canonical transcripts once per `appSessionId` in the store (`src/lib/transcriptStoreMemory.ts`) and derives feeds and panels from them.

## Session identity and races

The identity contract from `AGENTS.md`:

- `appSessionId` is the stable top-level identity; `parentAppSessionId + childSessionId` identifies a child; `providerSessionId` is replaceable and never a UI key.
- For work that can race closure, replacement, or shutdown: capture the stable identity and generation before starting, revalidate after every `await` before applying results, invalidate stale work before awaiting external cleanup, and make settlement and cleanup idempotent.
- Stale results must never mutate a replacement session. Turn counters, runtime generations, and configuration generations exist to make "is this still the session I started with?" a cheap check.

## Provider neutrality at the boundary

Presentation components stay provider-neutral. Provider-specific types and behavior are translated at the bridge boundary in the sidecar (`sidecar/src/normalize.ts`, `sidecar/src/providers/`) and at the adapter seams, not in React components. Meaningful provider differences are preserved rather than papered over: for example, Claude serializes multi-select question answers into its keyed answer map while Codex keeps arrays, and only Droid maps autonomy `off`/`low` to native Off.

Cross-process protocol definitions and all their consumers change in the same commit (`sidecar/src/protocol.ts`, `src/lib/bridge.ts`, `src/lib/bridgeWireValidation.ts`).

## Failures and types

- Represent valid states directly with discriminated unions; avoid optional-field combinations that permit contradictory states.
- Validate untrusted data once at real boundaries (IPC, bridge wire, provider responses, persisted state), then trust the contract.
- Never silence a missing invariant with `any`, a non-null assertion, or a fabricated default. Handle failures that can actually happen; distinguish expected cancellation from failure; never swallow errors silently.
- Catch where recovery or context belongs; otherwise let the responsible handler receive the error.

## React and UI

- Derive presentation values during render or through selectors; effects are for external synchronization, with complete cleanup.
- Large lists mount only what is visible; the transcript runtime's chunked store and bounded projections exist so streaming does not rebuild history.
- Build UI from the primitives in `src/components/ui/` (`Button`, `Badge`, `Field`/`Input`, `Row`, `Menu`, `Popover`, `Tooltip`, `Toaster`). Design tokens only: no raw hex, no arbitrary values, no Tailwind palette colors. `src/lib/themeTokens.ts`, `tailwind.config.js`, and `src/index.css` hold the token values; `npm run quality:design-tokens` enforces the baseline in `tools/design-token-baseline.json`, and the baseline only goes down.
- The design spec is `docs/design-system/` (`rules.md`, `engineering.md`, `feel.md`).

## Size and cleanliness

- Production files stay under 500 lines; test files under 800 (excluding blanks and comments). Leaf UI files usually sit at 50-250 lines, feature modules at 150-400.
- Delete what you supersede: no dead exports, unused props, commented-out code, or stale comments. No forwarding-only wrappers, context bags, or catch-all `utils` files.
- Leave touched code cleaner, but stay inside the task's blast radius; unrelated cleanup is a separate change.
- Comments are sparse, short, and explain why. Prefer a clearer name over a comment.

## Compatibility policy

One canonical current implementation. No legacy readers, migration paths, aliases, dual commands, fallback fields, or shims unless the user explicitly asks for old-contract support. Approved temporary paths need a stated supported case and a removal condition. Adapters for currently supported providers and recovery from real current failures are not compatibility debt.

## Commit conventions

Conventional Commits (`feat`, `fix`, `perf`, `refactor`, `docs`, `test`, `style`, `build`, `chore`) with a plain message and a DCO `Signed-off-by` trailer on every commit; CI checks both. Plain commit messages, no generated trailers. Keep commits focused and buildable.

## Related pages

- [Testing](how-to-contribute--testing) for the test landscape and rules.
- [Tooling](how-to-contribute--tooling) for lint, quality gates, and the perf harness.
- [Session identity](primitives--session-identity) and [Autonomy and modes](primitives--autonomy-and-modes) for the two contracts that span every subsystem.
