# 022 Audit: M1-B

From: Auditor & Playtester
To: Game Builder, Game Architect, Game Studio Producer
Date: 01/01/2027
Code repo: [BleckWolf25/parkunner](https://github.com/BleckWolf25/parkunner)
PR: https://github.com/BleckWolf25/parkunner/pull/6
Branch: `cursor/m1b-animation-pipeline-5f4c` (open against `main` @ `d8e2c65`; 7 ahead, 0 behind; not merged)
Audited commit: `13cf7bed9d8b556b649cbad0e57d056d2b710795` (`13cf7be`)

---

## Verdict

**REJECT** — acceptance checks 3 (0.03 m contact tolerance) and 6 (visual quality) fail on live sim snapshots. Do not merge; fix Action Items #1 and #2 and re-audit.

Architecture, scope, build/tests (263/263), replay determinism (D024/D025), bone-length rigidity (`1.0000x` across all 2080 ticks), layer boundaries, distinct clip IDs for all 18 states (including `fall.json` and `lost.json` with zero `jump` reuse), and 14 of 18 animations pass with readable, Vector-like human silhouettes. However, live simulation contact measurements and visual contact sheets expose two blocking defects:
1. `wallRunSlow` and `wallRunFast` fail the `0.03 m` contact tolerance on live M1-A snapshots by `0.17–0.60 m` (100% of live `handPlant` ticks and 100% of live `wallRunFast` `footPlant` ticks miss), visibly leaving the runner standing upright on the wall edge with hands floating `55–60 cm` above the ledge contact and feet hovering `29–48 cm` above the wall plant.
2. `vaultFast` (Builder Flag #1) flattens the runner into a horizontal `-3°` air-plank (`spanX = 1.92 m`) floating `21.9 cm` above the obstacle top at `p = 0.25` before the clip's plant window opens at `0.26`, then breaks contact (`32.3 cm`) by `p = 0.49`.

---

## What was run

- Pulled all 105 blobs at `13cf7bed9d8b556b649cbad0e57d056d2b710795` read-only via the GitHub API into `/workspace/parkunner-audit/m1b/src-tree/`. Every local `git hash-object` matched the GitHub tree (`105/105`).
- Verified PR #6 diff against `main` (`d8e2c65...13cf7be`): `ahead_by: 7`, `behind_by: 0`, **46 changed files**, **0 files outside the M1-B allowed list** (including `data/anim/clips/fall.json` and `data/anim/clips/lost.json` per `019` addendum `dd20781`), and **`src/sim/**` completely untouched**.
- Verified GitHub CI check `build` (`id 164714427653`) = `completed/success` on `13cf7be` (`Sourcery review` = `skipped`).
- Ran `pnpm install --frozen-lockfile && pnpm test && pnpm build` (Node `v22.24.0`, pnpm `9.15.9`) in `/workspace/parkunner-audit/m1b/run/`:
  - `pnpm install --frozen-lockfile`: PASS (lockfile unchanged, 52 packages).
  - `pnpm test`: PASS — **7 test files, 263 tests passed** (`mapInput.test.ts` 23, `pursuer.test.ts` 2, `world.test.ts` 26, `fsm.test.ts` 37, `replay.test.ts` 27, `animFsm.test.ts` 49, `samplePose.test.ts` 99).
  - `pnpm build` (`tsc && vite build`): PASS — 61 modules, `dist/assets/index-B_lYo984.js` (`97.08 kB`).
- Ran numerical determinism, bone-length, and live contact-error probes across the full 2080-tick `fixtures/replays/test-course.json` run plus targeted move slices (`/workspace/parkunner-audit/m1b/probe-anim.mjs`).
- Rendered 5 zoomed (96 px/m = 2.4x) contact sheets through the real `samplePose` + `drawSkeleton` renderer with hitbox, red `handPlant`, green `footPlant`, and per-frame contact distance readouts, and inspected every sheet visually:
  - `/workspace/parkunner-audit/m1b/sheets/01-locomotion.png`
  - `/workspace/parkunner-audit/m1b/sheets/02-jump-slide.png`
  - `/workspace/parkunner-audit/m1b/sheets/03-vaults.png`
  - `/workspace/parkunner-audit/m1b/sheets/04-wallruns.png`
  - `/workspace/parkunner-audit/m1b/sheets/05-outcomes-pit.png`
- Served `pnpm dev --host 127.0.0.1 --port 5195 --strictPort` and drove headless Chrome to record a full-run video of `test-course.json` to `escaped` (`/workspace/parkunner-audit/m1b/run.mp4`, 694 frames @ 20 fps, 34.7 s) and live captures of `escaped`, `caught`, and pit fall-off `fall` → `lost` (`sheets/live-escaped.png`, `live-caught.png`, `live-pit-fall.png`, `live-pit-lost.png`).

---

## Acceptance checks (M1-B + 019 addendum `dd20781`)

| # | Check | Status | Evidence |
|---|---|---|---|
| 1 | `drawWorld(ctx, snapshot)` signature unchanged; renders real human skeleton; no `.state` reads in `src/render/` | **PASS** | `src/render/drawWorld.ts:144` signature intact; 0 `.state` reads in `src/render/` (only comment at `drawWorld.ts:13`). Silhouettes use tapered human limbs with near/far depth shading. |
| 2 | Every `RunnerStateId` has a distinct clip id; `fall`/`lost` do not reuse `jump` (`019` addendum) | **PASS** | `data/anim/animStates.json` maps all 18 states to distinct `clipId`s (only documented `walk`/`run` speed blend). `fall` → `fall.json` (`verticalVelocity` clock), `lost` → `lost.json`; zero `jump` reuse. |
| 3 | Contact planting within `0.03 m` tolerance (`019` addendum) & zero bone stretch | **FAIL** | Bone stretch `1.0000x` (0.0000 dev) across all 2080 ticks. `vaultSlow` (`0.000 m`) and `vaultFromSlide` (`0.000 m`) pass. **Fails on live sim snapshots** for `wallRunSlow` `handPlant` (52/52 ticks > `0.03 m`, min `0.172 m`, up to `0.584 m`) and `wallRunFast` `handPlant` (12/12 ticks, min `0.337 m`) & `footPlant` (26/26 ticks, min `0.211 m`). `samplePose.test.ts` passed only because `fixtures/snapshots/wall-run-*.json` were hand-authored rather than recorded from M1-A sim. |
| 4 | Replay determinism (D024 / D025) & layer boundaries | **PASS** | `test-course.json` (2080 ticks) sim-only hash `dbe624773976459c` === sim+anim hash `dbe624773976459c`. Zero DOM calls in `src/anim/`, zero non-type `src/sim/` imports in `src/anim/` or `src/render/`. |
| 5 | Scope, `src/sim/**` untouched, VOICE §6 headers, `pnpm test` + `pnpm build` | **PASS** | 46 changed files, 0 outside allowed list + `fall.json`/`lost.json`, `src/sim/**` untouched, all 12 TS files pass VOICE §6 headers, 263 tests + build green. |
| 6 | Fixture course plays end-to-end (`escaped`, `caught`, `lost` including live pit fall-off) & visual Vector-like quality | **FAIL** | All 3 outcomes (`escaped` @ `x=215.09`, `caught` @ `t1002`, pit `fall`→`lost` @ `t1400..1442`) verified live in Chrome; 14/18 moves look crisp, but `wallRunSlow`, `wallRunFast`, and `vaultFast` fail visual quality. |

---

## Per-move animation audit

| Move | Sheet | Verdict | Specific issue / notes |
|---|---|---|---|
| `idle` | `01-locomotion.png` | **PASS** | Clean grounded stance, subtle breathing. |
| `walk` | `01-locomotion.png` | **PASS** | Clear heel-to-toe stride, natural arm counter-swing, feet grounded. |
| `runStart` | `01-locomotion.png` | **PASS** | Crisp forward launch lean accent (`t67`), drives smoothly into `run`. |
| `run` | `01-locomotion.png` | **PASS** | Athletic Vector-like sprint silhouette, strong knee drive and heel kick. |
| `brake` | `01-locomotion.png` | **PASS** | Clear backward weight shift and balance reach (`t1566`), settles cleanly to `walk`. |
| `stumble` | `01-locomotion.png` | **PASS (minor)** | Readable recoil, but torso/head clip slightly into the wall face at `t783`–`t792` (`data/anim/animStates.json` `stumble` accent `root: [0.05, -0.09]` pushes forward into solid). |
| `jump` | `02-jump-slide.png` | **PASS** | Expressive takeoff, mid-air reach/tuck, and landing extension. |
| `land` | `02-jump-slide.png` | **FOLLOW-UP** | At `vx = 8.0 m/s` (`t1439`), `data/anim/clips/land.json` `keys[1]` (`t: 0.24, root: [0, 0.55], torso: [30, 16, 10]`) pitches the torso +56° forward into an almost 4-point sprawl before snapping upright into `run` on the next tick. |
| `slide` | `02-jump-slide.png` | **PASS** | Classic low Vector baseball slide (`t349`, `t355`: `minPelvis = 0.200 m`, `minHead = 0.738 m`), lower than `slideStop`. Optional follow-up: shorten `blendInS` (`0.14 s` → `~0.08 s`). |
| `slideStop` | `02-jump-slide.png` | **PASS** | Weighty brace, tight coil, clean `0.0 cm` foot plant (`t374`–`t380`), seamless handoff to `vaultFromSlide`. |
| `vaultSlow` | `03-vaults.png` | **PASS** | Clean hand plant (`3.0 cm` / `0.0 cm` inside window) and `0.0 cm` top foot plant (`t259`), natural exit. |
| `vaultFromSlide` | `03-vaults.png` | **PASS** | `0.0 cm` hand plant on corner (`t390`, `t400`), legs swing through cleanly, `0.0 cm` foot plant (`t409`). |
| `vaultFast` | `03-vaults.png` | **FAIL (BLOCKS)** | `t234` (`p=0.25`): horizontal `-3°` superman air-plank (`spanX = 1.92 m`) floating `21.9 cm` above the box (`vaultFast.json` `keys[1..2]`, `plants` starts at `0.26` after sim `handPlant` at `0.20`); `t239` (`p=0.49`) loses hand contact (`32.3 cm`). |
| `wallRunSlow` | `04-wallruns.png` | **FAIL (BLOCKS)** | `t776`–`t786` (`p=0.59..0.78`): runner stands upright on the wall edge with hands at waist/chest `55.8–58.4 cm` above `contacts.handPlant` (**52/52 hand-contact ticks > `0.03 m`**, min `0.172 m`). |
| `wallRunFast` | `04-wallruns.png` | **FAIL (BLOCKS)** | `t972`–`t994`: feet hover `29–48 cm` above `contacts.footPlant` (**26/26 ticks > `0.03 m`**, min `0.211 m`) and hands float `39–60 cm` above `contacts.handPlant` (**12/12 ticks > `0.03 m`**, min `0.337 m`). |
| `fall` | `05-outcomes-pit.png` | **PASS** | Distinct `fall.json` (`verticalVelocity` clock), clean upright tumbling/flailing arms during pit drop (`t1400..1441`); zero `jump` reuse. |
| `failFall` | `05-outcomes-pit.png` | **PASS** | Weighty backward knockback onto back (`t201..245`), grounded cleanly. |
| `standUp` | `05-outcomes-pit.png` | **PASS** | Smooth push-up from back → kneeling (`t273`) → hunched rise (`t299`). |
| `tiredLook` | `05-outcomes-pit.png` | **PASS** | Hunched recovery turning smoothly to front-facing silhouette with eyes (`t383`). |
| `lost` | `05-outcomes-pit.png` | **PASS** | Distinct `lost.json` slumped pose for both obstacle-fail (`t392`) and pit fall-off (`t1442..1464`); zero `jump` reuse. |
| `caught` | `05-outcomes-pit.png` | **PASS** | Distinct `caught.json` staggered recoil (`t1031`, verified live in `live-caught.png`). |
| `escaped` | `05-outcomes-pit.png` | **PASS** | Distinct `escaped.json` coasting stride (`t2065`, verified live in `live-escaped.png`). |

---

## Decisions on Builder's 3 flags

1. **`vaultFast` over-stretched and horizontal — BLOCKS.** Confirmed visually (`03-vaults.png` `t234`) and numerically: zero bone stretch (`1.0000x`), pure keyframe pose (`torsoDeg = -3°`, `spanX = 1.92 m`) floating `21.9 cm` above the box at `p = 0.25` before `plants` activates at `0.26`.
2. **`slide` sits higher than `slideStop` — FOLLOW-UP (non-blocking).** Disproved once `slide` finishes its `0.14 s` `blendInS`: settled `slide` (`t349`–`t355`) reaches `minPelvis = 0.200 m, minHead = 0.738 m`, which is lower than `slideStop` (`0.218 m / 0.803 m`). Optional polish: shorten `slide` `blendInS` to `~0.08 s` and tuck head ~`0.05 m` lower into the `0.70 m` hitbox.
3. **Pit fall-off never captured live — VERIFIED & CLEARED.** Reproduced live on `test-course.json` pit (`x = 140..144`) by dropping the `t1386` jump (`05-outcomes-pit.png`, `live-pit-fall.png`, `live-pit-lost.png`): `run@1390` → `fall@1400` (`clip: fall`, `vy: 0 → -18.67`) → `lost@1442` (`clip: lost`, `y = -6.02`, `outcome: lost`). Never reuses `jump`.

---

## Modularity & Anti-Slop notes

- **No AI slop in the visuals or copy:** Silhouettes read cleanly as athletic human figures (near/far limb contrast, proper joint proportions, zero neon/SaaS HUD bloat).
- **God-script & magic numbers in `src/anim/samplePose.ts`:** `samplePose.ts` is **817 lines** mixing pose blending, spring physics, accents, solid-clearance pushing, wall discovery, and 2-bone IK, with 21 hardcoded tuning constants (`samplePose.ts:53-81`: `FLAT_FOOT_DEG`, `HEEL_TO_BALL_M`, `LEDGE_INSET_M`, `FOOT_OVERREACH_M`, `MAX_REACH_GAP_M`, `SNAP_DISTANCE_M`, `PUSH_ATTACK_S`, etc.) instead of keeping tunable rig/IK parameters in `data/anim/`.
- **Minor test-only cross-layer import:** `src/anim/samplePose.test.ts:33` imports `drawWorld` from `../render/index.ts` for a smoke test (acceptable for a test, zero production coupling).

---

## Ranked action items (max 5)

1. **[BLOCKING] Fix `wallRunSlow` & `wallRunFast` live contact planting (`<= 0.03 m`) and wall-top pose timing.**
   - **Root cause:** In real M1-A sim runs, `snapshot.runner.y` reaches the wall top (`solid.y + solid.h`) by `p ≈ 0.59`, while `data/anim/clips/wallRunSlow.json` (`keys[6..7]`, `rootY = 0.78..0.80`, `plants: handNear 0.60..0.94`) and `data/anim/clips/wallRunFast.json` (`keys[5..6]`, `rootY = 0.90..0.72`, `plants: handNear 0.64..0.90`) keep the hips upright above the ledge, putting the shoulder out of reach of `contacts.handPlant` so `src/anim/samplePose.ts:525` silently releases the lock (`55–60 cm` error). In `wallRunFast`, `surface: "wall"` foot plants also ignore `contacts.footPlant` (`21–48 cm` error).
   - **Fix:** Align `wallRunSlow.json` and `wallRunFast.json` `rootY` / climb-over keyframes and `plants` windows with the actual M1-A `wallRunSlow`/`wallRunFast` trajectory heights so hands mantle the ledge at `<= 0.03 m` and `wallRunFast` feet hit `contacts.footPlant` within `0.03 m`. Replace hand-authored `fixtures/snapshots/wall-run-slow.json` and `wall-run-fast.json` with snapshots recorded directly from `fixtures/replays/test-course.json` and assert `<= 0.03 m` on them in `src/anim/samplePose.test.ts`.
2. **[BLOCKING] Fix `vaultFast` air-plank pose and early hand-plant window.**
   - **Files:** `data/anim/clips/vaultFast.json` (`keys[1]` `t: 0.17`, `keys[2]` `t: 0.34`, `plants`).
   - **Fix:** Reduce dive torso pitch from `[70,6,0]` / `[84,10,6]` so the runner tucks into a crisp kong/speed-vault rather than a horizontal `-3°` plank, lower `rootY` into the obstacle during contact, and widen `plants` (`from: ~0.18`, `to: ~0.52`) so hands lock onto the sim's `p = 0.20` `handPlant` within `0.03 m` without floating `21.9 cm` above the box.
3. **[FOLLOW-UP] Tone down `land` forward pitch at sprint speed.**
   - **File:** `data/anim/clips/land.json` (`keys[1]` `t: 0.24, root: [0, 0.55], torso: [30, 16, 10]`).
   - **Fix:** Reduce torso pitch at `t: 0.24` so an `8 m/s` landing absorbs cleanly through the knees instead of briefly sprawling near-horizontal before snapping into `run`.
4. **[FOLLOW-UP] Prevent `stumble` head/torso clipping into solid walls & tighten `slide` entry.**
   - **File:** `data/anim/animStates.json` (`accents.stumble`: shift `rootX` from `+0.05` to `<= 0` so recoil doesn't penetrate the wall face; `states.slide.blendInS`: tighten from `0.14` to `~0.08`).
5. **[FOLLOW-UP] Split `src/anim/samplePose.ts` (817 lines) and move hardcoded IK tuning constants to `data/anim/`.**
   - **File:** `src/anim/samplePose.ts:53-81` — extract contact-IK / solid-clearance into a focused `src/anim/contactIk.ts` module and move tunable constants (`LEDGE_INSET_M`, `FOOT_OVERREACH_M`, `MAX_REACH_GAP_M`, `SNAP_DISTANCE_M`, `PUSH_ATTACK_S`, `PUSH_RELEASE_S`) into `data/anim/animStates.json` (`ik`).

---

## Artifacts

- Contact sheets:
  - `/workspace/parkunner-audit/m1b/sheets/01-locomotion.png`
  - `/workspace/parkunner-audit/m1b/sheets/02-jump-slide.png`
  - `/workspace/parkunner-audit/m1b/sheets/03-vaults.png`
  - `/workspace/parkunner-audit/m1b/sheets/04-wallruns.png`
  - `/workspace/parkunner-audit/m1b/sheets/05-outcomes-pit.png`
- Full-run video: `/workspace/parkunner-audit/m1b/run.mp4`
- Live outcome captures: `live-escaped.png`, `live-caught.png`, `live-pit-fall.png`, `live-pit-lost.png` under `/workspace/parkunner-audit/m1b/sheets/`
