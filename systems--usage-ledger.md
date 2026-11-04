# Usage ledger

Active contributors: Anas

## Purpose

The usage ledger records token metadata and the set of DROIDEX-owned sessions in one profile-scoped SQLite database, `usage.sqlite` inside the DROIDEX profile directory. Harness logs remain the evidence; the ledger is the canonical normalized history behind the desktop Profile view, Remote snapshots, and opt-in public profiles. Prompt text, responses, tool arguments, workspace paths, API keys, and raw log records never cross the aggregate profile API. `docs/usage.md` is the authority for these rules; this page maps them to code. For the user-facing Profile and public-profile behavior, see [../../features/usage-and-profile.md](features--usage-and-profile).

A dedicated worker thread owns the database, so parsing, directory reconciliation, SQLite writes, rollup rebuilds, and profile queries never block the sidecar event loop, the renderer, or the Remote host. The renderer never reads a harness log or sends usage counters back; it reads only bounded aggregates through the authenticated local endpoint.

## How it works

### Ingestion (`sidecar/src/usage/`)

- **Claude Code and Codex JSONL** (`UsageIngest.ts`, `parsers.ts`) are read from the last committed newline. Each cursor stores the canonical path, file identity, size, mtime, and a SHA-512 guard over up to 64 bytes before the offset, so tail rewrites, rotation, and same-size replacement are detected without retaining prompt bytes. Claude dedupes on message ID plus request ID and retains the largest streamed usage snapshot; Codex uses per-request usage or consecutive cumulative differences and skips the dense inherited history burst at the start of a fork while keeping its counter baseline (`ClaudeUsageUpdates.ts` handles in-place finalization updates).
- **Factory Droid** (`DroidSettingsFile.ts`, `DroidSettingsIngest.ts`, `DroidSettingsDirectory.ts`) reads mutable `~/.factory/sessions/**/*.settings.json` metadata, using each file's `tokenUsage` (never `inclusiveTokenUsage`, so parent sessions do not count child usage twice). Cumulative counters are diffed into monotonic deltas; a decrease starts a new generation. Directory discovery streams resumable lexicographic filename pages with a depth-first cursor; watchers are capped at 1,024 with a rotating bounded sweep so no directory is missed.
- **OpenCode** (`OpenCodeIngest.ts`) reads its own SQLite database read-only in `query_only` mode with a row-ID high-water mark, bounded pages, a per-table cursor, and a bounded set of unfinished row IDs revisited as OpenCode completes rows in place.
- **Discovery and wake-up** (`UsageDiscovery.ts`): watchers wake incremental ingest; every source also reconciles each minute, so dropped filesystem events lose nothing. Normalized events and their next cursor commit in one transaction; a crash rolls back both, and per-harness dedupe keys in `usage_event` make rereads idempotent.

### Storage and pricing

`UsageSchema.ts` defines schema v4: `usage_event` (append-only, identity-immutable; only a richer Claude snapshot may update counts), `usage_session` / `usage_session_model`, the rebuildable `usage_daily` aggregate, and the append-only ID-only `droidex_session` table for the profile headline session count, seeded from canonical history and recorded idempotently on create/resume. Unsupported schemas fail with backup/remove/restart instructions — no automatic migration or deletion of a user's ledger. `UsagePricing.ts` applies versioned, dated official Anthropic/OpenAI list prices (cache reads, 5-minute/1-hour writes, service tiers, context thresholds); unknown or custom model IDs stay unpriced rather than matched to a similar model, and provider-reported cost takes precedence over estimates.

### Worker and snapshots

`UsageWorkerClient.ts` plus `usageWorker.ts` and `UsageWorkerProtocol.ts` run the whole pipeline off-thread; each adapter keeps independent indexing state so a failed source poisons nothing. `UsageSnapshot.ts` builds the bounded aggregate snapshots (32 harnesses, 256 models, 366 days, 256 KiB on the authenticated response) with per-breakdown completeness flags. `UsageValidation.ts` guards payloads at the boundary, `types.ts` holds the shared shapes, and `profileRoute.ts` serves the authenticated snapshot from `bridgeServer.ts`'s HTTP surface.

### Renderer and Electron

`src/features/usage/` (`usagePace.ts`, `usageCopy.ts`, `useProviderUsage.ts`) renders pace and copy from snapshot data; the renderer does not publish partial totals as a finished profile.

Distinct from all of this: **anonymous install analytics**. `electron/usageAnalytics.cjs` and `src/lib/usageAnalytics.ts` report only that a packaged app was opened and that an installation UUID (random, minted at first launch) was first seen, plus a fixed allowlist of build facts, through Datadog RUM and Sentry. That telemetry shares nothing with the ledger — no prompts, no paths, no usage totals — and is opt-out from Settings.

## Integration points

- The authenticated profile snapshot is served over the bridge server's HTTP surface by `sidecar/src/usage/profileRoute.ts` (see [bridge-protocol.md](systems--bridge-protocol)).
- `droidex_session` seeding reads the canonical history index; session creation and resume append after the history row is durable (see [history-persistence.md](systems--history-persistence) and [sidecar-session-core/index.md](sidecar-session-core/index.md)).
- Public profile publication signs a strictly allowlisted aggregate and pushes it to the relay's Durable Object from the remote host (see [remote-stack.md](systems--remote-stack)).
- A paired Remote browser reads the same authenticated aggregate snapshots over the encrypted tunnel.

## Key source files

| File | Responsibility |
| --- | --- |
| `sidecar/src/usage/UsageIngest.ts` | Incremental JSONL ingestion for Claude Code and Codex |
| `sidecar/src/usage/UsageDatabase.ts` | SQLite access to `usage.sqlite` |
| `sidecar/src/usage/UsageSchema.ts` | Schema v4 tables and migration policy |
| `sidecar/src/usage/UsagePricing.ts` | Versioned, dated model price tables and estimates |
| `sidecar/src/usage/UsageSnapshot.ts` | Bounded aggregate snapshots with completeness flags |
| `sidecar/src/usage/UsageValidation.ts` | Snapshot and payload validation |
| `sidecar/src/usage/UsageWorkerClient.ts` + `usageWorker.ts` + `UsageWorkerProtocol.ts` | Dedicated worker thread and its protocol |
| `sidecar/src/usage/parsers.ts` | Harness-specific record parsers and dedupe keys |
| `sidecar/src/usage/DroidSettingsFile.ts` / `DroidSettingsIngest.ts` / `DroidSettingsDirectory.ts` | Droid settings metadata ingestion and directory discovery |
| `sidecar/src/usage/OpenCodeIngest.ts` | Read-only OpenCode database ingestion |
| `sidecar/src/usage/ClaudeUsageUpdates.ts` | In-place Claude usage finalization updates |
| `sidecar/src/usage/UsageDiscovery.ts` | Watchers, wake-ups, periodic reconciliation |
| `sidecar/src/usage/profileRoute.ts` | Authenticated HTTP snapshot route |
| `sidecar/src/usage/types.ts` | Shared usage types |
| `src/features/usage/` | Profile rendering: pace, copy, provider usage hook |
| `electron/usageAnalytics.cjs` / `src/lib/usageAnalytics.ts` | Anonymous install analytics (Sentry/Datadog) — separate from the ledger |
| `docs/usage.md` | Normative ledger and privacy documentation |
