# Working in uma-tools

Browser-based Uma Musume: Pretty Derby race simulator (Preact + TypeScript + esbuild, no framework, no server). Full docs are in `docs/`; this file only covers what an edit is likely to get wrong.

This is a fork of [`mackoz/uma-tools`](https://github.com/mackoz/uma-tools). Upstream's work-queue process (`wq.py`, `plans/`, `/wq`, `/project-review`, `/project-land`, PIPE-/UI- tickets) needs its private `uma-tools-plans` repo and doesn't apply here. Its rules are in upstream's `CLAUDE.md`.

## Hard rules

1. **Never hand-edit generated files.**
   - `*/bundle.js`, `*/bundle.css`, `*/bundle.2.js`, `*/simulator.worker.js`: esbuild output. Edit the source and rebuild.
   - `umas.json`, `skill_meta.json`, `icons.json` and their `umalator-global/` equivalents, and `uma-skill-tools/data/{jp,global}/{skill_data,skillnames,course_data}.json` (in the submodule): generated from the game's `master.mdb` by Perl scripts, or ported by `scripts/sync-upstream-data.mjs`. Fix the script and regenerate; see `docs/data-pipeline.md`.
   - Exceptions, maintained by hand: `uma-skill-tools/data/{jp,global}/tracknames.json`, `presets.ts`, `umalator-global/presets.ts` (`docs/cm-presets.md`).
2. **Bundles are not committed; CI is the only build path.** `deploy.yml` rebuilds all five apps on a push to `master` (skipped for markdown-only pushes). Still build locally first to catch a broken build.
3. **`umalator-global/` has no source of its own.** It compiles `../umalator/app.tsx` with `CC_GLOBAL: 'true'`. Any edit to `umalator/app.tsx` or its imports affects both apps: rebuild both, and grep `CC_GLOBAL` to see whether the change must branch on it.
4. **New asset references use the absolute `/uma-tools/` prefix,** as in `icons.json` and `umalator/app.css`. GitHub Pages needs it; see `docs/deployment.md`.

## Branching & PRs

- Check `git worktree list` first. Ask before switching branches in a checkout you didn't create, removing a worktree, or killing a process: another session may own it.
- Worktrees live under `.claude/worktrees/`. After creating one by any means, run `scripts/worktree-setup.sh` inside it (submodule, `node_modules` symlinks). Tear down with `scripts/stage-for-review.sh <branch>`: `git worktree remove` refuses when there is a submodule.
- Never run `npm install` inside a worktree: it replaces the shared `node_modules` symlink with a real directory.
- `/uma-tools/` assets (icons, fonts) 404 when served from a worktree. Do visual checks and `npm run smoke` from the main checkout.

## The `uma-skill-tools/` submodule

The engine, in its own git repo. It has diverged from alpha123's: don't assume alpha123's semantics, tests or numbers (`Rule30CARng` is just an alias for a `prando` PRNG here). Read `uma-skill-tools/CLAUDE.md` before changing it.

- After a fresh clone, run `git submodule update --init`; otherwise the folder is empty and every build fails.
- **Engine changes land there first:** commit and push in the submodule, then commit the gitlink bump here (`git add uma-skill-tools`). Otherwise the next `git submodule update` silently reverts them.
- On `master`, the gitlink must point at the tip of the submodule's `origin/master`, never a branch head. `npm run verify` checks this (`docs/adr/0011-gitlink-drift-guard.md`). Only while paired PRs are open may it point at the engine PR's branch; bump it again after the engine merges.
- Keep it free of Preact and DOM: it also runs in the web worker and the `tsx` CLI tools.
- Run parent commands (`npm test`, `scripts/*`) from the repo root or by absolute path: a hook denies them while the cwd is inside the submodule.

## Scope control

Match ceremony to change size. A trivial fix gets only a commit. Add a changelog entry when the change visibly affects umalator-global users, and an ADR (`docs/adr/`) when a decision could have gone another way.

## Build / verify commands

```sh
npm install                                  # once
cd umalator-global && node build.mjs         # production build; --debug: unminified, telemetry off
cd umalator-global && node build.mjs --serve # dev server on :8000, implies --debug
cd umalator && node build.mjs [--debug]      # JP app; no --serve mode
npm run build                                # all five apps
npm run test                                 # Vitest, then lint:tests
npm run typecheck                            # tsc --noEmit; no build runs it
npm run verify                               # builds, tests, tsc, CSS metrics, smoke, docs, package checks vs scripts/verify-baseline.json
npm run verify:baseline                      # re-record; only on master right after a merge, in its own commit
npm run smoke                                # Playwright on umalator-global; once: npx playwright install chromium
```

- `skill-visualizer-global` also has `--serve [port]`; `skill-visualizer` and `courseimages` don't. Ignore the old `build.bat` files.
- `verify` takes `--skip-smoke`, `--skip-tests`, `--skip-gitlink`, `--skip-pkg-guard`, `--skip-deps`.
- **A successful build doesn't mean the types check.** `tsc` has a few known errors, and `strict` is off on purpose (`docs/adr/0020-pin-strict-false-reenable-per-flag.md`). Compare `npm run typecheck` before and after your change, and add no new errors.
- The smoke test encodes two intentional facts; don't "fix" them: `.skill-picker-overlay` has a literal z-index of 10000, and `.infoModalOverlay` stacks below `#iconSidebar`.
- `pkg-guard` fails if a `package.json` gains `type`, `directories` or `keywords` (npm adds them by accident). `deps` fails if `node_modules` doesn't match `package-lock.json`.
- `scripts/check-artifact.mjs <file.html>` checks a standalone HTML artifact. In Playwright use `locator.hover()`, not `mouse.move()`, below the fold.
- `scripts/repo-status.sh`, `commit-push.sh`, `pr-status.sh`, `sync-main.sh`, `dev-serve.sh` wrap common git/gh steps (`--help`, `--dry-run`).
- Game data stale and no `master.mdb`: `scripts/sync-upstream-data.mjs` ports data from a local `alpha123/uma-tools` checkout. `master.mdb` itself is plain SQLite; only the `meta` asset DB is encrypted.

## Linting and formatting

- [Biome](https://biomejs.dev): `npm run lint`, `npm run lint:fix`. The pre-commit hook formats staged files only and runs `scripts/check-no-pii.mjs` on every staged file.
- **Never bulk-reformat** (`biome check --write .`): ~160 files, 50k+ lines, vendored code included.
- The rules turned off in `biome.json` are off on purpose. Don't turn them on in passing.
- `.only`, `.skip`, duplicate hooks and exports in test files are errors (`npm run lint:tests`). `it.skipIf()`, `it.runIf()` and `it.todo()` are fine.
- Don't suggest `type-coverage`: it crashes on TypeScript 7 ([#150](https://github.com/plantain-00/type-coverage/issues/150)).

## JP vs Global data split

Same generators, different `master.mdb`. See `docs/data-pipeline.md`.

| | JP | Global |
|---|---|---|
| Location | repo root + `uma-skill-tools/data/jp/` | `umalator-global/` + `uma-skill-tools/data/global/` |
| Skill names | `["ja", "en"]` tuples | `["en"]` single-element |
| CM/LOH presets | `presets.ts` | `umalator-global/presets.ts` |

- Don't mix the datasets: the shapes differ, and code branches on `CC_GLOBAL`, not on which JSON is loaded. Both share the `icons/` tree and `icons.json`.
- The engine always reads `data/jp/`; a build plugin redirects the Global web app's imports to `data/global/` (`docs/apps.md`).
- Umas and outfits not yet on Global are listed in `umalator-global/unreleased.json`, ported by `scripts/add-staged-global-umas.mjs` and hidden behind "Show Unreleased Umas". The root `unreleased.json` stays empty.

## Code conventions

- Tabs for indentation.
- Preact, not React: the JSX factory is `h`/`Fragment`. Don't import from `react`.
- `HorseState` (`components/HorseDefTypes.ts`) is an Immutable.js `Record`: use `.set()`/`.update()`, never mutate.
- `// ANCHOR: <name>` comments are cited by name from upstream's docs. They may move with their code; don't delete or rename them.

## Documentation changes

- After a code change, fix claims it made stale in `README.md`, `CLAUDE.md` and `docs/`. Search for counts too ("five of the six apps"), not only names.
- Keep a doc's format: tables stay tables.
- Check facts (stats, mechanics, numbers) against the source or a real `master.mdb` query, and cite the file.
- No absolute home paths or personal names; the pre-commit hook refuses them.

## Where to look next

| Question | Doc |
|---|---|
| What each app does and how it's built | `docs/apps.md` |
| How a simulation runs, and known rough edges (read before engine changes) | `docs/architecture.md` |
| Regenerating game data | `docs/data-pipeline.md` |
| How `master.mdb` tables join | `docs/master-mdb-schema.md` |
| Deploying or running locally | `docs/deployment.md` |
| How the Skill Chart evaluates skills | `docs/statistical-analysis.md` |
| CM/LOH presets and the default schedule | `docs/cm-presets.md` |
| Why something is designed this way | `docs/adr/`, `uma-skill-tools/docs/adr/` |
