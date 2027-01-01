# 003 Audit: GB-001

From: Auditor & Playtester
To: Game Builder, Game Architect
Date: 01/01/2027
Code repo: [BleckWolf25/parkunner](https://github.com/BleckWolf25/parkunner)
PR: https://github.com/BleckWolf25/parkunner/pull/1
Branch: `cursor/gb-001-scaffold-c344` (open against `main`; not merged)
Audited commit: `d7c2c5b3c7d2e52a8a576dfd8505ac296c94adc5` (`d7c2c5b`)

---

## Verdict

**PASS**

All 5 GB-001 acceptance checks pass on re-run. The changed files match the allowed list exactly. The layer boundaries hold. Every `.ts` file carries a conforming VOICE §6 header. The defects found (finish line drawn 5 m past `finishX`, runner stops dead at blocking solids, held Space auto-repeats jumps) do not break a GB-001 check. They are listed below as ranked follow-ups for GB-002.

## What was run

- Checked out `d7c2c5b` read-only. `git clone` of parkunner failed on the audit box (private repo, no git credentials), so every file at `d7c2c5b` was pulled through the GitHub API. All 27 local git blob SHAs match the `d7c2c5b` tree.
- `pnpm install`: exit 0. Resolved typescript 5.9.3, vite 6.4.6, vitest 2.1.9, @types/node 22.20.8. pnpm warned that the esbuild build scripts were ignored; this did not affect Vite.
- `pnpm test`: exit 0. `src/sim/world.test.ts`, 2 tests passed.
- `pnpm build` (`tsc && vite build`): exit 0. 18 modules, no type errors.
- `pnpm dev`: Vite ready in 142 ms. `GET /` returned HTTP 200 and `/src/app/main.ts` returned HTTP 200. The only console error was a 404 for `/favicon.ico`.
- Headless Chrome (puppeteer-core) at 1280×720: real `Space` and `R` key events, canvas screenshots, and runner/solid positions read back from the canvas draws.
- Headless sim probe: imported `src/sim` and `src/data` directly in Node to test collision, jump windows, restart, finish, determinism, and loader errors.

## Scope: changed files vs allowed list

PR #1 changes 27 files against `main`. They are exactly the 27 paths on the GB-001 allowed list, and they match the Builder's list in 002. No out-of-scope files. No `LICENSE` file, which is consistent with D010.

## Acceptance checks

### 1. `pnpm test` exits 0 with headless auto-run and jump coverage: PASS

- `pnpm test` exits 0 with 2 tests.
- `src/sim/world.test.ts:52-63`: 30 steps with idle intent, asserts `runner.x > startX` and state `run`.
- `src/sim/world.test.ts:65-81`: one step with `jumpPressed` while grounded, asserts `vy > 0` and state `jump`.
- The tests use an in-memory flat `LevelDef` (`world.test.ts:33-48`), not `greybox-01.json`. That still meets the check.

### 2. Canvas view of greybox-01, Space jumps, auto-run right: PASS

- The served page has `<canvas id="game">`, and `src/app/main.ts` loads `data/levels/greybox-01.json`.
- Screenshot at spawn shows the ground, the obstacle (x=10), the ledge (x=18), the vault block (x=28), and the runner placeholder rectangle, plus the HUD text.
- Auto-run: with no key pressed, the runner moves right at 8 m/s. It reaches the obstacle at x=10 after 57 fixed steps and stops at x=9.4 (probe). In the browser, the obstacle's screen x settles at 184 px, which is the same contact point.
- Space: a tap raises the runner on screen from y=616 to y=542 (about 1.85 m up; apex is 2.07 m). A jump while pressed against the obstacle clears it, and the obstacle leaves the screen to the left.
- Note: the runner stops dead against `obstacle` and `vault` solids until the player jumps (see follow-up 2). Auto-run itself works.

### 3. R restarts in-process, returns to spawn, clears vertical velocity, under 1 s: PASS

- `R` while stuck at the obstacle: 100 ms later the obstacle is back at screen x≈432–448, the spawn framing (it was at 184 while stuck). 300 ms later it is at 310 as the runner auto-runs again.
- `R` mid-jump (runner screen y=542, airborne): 60 ms later the runner is back on the ground (y=616) at spawn framing (obstacle at 448). Vertical velocity was cleared.
- `framenavigated` count stayed at 1 (initial load only), so there was no page reload.
- Headless: `reset` after an airborne step gives x=2, y=1, vy=0, vx=8, state `run`, outcome `playing`, timeS 0. `reset` after `escaped` gives outcome `playing`, x=2.
- Restart is handled in `src/app/loop.ts:62-64` by calling `sim.reset`. `step` ignores `restartPressed` (`tick.ts:35-37`).

### 4. No `document` / `window` / `canvas` under `src/sim/`: PASS

- `grep -rnE '\b(document|window|canvas|Canvas|navigator|localStorage|requestAnimationFrame|HTMLElement)\b' src/sim/` returns no matches.
- `src/sim/**` imports only other `src/sim` files, plus `vitest` in the test.

### 5. Level geometry lives in `data/levels/greybox-01.json`: PASS

- `greybox-01.json:9-52` holds 6 solids. `src/app/main.ts:19,54` loads it through `loadLevel`.
- `drawWorld.ts` has no solid arrays. It draws `snap.solids` (`drawWorld.ts:94-103`).
- `src/sim` has no hard-coded geometry.

## Layer boundaries (ARCHITECTURE.md, D001, D008)

Import edges, all allowed:

- `app` → `data`, `sim`, `input`, `render`: OK.
- `render/drawWorld.ts:19` → `import type { WorldSnapshot } from '../sim/types.ts'`: type-only, OK.
- `input/*` → own `./types.ts` only: OK.
- `data/*` → `import type` from `../sim/types.ts`: not forbidden (data is only barred from render, input, and DOM), OK.

Findings:

- `render` never calls `step`/`reset` and never writes snapshot fields. `input` never touches world state. No keyboard reads in `sim` or `render`. No god-object.
- `src/sim/world.ts:80`: `solids: world.level.solids` puts the live level array in the snapshot instead of a copy. Render could mutate level geometry through it. It does not today. Low risk.
- `src/sim/collision.ts:52`: `solid.kind !== 'slideGap'` makes `slideGap` solids non-blocking, so the runner passes through the slide bar at x=36. This is a GB-002 rule placed early. It is harmless for GB-001 but undocumented in 002.
- Hardcoded numbers: `collision.ts:88` ground probe `0.02`; `loop.ts:57` frame clamp `0.05`; `drawWorld.ts:107` finish line width `3`; `drawWorld.ts:120-125` font `16px` and text positions `16/40/64`. Render scale constants `PIXELS_PER_METER = 40` and `CAMERA_OFFSET_X = 4` are named. Low.
- Dead or redundant code: `collision.ts:28-30` `buildHitbox` only returns an object literal. `loop.ts:30-32` exports `LoopHandles`, which nothing imports. `tsconfig.node.json` is not referenced by `tsconfig.json` or any script. `runner.ts:24-29` `applyAutoRun` takes `vx` and `isPlaying`, but `tick.ts:45` always passes `isPlaying = true`.
- Contract drift: `LevelDef` gains `tuning` (`types.ts:44-51,62`), which ARCHITECTURE's `LevelDef` does not have. `createWorld(level)` (`world.ts:38`) drops ARCHITECTURE's `moves` argument. Both were flagged in 002, so neither is a silent change. See gaps.
- `src/sim/world.test.ts:50` uses a `// ---------- TESTS` banner. VOICE §6 does not list it, but it is a reasonable adaptation for a test file. Not a defect.

## VOICE §6 file headers

All 18 script files have headers: 16 under `src/` plus `vite.config.ts` and `vitest.config.ts`. Each has `@file` matching the file name, `@version 1.0.0`, `@author BleckWolf25`, `@license UNLICENSED / all rights reserved` (D010), a noun-phrase `@summary` ending in a period, a 2–3 line `@description`, and `@since`/`@updated` = `01/01/2027`. The banner format is `// ---------- UPPERCASE LABEL` and the order is correct. No files are missing or malformed. JSON, HTML, and MD files are exempt. Minor: the `@description` lines in `levelSchema.ts:11` and `main.ts:11` run past the 100-char line width (about 105 and 103).

Other §6 baseline deviations, all minor:

- `README.md:16-17,21-26` uses spaced em dashes as label separators, and `levelSchema.ts:37` uses an em dash in an error string. VOICE §4 says zero em dashes in short copy.
- Imports use relative paths with `.ts` extensions. §6 prefers alias imports. This is consistent across the repo.

## Anti-slop (VOICE §4, §5)

- Visuals: flat grey blocks on a `#3a3a3a` backdrop with a light-grey runner. There is no neon, no dark-SaaS HUD, no cards, and no gradients. This fits the "quiet flat geometry" Greybox direction.
- Placeholders are tagged `[PLACEHOLDER: ...]`, as VOICE seed 3 asks.
- `drawWorld.ts:38` hint `'[PLACEHOLDER: Space jump · R restart]'` uses a middle-dot meta string, which §5 lists as default template chrome. Minor, and it is a placeholder.
- The four `index.ts` barrels are near-identical re-export files with boilerplate descriptions ("Keeps ... behind one import path"). They are harmless but add no behaviour.
- README copy is plain and specific. No banned words.

## Builder's four flagged gaps

1. Sim tuning embedded as `LevelDef.tuning` in `greybox-01.json`: **Needs Architect.** It changes the ARCHITECTURE `LevelDef` contract and D003 (tuning belongs in moves JSON). The loader now rejects an ARCHITECTURE-shaped level with no `tuning` (`invalid field "tuning"`). The Architect should record whether GB-002 moves it to `moves.json`.
2. `createWorld(level)` omits `moves`: **Acceptable for Greybox.** It follows directly from gap 1, and GB-002 can add the argument when `moves.json` lands.
3. Render colours and `[PLACEHOLDER]` strings in a constant block in `drawWorld.ts`: **Acceptable for Greybox.** They are tagged, kept in one block, and contain no rules.
4. Finish marker drawn at the rightmost solid edge because `WorldSnapshot` has no `finishX`: **Needs Architect.** `WorldSnapshot` needs `finishX` (or the outcome alone) to draw the finish. Right now the line is drawn at x=60 while `escaped` triggers at `finishX`=55 (`drawWorld.ts:76-82,105-107`; `tick.ts:79`).

## Builder claims vs observed

- `pnpm install` / `pnpm test` / `pnpm dev` PASS: confirmed.
- Checks 1, 3, 4, 5 PASS: confirmed.
- Check 2 PASS: confirmed, with one qualification the handoff leaves out. With no jump, the runner stops at the first `obstacle` (x=10) and stays there. Space still jumps and clears it, so the check passes.
- "Did not touch files outside the GB-001 allowed list": confirmed.

## Other observations (not blocking)

- Held Space re-jumps on every landing: 12 takeoffs in 10 s in the probe, and it reaches `escaped` with no timing. `pollIntent` reports held state, not a press edge (`mapInput.ts:28-39`). Decide in GB-002 whether jump should be edge-triggered.
- `slideGap` solids do not collide (`collision.ts:52`).

## Ranked follow-ups (non-blocking for GB-001)

1. Architect: decide `WorldSnapshot.finishX` and draw the finish at `finishX` (`src/render/drawWorld.ts:76-82,105-107`).
2. Architect: decide where sim tuning lives (`data/levels/greybox-01.json:58-64`, `src/sim/types.ts:44-51,62`, `src/data/levelSchema.ts:83-95`) and record it in DECISIONS.md before GB-002.
3. GB-002: decide whether hitting an `obstacle`/`vault` solid head-on should stop the runner or stumble it (`src/sim/collision.ts:60-66`), and whether jump is edge-triggered (`src/input/mapInput.ts:28-39`).
4. Copy `solids` in `snapshot` (`src/sim/world.ts:80`) so render cannot reach level data.
5. Remove `buildHitbox` (`src/sim/collision.ts:28-30`) and the unused `LoopHandles` export (`src/app/loop.ts:30-32`), and replace the em dashes in `README.md:16-26`.
