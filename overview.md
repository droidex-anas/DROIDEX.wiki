# DROIDEX

DROIDEX is an open-source macOS desktop workspace for coding agents. It runs Factory Droid, Claude Code, and Codex side by side and keeps every chat, terminal, browser session, diff, and pull request attached to the work that produced it. The repo lives at `github.com/droidex-anas/DROIDEX`, releases ship from `droidex-anas/droidex-releases`, and issues and discussions live in `droidex-anas/droid-maxxing`.

It is built as one Electron application with three cooperating processes:

- A React renderer in `src/` that owns everything you see.
- An Electron host in `electron/` that owns windows, terminals, browser pages, files, Git, and updates.
- A Node sidecar in `sidecar/src/` that drives the agent CLIs and SDKs, persists history, and speaks a WebSocket bridge protocol to the renderer.

Two satellite deployments extend the desktop app: a web client in `remote-web/` that mirrors the renderer to a phone over an encrypted tunnel, and a Cloudflare Worker relay in `relay/` that routes the encrypted frames. See [Remote access](features--remote).

## What you can do with it

- **Chat with any agent.** Sessions start with Factory Droid, Claude Code, or Codex using the CLIs and accounts you already have. Each session keeps the agent it started with. See [Sessions and chat](features--sessions-and-chat).
- **Run work in parallel.** Agents spawn subagents that stream into a side pane; the sidebar sorts conversations by what they need from you. See [Agents and missions](features--agents-and-missions).
- **Give agents a browser.** An embedded, agent-drivable browser with screenshots, console, and network reads, with sensitive fields painted over before images leave the process. See [Browser automation](systems--browser-automation).
- **Design on a canvas.** A Design mode where agents build named interactive frames against a selected design system, compiled and previewed live. See [Canvas engine](systems--canvas-engine).
- **Automate and schedule.** Scheduled prompts and automations that start new chats from one list. See [Automations](features--automations).
- **Coordinate projects.** Local Projects let one lead chat start and steer thread chats, with bounded reports back. See [Local projects](features--local-projects).
- **Track usage.** A local SQLite ledger of token activity, streaks, and model rankings, with an optional signed public profile. See [Usage and profile](features--usage-and-profile).

## Where to go next

- New to the codebase: start with [Architecture](overview--architecture), then [Getting started](overview--getting-started).
- Domain vocabulary such as `appSessionId`, autonomy levels, and steers: [Glossary](overview--glossary).
- How the project is built day to day: [How to contribute](how-to-contribute).
- The authoritative long-form documents are `README.md`, `AGENTS.md`, and `docs/architecture.md`.
