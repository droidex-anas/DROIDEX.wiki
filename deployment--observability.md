# Observability

Active contributors: Anas, anasibnanwar

DROIDEX observes releases through two deliberately narrow channels — private Sentry crash reporting and anonymous Datadog RUM installation counting — plus always-on local hot-path metrics for diagnosis. The authority is `docs/deployment-observability.md`; the triage procedures live in `docs/runbooks.md`.

## Sentry crash and bug reporting

Sentry captures uncaught main/renderer/native crashes and sidecar exits. The `/bug` and `/feedback` composer commands open a private feedback form; a successful submission produces a copyable `RPT-…` report ID, shown only after Sentry acknowledges the exact event ID DROIDEX submitted. Network failures, timeouts, and rate limits keep the form open for retry.

Manual reports use an explicit payload allowlist: the user's description and category, the `RPT-…` ID, a stable pseudonymous `USR-…` installation ID, and app/macOS/CPU/Electron runtime versions plus packaged status. Nothing else is attached — no chats, prompts, project paths, logs, environment variables, credentials, or breadcrumbs — and the UI states that boundary before submission. Crash events retain exceptions, stacks, and the default Electron runtime diagnostics; minidump attachments may still contain incidental sensitive data, so Sentry access is restricted to release/incident operators.

Two environments keep counts honest: development launches report under Sentry's `development` environment and must never be included in production usage figures. Packaged launches create Release Health sessions keyed by the `USR-…` profile ID (one Electron user-data directory — not a person or a device), giving app sessions, crash-free sessions, and observed version adoption. The runbook "Release Health and profile usage" spells out the interpretation limits.

Sentry is operational observability, not product analytics: no clicks, prompts, commands, project names, or session content are tracked, and using Sentry messages as analytics events is explicitly out of bounds. Automatic diagnostics default to on, are disclosed in the README and **Settings → Privacy & diagnostics**, and disabling them closes the Sentry client and deletes the local profile ID (explicit `/bug` submissions remain available with report-scoped IDs).

## Anonymous installation counting (Datadog RUM)

To answer "how many installations run this?", `src/lib/usageAnalytics.ts` and `electron/usageAnalytics.cjs` send exactly two events through `@datadog/browser-rum-slim`:

- `app_opened` — every launch of a packaged, configured, non-opted-out build; properties: `app_version`, `platform`, `architecture`, `distribution_channel`.
- `install_first_launch` — once per installation ID; the same four plus `install_origin` (`new_install` vs `existing_install`), which separates fresh installs from the existing base updating into an instrumented build.

The installation identifier is a `crypto.randomUUID()` minted on first launch and stored at `<userData>/usage-analytics.json`. It survives updates, is derived from nothing identifying (no hardware, username, email, or IP), and opting out deletes it; opting back in mints a new one, so the counts are installations over time, never people.

Boundaries:

- Only client-side RUM credentials (`DATADOG_APPLICATION_ID`, `DATADOG_CLIENT_TOKEN`, `DATADOG_SITE`) are embedded — the RUM client token can only submit events to one application. A Datadog API key must never be added.
- Session Replay is not shipped (the `slim` SDK has no recorder); interaction/resource/long-task tracking is off; `defaultPrivacyLevel` is `mask`; `beforeSend` rewrites every URL to `app://droidex` and drops any event that is not one of the two actions. No prompt, message, file content, repository name, path, or username is collected. Server-side, Datadog still derives `session.ip` and `geo` from the connection; the privacy panel names both.
- Telemetry initializes only when `app.isPackaged` is true; dev, tests, and CI send nothing. Every failure path is silent and never blocks startup.
- Opt out per-launch with `DROIDEX_DISABLE_USAGE_ANALYTICS=1` (or `true`), or persistently in **Settings → Privacy & diagnostics → Anonymous usage analytics**.
- Only the release workflow sets `DROIDEX_DISTRIBUTION_CHANNEL=release`; local `dist:mac` builds report `local` and are excluded from the release-channel queries in `docs/deployment-observability.md`.

## Privacy boundaries

The README's privacy commitment holds across both systems: no prompts, messages, file contents, repository names, or file paths are ever sent. Sentry covers crashes and user-initiated reports; Datadog counts installations. Anything beyond those two purposes would need its own privacy review. GitHub release `download_count` is deliberately not treated as an install number — it counts asset requests, including Sparkle update checks and bots.

## Local runtime metrics

The always-on hot-path metrics (per-update render and stream timing already collected for the perf gates) are exposed at `/perf/metrics` for local diagnosis of a slow machine, independent of any remote telemetry. Use them with the replay harness scenarios (`npm run perf:replay -- --scenario <smoke|streaming|…>`) described in `../how-to-contribute/debugging.md` when a user reports lag.

## Triage

When a deployment causes user impact: stop promoting the candidate, capture OS/app version, architecture, and the release tag, reproduce with `npm run electron`, then run the matching runbook in `docs/runbooks.md` — "User feedback report" (search Sentry by `RPT-…` ID), "Release Health and profile usage", or "Publish a macOS release" for rollout verification. Keep report IDs, descriptions, and crash attachments out of the public releases repository.

## Related

- `release-pipeline.md` — where `SENTRY_DSN` and the Datadog values get embedded.
- `../how-to-contribute/debugging.md` — perf harness and local metrics.
- `../systems/remote-stack.md` — the remote relay's separate logging posture.
