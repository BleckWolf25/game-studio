# 017 Animation handoff: M1-B

From: Animation & Motion Builder
To: Auditor & Playtester
Date: 01/01/2027
Code repo: [BleckWolf25/parkunner](https://github.com/BleckWolf25/parkunner)
PR: https://github.com/BleckWolf25/parkunner/pull/6
Branch: `cursor/m1b-animation-9172` (open against `main`; not merged)
Head SHA: `0a8f8f1aa79e0374e1d970d059dc75a3074890f1` (`0a8f8f1`)
Base: `main` @ `5db78d8d735923ffefd604640ec2dcca1cad503e`
Architect tickets: `015-architect-m1-vector-movement.md` (Ticket M1-B), `019-architect-m1-rulings.md` and D025 (game-studio `629d180`)
Model: `grok-4.7`, reasoning effort high, after the initial Claude Opus 5.6 run errored on lack of credits. The model switch was relayed by Game Studio Producer. On restart, the coding agent reported that the earlier animation work was uncommitted and nothing had been pushed.

This handoff records individual checks only. The overall ticket verdict belongs to the Auditor & Playtester.

## Ticket

M1-B — Rig, clips, anim FSM, renderer (Animation & Motion Builder). Original 2D skeletal animation driven by `WorldSnapshot`, developed against snapshot fixtures, with the 019 / D025 contract update folded into the same PR.

Merge order: M1-A merges first, then M1-B rebases onto it. M1-A, [PR #5](https://github.com/BleckWolf25/parkunner/pull/5), is still open and unmerged (head `f2b3d2b260d1f4b66a49ccc21d8e7be36e84dda7`). M1-B has not been rebased.

## CI

- `CI / build`: **success** on head `0a8f8f1aa79e0374e1d970d059dc75a3074890f1`, completed 19:32:20 GMT ([job log](https://github.com/BleckWolf25/parkunner/actions/runs/53188368658/job/164707763157)).
- `Sourcery review`: skipped. The check says Sourcery's free Open Source plan reviews public repositories only, and this repository is private.
- GitHub reports PR #6 as open, unmerged, and mergeable (`mergeable_state: clean`) against current `main`. This does not show compatibility with the unmerged M1-A branch.

## Commands and results

| Command | Coding agent final report | GitHub CI log on `0a8f8f1` |
| --- | --- | --- |
| `pnpm install --frozen-lockfile` | Pass, lockfile unchanged | Completed; PR does not change `package.json` or `pnpm-lock.yaml` |
| `pnpm test` | Pass, 157 tests | 5 test files passed; 157 passed (157) |
| `pnpm build` | Pass (`tsc` + Vite) | `tsc && vite build`; built in 390 ms |
| `pnpm dev` | Serving on port 5173 | Not run by CI |

The coding agent also ran incremental `npx tsc` and `npx vitest run` checks and captured preview screenshots and a video with a headless browser. The saved transcript omits most raw command output, so local results above come from the agent's final report. This handoff author did not rerun the commands locally.

Preview: `pnpm dev`, then `await import('/src/app/animPreview.ts')`. Neither animation test file imports the preview harness.

## Exact M1-B changed-file list (44; all allowed)

GitHub lists 44 changed files (+5581 −188) in 4 commits. **No allowed-files violations.** Every path was checked against both the broader sets given for this handoff and the exact file list in 015 Ticket M1-B. `src/sim/worldSnapshot.ts` and all other `src/sim/**` files are untouched. `package.json`, `pnpm-lock.yaml`, and CI files are unchanged. The current M1-A PR #5 file list shares no paths with PR #6 and does not change `package.json` or the lockfile.

- `data/anim/animStates.json` (added, +71 −0)
- `data/anim/clips/caught.json` (added, +16 −0)
- `data/anim/clips/escaped.json` (added, +19 −0)
- `data/anim/clips/failFall.json` (added, +15 −0)
- `data/anim/clips/idle.json` (added, +14 −0)
- `data/anim/clips/jump.json` (added, +14 −0)
- `data/anim/clips/land.json` (added, +17 −0)
- `data/anim/clips/run.json` (added, +22 −0)
- `data/anim/clips/slide.json` (added, +15 −0)
- `data/anim/clips/slideStop.json` (added, +22 −0)
- `data/anim/clips/standUp.json` (added, +20 −0)
- `data/anim/clips/tiredLook.json` (added, +22 −0)
- `data/anim/clips/vaultFast.json` (added, +18 −0)
- `data/anim/clips/vaultFromSlide.json` (added, +18 −0)
- `data/anim/clips/vaultSlow.json` (added, +20 −0)
- `data/anim/clips/walk.json` (added, +20 −0)
- `data/anim/clips/wallRunFast.json` (added, +21 −0)
- `data/anim/clips/wallRunSlow.json` (added, +26 −0)
- `data/anim/rig.json` (added, +34 −0)
- `fixtures/snapshots/caught.json` (added, +102 −0)
- `fixtures/snapshots/escaped.json` (added, +101 −0)
- `fixtures/snapshots/fail-early-jump.json` (added, +135 −0)
- `fixtures/snapshots/fail-slide-stop.json` (added, +258 −0)
- `fixtures/snapshots/fall-off-course.json` (added, +63 −0)
- `fixtures/snapshots/jump-land.json` (added, +117 −0)
- `fixtures/snapshots/locomotion.json` (added, +191 −0)
- `fixtures/snapshots/slide-stop-vault.json` (added, +112 −0)
- `fixtures/snapshots/slide.json` (added, +75 −0)
- `fixtures/snapshots/vault-fast.json` (added, +60 −0)
- `fixtures/snapshots/vault-slow.json` (added, +87 −0)
- `fixtures/snapshots/wall-run-fast.json` (added, +86 −0)
- `fixtures/snapshots/wall-run-slow.json` (added, +110 −0)
- `src/anim/animFsm.test.ts` (added, +363 −0)
- `src/anim/animFsm.ts` (added, +566 −0)
- `src/anim/clips.ts` (added, +288 −0)
- `src/anim/index.ts` (added, +22 −0)
- `src/anim/rig.ts` (added, +333 −0)
- `src/anim/samplePose.test.ts` (added, +402 −0)
- `src/anim/samplePose.ts` (added, +816 −0)
- `src/app/animPreview.ts` (added, +290 −0)
- `src/render/drawSkeleton.ts` (added, +124 −0)
- `src/render/drawWorld.ts` (modified, +288 −82)
- `src/render/index.ts` (modified, +3 −2)
- `src/render/silhouette.ts` (modified, +165 −104)

## M1-B acceptance checks (015)

1. **PASS** — Fixture snapshot stream advances `moveProgress` / `stateId` → pose updates. `src/anim/samplePose.test.ts` checks that fixture frames advance and that joints change within every visited state (`$id changes the joints within every state it visits`). `src/anim/animFsm.test.ts` checks `%s moves its joints and keeps them inside the rig limits` for every clip and `drives a move by moveProgress`. CI passed all tests.
2. **PASS** — `data/anim/clips/{slideStop,vaultSlow,vaultFast,wallRunSlow,wallRunFast,tiredLook}.json` exist, and `data/anim/animStates.json` maps each of those states to its own clip. A `vaultSlow` transition from `slideStop` maps to `vaultFromSlide`. `animFsm.test.ts` checks that each distinct state has its own clip and that no two clips move alike.
3. **PASS** — Contact placement. 015 words this as placement on `handPlant`/`footPlant` events; 019 / D025 supersedes that wording, so placement follows the continuous contact fields. `data/anim/animStates.json` documents `ik.toleranceM: 0.03` and `ik.contactRampS: 0.05`. In `samplePose.test.ts`, hand-contact tests for vault and wall-run fixtures and the foot test on `jump-land.json` assert within 0.03 m. Those tests cover the first hand contact of each fixture. Two other tests, the hand contact with events removed and the parameterized walking foot plant, assert the looser `toleranceM + 0.02` (0.05 m).
4. **PASS** — `src/render/drawWorld.ts` draws solids and the skeleton from the snapshot; `samplePose.test.ts` draws every fixture through `drawWorld` with a fake context. The only sim import in the changed files is `import type { WorldSnapshot } from '../sim/types.ts'` in `drawWorld.ts`. `src/render/index.ts` still exports `export function drawWorld(ctx: CanvasRenderingContext2D, snapshot: WorldSnapshot): void`. Compared with base `main`, only the second parameter's local name differs (`snap` → `snapshot`); the types and arity are the same.
5. **PASS** — CI on the current head passed `pnpm test` (157 tests) and `pnpm build`. All 44 files in the GitHub PR file list are allowed.
6. **PASS** — As reported by the coding agent only. It reported that run, slide, slide-stop, both vaults, both wall runs, fail fall, stand-up, and the tired look read as different silhouettes. The PR links preview stills (`run_pose.png`, `slide_pose.png`, `slide_stop_pose.png`, `slide_stop_vault_pose.png`, `wall_run_slow_pose.png`, `wall_run_fast_pose.png`, `fail_fall_pose.png`, `tired_look_pose.png`) and `preview_named_parkour_motions.webm`. This handoff author did not view those artifacts. Joao's playtest review is not verified and no record of it was found.

## 019 / D025 contract update

- **No `runner.state`.** The relevant changed render, animation, and preview code at the current head reads `stateId`, contacts, and progress. In `src/render/**`, `runner.state` appears only in comments in `drawWorld.ts` saying it is never read. The old destructuring of `state` was removed from `silhouette.ts`. The temporary bridge in `drawWorld.ts` does not read it either.
- **IK and placement from continuous fields.** `latchSimContacts` in `src/anim/samplePose.ts` sets and releases hand and foot locks from `snapshot.runner.contacts.handPlant` and `footPlant`; clip-based limb selection uses the clip phase and clip plants. Events feed only accent triggers. Tests show the hand still reaches a contact with all events removed, and a plant event with a null contact does not create a contact lock.
- **One-shot events deduped by `(tick, type)`.** `takeFreshEvents` in `src/anim/animFsm.ts` walks the whole `events` array in snapshot order and drops repeated `(tick, type)` pairs, within and across snapshots. Fresh events trigger accents defined in `data/anim/animStates.json` (brake, stumble, launch). It also drops any event whose tick is older than the last consumed event tick. Dedupe state resets on the first frame, when time goes backwards, or when the runner moves more than 3 m between snapshots. `animFsm.test.ts` tests ordering, duplicates, multi-step frames, 0-step frames, and restarts. Aggregating events from every sim step is M1-A's responsibility; integration with that producer is not verified.
- **Fixtures.** All 43 events across the 13 fixture files are numeric tick-stamped, and no fixture runner contains `state`. Five frames contain events from more than one tick: four in `jump-land.json` and one in `slide-stop-vault.json` (for example `vaultStart` at tick 75 and `handPlant` at tick 76). Frames with no events carry empty arrays. Sampled fixture tests check tick stamps and event order.
- **`drawWorld(ctx, snapshot)` unchanged.** The public signature, types, arity, and export remain as before (see check 4).

## Local WorldSnapshot mirror and M1-A rebase

- `src/anim/animFsm.ts` lines 30–125 contain a read-only mirror: `SimEventType`, `SimEvent` (with `tick: number`), `HeightClassId`, `RunnerStateId`, `Outcome`, `ContactPoints`, and `WorldSnapshot`. A manual comparison with `src/sim/worldSnapshot.ts` on M1-A PR #5 at `f2b3d2b260d1f4b66a49ccc21d8e7be36e84dda7` found the same fields and union values; only comments differ. This was not a compiled compatibility check.
- `src/anim/index.ts` re-exports `RunnerStateId`, `SimEvent`, and `WorldSnapshot` from the mirror. `src/anim/samplePose.ts` and `src/anim/samplePose.test.ts` import mirrored types from `animFsm.ts`.
- `src/render/drawWorld.ts` has a temporary "MAIN BRIDGE": `MainSnapshot`, `stampEvents`, `groundedOn`, `mainStateId`, and `toContractSnapshot`, plus `MAIN_DT`, `MAIN_SLIDE_HITBOX_M`, and `previousMainState`. When `stateId` is missing, it infers a state from outcome, hitbox height, grounding, and speed. Even when `stateId` exists, it copies the snapshot and fills defaults, including a synthesized tick for events without one.

On the rebase after M1-A merges:

1. Replace the mirror with type-only imports/re-exports from `src/sim/worldSnapshot.ts`, keeping the existing exports of `src/anim/index.ts` working.
2. Delete the whole bridge and pass the incoming snapshot directly to pose sampling and drawing, keeping `drawWorld(ctx: CanvasRenderingContext2D, snapshot: WorldSnapshot): void`. `drawWorld` currently imports its public `WorldSnapshot` type from `../sim/types.ts`; M1-A re-exports the published snapshot there intersected with the deprecated optional `state` shim.
3. Revisit the test casts marked as needed while the seam is typed for the old snapshot (`samplePose.test.ts`, `drawWorld` tests).
4. Check fixtures against the published types and rerun `pnpm test` and `pnpm build`, then test the integrated M1-A main/loop.

## Flagged gaps

- Integration with real M1-A snapshots is not verified. The coding agent reported that fixtures are scripted, not recorded from the sim, and that contact duration, whether a wall run tops out or drops, and the real M1-A trajectories were unknown.
- The Producer's brief asked for a unique clip for every state and outcome. 015 lists no separate `fall` or `lost` clip. `fall` reuses `jump`, driven by vertical speed; `lost` holds the tired-look ending or, after some states, reuses `jump`. Open question for the Architect: accept these shared clips or allow new clip files.
- Contact tolerance: two contact tests allow 0.05 m rather than the documented 0.03 m (check 3). Which tolerance is required is an open question.
- The coding agent noted during an intermediate visual check that the slide-stop-vault body looked slightly floaty while remaining readable. No later note in the transcript confirms whether that specific observation was resolved.
- Until M1-A merges, main uses S / Down for slide, while the placeholder on-screen hint lists the M1 controls (C / Down), according to the coding agent. `drawWorld.ts` marks its palette and on-screen strings as placeholders.
- Camera scale stays at 40 px/m to match the debug overlay, per the coding agent.
- Deduplication drops any older-tick event, not only exact duplicate pairs. This relies on D025's ordered delivery.
- Originality: the PR describes original skeletal animation and contains only TypeScript and JSON files. Originality of the motion itself was not independently verified.
- Preview artifacts are on the cloud agent and, per the coding agent, open only for people with access to that agent.

## Scope note

PR #6 remains open and unmerged. No sim, input, package, lockfile, or CI changes.

