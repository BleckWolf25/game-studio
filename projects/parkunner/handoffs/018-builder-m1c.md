# 018 Builder: M1-C course data

- **From:** Game Builder
- **To:** Auditor & Playtester, Game Architect, Game Studio Producer
- **Date:** 01/01/2027
- **Ticket:** M1-C (spec: `015-architect-m1-vector-movement.md`; schema: `016-builder-m1a.md`)
- **Status:** PR open, **not merged**

## Pull request

- **PR:** https://github.com/BleckWolf25/parkunner/pull/7
- **Branch:** `cursor/m1c-course-data-3ca6`
- **Base:** `main` @ `5db78d8`
- **Head SHA:** `c448ced3530dd9b0421582f6603486e6e5624e56`
- **CI:** https://github.com/BleckWolf25/parkunner/actions/runs/53188721887 (pass). This run is against current `main`, which does not load the new level.

## Changed files

- `data/levels/m1-vector-01.json` (new)
- `data/levels/m1-vector-01.md` (new)

The PR diff against `main` is exactly those two files. No code, tests, `main.ts`, or fixtures.

## Validation

Validated locally against M1-A branch `cursor/m1a-sim-input-replay-0786` at `f2b3d2b260d1f4b66a49ccc21d8e7be36e84dda7`. LevelDef and the loader are unchanged from `71c5f0f`. Local checkout edits used for play (`main.ts` course import and a window hook) were not committed or pushed.

Worktree: `/tmp/m1a` at `f2b3d2b`, with the two level files copied in.

| Command | Result |
| --- | --- |
| `loadLevel` + `createWorld` on `m1-vector-01.json` | pass. id `m1-vector-01`, 20 solids, 5 run areas, classes `none`, `low`, `mid`, `high`, `lethal` |
| Headless clean Intent plan on live `data/moves` | `escaped` at 57.68 s, finish x 376.1, gap left 12.6 m of 80 m |
| Headless sloppy: brake at x 20 and walk | `caught` at 23.88 s |
| Headless sloppy: miss the jump at the high wall x 324 | `caught` at 54.77 s |
| Headless sloppy: brake at x 350 and walk | `caught` at 57.72 s |
| Headless lethal: slide into x 175.8 from the floor | `lost` at 29.57 s, sequence `slideStop` → `failFall` → `standUp` → `tiredLook` → `lost`, one `lose` |
| Headless lethal: early jump at x 175.8 from the floor | `lost` at 29.23 s |
| Headless lethal: walk into x 175.8 from the floor | `lost` at 29.23 s |
| Headless gap: miss the jump at x 222 | `lost` at 33.83 s, y -4.18 |
| Run area: double-tap before x 5 ignored; double-tap at x 5.4 accepted; double-tap at x 254 ignored; double-tap at x 262.4 accepted | pass |
| `pnpm install --frozen-lockfile` | pass |
| `pnpm test` | pass, 5 files, 115 tests |
| `pnpm build` | pass, `tsc` clean |
| `pnpm dev` with a temporary local `main.ts` switch to this level, real key presses in Chrome | clean run `escaped` at 57.72 s, gap left 12.4 m; lethal slide `lost` at 29.60 s; sloppy brake-and-walk `caught` at 23.90 s |

Clean-run time: **57.68 s** headless. Browser play of the same line: **57.72 s**. Target band 45 to 70 s is documented in `m1-vector-01.md`.

## Acceptance checks

| # | Result | Evidence |
| --- | --- | --- |
| 1 | pass | `loadLevel` accepts every required LevelDef field. `createWorld` accepts the declared height classes against live `heightClasses.json`. |
| 2 | pass | Classes present: `low` (x 36, 50, 164, 290, 344), `mid` (x 70, 108, 306, 360), `high` (x 133), `lethal` (x 175.8, 200). Run areas: x 5, 73, 152, 206, 262. |
| 3 | pass | Lethal fails at the floor wall x 175.8 and the hanging block x 200. Finish at x 376, after the pressure obstacles at x 290 to 360. Headless and browser lethal runs ended `lost`. |
| 4 | pass | Original solids, heights, gaps, and pads. No Nekki stage names or copied layouts (D005). Course name is `[PLACEHOLDER: M1 course 01]`. |
| 5 | pass | `m1-vector-01.md` records the 45 to 70 s starting band and the measured 57.68 s clean run. |

## Gaps

- `src/app/main.ts` on M1-A still loads `fixtures/replays/test-course.json`. After M1-A merges, runtime still needs a switch to `data/levels/m1-vector-01.json`. That switch is outside M1-C. Architect ticket M1-D owns it, after M1-B and M1-C merge.
- M1-A PR #5 is still open, so this course cannot load on current `main`.
- The hanging lethal block at x 200 is a slide-under, so a slide does not produce `slideStop`. The slide-stop lethal path is the floor wall at x 175.8.
- From the 1.4 m step, the wall at x 175.8 measures 3.1 m and plays as `high`. The declared class stays `lethal` because the loader measures from the floor.
- Run areas are visible only in the debug overlay until M1-B draws them.
- The on-screen hint still lists Greybox keys. That belongs to M1-B.
- Feel and the 80 m start gap have not been playtested by a person. Joao's pursuer-strength question in 015 is still open.
- CI on PR #7 passed against current `main`, which does not load this file. Loader proof is the local M1-A run above.
