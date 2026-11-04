# Reference

- [Configuration](reference--configuration) — every environment variable DROIDEX reads, grouped by purpose (dev server and bridge, CLI discovery, profiles and history, runtime budgets, packaging and signing, telemetry, remote hosting), plus where user settings and onboarding state live. Start here when a knob's meaning or a CI-only secret is unclear.
- [Data models](reference--data-models) — the persistent data shapes: the `session-index.sqlite` and `session-search.sqlite` schemas, the provider transcript JSONL rows, per-child session files, the usage ledger, the automations store, the canvas manifest, the live-runtime journal, and the relay's stored records. Read this before touching a schema or a parser.
- [Dependencies](reference--dependencies) — the dependency landscape of `package.json` and `sidecar/package.json`: what each key runtime, renderer, and sidecar dependency is for, the native modules and how they rebuild, and the quality toolchain that guards the repo.
