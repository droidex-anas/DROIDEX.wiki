# Maintainers

DROIDEX is effectively maintainer-led: `.github/CODEOWNERS` assigns every pull request to `@droidex-anas`, and the git history shows Anas as the dominant primary contributor across every subsystem, with smaller recent contributions from anasibnanwar and Evi. Bot and agent accounts (`github-actions[bot]`, `Cursor Agent`, `Claude`) are filtered from the counts below. Recent contributors cover the six months to early November 2026; "last activity" is the last commit that touched the path on `origin/main`.

| Subsystem | Official owners (CODEOWNERS) | Recent contributors | Last activity |
| --- | --- | --- | --- |
| Renderer (`src/`) | @droidex-anas | Anas, anasibnanwar, Evi | 2026-11-02 |
| Electron host (`electron/`) | @droidex-anas | Anas, anasibnanwar | 2026-10-31 |
| Sidecar session core (`sidecar/src/Session*.ts`, `sidecar/src/Child*.ts`) | @droidex-anas | Anas, anasibnanwar, Evi | 2026-11-02 |
| Providers (`sidecar/src/providers/`) | @droidex-anas | Anas, anasibnanwar | 2026-11-02 |
| History (`sidecar/src/history*.ts`, `History*.ts`, `sessionFile*.ts`) | @droidex-anas | Anas | 2026-10-31 |
| Canvas (`sidecar/src/canvas/`) | @droidex-anas | Anas | 2026-10-31 |
| Browser (`sidecar/src/browser/`, `electron/nativeBrowser*`) | @droidex-anas | Anas, anasibnanwar | 2026-10-27 |
| Automations (`sidecar/src/automations/`) | @droidex-anas | Anas | 2026-10-10 |
| Projects (`sidecar/src/projects/`) | @droidex-anas | Anas, Evi, anasibnanwar | 2026-10-23 |
| Remote stack (`sidecar/src/remote/`, `remote-web/`, `relay/`) | @droidex-anas | Anas | 2026-10-31 |
| Usage (`sidecar/src/usage/`) | @droidex-anas | Anas | 2026-10-23 |
| Tooling and CI (`tools/`, `.github/workflows/`) | @droidex-anas | Anas, anasibnanwar, Evi | 2026-10-31 |

## What this means in practice

- Every pull request, whatever the area, is reviewed by the maintainer; there are no per-subsystem owners.
- Areas outside the day-to-day core — automations, usage, the remote stack, canvas — have effectively a single author, so changes there deserve extra reviewer attention since no second familiar maintainer exists.
- Contribution workflow and gates are described in `../how-to-contribute/development-workflow.md` and `../how-to-contribute/tooling.md`.
