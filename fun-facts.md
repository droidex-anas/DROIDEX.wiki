# Fun facts

Small verifiable oddities from the DROIDEX repository. The big-picture numbers are in `by-the-numbers.md`; the history behind them is in `lore.md`.

## The project has three names

The git remote points at `github.com/droidex-anas/DROIDEX.git`, but `CONTRIBUTING.md` tells contributors to clone and file issues against **droid-maxxing** — a different repository name entirely. And the original name survives in the code: `sidecar/package.json` still declares itself `droid-control-sidecar`, `.env.example` uses `DROID_CONTROL_*`-prefixed variables alongside `DROIDEX_USER_DATA_DIR`, and the first commit (2026-06-06) is titled "Initial Droid Control baseline." So: born Droid Control, renamed DROIDEX, contributing under droid-maxxing.

## The largest file is the prompt input, by a wide margin

`src/components/PromptInput.tsx` weighs in at about 115 KB — nearly three times the next-largest component (`src/components/MissionControl.tsx` at ~43 KB, `src/components/ChatView.tsx` at ~40 KB). Everything you can type into DROIDEX passes through the app's single heaviest file. That size is tracked, not accidental: the repo enforces a 500-line cap on production files generally, and files like this one carry documented exceptions.

## The baseline commit already had a browser

The founding commit of 2026-06-06 included the sidecar browser runtime (`sidecar/src/browser`), CDP client code ("browser: add mac chrome process and cdp client", same day), and even canvas math tests. The browser tool wasn't a feature that was added to DROIDEX; DROIDEX appears to have been built around it.

## Only six TODOs in ~3,800 commits

A search for `TODO`, `FIXME`, and `HACK` across the whole tree (excluding `node_modules`) finds just six matches. For a five-month-old codebase of this size, that is either remarkable discipline or a policy of fixing things instead of annotating them — the contribution guide's "no TODO without an owner" rule suggests the former.

## A pixel creature lives in the renderer

`src/lib/pixelCreature.ts` first appeared on 2026-10-15, in the middle of the great design-system sweep. Its date suggests it arrived as part of the visual identity work rather than as an engineering tool — one of the small touches from the two weeks when the whole UI was rebuilt onto `docs/design-system/`.

## Remote web was written twice in one month

`remote-web/` first appeared 2026-10-14 as a standalone companion client (its own `Remote.tsx`, `UsageScreen.tsx`, heatmap CSS). Two days later a commit titled "run the full DROIDEX renderer in the browser" landed, and the entire first client — along with the sidecar's `localBridge` and `profileUsage` modules that served it — was deleted. The version you would find in the repo today is generation two.
