# History persistence

Active contributors: Anas, anasibnanwar, Evi

## Purpose

History persistence turns live sidecar session state into durable, restartable history without stalling agent orchestration. It owns two SQLite databases under the profile history directory (`~/.factory/droidex` by default, `DROIDEX_HISTORY_DIR` or `<profile>/history` for an isolated dev profile): `session-index.sqlite`, the canonical record of summaries, children, and event metadata, and `session-search.sqlite`, a derived cache of file summaries and FTS5 trigram content. All SQLite work runs in two supervised Node worker threads — one writer, one indexer — so batched durability, provider-file reconciliation, transcript parsing, and full-text indexing never touch the sidecar event loop. `docs/architecture.md` section "History persistence" is the authoritative summary; this page explains how the code delivers it.

## Directory layout

All modules live in `sidecar/src/`:

- **Seam (orchestration side):** `HistoryPersistence.ts`, `HistoryPersistenceQueue.ts`, `HistoryPersistencePending.ts`, `historyPersistenceQueueValues.ts`, `HistoryDurabilityPolicy.ts`, `persistenceDirtyMarker.ts`
- **Worker transport and runtime:** `HistoryWorkerClient.ts`, `historyPersistenceProtocol.ts`, `historyPersistenceWorker.ts`, `historyPersistenceWorkerLoader.mjs`
- **Canonical writer:** `historyPersistenceDatabase.ts`, `historyWriteStatements.ts`, `historySchemaMigrations.ts`
- **Index worker:** `historyIndexDatabase.ts`, `historySearchIndex.ts`, `historySearchReader.ts`, `historySearchSchema.ts`, `sessionSearch.ts`
- **Provider-file side (read path):** `history.ts`, `sessionFileCache.ts`, `sessionFileCacheSchema.ts`, `sessionFileEntries.ts`, `sessionFileWatcher.ts`, `sessionFileHead.ts`, `sessionFileSummaryCache.ts`, `sessionFileMirror.ts`, `SessionFileServing.ts`, `sessionTranscript.ts`, `sessionTranscriptParser.ts`, `providers/ProviderTranscriptFile.ts`
- **Renderer-facing queries:** `SessionHistoryQueries.ts`

## Key abstractions

| Abstraction | File | Responsibility |
| --- | --- | --- |
| `HistoryPersistence` | `sidecar/src/HistoryPersistence.ts` | Sidecar-facing seam. Keeps live summary/child overlays readable while writes are pending; owns the durability boundary and status reporting (`healthy` / `degraded` / `unavailable` / `search_unavailable`) |
| `HistoryPersistenceQueue` | `sidecar/src/HistoryPersistenceQueue.ts` | Write-behind queue: debounced flush (25 ms) or batch threshold, one batch in flight, bounded retry with backoff, durability barriers |
| `HistoryPersistencePending` | `sidecar/src/HistoryPersistencePending.ts` | Pending set: event metadata retained losslessly; summaries and children collapsed latest-wins by stable identity; batches cut at 512 rows / 512 KiB |
| `HistoryDurabilityPolicy` | `sidecar/src/HistoryDurabilityPolicy.ts` | Decides which summary/child transitions cross a durability boundary (creation, streaming end, provider/compaction identity change, terminal phase) and holds new state while a boundary is blocked |
| `PersistenceDirtyMarker` | `sidecar/src/persistenceDirtyMarker.ts` | `history-unflushed.marker` beside the database; records the writer's PID so a restart can report whether the previous sidecar exited with unflushed work |
| `HistoryWorkerClient` | `sidecar/src/HistoryWorkerClient.ts` | MessagePort transport to the workers; transport watchdogs, supervised worker recreation, writer-generation lease minting |
| `historyPersistenceWorker.ts` | `sidecar/src/historyPersistenceWorker.ts` | Worker entrypoint, one per lane (`persistence` / `search`); serializes operations per lane, warms the writer database at boot |
| `HistoryPersistenceDatabase` | `sidecar/src/historyPersistenceDatabase.ts` | The single SQLite writer: `BEGIN IMMEDIATE` per batch, `synchronous=FULL` WAL checkpoint barriers, transactional writer-lease claim |
| `HistoryWriteStatements` | `sidecar/src/historyWriteStatements.ts` | Prepared upserts for `events`, `app_sessions` (including `fast_mode`, `context_window_tokens`), `child_sessions`; bumps the search-identity revision when provider aliases change |
| `HistoryIndexDatabase` | `sidecar/src/historyIndexDatabase.ts` | Index worker's brain: opens canonical DB read-only plus derived DB, two-lane paced indexing, corruption salvage |
| `HistorySearchIndex` | `sidecar/src/historySearchIndex.ts` | Incremental FTS5 indexing: byte-cursor and tail-fingerprint state per provider, per-provider row deletion and rebuild |
| `SessionFileCache` | `sidecar/src/sessionFileCache.ts` | Derived `session_file_cache` table; revisioned reconciliation deltas over the provider-file tree |
| `SessionFileWatcher` | `sidecar/src/sessionFileWatcher.ts` | `fs.watch` over the sessions trees; decides *when* and *what* changed, never holds session state |
| `SessionFileMirror` | `sidecar/src/sessionFileMirror.ts` | Orchestration-thread mirror of the cache; accepts only revision-matched deltas, falls back to an authoritative snapshot on mismatch |
| `ProviderTranscriptFile` | `sidecar/src/providers/ProviderTranscriptFile.ts` | App-owned Claude/Codex JSONL writer: one head line plus message lines, appends serialized through a per-file async write queue |

