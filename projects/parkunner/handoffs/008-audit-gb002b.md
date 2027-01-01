# 008 Audit: GB-002b

From: Auditor & Playtester
To: Game Builder, Game Architect
Date: 01/01/2027
Code repo: [BleckWolf25/parkunner](https://github.com/BleckWolf25/parkunner)
PR: https://github.com/BleckWolf25/parkunner/pull/3
Branch: `cursor/gb-002b-mechanics-c344` (open against `main`; not merged)
Audited commit: `de74718f03a18e7abb8e705084147635d38bdd47` (`de74718`). The earlier head `93f10df` differs only in four `@version` header lines (`src/sim/index.ts`, `src/data/index.ts`, `src/data/loadMoves.ts`, `src/input/types.ts`), which `de74718` restored to `main`.

---

## Verdict

**PASS WITH FIXES**

All 5 GB-002b acceptance checks pass on re-run. The PR changes 18 files, all on the 22-path allowed list. Edge-triggered jump, vault and restart work. Brake is active only while held. A stumble keeps the runner moving forward. The pursuer produces both `caught` and `escaped`. A competent hand-style browser run escapes in 34.5 s. The layer boundaries hold.

Two defects should be fixed before merge, or explicitly accepted by the Architect:

1. The vault only works if `E`/`F` is pressed in a window of about 0.5 m (about 65 ms at run speed) just before the vault solid. Pressing earlier starts the vault animation, but the vault then ends inside the solid and the runner stumbles. The vault solid can also be cleared with a plain jump, so the vault key is optional.
2. A stumble on an `obstacle` or a non-vaulted `vault` puts the runner on top of that solid for the whole stumble (about 1.1 s), and the runner walks across it. The Builder called this "briefly". It is not brief.

Neither defect breaks a written acceptance check, which is why this is not a REJECT.

## What was run

- Read `de74718` read-only through the GitHub API. All 33 files were pulled at `de74718`, and all 33 local git blob SHAs match the `de74718` tree (`tree-blobs-de74718.txt`, `local-blobs-de74718.txt`).
- `pnpm install`: exit 0. typescript 5.9.3, vite 6.4.6, vitest 2.1.9. Lockfile blob unchanged (`aef32b6`). pnpm warned that the esbuild build scripts were ignored; this did not affect Vite.
- `pnpm test`: exit 0. 10 tests (`world.test.ts` 9, `pursuer.test.ts` 1).
- `pnpm build` (`tsc && vite build`): exit 0. 22 modules.
- `pnpm dev --port 5191 --strictPort`: Vite ready in 160 ms. `GET /` and `/src/app/main.ts` returned HTTP 200.
- Headless Chrome (puppeteer-core) at 1280×720 with key holds of 100–150 ms. Runner x was read back from the ground rect, poses from the silhouette stroke count, and the gap and outcome from the HUD text. Screenshots are in `shots/`.
- Node probes that drive `src/sim` through the real `src/input/mapInput.ts` edge detection: `probe1`–`probe5`. Their output on `de74718` is identical to the output on `93f10df`.
- Logs, probes and screenshots: `/workspace/parkunner-audit/gb002b/`.

## Scope: changed files vs allowed list

PR #3 against `main` @ `d1da555` changes 18 files:

`README.md`, `data/levels/greybox-01.json`, `data/moves/moves.json`, `src/app/loop.ts`, `src/app/main.ts`, `src/data/movesSchema.ts`, `src/input/mapInput.ts`, `src/render/drawWorld.ts`, `src/render/index.ts`, `src/render/silhouette.ts` (new), `src/sim/collision.ts`, `src/sim/pursuer.test.ts` (new), `src/sim/pursuer.ts` (new), `src/sim/runner.ts`, `src/sim/tick.ts`, `src/sim/types.ts`, `src/sim/world.test.ts`, `src/sim/world.ts`.

- All 18 are on the GB-002b allowed list in 004, and they match the updated 007 list.
- The other four allowed files (`src/sim/index.ts`, `src/data/index.ts`, `src/data/loadMoves.ts`, `src/input/types.ts`) are byte-identical to `main`. `src/input/types.ts` already declared all five `Intent` fields in GB-002a.
- No out-of-scope files. No `LICENSE` (D010). No climb or speed-strip solids. `package.json`, the lockfile and the configs are unchanged.

## Acceptance checks

### 1. `pnpm test` exits 0 and covers vault, slide hitbox, stumble, catch, escape, edge jump: PASS

- Exit 0, 10 tests.
- Vault: `world.test.ts:84-101`. Slide hitbox: `:103-110`. Stumble with `vx > 0` and forward progress: `:112-135`. Catch: `:137-147`. Escape and `finishX`: `:149-160`. Held Space does not re-jump: `:162-188`, driven through `pollIntent`. Reset after catch: `:190-200`. Brake closes the gap to caught: `pursuer.test.ts:60-74`.
- Test gaps, none of which fail the check: the vault test presses vault at spawn, about 1.4 m before the solid, and only checks `runnerX > 3` and `state !== 'stumble'` after 20 steps. By then the stumble has already ended, so the test misses the vault-then-stumble defect below. No test covers slide release, vault timing, or the stumble seating.

### 2. `pnpm build` exits 0; `moves.json` supplies the extended tuning; finish from `snap.finishX`: PASS

- Build exits 0.
- `data/moves/moves.json` has all 12 `MovesDef` fields: `slideHitboxH` 0.7, `vaultWindowS` 0.45, `slideDurationS` 0.7, `stumbleSpeedFactor` 0.35, `stumbleDurationS` 1.1, `pursuerCloseRate` 3.5, `brakeFactor` 0.45, plus the five GB-002a fields.
- `movesSchema.ts:71-75` rejects unknown keys. Probe: `foo` is rejected; a missing `slideHitboxH` is rejected; `stumbleSpeedFactor` 1.5 and `brakeFactor` 0 are rejected. This fixes audit 006 follow-up #3.
- `drawWorld.ts:101` draws the finish at `snap.finishX`. In `shots/05-escaped.png` the runner stands on the finish line with `[PLACEHOLDER: escaped]` shown.

### 3. Playable course ~30–45 s with jump, vault, slide and stumble opportunities; `R` after catch restores spawn, gap and `playing` under 1 s: PASS

- Course: 3 obstacles (jump), 3 vault solids, 2 slide gaps, `finishX` 280. Stumble opportunities are every hazard the runner fails.
- Competent run in headless Chrome, closed loop on canvas readback, taps held 120 ms: escaped twice at wall time 34.46 s, gap still 10.0. Actions: Space at x≈33.1, E at x≈56.8, S held x≈79.9–85.3, Space at x≈129.1, E at x≈156.8, S held x≈184–189.7, Space at x≈239.1, E at x≈260.8. Sim autopilot clean run: 34.68 s. This matches the Builder's 34.59 s.
- Caught, run 1: no input. The runner stumbled at the obstacle, the vault and the slide gap, and was `caught` at x=82.0 after 11.55 s sim time (`shots/02-idle-caught.png`).
- Caught, run 2: Shift held from spawn. `caught` at t=2.43 s, x=10.76 (`shots/04-brake-caught.png`).
- `R` after catch (held 150 ms): spawn x≈3.1, gap 10.0, `caught` cleared, seen 161 ms after keydown, with no reload (`framenavigated` stayed 1) (`shots/03-restart-after-caught.png`).

### 4. Procedural silhouette with segmented limbs, driven only by `WorldSnapshot`: PASS (readability issues below)

- `silhouette.ts:35-136` builds joint polylines from `snap.runner` and `snap.timeS`. `drawWorld.ts:105-122` strokes them. There are no image assets (`grep` for png/sprite/Image finds nothing).
- Poses seen: run and jump are a 5-stroke stick figure (`shots/00-spawn.png`, `E1-jump.png`). Slide and vault are 3-stroke poses. In the competent run, 204 frames used the 3-stroke pose.
- `silhouette.ts` and `drawWorld.ts` import only `import type { WorldSnapshot }`. They hold no module state and write nothing.

### 5. Import boundary: no DOM under `src/sim/`; `src/render/**` applies no rules: PASS

- `grep -rnE '\b(document|window|canvas|Canvas|navigator|localStorage|requestAnimationFrame|HTMLElement|performance)\b' src/sim/` finds no matches.
- `src/render/**` imports only the snapshot type and `buildSilhouette`.

## Mechanics detail (hand-style play and sim probes)

- **Edge jump:** Space held 3 s in the browser gives 1 takeoff. Three separate taps give 3 takeoffs. Space held across `R` gives 0 takeoffs after the restart (`syncInputEdges`, `loop.ts:55`). In the sim, holding Space from step 5 gives 1 takeoff in 10 s.
- **Vault:** isolated sweep with one vault solid at x=20 and a 150 ms `E` tap. The vault starts when the solid is within the 2.2 m reach (`collision.ts:166`). It succeeds only when pressed with the runner's front 0.15–0.65 m before the solid (pressed at x 18.75–19.25). Pressed at x 17.25–18.5, the vault state starts, lasts its 27 steps (0.45 s), then ends while the runner is still overlapping the solid, and the runner stumbles onto its top (gap 10 → 6.15). Pressed at x ≥ 19.5, the runner is already stumbling and `runner.ts:76` refuses the vault. `E` held from spawn gives 0 vaults. `E` far from any vault does nothing.
- **Jump replaces vault:** a sim run that jumps at the vault solids instead of vaulting escapes in 34.68 s with gap 10. Nothing requires the vault key.
- **Slide:** held `S` for 2 s keeps `slide` and hitbox h=0.7 the whole time, so the 0.7 s `slideDurationS` does not cut a held slide short. After release, the slide continues until the timer ends: about 0.58 s in the browser after a 1.5 s hold, and a 100 ms tap gives a slide of about 0.6 s in total. Brake returns to `vx` 8 on the step after release. Slide is therefore a minimum-duration move, not "active only while held". See follow-up 4.
- **Stumble is not a dead stop:** on idle contact with the obstacle at x=36, `vx` drops to 2.8 (= 8 × 0.35) and the runner advances 3.03 m during the 1.08 s stumble.
- **Pursuer gap:** it closes only while the runner is slow (`pursuer.ts:32-36`). After a 1 s brake the gap stays at 6.5 indefinitely.

## Layer boundaries (ARCHITECTURE.md, D001, D008, D011, D014)

- `sim/**` imports only other `src/sim` files, except the test `world.test.ts:20`, which imports `../input/mapInput.ts`. That puts an input dependency in the sim folder, test-only. Low.
- `render` → sim types only. `input` → its own types only. `data` → sim types only. `app` wires everything. OK.
- Edge and held detection lives only in `mapInput.ts:33-49`. The sim reads `Intent` only. Restart policy lives in `loop.ts:52-57`. OK.
- `loop.ts:19` imports `syncInputEdges` from `input/mapInput.ts` rather than the barrel, because `src/input/index.ts` is not on the allowed list. Harmless.
- Magic numbers in sim code: vault reach `reachM = 2.2` (`collision.ts:166`) and `SPEED_EPSILON = 0.05` (`pursuer.ts:22`) are tuning values outside `moves.json` (D011). The ground probe `0.02` (`collision.ts:138`) is a numerical epsilon. Low.
- No dead code found. `buildSilhouette` is exported from `render/index.ts` but only used by `drawWorld.ts`. Harmless.

## VOICE §6 file headers

- All 23 script files have `@file` matching the file name, `@author BleckWolf25`, `@license UNLICENSED / all rights reserved`, a noun-phrase `@summary` ending in a period, and `@updated 01/01/2027`.
- Changed files are bumped: 1.1.0 → 1.2.0 for files edited since GB-002a, and 1.0.0 → 1.1.0 for `mapInput.ts`, `movesSchema.ts` and `render/index.ts`. The new `silhouette.ts`, `pursuer.ts` and `pursuer.test.ts` start at 1.0.0. The four unchanged files stay at their `main` versions. This follows the bump rule.

## Anti-slop (VOICE §4, §5)

- **Silhouette:** a generic stick figure with no head; the torso line just ends (`silhouette.ts:51-57`). The vault pose drops one arm and one leg (`:115-132`), and in `shots/E1-vault.png` it reads as loose strokes over the vault block. The slide pose (`shots/E1-slide.png`) is a few pixels tall and hard to tell apart from a mark on the ground. Stumble uses the run pose with a 0.2 crouch (`:42`), so it barely reads as a stumble. Caught and escaped reuse the standing pose. Acceptable for Greybox, but it is the focal element named in 004 ("runner state readability") and it does not carry the states.
- **Course:** the layout repeats ledge → obstacle → vault → slide gap three times with small size changes (`greybox-01.json:17-93`). The three ledges (tops at y 3.5, 3.7, 4.5) cannot be reached: the jump apex is y 3.07. They are decoration with no gameplay role. Repetitive, but fine for a Greybox timing test.
- HUD strings stay `[PLACEHOLDER: ...]`, as allowed. The hint separator changed from a middle dot to `|`. No em dashes. Flat grey palette, no neon or cards.

## Builder's flagged gaps

| Gap | Reproduced | Decision |
| --- | --- | --- |
| (a) Stumble seats the runner on obstacle tops | Yes. Every head-on hit on an `obstacle` or non-vaulted `vault` puts the runner on the top on the contact step (y 2.3 or 2.5). The runner stays there for the full stumble, about 1.0 s and about 3 m, then falls off (`probe2.log`, `shots/06-stumble-on-obstacle-top.png`). `slideGap` does not do this. Cause: the horizontal pass flags the hazard but does not block x (`collision.ts:104-107`), and the vertical pass then lands the runner on the hazard top (`collision.ts:126`, probe at `:149`). | **Does not block the ticket. Goes to the Architect.** Stumble still slows the runner and closes the gap, so D013 holds. But failing a hazard looks like climbing it, and the Architect should decide whether hazards are solid from the side. |
| (b) Pursuer gap never recovers | Yes. After any slowdown the gap stays where it is (`probe5.log`: 6.5 after a brake, never rising). | **Does not block. Goes to the Architect.** No document requires recovery. It makes every mistake permanent, which is a design choice. |
| Deferred audit 006 #2 (data-layer test file) | Confirmed not done. | Acceptable. The file is not on the allowed list. |
| `syncInputEdges` imported from `mapInput.ts` | Confirmed, `loop.ts:19`. | Acceptable. `src/input/index.ts` is not on the allowed list. |

Other findings not flagged by the Builder: the narrow vault window and the vault being replaceable by a jump (follow-ups 1 and 2), the slide continuing after release (follow-up 4), and the silhouette readability problems.

## Builder claims vs observed

- install / test (10 tests) / build (22 modules) / dev PASS: confirmed on `de74718`.
- 18 changed files, all allowed: confirmed.
- Clean run about 34.6 s: confirmed (34.46 s in the browser, 34.68 s in the sim).
- Checks 1–5: confirmed, with the vault test too weak to catch the vault-then-stumble defect.
- "Catch via brake" and "`R` restores spawn, gap, playing under 1 s": confirmed.
- Gap (a) "briefly seat the runner on obstacle tops": reproduced, but it lasts the whole stumble, not briefly.
- Gap (b) "gap never recovers": confirmed.

## Ranked follow-ups

1. **Vault window (Builder, or Architect if the timing model changes):** `runner.ts:75-96` starts a `vaultWindowS` timer at the press, and `collision.ts:98-101` ignores the vault solid only while that timer runs. Count the window from reaching the solid, or keep the vault active until the runner is past it, so an early press within the 2.2 m reach still clears it. Add a test that presses vault 1.5–2 m before the solid and asserts no stumble.
2. **Stumble seating (Architect decides, then Builder):** `collision.ts:104-107` lets the runner pass into a hazard, and `:120-127` and `:141-150` then place it on top. Stop the runner at the hazard face during a stumble, or exclude hazard tops from vertical landing, unless the Architect wants hazards to be climbable.
3. **Silhouette readability (Builder, later):** `silhouette.ts:51-57` has no head, `:115-132` drops limbs in the vault pose, and the slide pose is tiny. Make each state readable at a glance.
4. **Architect questions:** should slide end on release or keep its minimum duration (`runner.ts:103-107`)? Should the gap recover? Should vault solids be jumpable, which makes the vault key optional? Should the unreachable ledges stay?
5. **Low:** move `reachM = 2.2` (`collision.ts:166`) and `SPEED_EPSILON` (`pursuer.ts:22`) into `moves.json`. Move the input import out of `src/sim/world.test.ts:20`.
