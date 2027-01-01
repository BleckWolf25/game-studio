# 020 Audit: M1-A

From: Auditor & Playtester
To: Game Builder, Game Architect, Game Studio Producer
Date: 01/01/2027
Code repo: [BleckWolf25/parkunner](https://github.com/BleckWolf25/parkunner)
PR: https://github.com/BleckWolf25/parkunner/pull/5
Branch: `cursor/m1a-sim-input-replay-0786` (open against `main` @ `5db78d8`; not merged)
Audited commit: `f2b3d2b260d1f4b66a49ccc21d8e7be36e84dda7` (`f2b3d2b`; supersedes `71c5f0f`)

---

## Verdict

**PASS**

All 8 M1-A acceptance checks and the D025/D026 rulings in `019-architect-m1-rulings.md` pass. PR #5 changes 45 files vs base `5db78d8` (11 files in the `71c5f0f..f2b3d2b` follow-up commit), all strictly within the M1-A allowed list, with `src/render/**`, `data/levels/**`, and lockfiles untouched. CI check `build` (`164705969492`) is green on `f2b3d2b`, all 115 tests pass, replays are bit-for-bit deterministic across repeated runs and fresh processes, and headless Chrome playtesting verified controls, moves, overlay, restart, and pursuer catch.

## What was run

- Pulled all 60 blobs at `f2b3d2b260d1f4b66a49ccc21d8e7be36e84dda7` read-only via the GitHub API into `/workspace/parkunner-audit/m1a/src-tree/`. Every local `git hash-object` matched the GitHub tree (`ALL_MATCH_F2B3D2B`). Diffed against `71c5f0f` (11 files) and base `5db78d8` (45 files).
- Confirmed GitHub check runs for `f2b3d2b`: `build` (`id: 164705969492`) = `completed / success`; `Sourcery review` = `skipped`.
- Local install, test, and build with Node `v22.24.0` and pnpm `9.15.9` in `/workspace/parkunner-audit/m1a/run/`:
  - `pnpm install --frozen-lockfile`: exit 0, lockfile unchanged (52 packages).
  - `pnpm test`: exit 0 — 5 test files, 115 tests passed (`mapInput.test.ts` 23, `pursuer.test.ts` 2, `world.test.ts` 26, `fsm.test.ts` 37, `replay.test.ts` 27).
  - `pnpm build` (`tsc && vite build`): exit 0 — 34 modules transformed, `dist/index.html` (0.62 kB), `dist/assets/index-Dr5nilFL.js` (40.43 kB).
- Direct Node sim probe (`/workspace/parkunner-audit/m1a/probe-sim.mjs`) run via `node --experimental-strip-types` across multiple fresh processes: verified D025 fake-clock event buffer/drain and mid-buffer restart, snapshot copy isolation, all 9 replay fixtures (3x in-process + cross-process SHA-256 hashes), D017 double-tap window edges, and high-wall jump timing sweep.
- Headless Chrome hand-style playtest (`/workspace/parkunner-audit/m1a/playtest-chrome.mjs`, `puppeteer-core` + `/usr/bin/google-chrome`) against `pnpm dev --host 127.0.0.1 --port 5193 --strictPort`: real `keydown`/hold/`keyup` taps, measured double-tap windows (`143 ms` vs `363 ms`), Backquote and `?debug` overlay toggles, Space jump, C slide, auto vault with contact markers, KeyR restart, and pursuer catch.
- Evidence saved under `/workspace/parkunner-audit/m1a/`: `build-f2b3d2b.log`, `playtest.log`, `vite.log`, `probe-sim.mjs`, `playtest-chrome.mjs`, `tree-blobs-f2b3d2b.txt`, `local-blobs-f2b3d2b.txt`, `NOTES-71c5f0f.md`, and `shots/01..10.png`.

## Scope: changed files vs allowed list

- **Base `5db78d8` → Head `f2b3d2b`:** 36 base blobs → 60 head blobs; **45 changed files**, **0 outside the M1-A allowed list** (`015-architect-m1-vector-movement.md`). Only allowed file untouched: `src/data/loadLevel.ts`.
- **Delta `71c5f0f` → `f2b3d2b`:** **11 files**, all on the allowed list: `src/app/debugOverlay.ts`, `src/app/loop.ts`, `src/sim/fsm.ts`, `src/sim/index.ts`, `src/sim/pursuer.test.ts`, `src/sim/replay.test.ts`, `src/sim/tick.ts`, `src/sim/types.ts`, `src/sim/world.test.ts`, `src/sim/world.ts`, `src/sim/worldSnapshot.ts`.
- `src/render/**`, `src/anim/**`, `data/anim/**`, `data/levels/**`, `fixtures/snapshots/**`, `package.json`, and `pnpm-lock.yaml` are byte-identical to base.

## Acceptance checks (015 M1-A + 019 rulings)

| # | Check | Result | Evidence |
| --- | --- | --- | --- |
| 1 | Slide-into `low`/`mid`/`high` → `slideStop` then auto vault/jump with zero intent after | **PASS** | `slide-into-low` & `slide-into-mid`: last intent tick 176 → `slideStop@176(vx=6.73)` → `vaultSlow@201(vx=0)` → `fall@239(vx=3.20)` → `walk`. `slide-into-high`: last intent tick 176 → `slideStop@176` → auto `jump@201(vy=11)` → `wallRunSlow@202`. |
| 2 | Too-high / `lethal` → `failFall` → `standUp` → `tiredLook` → `lost` + `lose` event | **PASS** | `slide-into-lethal`: `failFall@201` → `standUp@246` → `tiredLook@300` → `lost@384` (1 `lose` @ tick 384). `early-jump-lethal`: `failFall@179` → `standUp@224` → `tiredLook@278` → `lost@362` (1 `lose` @ tick 362). `pursuer.ts:27-35` blocks `caught` during lose sequence. |
| 3 | Early jump → `wallRunSlow`; late-close → `wallRunFast` (or none/slow per table) | **PASS** | High-wall sweep: `10.58 m` (tick 100) lands before wall → `idle@179` (no wall run); `3.91 m` (tick 150, `early-jump-high`) → `wallRunSlow@179`, exits `vx=3.20` at tick 233; `0.58 m` (tick 175) / `late-jump-high` → `wallRunFast@179`, exits `vx=7.50` at tick 208; `0.18 m` (tick 178) → `wallRunSlow@179`. |
| 4 | Double-tap run inside run area only; brake emits `brakeStart` and ends run | **PASS** | `run-and-brake` + Node probe + Chrome playtest: Shift/ArrowRight double-tap accepted inside run area (`runStart`), ignored outside; single tap and slow double-tap (`0.281 s` Node / `363 ms` Chrome > `0.28 s` window) ignored; exact `0.28 s` accepted; Ctrl/ArrowLeft double-tap emits `brakeStart` and drops to `walk`. |
| 5 | No `vaultPressed` (or `brakePressed`); vault/wall-run from context only | **PASS** | Repo grep for `vaultPressed|brakePressed` across `src/`, `data/`, `fixtures/` returned 0 hits. Key mapping lives solely in `src/input/mapInput.ts:21-25`. |
| 6 | Intent-log replays in `pnpm test`, deterministic within `1e-4` | **PASS** | All 9 replay fixtures matched recorded checkpoints with `0.0 m` max error and identical per-tick SHA-256 hashes across 3 in-process runs and fresh Node processes (`CROSS-PROCESS HASHES MATCH: true`). Zero `Math.random`/`Date.now`/`performance.now` in `src/sim/`. |
| 7 | `worldSnapshot.ts` matches 015 §1.9 + D025; copies; no runtime `state` | **PASS** | Field-for-field match on `WorldSnapshot`, `SimEvent` (with `tick: number`), `RunnerStateId`, `Outcome`, `ContactPoints`. Mutating returned `solids`/`runAreas` did not mutate `world`. `'state' in snap.runner === false`. |
| 8 | `pnpm build` + `pnpm dev` smoke: controls, fail, restart < 1 s, pursuer catch, overlay toggle | **PASS** | Chrome playtest (`shots/01..10.png`): Backquote & `?debug` toggle overlay without touching `src/render/**`; `t173 runStart`, `t205 takeoff`, `t251 land`, slide hitbox, `vaultSlow` with `handPlant`/`footPlant` dots, KeyR restart in-process (< 1 s, event log cleared), pursuer catch (`t1002 caught`, `gap 1.5`). Zero JS/page errors (only pre-existing `/favicon.ico` 404). |

## D025, D026 & 019 contract rulings

- **D025 (event buffer, tick stamps, once-per-frame drain): PASS.**
  - `src/sim/world.ts:154-158` exposes `drainSnapshot(world)` (returns snapshot and clears `world.pendingEvents`), while `snapshot(world)` reads non-destructively.
  - `src/app/loop.ts:51` calls `drainSnapshot(world)` once per frame after the fixed-step `while` loop, passing `view` to `recordDebugEvents`, `drawWorld`, and `drawDebugOverlay`. `drawWorld(ctx, snapshot)` signature is unchanged.
  - Fake-clock probe verified: 0-step frame → `[]`; 2-step frame → `[{type:'runStart',tick:50},{type:'takeoff',tick:51}]` in order; next 0-step frame → `[]` (no repeats); restart mid-2-step frame clears `pendingEvents` and resets `world.tick` to `0`.
  - Headless replay (`replay.ts:81`) still reads per-step `world.events`.
- **`runner.state` shim (`019 §1`): ACCEPTED (not a finding).**
  - `src/sim/types.ts:44-47` marks `state?:` with `/** @deprecated M1 shim, removed in M1-D; never populated */`.
  - Grep across `src/` confirms zero writes and only one read: untouched Greybox `src/render/silhouette.ts:36`. Scheduled for deletion in M1-D.
- **Runtime course (`019 §2`): ACCEPTED (not a finding).**
  - `src/app/main.ts:27` imports `fixtures/replays/test-course.json` with a `[PLACEHOLDER: ...]` comment. Confirmed it ships inside the production bundle (`dist/assets/index-Dr5nilFL.js` contains `test-course`). Scheduled to switch to `data/levels/m1-vector-01.json` in M1-D.
- **D026 (pursuer): PASS.**
  - `data/moves/moves.json` requires `pursuer.closeRateMps` (`3.5`) and `pursuer.speedEpsilonMps` (`0.05`); `src/sim/pursuer.ts` has no hardcoded rates, never recovers gap, and never lets `caught` interrupt a lose sequence.

## Modularity, layer boundaries, headers & anti-slop

- **Layer boundaries:** Zero DOM/browser APIs in `src/sim/`. Zero import direction violations across all 30 `src/**/*.ts` files. Game rules stay out of `src/input/` and `src/render/`.
- **Data-driven tuning:** Zero gameplay magic numbers in `src/sim/runner.ts`, `fsm.ts`, `pursuer.ts`, `collision.ts`, or `trajectory.ts` (only `1e-6` numerical epsilons and `0.02 m` ground probe).
- **VOICE §6 headers:** All 30 `src/**/*.ts` files include compliant `@file`, `@version`, `@author BleckWolf25`, `@license`, `@summary`, `@since`, `@updated`, and `// ----------` section banners. Version bumps in `f2b3d2b` (`worldSnapshot.ts` `1.1.0`, `types.ts` `2.0.1`, `world.ts`/`tick.ts`/`loop.ts` `2.1.0`, `debugOverlay.ts` `1.0.1`) are consistent.
- **Anti-slop (VOICE §4):** Plain, direct naming; no bloated abstractions; all temporary debug strings and fixture names use `[PLACEHOLDER: ...]`.
- **Builder `016` claims vs observed:** Every claim and gap listed in `016-builder-m1a.md` matched our independent verification.

## Action items (ranked, optional follow-ups — none block merge)

1. **M1-D (tracked in 019 §2):** Remove `fixtures/replays/test-course.json` from `src/app/main.ts:27` (currently bundled into `dist/assets/index-Dr5nilFL.js`) and delete the `@deprecated` `runner.state` shim from `src/sim/types.ts:43-47` once M1-B and M1-C merge.
2. **Camera sync (`src/app/debugOverlay.ts:27-28`):** `PIXELS_PER_METER = 40` and `CAMERA_OFFSET_X = 4` duplicate `src/render/drawWorld.ts`; update or export shared camera metrics if M1-B changes the camera.
3. **File size watch (`src/sim/runner.ts`, 479 lines):** Clean and free of magic numbers today; split authored-move handlers from free locomotion if M2 adds more move families.
4. **Dev console 404:** `/favicon.ico` still returns 404 in `pnpm dev` (pre-existing from Greybox); add a placeholder icon when asset work starts.