## How it works

### Write path

```mermaid
flowchart TD
  SM[SessionManager / SessionTimeline] -->|syncSummaries, recordEvent, upsertChildSession| HP[HistoryPersistence]
  HP --> RT[Runtime overlay maps<br/>immediately readable]
  HP --> Q[HistoryPersistenceQueue]
  Q --> P[HistoryPersistencePending<br/>lossless events, latest-wins collapse,<br/>512-row / 512-KiB batches, 50k-row / 64-MiB ceiling]
  P -->|takeBatch| C[HistoryWorkerClient<br/>writer lease: owner + generation + pid]
  C -->|MessagePort| W[historyPersistenceWorker<br/>persistence lane]
  W --> DB[HistoryPersistenceDatabase<br/>BEGIN IMMEDIATE, synchronous=NORMAL]
  DB --> SI[(session-index.sqlite)]
  D[DurabilityPolicy boundary<br/>create, settle, replace, compact,<br/>child settle, unregister, shutdown] -->|flush + barrier| B[PRAGMA synchronous=FULL<br/>wal_checkpoint FULL]
  B -->|onDurable| SM
```

Ordinary writes commit under WAL `synchronous=NORMAL` and never block the event loop: the queue awaits worker replies asynchronously, and owners revalidate the captured session or turn before applying results. `HistoryDurabilityPolicy` marks boundary-crossing transitions (session creation, turn settlement, provider replacement, compaction identity change, child settlement, unregister via `forgetSession`, shutdown); `HistoryPersistence.flush()` drains the queue and then sends a `durability-barrier` request, which the worker executes as a lease-claiming transaction followed by a `synchronous=FULL` WAL checkpoint. A boundary asked for while one is in flight triggers one more pass (`anotherPass`), but ordinary streaming output never extends a boundary.

The writer-generation lease lives in the canonical `settings` table. Each `HistoryWorkerClient` owns a random `owner` id and a `generation` that increments on every supervised worker recreation. `claimWriterLease` rejects a batch when another live process owns the lease or when a timed-out worker's generation was already superseded — so a late-terminated worker cannot overwrite recovered state or cross a checkpoint. Failed transactions roll back completely; the queue retains the batch and retries with exponential backoff (250 ms to 5 s) while the client recreates the worker. Live output continues while queue capacity (50,000 rows / 64 MiB) remains; beyond that, `HistoryPersistenceBackpressureError`.

### Index path

```mermaid
flowchart TD
  W2[historyPersistenceWorker<br/>search lane] --> HID[HistoryIndexDatabase]
  SW[SessionFileWatcher<br/>batched external changes] --> SFS[SessionFileServing] --> HP2[HistoryPersistence.reconcileSessionFilePaths]
  HP2 --> HID
  HID --> SFC[SessionFileCache<br/>head read: sessionFileHead.ts,<br/>admission + summary via history.ts]
  SFC -->|revisioned delta| MIR[SessionFileMirror]
  HID -->|pending entries| LANES[Recent lane: updated within 7 days,<br/>1 slice / 2 s<br/>Backfill lane: idle only,<br/>1 slice / 5 s]
  LANES -->|256-KiB slice| SSI[HistorySearchIndex<br/>byte cursor + tail fingerprint]
  SSI --> SS[(session-search.sqlite<br/>FTS5 trigram)]
  R[Renderer sessions.search] --> SHQ[SessionHistoryQueries] --> HP2
  HP2 --> HSR[HistorySearchReader<br/>alias to canonical appSessionId] --> R
```

