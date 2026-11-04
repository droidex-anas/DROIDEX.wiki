# Usage and profile

Active contributors: Anas

## Purpose

Two related features read one local ledger: the usage surfaces that show a harness account's rate-limit windows and a warning when a window will run out, and the profile that shows your own history — token activity, session counts, streaks, harness and model rankings — with an optional signed public profile page and a share-card image.

## How it works

### Rate-limit windows and pace

Each harness account reports usage meters (5-hour, daily, weekly, monthly windows, sometimes per-model). `src/features/usage/useProviderUsage.ts` decides when to ask: when a watcher starts or the bridge returns, whenever the window regains focus, and every five minutes while the usage panel is open. The sidecar pushes its own reads after turns.

`src/features/usage/usagePace.ts` projects each window: if it keeps the average rate it has had since it opened, when does it run out? No pace is read in the window's first 5% (an average then is mostly its first burst), a spent window reads "limit reached", and `paceWarning` picks the soonest-to-empty window to warn about above the composer. `src/features/usage/usageCopy.ts` turns meters into labels ("Weekly · Opus", "Runs out in 1h 40m", extra-usage states), and `src/lib/usageLimit.ts` renders the transcript's limit and reset lines ("Weekly Opus limit reached", "Resets Sunday 10:30"), noting that a limit without a window is only a usage limit and a window without a reset time is re-checked on the next message.

### The local profile

The profile page (`src/components/ProfileSettings.tsx`) reads aggregate snapshots of the local SQLite ledger through `src/features/profile/useProfileUsage.ts`, which polls every five seconds while mounted because the sidecar does not push ledger changes; indexing progress and new chats appear without a manual refresh.

The snapshot drives the profile surfaces in `src/features/profile/`: a hero stat block and skeleton (`ProfileStats.tsx`), the GitHub-style activity heatmap (`ProfileActivity.tsx` over `activityCalendar.ts`, which builds Sunday-first week columns from local-calendar day keys and renders them in `profileCard.ts` too), current and longest streaks, and top-five harness and model rankings (`ProfileBreakdown.tsx`). Day keys follow the user's IANA time zone, so travel and DST do not permanently mis-bucket activity. `usageGap.ts` labels a total "≥" only when more than 1% of its events did not report it — a handful of unreported entries does not qualify a total of billions.

The headline session count is the number of durable top-level DROIDEX sessions, not harness usage sessions; ranking counts remain usage-bearing harness sessions. `docs/usage.md` is the authority for these semantics.

### The public profile

Publishing is explicit. `src/features/profile/profileShare.ts` builds a `PublicProfileSnapshot` (version 3) from the local snapshot: chosen name, username, generation time, lifetime and peak-day tokens with completeness flags, session count, streaks, daily totals, and at most five harness and model rankings. Publishing is refused while local indexing is still running or has failed — the UI must not present a partial snapshot as a finished profile. `src/features/profile/useProfilePublication.ts` performs publish, update, and revoke through the desktop API, and verifies the relay's current payload against the username before trusting it; `known` is only set once the relay has actually answered.

The privacy boundary is a strict allowlist: cost, coverage diagnostics, event counts, time zone, projects, session identifiers, paths, prompts, and source status never enter the public payload. The laptop signs the compact payload (capped at 20 KiB) with the username owner key only after Remote identity and authenticator setup are complete, and the fixed `droidex.vercel.app/public/<username>` route verifies that signature client-side before rendering. The page stays viewable while the laptop is offline. Publication plumbing through Remote is covered in [remote.md](features--remote); the relay and verification internals in [../systems/usage-ledger.md](systems--usage-ledger).

### Share card

`src/features/profile/profileCard.ts` renders the shareable PNG entirely client-side at 1200×630 (×2 scale), always in the dark DROIDEX theme so a shared image looks the same on every timeline regardless of either party's app theme. It draws the pixel-creature avatar, headline stats, streak, and the 53-week heatmap with the DX pixel mark in the grid. `src/components/ProfileSharePanel.tsx` offers copy-link, download-card, refresh, and unpublish from the same verified snapshot.

### Anonymous install telemetry

Unrelated to the ledger, `src/lib/usageAnalytics.ts` reports only that a packaged app was opened and that an installation was first seen, with a random installation UUID and five build facts on a fixed allowlist. No prompt, path, repository, or account data is collected, Datadog's automatic instrumentation is disabled rather than filtered, and every failure is swallowed so telemetry can never keep the app from starting.

## Key source files

| File | Role |
| --- | --- |
| `src/features/usage/usagePace.ts` | Window pace projection and the composer warning |
| `src/lib/usageLimit.ts` | Limit/reset labels and reset-time formatting |
| `src/features/profile/useProfileUsage.ts` | Live local-ledger polling for the profile |
| `src/features/profile/profileShare.ts` | Public snapshot construction and verification |
| `src/features/profile/useProfilePublication.ts` | Publish/update/revoke against the relay |
| `src/features/profile/profileCard.ts` | Client-side share-card PNG rendering |
| `docs/usage.md` | Authority for ledger and profile semantics |

## Integration points

- All profile aggregates come from the sidecar-owned SQLite ledger; ingest internals are in [../systems/usage-ledger.md](systems--usage-ledger).
- Public profile publication rides Remote identity, authenticator, and relay objects; see [remote.md](features--remote).
- Usage meters arrive over the bridge from each provider adapter's account reads ([../systems/provider-adapters.md](systems--provider-adapters)).
