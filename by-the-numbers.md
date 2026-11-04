# By the numbers

Data collected on 2026-11-04.

A quantitative snapshot of the DROIDEX repository: how big it is, where the
activity concentrates, how much of it machines wrote, and where the complexity
lives. For what the pieces actually do, see `overview/architecture.md`.

## Size

Lines of code by language group. TypeScript covers `src/`, `sidecar/src/`,
`remote-web/`, and `relay/`; JavaScript/CJS covers `electron/` and `tools/`;
CSS and HTML are the renderer's stylesheets and entry documents.

```mermaid
xychart-beta
    title "Lines of code by language"
    x-axis ["TypeScript", "JavaScript/CJS", "CSS", "HTML"]
    y-axis "Lines" 0 --> 350000
    bar [321500, 31459, 2469, 79]
```

TypeScript dominates at roughly 10x everything else combined — the product is
a typed Node/Electron codebase almost end to end.

Source files versus test files per area (test files match `*.test.*` /
`*.spec.*`; `sidecar/regression/` is counted separately and its contents are
held out from agent access):

| Area | Source files | Test files |
| --- | --- | --- |
| `src/` | 788 | 273 |
| `sidecar/src/` | 397 | 198 |
| `electron/` | 82 | 0 |
| `tools/` | 32 | 12 |
| `sidecar/regression/` | — | 4 |

Total commits: **3,793** since the first commit on 2026-06-06.

## Activity

Commits per month since the first commit:

```mermaid
xychart-beta
    title "Commits per month"
    x-axis ["2026-06", "2026-07", "2026-08", "2026-09", "2026-10", "2026-11"]
    y-axis "Commits" 0 --> 1700
    bar [236, 243, 534, 1179, 1594, 7]
```

November is a partial month (four days). The trend is steep: October alone
produced 42% of all commits.

Most-changed files in the last 90 days (number of commits touching each path):

| Commits | Path |
| --- | --- |
| 195 | `sidecar/src/SessionManager.ts` |
| 192 | `src/components/PromptInput.tsx` |
| 155 | `sidecar/src/SessionLifecycle.ts` |
| 151 | `src/hooks/useStore.tsx` |
| 145 | `docs/architecture.md` |
| 120 | `src/types/bridge.ts` |
| 118 | `src/App.tsx` |
| 113 | `sidecar/src/projects/ProjectService.ts` |
| 112 | `sidecar/src/protocol.ts` |
| 108 | `sidecar/src/SessionLifecycle.test.ts` |

The churn hotspots are the session lifecycle, the prompt input, and the
central store — the same files that top the size table below. `docs/architecture.md`
being the fifth most-touched path is its own signal: the documentation is
maintained like code.

## Bot-attributed commits

Of 3,793 commits, **502 (13.2%)** are authored or co-authored by a bot or
agent account (`Cursor Agent`, `Claude`, `github-actions[bot]`, or a
`Co-authored-by:` trailer naming one). 389 carry a bot as the author; 192 add
one as a co-author; the union is 502.

This is a lower bound on AI-assisted work. Agents invoked inline through a
human's own commit flow — reviews, edits, generated diffs committed under the
human's identity — leave no attribution trail, so the real share is higher.

## Complexity

Largest source files by line count (tests excluded), verified with `wc -l`:

| Lines | Path |
| --- | --- |
| 3,490 | `src/hooks/useStore.tsx` |
| 2,933 | `src/components/PromptInput.tsx` |
| 2,606 | `sidecar/src/SessionManager.ts` |
| 2,265 | `sidecar/src/SessionLifecycle.ts` |
| 1,820 | `sidecar/src/history.ts` |
| 1,578 | `electron/main.cjs` |
| 1,575 | `electron/git.cjs` |
| 1,429 | `sidecar/src/protocol.ts` |
| 1,398 | `src/App.tsx` |
| 1,377 | `sidecar/src/ChildSessions.ts` |

Test-to-source ratio per area (test files divided by source files):

| Area | Ratio |
| --- | --- |
| `src/` | 0.35 |
| `sidecar/src/` | 0.50 |
| `electron/` | 0.00 |
| `tools/` | 0.38 |

`electron/` has no in-tree tests at all — the host layer is exercised through
the app, not suites.

The repository's own engineering rules cap production files at 500 lines, and
every file in the table above exceeds that ceiling several times over. The
biggest exceptions — `src/hooks/useStore.tsx` at 3,490 lines,
`src/components/PromptInput.tsx` at 2,933, `sidecar/src/SessionManager.ts` at
2,606, `sidecar/src/SessionLifecycle.ts` at 2,265, and `src/App.tsx` at 1,398 —
are acknowledged debt: they are also the busiest files in the 90-day churn
table, which is likely not a coincidence. Some of the story behind that
concentration is in `lore.md`.

## Reading the numbers

Methodology notes, so the counts above can be reproduced and trusted:

- "TypeScript" counts all `*.ts` and `*.tsx` files under `src/`, `sidecar/src/`,
  `remote-web/`, and `relay/`; "JavaScript/CJS" counts `*.js`, `*.cjs`, and
  `*.mjs` under `electron/` and `tools/`. CSS counts `*.css` under `src/`;
  HTML counts top-level `*.html` files. Everything excludes `node_modules`.
- A file counts as a test if its name matches `*.test.*` or `*.spec.*`; all
  other code files count as source. The `sidecar/regression/` suite was
  counted by filename only — its contents are deliberately unreadable by
  agents, including this one.
- "Bot-attributed" matches bot/agent markers in the author name or the commit
  body (`Co-authored-by:` trailers) via `git log --format='%an%n%b%n---'`,
  deduplicated per commit. It cannot see unattributed AI assistance.
- Churn is commits touching a path in the last 90 days, not lines changed;
  renames can split a file's history.
- Commits per month use author dates from `git log --date=format:%Y-%m`.
