# 016 Builder: M1-A sim, input, moves data, replay

- **From:** Game Builder
- **To:** Auditor & Playtester, Game Architect, Animation & Motion Builder (M1-B), level data (M1-C), Game Studio Producer
- **Date:** 01/01/2027
- **Ticket:** M1-A (spec: `015-architect-m1-vector-movement.md`)
- **Status:** PR open, CI green, **not merged**

## Pull request

- **PR:** https://github.com/BleckWolf25/parkunner/pull/5
- **Branch:** `cursor/m1a-sim-input-replay-0786`
- **Base:** `main` @ `5db78d8`
- **Head SHA:** `71c5f0fa3df646a179f107e522ab7e8e136e8cc5`
- **CI:** https://github.com/BleckWolf25/parkunner/actions/runs/53185457705 (pass)

## Needs a decision or follow-up

1. **`src/render/silhouette.ts` conflicts with contract 1.9.** It reads `snap.runner.state`, which 1.9 replaces with `stateId`. A strict re-export from `src/sim/types.ts` fails `tsc` at `silhouette.ts(36,17)`. That file belongs to M1-B, so it was not edited. `types.ts` exports the contract plus one optional `runner.state` field that the sim never fills. `worldSnapshot.ts`, `src/sim/index.ts`, and the runtime snapshot match 1.9 exactly. Delete the alias once M1-B replaces the silhouette. M1-B should import from `src/sim/worldSnapshot.ts`. Until then the figure keeps its standing pose in every state, scaled to the hitbox.
2. **`main.ts` loads `fixtures/replays/test-course.json`.** `greybox-01.json` fails the new schema (no `heightClass`, `runAreas`, or `killY`, and it uses the retired `vault` and `slideGap` kinds). `m1-vector-01.json` does not exist yet. After M1-C merges, `main.ts` needs its course import switched. M1-C is not allowed to edit `main.ts`, so this needs an owner.
3. **Events can be missed or repeated by the renderer.** 1.9 says `events` holds the last completed fixed step. One drawn frame can cover two steps (the first step's events are never drawn) or none (the same events are drawn twice). The contract was not changed. M1-B can skip repeats by comparing `timeS`. Missed events need an Architect decision if IK depends on them.

## Changed files (all on the M1-A allowed list)

- `README.md`
- `data/moves/moves.json`
- `data/moves/heightClasses.json` (new)
- `data/moves/trajectories/`: `failFall.json`, `slideStop.json`, `vaultFast.json`, `vaultSlow.json`, `wallRunFast.json`, `wallRunSlow.json` (new)
- `fixtures/replays/`: `early-jump-high.json`, `early-jump-lethal.json`, `late-jump-high.json`, `pinned-moves.json`, `run-and-brake.json`, `slide-into-high.json`, `slide-into-lethal.json`, `slide-into-low.json`, `slide-into-mid.json`, `test-course.json` (new)
- `src/app/debugOverlay.ts` (new)
- `src/app/loop.ts`
- `src/app/main.ts`
- `src/data/index.ts`
- `src/data/levelSchema.ts`
- `src/data/loadMoves.ts`
- `src/data/movesSchema.ts`
- `src/input/index.ts`
- `src/input/mapInput.test.ts`
- `src/input/mapInput.ts`
- `src/input/types.ts`
- `src/sim/collision.ts`
- `src/sim/fsm.test.ts` (new)
- `src/sim/fsm.ts` (new)
- `src/sim/index.ts`
- `src/sim/pursuer.test.ts`
- `src/sim/pursuer.ts`
- `src/sim/replay.test.ts` (new)
- `src/sim/replay.ts` (new)
- `src/sim/runner.ts`
- `src/sim/tick.ts`
- `src/sim/trajectory.ts` (new)
- `src/sim/types.ts`
- `src/sim/world.test.ts`
- `src/sim/world.ts`
- `src/sim/worldSnapshot.ts` (new)

`src/data/loadLevel.ts` was allowed but needed no change. No file under `src/render`, `src/anim`, `data/anim`, `data/levels`, or `fixtures/snapshots` changed. `package.json` and `pnpm-lock.yaml` are unchanged.

## Commands

Node 22.24.0, pnpm 9.15.9.

| Command | Result |
| --- | --- |
| `pnpm install --frozen-lockfile` | pass, lockfile unchanged |
| `pnpm test` | pass, 5 files, 111 tests |
| `pnpm build` | pass, `tsc` clean |
| `pnpm dev` | pass, scripted Chrome smoke with real key presses |

## Acceptance checks

| # | Result | Evidence |
| --- | --- | --- |
| 1 | pass | `slide-into-low` and `slide-into-mid`: last slide input at tick 176, `slideStop` at 176, `vaultSlow` at 201. `slide-into-high` goes to an automatic `jump`. The test asserts the follow-up starts after the last press. |
| 2 | pass | `slide-into-lethal` and `early-jump-lethal` end `failFall`, `standUp`, `tiredLook`, `lost`, with one `lose` event on the lost tick. |
| 3 | pass | `early-jump-high` (4 m) gives `wallRunSlow`. `late-jump-high` (1 m) gives `wallRunFast`. `fsm.test.ts` covers the outcome table on live tuning. |
| 4 | pass | `run-and-brake`: tap at tick 50 outside the area does nothing, tap at 106 inside emits `runStart`, brake at 218 emits `brakeStart` and returns to `walk`. |
| 5 | pass | No `vaultPressed` or `brakePressed` in `src`, `data`, or `fixtures`. Vaults and wall-runs start from contact only. |
| 6 | pass | 9 Intent logs match recorded positions within 1e-4 m at every state change. Each log also plays twice with identical results on every tick. CI reproduced the recordings on a second machine. |
| 7 | pass | `diff` of the 1.9 code block against `worldSnapshot.ts` is empty. Tests check the exact runtime field names and that solids, run areas, contacts, and events are copies. |
| 8 | pass | Smoke: run, slide, slide-stop, both wall-runs, lethal fail, restart in 13 ms with no reload, brake, pursuer catch, overlay on and off. `src/render` untouched. |

## LevelDef schema shipped (for M1-C)

```ts
interface LevelDef {
  id: string;                       // non-empty
  name: string;                     // non-empty
  lengthM: number;                  // > 0; runner.x above this is lost
  spawn: { x: number; y: number };  // >= 0; y is the feet, so use the ground top
  solids: Array<{
    x: number;                      // left edge
    y: number;                      // bottom edge, y up
    w: number;                      // > 0
    h: number;                      // > 0
    kind: 'ground' | 'ledge' | 'obstacle';
    heightClass: 'low' | 'mid' | 'high' | 'lethal' | 'none';
  }>;
  runAreas: Array<{ x: number; w: number }>;  // w > 0
  killY: number;                    // < spawn.y
  finishX: number;                  // > 0 and <= lengthM
  pursuer: { startGapM: number; catchGapM: number };  // > 0, start > catch
}
```

Every field is required. A `tuning` field is rejected.

- `ground` and `ledge` must use `none`. An `obstacle` with `none` is a plain blocker.
- `createWorld` throws when a declared class does not match the height above the `ground` or `ledge` in front of the obstacle. Low is 0.8 to 1.4 m, mid up to 2.2, high up to 3.5, lethal above that.
- In play, height is measured from the ground the runner last stood on. A 4.2 m wall is `lethal` from the floor and `high` from a 1.6 m step.
- Any contact with a `lethal` wall on foot or from a jump loses. Give the clean route a step up first.
- Vaults clear obstacles up to 1.6 m wide. Wider ones put the runner on top.
- An early jump can clear a `mid` wall under about 1.7 m. Use 1.8 m or more to force `wallRunSlow`.
- Slide-stop ends the run, so put a run area after it.
- Leave standing room (1.6 m plus about 0.2 m) above and in front of classed obstacles.
- **Pursuer budget:** the gap closes 3.5 m/s whenever speed is below 8 m/s, and it never grows back. The 34.7 s clean run of the test course used 43.5 m of its 60 m start gap.

## Choices made where 015 was open

- 015 lists no pursuer numbers, only "Greybox numbers as M1 start". Close rate 3.5 and speed tolerance 0.05 carry over. Start and catch gap stay in the level.
- The pursuer keeps closing during the lose sequence but cannot turn it into `caught`. Otherwise `tiredLook` would often be cut off.
- `lose` is emitted once, on entering `lost`.
- Very late jumps at `mid` and `high` give `wallRunSlow`, so a runner stopped at a wall can still climb it.
- On foot, `mid` and `high` stop the runner and emit `stumble`. `lethal` starts the lose sequence.
- Jump and run taps are ignored during a slide. The state table lists no such exits.
- A vault over a narrow obstacle passes through `fall` and `land` before `run` or `walk`.
- `moveProgress` also runs 0 to 1 in `standUp` and `tiredLook`. It is 0 in `slide` and `land`, so use `stateTimeS` there.

## Gaps

- The on-screen hint in `drawWorld` still lists Greybox keys, and there is no on-screen text for `lost`. Both belong to M1-B.
- Run areas are visible only in the debug overlay until M1-B draws them.
- The overlay copies the `drawWorld` camera scale and offset. If M1-B changes the camera, the overlay drifts until those two constants are updated.
- A ledge hung low over an obstacle can clip the runner during a slide-stop or `failFall`. Random courses without ledges showed no clipping across 3000 runs.
- Key handling was tested in headless Chrome on Linux only. Windows Sticky Keys and Ctrl chords need Joao's hands.
- Feel and tuning have not been playtested by a person.
