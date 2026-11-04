# Getting started

DROIDEX targets macOS. You need Node.js 22, npm, and a Mac. The app drives agent CLIs (Factory Droid, Claude Code, Codex) and can install the Factory Droid CLI for you during onboarding, but none of them are required to build and run the UI.

## Setup

```bash
git clone https://github.com/<your-username>/droid-maxxing.git
cd droid-maxxing
npm install
npm ci --prefix sidecar
```

Run the full desktop app (builds the sidecar, then launches Electron):

```bash
npm run electron
```

Run only the renderer against Vite's dev server:

```bash
npm run dev
```

To run a development build beside an installed copy of DROIDEX, give it its own port and profile directory so the two do not fight over the same state:

```bash
ELECTRON_START_URL=http://127.0.0.1:1421 BRIDGE_PORT=8766 \
DROIDEX_USER_DATA_DIR="$HOME/Library/Application Support/DROIDEX-dev" \
npm run electron
```

Copy `.env.example` to `.env` for local overrides; it documents every supported environment variable. The frequently used ones:

| Variable | Purpose |
| --- | --- |
| `ELECTRON_START_URL` | Dev server URL the Electron shell loads |
| `BRIDGE_PORT` | Sidecar WebSocket port |
| `DROID_PATH` / `CLAUDE_PATH` / `CODEX_PATH` | Explicit agent CLI paths |
| `DROIDEX_USER_DATA_DIR` | Separate Electron profile for a second instance |
| `DROIDEX_HISTORY_DIR` | History state directory for a bare sidecar |

## Everyday commands

| Command | Purpose |
| --- | --- |
| `npm run typecheck` | Renderer TypeScript |
| `npm run sidecar:typecheck` | Sidecar TypeScript |
| `npm run electron:check` | Electron host syntax check |
| `npm run test` | Renderer and Electron tests |
| `npm --prefix sidecar run test` | Sidecar tests |
| `npm run lint` / `npm run format:check` | ESLint and Prettier |
| `npm run build` | Production build |
| `npm run docs:check` | Generated docs in sync |

The full command reference is generated into `docs/generated/project-reference.md` by `npm run docs:generate`.

## Validation before a change

Run the checks that match the files you touched. For broad changes run all of: `npm run format:check`, `npm run typecheck`, `npm run sidecar:typecheck`, `npm run electron:check`, `npm run test`, `npm --prefix sidecar run test`, `npm run docs:check`, `npm run build`. For UI changes add `npm run quality:design-tokens` and look at the running app in light and dark. For performance-sensitive changes use the replay harness: `npm run perf:replay -- --scenario streaming`, then `npm run perf:compare` and `npm run perf:gates`.

The pre-commit hook runs lint-staged, file-size, tech-debt, design-token, and typecheck gates, so most mistakes are caught before you push.

## Where to read next

- `AGENTS.md` is the authoritative engineering guide; `CONTRIBUTING.md` covers the pull request process and the required DCO sign-off.
- `docs/architecture.md` before any change that crosses the renderer, Electron, or sidecar boundary.
- [Development workflow](how-to-contribute--development-workflow) for the branch-to-merge cycle, and [Testing](how-to-contribute--testing) for the test landscape.
