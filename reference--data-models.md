# Data models

Active contributors: Anas

DROIDEX persists session history, search, usage, automations, canvases, and a live-runtime journal under the profile's history directory (default `~/.factory/droidex`, see [Configuration](reference--configuration)). Every schema below is read from the source; change a schema and its parser in the same commit. For the write path, see `../systems/history-persistence.md`.

## `session-index.sqlite`

Written by the statements in `sidecar/src/historyWriteStatements.ts`; migrated in `sidecar/src/historySchemaMigrations.ts`.

**`app_sessions`** (keyed by `app_session_id`): `provider_session_id`, `compacted_from_provider_session_ids` (JSON array), `session_purpose`, `interaction_mode`, `title`, `cwd`, `workspace_kind`, `updated_at`, `model_id`, `reasoning_effort`, `fast_mode` (nullable INTEGER, added in schema v5), `context_window_tokens` (nullable INTEGER, also v5), `compaction_model`, `worker_model_id`/`worker_reasoning_effort`, `validator_model_id`/`validator_reasoning_effort`, `autonomy`, token counters (`tokens_in`, `tokens_out`, `context_tokens`, `context_remaining_tokens`), `context_accuracy`, `context_updated_at`, `max_context_tokens`, `auto_compactions`. A chat stored before the v5 migration keeps NULL in `fast_mode` and `context_window_tokens`, which reads as "never chosen".

**`child_sessions`** (primary key `(parent_app_session_id, child_session_id)`): `provider_session_id` (replaceable backend identity, unique per parent where non-NULL), `previous_provider_session_ids` (JSON array, default `'[]'`), `role` CHECK `('worker','validator')`, `label`, `prompt`, `group_name`, `phase`, `status` CHECK `('pending','running','paused','completed','failed')`, `model_id`, `reasoning_effort`, `spawn_link_kind` CHECK `('tool-use','spawn')` with `spawn_link_id` (both NULL or both set), `transcript_available` (0/1), `started_at`, `settled_at` (added in v4; NULL means "we never saw it finish"), `updated_at`.

**`events`**: `id`, `source_session_id`, `app_session_id`, `kind`, `ts` (insert-or-ignore; the id is the dedupe key).

**`settings`** (key-value by `scope`): stores each session's immutable Droid profile under `<prefix><app_session_id>` — a profile that changes on write is an error — and the `history.search_identity_revision` counter, incremented whenever a session's search identity (provider id, aliases, `updated_at`) changes.

Migrations run inside `BEGIN IMMEDIATE` transactions: they land whole or leave the index exactly as it was.

## `session-search.sqlite`

A derived, fully rebuildable FTS5 index defined in `sidecar/src/historySearchSchema.ts` (version 4):

- `history_search_metadata` (`key`, `value`) — schema version marker.
- `history_search_state` — one row per provider session: `provider_session_id` (PK), `path`, `birthtime_ms`, `mtime_ms`, `size_bytes`, `indexed_bytes`, `updated_at`, `tail_fingerprint`. The byte cursor (`indexed_bytes`) plus the tail fingerprint make re-indexing incremental: only appended bytes are parsed unless the fingerprint says the tail was rewritten.
- `history_search_rows` — maps FTS rows back to their source: `rowid`, `provider_session_id`, `source_offset`, `event_index`, unique on the triple.
- `history_search_fts` — FTS5 virtual table (`author` and `ts` UNINDEXED, `text` with `tokenize='trigram'`) for substring search over transcript text.

If the host SQLite lacks FTS5, search degrades gracefully (`HistorySearchUnavailableError`); canonical history stays durable.

## Provider transcript JSONL

Transcripts are JSONL files parsed line-by-line by `sidecar/src/sessionTranscriptParser.ts`; each row converts to events independently, which is what makes backward parse-on-demand windowing safe. Message rows carry a stable caller-supplied `id`, `timestamp`, `message.role`/`message.content`, an optional `spoken: true` mark (rendered as a spoken event), and a `forkPointId` where the provider can fork the conversation. Assistant blocks may carry `pollsChildSessionId` (a poll tied to one child) and `interrupted: true`. Session-start rows carry `cwd`, `title`/`sessionTitle`, DROIDEX-written `provider`/`resumeId`, `canvasTools`, `organizationId`, and Factory Task-tool spawn links (`callingSessionId`, `callingToolUseId`). Replay caps text at 12,000 chars per event, except App answers whose `app` fence must survive whole (256,000). Per-child transcripts live at `provider-sessions/<childSessionId>.jsonl`.

