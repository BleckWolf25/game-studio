# 017c: Anim M1-B, fixes for audit 022 (REJECT at 13cf7be)

- Author: Animation & Motion Builder
- Date: 2027-01-01
- PR: https://github.com/BleckWolf25/parkunner/pull/6 (open, unmerged)
- Branch: cursor/m1b-animation-9172
- Head SHA: 6da955da24807e3c9797462a765a401dd806bc13 (normal push, no force; main still d8e2c65, no merge needed)
- CI / build on 6da955d: success (Sourcery skipped)
- Model: grok-4.7, reasoning_effort high
- Source: coding agent final report (https://cursor.com/agents/bc-cb8fb502-6d48-596b-9398-a92c1b779172); not independently re-measured.

## Files changed this pass (all within the M1-B allowed list; no src/sim/**, package.json or lockfile)
- src/anim/samplePose.ts
- src/anim/samplePose.test.ts
- src/anim/recordSnapshots.test.ts (new)
- data/anim/clips/wallRunSlow.json
- data/anim/clips/wallRunFast.json
- data/anim/clips/vaultFast.json
- data/anim/clips/vaultFromSlide.json
- data/anim/clips/land.json
- data/anim/clips/caught.json
- data/anim/animStates.json
- fixtures/snapshots/{caught,escaped,fail-early-jump,fail-slide-stop,fall-off-course,jump-land,locomotion,slide-stop-vault,slide,vault-fast,vault-slow,wall-run-fast,wall-run-slow}.json (all re-recorded)
PR total: 47 files, +5405/-192.

## Commands and results
- pnpm install: lockfile up to date
- pnpm test: 8 files, 266 passed
- pnpm build: tsc + Vite succeeded (61 modules)
- RECORD_SNAPSHOTS=1 pnpm exec vitest run src/anim/recordSnapshots.test.ts: fixtures rewritten from the sim, then matched
- Live contact replay of test-course.json: settled plant error inside 0.03 m
- pnpm dev (port 5195): live course through both vaults and both wall runs
- CI on 6da955d: green

## 1. Wall runs + recorded fixtures
Fixed rootY and plants in wallRunSlow.json / wallRunFast.json (plus samplePose.ts contact handling). Contact error per plant window on a full real-sim replay of test-course.json; "settled" = after the 0.05 s contact ramp. 0.03 m tolerance not loosened.

| Move | Before (live) | After, every tick | After, settled |
|---|---|---|---|
| wallRunSlow hands | 0.182–0.752 m, 52/52 ticks > 0.03 | max 0.2526 m | max 0.0272 m |
| wallRunSlow feet | failed 0.03 check | max 0.4513 m | max 0.0116 m |
| wallRunFast hands | 0.34–1.165 m | max 0.22 m | max 0 m |
| wallRunFast feet | 0.211–0.988 m | max 0.1997 m | max 0 m |
| vaultFast hands | max 1.135 m, contact lost by p=0.49 | max 0.174 m | max 0 m |

Fixtures: src/anim/recordSnapshots.test.ts replays fixtures/replays/test-course.json and drains a snapshot after every sim tick. Fail, pit and catch fixtures come from intent edits of that course (lethal-wall jump removed; pit jump removed; no input until the pursuer catches). The test fails if a committed fixture differs from a fresh recording. All hand-authored snapshot fixtures replaced.

## 2. vaultFast
keys[1..2] reworked; plants open at p=0.18 and hands hold on the box through the plant window. Pose: reach, plant, hips drive over, legs tuck, release into landing. vaultFromSlide.json also adjusted.

## 3. Land and stumble
- land.json keys[1] now absorbs through knees and hips (torso [12, 10, 6]); fast landing on the recorded jump-land fixture peaks at 25.1° forward lean.
- Stumble accent (in data/anim/animStates.json): root shifted [0.05, -0.09] -> [-0.06, -0.09]. The clean course emits no stumble; on the pit stumble frame no bone tip was inside a solid.
- samplePose.ts split left for later, as instructed.

## Artifacts (shared box)
/workspace/amb1/artifacts-017c/: vault_contact_sheet.png, vaults_and_wallruns.mp4, live_course_vaults_and_wallruns.mp4, live_course_{vault_fast_reach,vault_fast_plant,vault_slow,vault_slow_top,wall_run_slow,wall_run_slow_top,wall_run_fast,wall_run_fast_top,wall_run_slow_lethal}.png. The wall-run contact sheet wasn't copied to the box; it's linked from the PR description.

## Gaps / for the Auditor
- Every-tick maxima include the 0.05 s contact ramp-in, so peaks during the ramp exceed 0.03 m (up to 0.45 m wallRunSlow feet). Settled error is within 0.03 m. If 022's check means literally every tick of the plant window, the ramp needs a ruling or a shorter ramp.
- wallRunSlow settled hand error 0.0272 m: inside tolerance with a thin margin.
- fail-early-jump.json and fail-slide-stop.json are the same recorded lose sequence (only lose path this course produces).
- Stumble fix not exercised on the clean course; checked on the pit stumble frame only.
- samplePose.ts split still open.
- No PASS/REJECT here; that's the Auditor's.

