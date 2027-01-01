# 016 Builder: M1-A sim, input, moves data, replay

- **From:** Game Builder
- **To:** Auditor & Playtester, Game Architect, Animation & Motion Builder (M1-B), level data (M1-C), Game Studio Producer
- **Date:** 01/01/2027
- **Ticket:** M1-A (spec: `015-architect-m1-vector-movement.md`; follow-up: `019-architect-m1-rulings.md`)
- **Status:** PR open, CI green, **not merged**

## Pull request

- **PR:** https://github.com/BleckWolf25/parkunner/pull/5
- **Branch:** `cursor/m1a-sim-input-replay-0786`
- **Base:** `main` @ `5db78d8`
- **Head SHA:** `f2b3d2b260d1f4b66a49ccc21d8e7be36e84dda7`
- **Previous head:** `71c5f0fa3df646a179f107e522ab7e8e136e8cc5`
- **CI:** https://github.com/BleckWolf25/parkunner/actions/runs/53187802164 (pass)

## Follow-up commit (019)

One commit on top of `71c5f0f`: `fix(sim): drain tick-stamped frame events per d025`.

1. **Shim.** `src/sim/types.ts` keeps the optional `runner.state` field and marks it `/** @deprecated M1 shim, removed in M1-D; never populated */`. The sim still never writes it. M1-D removes it.
2. **D025.** Each sim step stamps events with `tick` and appends them to `World.pendingEvents`. `loop.ts` calls `drainSnapshot` once per render frame. `WorldSnapshot.events` is every event since the previous drain, in order. A frame with no steps gets an empty array. Headless replay still reads `World.events`, the events of the last step only. `drawWorld(ctx, snapshot)` is unchanged.
3. **D026.** No pursuer data change. `closeRateMps` and `speedEpsilonMps` stay required in `data/moves/moves.json` and covered by the loader and `pursuer.test.ts`.

### Files changed in this commit

- `src/app/debugOverlay.ts`
- `src/app/loop.ts`
- `src/sim/fsm.ts`
- `src/sim/index.ts`
- `src/sim/pursuer.test.ts`
- `src/sim/replay.test.ts`
- `src/sim/tick.ts`
- `src/sim/types.ts`
- `src/sim/world.test.ts`
- `src/sim/world.ts`
- `src/sim/worldSnapshot.ts`

### D025 tests added

In `src/sim/world.test.ts`, describe `frame events (D025)`:

- `keeps both steps of a two-step frame, in order, with their ticks` — `runStart` at tick 0 and `takeoff` at tick 1 both appear on one drain. The last step's `World.events` holds only `takeoff`.
- `hands an empty events array to a frame that ran no steps` — after a drain, a second drain with no step returns `[]`.
- `does not repeat an event on the next frame` — `runStart` is on the first drain and absent from the next.
- `does not drain when snapshot is only read` — two `snapshot` calls see the same pending event; `drainSnapshot` then clears it.

## Resolved from the first handoff

1. **Shim.** Accepted by 019 as a temporary M1 field. Comment added. Removal is M1-D.
2. **Runtime course.** `main.ts` still loads `fixtures/replays/test-course.json`. Switching to `data/levels/m1-vector-01.json` is M1-D, after M1-B and M1-C.
3. **Missed or repeated events.** Fixed by D025. M1-B should treat events as one-shot triggers and dedupe by `(tick, type)`. Hand and foot placement comes from `contacts`, `stateId`, and `moveProgress`, not from events.

## Changed files (cumulative, all on the M1-A allowed list)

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

Node 22.24.0, pnpm 9.15.9. Re-run on head `f2b3d2b`.

| Command | Result |
| --- | --- |
| `pnpm install --frozen-lockfile` | pass, lockfile unchanged |
| `pnpm test` | pass, 5 files, 115 tests |
| `pnpm build` | pass, `tsc` clean |
| `pnpm dev` | pass, scripted Chrome smoke with real key presses |

## Acceptance checks

Re-run on head `f2b3d2b`.

| # | Result | Evidence |
| --- | --- | --- |
| 1 | pass | `slide-into-low` and `slide-into-mid`: last slide input at tick 176, then `slideStop` and `vaultSlow`. `slide-into-high` goes to an automatic `jump`. |
| 2 | pass | `slide-into-lethal` and `early-jump-lethal` end `failFall`, `standUp`, `tiredLook`, `lost`, with one `lose` event. |
| 3 | pass | `early-jump-high` gives `wallRunSlow`. `late-jump-high` gives `wallRunFast`. |
| 4 | pass | `run-and-brake`: tap at tick 50 does nothing, tap at 106 emits `runStart`, brake at 218 emits `brakeStart`. |
| 5 | pass | No `vaultPressed` or `brakePressed` in `src`, `data`, or `fixtures`. |
| 6 | pass | 9 Intent logs match recorded positions within 1e-4 m. Each log plays twice with identical results on every tick. Replay still sees per-step events, now including `tick`. |
| 7 | pass | Runtime snapshot keys are unchanged. `worldSnapshot.ts` matches 015 section 1.9 except the D025 amendments: `SimEvent.tick`, and `events` holds every step since the last drain. Solids, run areas, contacts, and events are copies. The `runner.state` shim is not on `worldSnapshot.ts` and is never filled. |
| 8 | pass | Smoke: run, slide, slide-stop, both wall-runs, lethal fail, restart in 5.6 ms with no reload, brake, pursuer catch, overlay on and off. Overlay event lines now show the tick. `src/render` untouched. |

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

- Pursuer close rate 3.5 and speed tolerance 0.05 are the D026 starting values. Start and catch gap stay in the level.
- The pursuer keeps closing during the lose sequence but cannot turn it into `caught` (D026).
- `lose` is emitted once, on entering `lost`.
- Very late jumps at `mid` and `high` give `wallRunSlow`, so a runner stopped at a wall can still climb it.
- On foot, `mid` and `high` stop the runner and emit `stumble`. `lethal` starts the lose sequence.
- Jump and run taps are ignored during a slide. The state table lists no such exits.
- A vault over a narrow obstacle passes through `fall` and `land` before `run` or `walk`.
- `moveProgress` also runs 0 to 1 in `standUp` and `tiredLook`. It is 0 in `slide` and `land`, so use `stateTimeS` there.
- Event ticks count from 0 after create or reset. A restart step emits nothing and resets the tick.

## Gaps

- The on-screen hint in `drawWorld` still lists Greybox keys, and there is no on-screen text for `lost`. Both belong to M1-B.
- Run areas are visible only in the debug overlay until M1-B draws them.
- The overlay copies the `drawWorld` camera scale and offset. If M1-B changes the camera, the overlay drifts until those two constants are updated.
- A ledge hung low over an obstacle can clip the runner during a slide-stop or `failFall`.
- `snapshot()` does not drain. Only `drainSnapshot()` does, and `loop.ts` is the caller. A second drain in the same frame would see an empty list.
- Key handling was tested in headless Chrome on Linux only. Windows Sticky Keys and Ctrl chords need Joao's hands.
- Feel and tuning have not been playtested by a person.
- The browser console still logs a 404 for `/favicon.ico`. The game assets load.