The index worker owns every scan of the provider-file trees (`~/.factory/sessions`, the app's `provider-sessions/`, and the optional Alt Droid tree) and reconciles watcher-reported changes exactly; the orchestration thread only ever applies revisioned deltas to `SessionFileMirror` and requests an authoritative snapshot when a delta's `previousRevision` mismatches. Admission happens on the worker: `readSessionFileHead` reads a bounded head window; app-owned Codex/Claude files are admitted after their first durable prompt, external Droid files only after a completed exchange (`summarizeSessionFile` in `history.ts`). Admission rules are versioned by `SESSION_FILE_SUMMARY_CACHE_VERSION` in `sessionFileSummaryCache.ts`, so a rule change reconsiders unchanged files.

FTS indexing is incremental and restartable. Per-provider state in `history_search_state` records `indexed_bytes` and a `tail_fingerprint` (hash of the last 4 KiB); each slice (`readSessionSearchSlice` in `sessionSearch.ts`, 256 KiB target) parses only new JSONL records, commits rows plus the advanced cursor in one transaction, and skips any single record that exceeds the slice ceiling. Replacement, truncation, or a changed tail rebuilds only that provider's rows; deletion removes them through `history_search_rows`. Backfill is deliberately slow so it never competes with live work: the recent lane (chats touched in the last 7 days) indexes one slice every 2 s while the desktop is active, and both lanes drop to a 5 s cadence only after Electron reports at least 60 s of OS idle. Live transcript events, streaming sessions, running children, and interactive searches pause the idle lane.

Search queries of at least three characters run as FTS5 trigram phrases; `HistorySearchReader` resolves provider and compaction aliases to canonical `appSessionId`s via a cached canonical-identity map invalidated by the `history.search_identity_revision` counter, and `SessionHistoryQueries` discards superseded `requestId`s.

## Failure modes

- **Canonical open/schema failure.** `HistoryIndex` throws; `HistoryPersistence` records `startupError`, starts neither worker, and reports `unavailable`. History stays disabled until restart — the sidecar never publishes an empty catalog or replaces canonical storage. Schema drift fails with a recovery message that names the backup procedure (`historySchemaRecovery`), never deletion.
- **Worker failure.** The client fails all active calls, recreates the worker with a bumped generation, and the queue retries retained batches. Status flips `degraded` and back to `healthy` on recovery.
- **Search corruption.** A corrupt `session-search.sqlite` is renamed to a `.corrupt-<ts>` set-aside (with WAL/SHM), salvageable cached summary rows are copied into the rebuild, and the user gets repair instructions — the file is never deleted, because retained summaries for missing transcripts cannot be reconstructed. Missing FTS5 in the host SQLite disables search (`HistorySearchUnavailableError`) while catalog listing and loading continue.
- **Unflushed shutdown.** The dirty marker plus the lease's live-PID check tell the next boot whether the previous sidecar died with pending work or whether another live sidecar still owns durability.

## Integration points

- `SessionManager` composes `HistoryPersistence` and calls its boundary on session create, turn settlement, provider replacement, compaction, child settlement, and unregister (see [Sidecar session core](sidecar-session-core/index.md); `SessionTimeline` is the record-before-emit owner for transcript events).
- `SessionFileServing` wires the watchers to targeted reconciliation and publishes `sessions.list`; boot reconciliation gates the first list.
- The renderer reaches search and export through `SessionHistoryQueries.ts` (`sessions.search`, `session.markdownExport`) over the bridge; see [Architecture](overview--architecture).
- Profile isolation: two sidecars on one profile would contend for the same SQLite writer. The lease rejects a second writer, `DROIDEX_HISTORY_DIR`/per-profile history dirs give dev instances their own database, and `DROIDEX_USER_DATA_DIR` scopes the packaged app's sidecar to `<profile>/history`.
- Schema details for `app_sessions` (including `fast_mode` and `context_window_tokens`, added in schema v5) and `child_sessions` are on [Data models](reference--data-models).

## Entry points for modification

- **Admission or summary rules:** `summarizeSessionFile` and `readSessionModelSettings` in `sidecar/src/history.ts`; bump `SESSION_FILE_SUMMARY_CACHE_VERSION`.
- **Canonical schema:** `HistoryIndex.createSchema` and `hasCanonicalHistorySchema` in `sidecar/src/history.ts`; add the migration in `sidecar/src/historySchemaMigrations.ts` and raise `HISTORY_SCHEMA_VERSION`.
- **Durability boundaries:** transition predicates in `sidecar/src/HistoryDurabilityPolicy.ts`; boundary mechanics in `runBoundary`/`startDurabilityBarrier` (`HistoryPersistence.ts`, `HistoryPersistenceQueue.ts`).
- **Indexing pace or admission of slices:** lane constants at the top of `sidecar/src/historyIndexDatabase.ts`; slice size and fingerprinting in `sidecar/src/sessionSearch.ts`.
- **Stored JSONL shapes:** `sidecar/src/providers/ProviderTranscriptFile.ts` — the reader (`sessionFileHead.ts`, `history.ts`, `sessionTranscriptParser.ts`) is the contract; change them together.

## Key source files

| File | Role |
| --- | --- |
| `sidecar/src/HistoryPersistence.ts` | Seam, overlays, durability boundary, status |
| `sidecar/src/HistoryPersistenceQueue.ts` | Write-behind batching, retry, barriers |
| `sidecar/src/HistoryPersistencePending.ts` | Lossless events, latest-wins collapse |
| `sidecar/src/historyPersistenceQueueValues.ts` | Ceilings, keys, deep-copy helpers |
| `sidecar/src/HistoryDurabilityPolicy.ts` | Boundary transition predicates |
| `sidecar/src/persistenceDirtyMarker.ts` | Crash-recovery marker |
| `sidecar/src/HistoryWorkerClient.ts` | Worker transport, watchdogs, lease minting |
| `sidecar/src/historyPersistenceProtocol.ts` | Request/response protocol over MessagePort |
| `sidecar/src/historyPersistenceWorker.ts` | Worker entrypoint (both lanes) |
| `sidecar/src/historyPersistenceDatabase.ts` | Single writer, lease claim, checkpoints |
| `sidecar/src/historyWriteStatements.ts` | Prepared upserts |
| `sidecar/src/historySchemaMigrations.ts` | Transactional schema upgrades |
| `sidecar/src/historyIndexDatabase.ts` | Index worker, lanes, corruption salvage |
| `sidecar/src/historySearchIndex.ts` | Incremental FTS5 state machine |
| `sidecar/src/historySearchSchema.ts` | FTS5 schema, canonical-shape check |
| `sidecar/src/historySearchReader.ts` | Query execution and alias resolution |
| `sidecar/src/sessionSearch.ts` | Slice extraction, fingerprints, snippets |
| `sidecar/src/history.ts` | Canonical reads, chain replay, admission |
| `sidecar/src/sessionFileCache.ts` | Derived file cache and reconciliation |
| `sidecar/src/sessionFileWatcher.ts` | Batched external-change watch |
| `sidecar/src/sessionFileHead.ts` | Bounded head read for admission |
| `sidecar/src/sessionFileSummaryCache.ts` | Cached-summary serialization/version |
| `sidecar/src/sessionFileMirror.ts` | Orchestration-thread mirror |
| `sidecar/src/SessionFileServing.ts` | Watcher wiring and list publication |
| `sidecar/src/sessionTranscript.ts` | Lazy backward transcript windowing |
| `sidecar/src/sessionTranscriptParser.ts` | Stored line to event translation |
| `sidecar/src/providers/ProviderTranscriptFile.ts` | App-owned transcript writer |
| `sidecar/src/SessionHistoryQueries.ts` | Renderer search and export commands |
| `sidecar/src/historyWorkerBundle.test.ts` | Gates that the worker bundle has no third-party runtime (a value import of the Droid SDK would cost both isolates ~tens of MiB RSS) and stays under 200 KB |