## Usage ledger

`sidecar/src/usage/UsageSchema.ts` (schema version 4, WAL, append-only enforced by triggers): `harness` and `droidex_session` lookup tables; `usage_session` (PK `(harness_id, id)`, with `project`, `started_at`, `ended_at`, `turn_count`); `usage_session_model`; `usage_event` (PK `id`, unique `(harness_id, dedupe_key)`, with `ts`, `provider`, `model`, `service_tier`, the summed token/cost columns — `input_tokens`, `output_tokens`, `cache_write_tokens`, `cache_read_tokens`, `reasoning_tokens`, `provider_cost_microusd`, `estimated_cost_microusd`, `cost_microusd` — plus `pricing_version` and `cache_write_1h_tokens`); `model_price` (per model, `effective_from`, per-megatok micro-USD rates); `ingest_cursor` (per-source byte offset with a 64-byte `guard` blob, `mtime_ms`, parser name/version/state, `revision`); `usage_source_cursor` (per-adapter state); `usage_daily` rollups (PK `(day, harness_id, model_key)`); `rollup_state` (single row, timezone and event count); and the `usage_totals` view. Details in `../systems/usage-ledger.md`.

## Automations store

Parsed by `sidecar/src/automations/automationStoreParsing.ts`: a JSON object with `version: 1`, an optional `permissionSemanticsRevision` (rejected unless it matches the current revision — stored autonomy levels keep their meaning on Droid), and four lists: `automations` (each with normalized input, `nextRunAt` recomputed when an enabled automation has none, `lastRunAt`, `lastRunStatus`, `lastRunError`, `lastRunDurationMs`, `lastAppSessionId`, `completedAt`, `createdAt`, `updatedAt`), `runs` (each with a full automation snapshot, `scheduledAt`, `requestedAt`, `trigger` `manual|schedule`, `status`, timing, `appSessionId`, `resolvedCwd`, `error`, effective model/effort, `selectionVerified`), `proposals`, and `sessionOrigins`. Invalid records are dropped with a console error, not fatal. See `../features/automations.md`.

## Canvas manifest

`sidecar/src/canvas/canvasManifest.ts` (with limits from `sidecar/src/canvas/schema.ts`) validates an untrusted manifest on every load: `version: 2`, `canvasId`, `name`, `createdAt`/`updatedAt`, `sequence` and `layoutSequence`, `attachedAppSessionIds`, `creation` (mutation + owning appSessionId, or null), `designSystemAdherence`, `designs[]` (each with `designId`, `name`, `rect`, `layoutVersion`, `manifestVersion`, nullable `revisionId` and `lastWorkingRevisionId`, `designSystem`, optional `seed`), `annotationsVersion` + `annotations[]`, `tombstones[]` (capped at 50), the canonical `revisions[]` commit index, and the bounded retry ledger `mutations[]` (capped at 4096 unsettled, 256 retained) — a discriminated union of `create|write|edit|switch|restore|arrange|remove|undo|rename|annotate` receipts, each with a 64-hex `fingerprint` so a retry after a lost response answers the original result. Duplicate design, annotation, mutation, tombstone, and revision IDs are refused. See `../systems/canvas-engine.md`.

## Live-runtime journal

`live-runtime-v2.json` (renamed from `live-runtime.json` so pre-owner-check builds cannot adopt its sessions), written by `sidecar/src/liveRuntimeJournal.ts` at the root of the user data dir. Shape: optional `owner` (`pid`, `bootedAt` — machine boot time defeats recycled pids), `sessions[]` (`appSessionId`, `providerSessionId`, `phase`, `streaming`, `lastActiveAt`), `children[]` (`parentAppSessionId`, `childSessionId`, optional `providerSessionId`, `status`), and `processes[]` (`appSessionId`, `pid`, `startedAt`). A successor sidecar only reaps leftovers when the owner is gone. Malformed journals read as empty.

## Relay stored records

The Cloudflare Durable Object in `relay/src/room.ts` stores two records: `owner` — the handle-plus-key owner of a room, verified via `verifyIdentity` and challenge proofs — and `profile` — a `StoredProfile` published, shared, or revoked via `profilePublishProof`/`profileShareProof`/`profileRevokeProof` signature checks, with payload and frame size caps (`MAX_PROFILE_PAYLOAD_LENGTH`, `MAX_RELAY_FRAME_BYTES`). See `../systems/remote-stack.md`.
