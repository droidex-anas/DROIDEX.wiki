# Dependencies

Active contributors: Anas, anasibnanwar

DROIDEX keeps its dependency footprint deliberately small: 5 runtime dependencies plus one optional native module in `package.json` (and roughly 60 devDependencies), and 14 dependencies in `sidecar/package.json` (plus 4 devDependencies). The renderer's "runtime" stack — React, Vite, Tailwind, CodeMirror, xterm, the markdown pipeline — ships from the root `package.json`'s `devDependencies` because Vite bundles it; only what the Electron main process loads at runtime is a true `dependency`. The quality toolchain is described further in `../how-to-contribute/tooling.md`.

## Runtime dependencies (`package.json`)

| Dependency | What it is for |
| --- | --- |
| `electron-updater` | Sparkle-style auto-update checks for packaged builds. |
| `node-pty` ^1.1.0 | Pseudo-terminals for the integrated terminal. Native; rebuilt against Electron with `npm run electron:rebuild`. |
| `@napi-rs/canvas` 1.0.2 | Offscreen canvas used for brand-asset rendering and Canvas export outside the renderer. |
| `@sentry/electron` / `@sentry/core` | Crash and error reporting in signed release builds (client DSN only). |
| `@droidex/sparkle-updater` (optional, `file:native/sparkle-updater`) | macOS Sparkle update bindings for the native updater path. |

## Renderer stack (root devDependencies that bundle)

- **Framework**: `react`/`react-dom` 19, `vite` 6 with `@vitejs/plugin-react`, `tailwindcss` 3 (with `autoprefixer`/`postcss`), `framer-motion` 12 for animation.
- **Editors and terminals**: CodeMirror 6 (`@codemirror/state`, `view`, `language`, `commands`, `lang-markdown`), `@xterm/xterm` 6 with `@xterm/addon-fit`.
- **Markdown pipeline**: `react-markdown` 9 with `remark-gfm` and `remark-breaks`, `katex` for math, `mermaid` 11 for diagrams, `prism-react-renderer` for code highlighting.
- **Lists and layout**: `@tanstack/react-virtual` (+ `virtual-core`) for windowed lists, `@floating-ui/react` for popovers and menus.
- **Icons and fonts**: `lucide-react`, `react-icons`, `@fontsource/jetbrains-mono`.
- **Document viewers**: `pdfjs-dist`, `docx-preview`, `read-excel-file` for the file preview panels.
- **Telemetry**: `@datadog/browser-rum-slim` for installation counting (release builds only).

## Sidecar dependencies (`sidecar/package.json`)

| Dependency | What it is for |
| --- | --- |
| `@factory/droid-sdk` ^0.6.0 | The Factory Droid SDK the sidecar exists to bridge. |
| `@anthropic-ai/claude-agent-sdk` ^0.3.270 | Claude Code provider adapter (pinned `zod` via overrides). |
| `@modelcontextprotocol/sdk` 1.30.0 | MCP tool servers for agents. |
| `ws` ^8.18.0 | The WebSocket bridge the renderer talks to. |
| `zod` + `zod-to-json-schema` | Runtime validation at the bridge and manifest boundaries. |
| `esbuild` ^0.24.0 | Bundles the sidecar and its four workers (history, compiler, usage, remote host). |
| `react`, `react-dom`, `react-is`, `lucide-react`, `recharts`, `tailwindcss`, `postcss`, `postcss-value-parser` | Canvas compiler pipeline: rendering designs and chart frames server-side with the same component and style vocabulary as the renderer. |

Sidecar devDependencies are just `@types/node`, `@types/ws`, `tsx`, and `typescript`.

## Native modules

- `node-pty` needs a rebuild against the installed Electron: `npm run electron:rebuild` (`@electron/rebuild` is a devDependency).
- `native/sparkle-updater` is the in-repo optional module wired to the Sparkle feed scripts (`npm run sparkle:prepare`, `sparkle:appcast`).
- `@napi-rs/canvas` ships prebuilt binaries, so it needs no rebuild.

## Quality toolchain

- `eslint` 9 flat config with `typescript-eslint` 8 and the React plugin family; `prettier` 3 formats.
- `knip` for dead-code and unused-dependency gates (`npm run quality:deadcode`, `quality:deps`), `jscpd` for duplicate code, `dependency-cruiser` for module boundaries (`quality:boundaries`).
- `@playwright/test` for integration and Electron smoke suites.
- `husky` + `lint-staged` run the pre-commit gates (lint, format, file size, tech debt, design tokens, typecheck).
- `electron-builder` 26 for `dist:mac`; `rollup-plugin-visualizer` and `0x` for bundle and CPU profiling.

Dependency counts come from the manifests only. For environment setup see `../overview/getting-started.md`; for how the sidecar's workers are built, `../overview/architecture.md`.
