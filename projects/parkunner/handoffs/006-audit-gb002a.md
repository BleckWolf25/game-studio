# 006 Audit: GB-002a

From: Auditor & Playtester
To: Game Builder, Game Architect
Date: 01/01/2027
Code repo: [BleckWolf25/parkunner](https://github.com/BleckWolf25/parkunner)
PR: https://github.com/BleckWolf25/parkunner/pull/2
Branch: `cursor/gb-002a-cleanup-c344` (open against `main`; not merged)
Audited commit: `c70ee990db907d2d7a84080fada4351815104c33` (`c70ee99`)

---

## Verdict

**PASS**

All 5 GB-002a acceptance checks pass on re-run. The PR changes exactly the 18 allowed files. No GB-002b behaviour was added. The layer boundaries hold. `greybox-01.json` carries no tuning. Every GB-001 follow-up assigned to GB-002a (finishX, tuning home, solids copy, `buildHitbox`, `LoopHandles`, README em dashes) is fixed. Gameplay is identical to GB-001: the same intent sequences give bit-identical runner trajectories. The findings below are minor and non-blocking.

## What was run

- Read `c70ee99` read-only through the GitHub API (parkunner is private and the audit box has no git credentials). All 30 local git blob SHAs match the `c70ee99` tree, and the PR #2 file list has 18 entries.
- `pnpm install`: exit 0. typescript 5.9.3, vite 6.4.6, vitest 2.1.9, @types/node 22.20.8. Lockfile blob unchanged (`aef32b6`). pnpm warned that the esbuild build scripts were ignored; this did not affect Vite.
- `pnpm test`: exit 0. `src/sim/world.test.ts`, 5 tests passed.
- `pnpm build` (`tsc && vite build`): exit 0. 21 modules, no type errors.
- `pnpm dev`: port 5173 was held by the GB-001 audit's dev server, so this ran on `--port 5180`. Vite ready in 149 ms. `GET /` and `/src/app/main.ts` returned HTTP 200. The only console error was a 404 for `/favicon.ico`.
- Headless Chrome (puppeteer-core) at 1280×720: real `Space` and `R` key events, canvas screenshots, and obstacle, runner, finish-line and ground-end positions plus HUD text read back from the canvas draws.
- Headless probe in Node: imported `src/sim`, `src/data` and `src/input` from `c70ee99` and the GB-001 tree (`d7c2c5b`) side by side, and compared trajectories, collision, finish, restart, snapshot copies, and loader errors.
- Logs and screenshots: `/workspace/parkunner-audit/gb002a/` (`install.log`, `test.log`, `build.log`, `dev.log`, `probe.log`, `play.log`, `restart.log`, `shots/`).

## Scope: changed files vs allowed list

PR #2 changes 18 files against `main` @ `fc2ac84`. They are exactly the 18 paths on the GB-002a allowed list in 004, and they match the Builder's list in 005:

`README.md`, `data/levels/greybox-01.json`, `data/moves/moves.json` (new), `src/app/loop.ts`, `src/app/main.ts`, `src/data/index.ts`, `src/data/levelSchema.ts`, `src/data/loadLevel.ts`, `src/data/loadMoves.ts` (new), `src/data/movesSchema.ts` (new), `src/render/drawWorld.ts`, `src/sim/collision.ts`, `src/sim/index.ts`, `src/sim/runner.ts`, `src/sim/tick.ts`, `src/sim/types.ts`, `src/sim/world.test.ts`, `src/sim/world.ts`.

- No out-of-scope files. `src/input/**`, `src/render/index.ts`, `package.json`, lockfile, configs and `index.html` are byte-identical to GB-001.
- No `pursuer.ts` or `silhouette.ts`. No `LICENSE` file (D010).
- `src/data/loadLevel.ts` changes only its `@version` line (1.0.0 → 1.1.0). Harmless.

## Acceptance checks

### 1. `pnpm test` exits 0; auto-run and jump coverage; finishX; solids copy: PASS

- `pnpm test` exits 0 with 5 tests.
- Auto-run `src/sim/world.test.ts:54-65` and jump `:67-83` are unchanged apart from passing `TEST_MOVES` into `createWorld`.
- `:85-88` asserts `snapshot(world).finishX === TEST_LEVEL.finishX`.
- `:90-103` mutates `view.solids[0].x`, `view.solids[0].kind` and pops the array, then asserts the level's solids are unchanged.
- `:105-128` asserts `loadLevel` throws `/tuning/` on a payload with `tuning`.
- Probe: `snapshot().solids === level.solids` is false, two snapshots return different arrays and different solid objects, and changing `s1.solids[1].x` or pushing to `s1.solids` leaves `level.solids` and `s2.solids` untouched.

### 2. `pnpm build` exits 0; no `tuning` in level; `moves.json` values; loader rejects `tuning`: PASS

- `pnpm build` exits 0.
- `data/levels/greybox-01.json` keys: `id, name, lengthM, spawn, solids, finishX, pursuer`. No `tuning`.
- `data/moves/moves.json`: `runSpeed` 8, `gravity` 28, `jumpVelocity` 11, `hitboxW` 0.6, `hitboxH` 1.6. These are the values removed from the level.
- `src/data/levelSchema.ts:91-93` rejects any payload with `'tuning' in json`. Probe: a level with `tuning` throws `[parkunner:data] x.json: invalid field "tuning" - not allowed; put sim tuning in data/moves/moves.json`; `"tuning": null` is rejected too; the clean level is accepted.
- `MovesDef` (`src/sim/types.ts:45-51`) and `LevelDef` (`:54-62`) match the ARCHITECTURE contracts for GB-002a. `LevelTuning` is gone.
- `createWorld(level, moves)` (`src/sim/world.ts:48`) stores `moves` on the world. `tick.ts:44`, `runner.ts` and `world.ts:27,73` read `world.moves`. Probe: `runSpeed` 4 gives x=4 after 0.5 s, and `hitboxH` 3 gives snapshot hitbox h=3, so the sim really reads `moves.json`.
- `movesSchema.ts` accepts unknown extra fields (probe: `{ ...moves, foo: 1 }` accepted). Not required by the ticket.

### 3. `pnpm dev`: auto-run, Space, R as in GB-001; finish line at `finishX` 55: PASS

- Auto-run: with no key, the runner moves right and stops against the obstacle at x=10. The obstacle settles at screen x=184, the same as GB-001. Probe: stopped from step 57 at x=9.4, vx=0.
- Space: a tap while stuck lifts the runner (screen y 609 → 533) and clears the obstacle (obstacle screen x ends at -179).
- R (held 150 ms): while stuck, the obstacle returns to screen x=448 within 100 ms and is at 331 after 400 ms as the runner auto-runs again. Mid-air (runner y=543), R puts it back on the ground (y=616) at spawn framing (obstacle 459). After `escaped`, R clears the escaped HUD and returns to spawn framing (obstacle 443). `framenavigated` stayed at 1, so there was no reload.
- Finish line: `drawWorld.ts:97-99` draws at `worldToScreen(snap.finishX, ...)`; `courseEndX` is deleted. On the first escaped frame the finish line is at screen x=181 and the ground ends at x=381, a gap of 200 px = 5 m at 40 px/m. The pixel scan of `shots/07-escaped-at-finish.png` confirms the line at x=181–184 and the ground edge at x=381. The escaped HUD `[PLACEHOLDER: escaped]` is drawn at the finish.
- The Builder's absolute positions (≈243–246 vs ≈440) differ from mine (181 vs 381), but the 200 px gap is the same. The difference comes from where the runner stopped; it does not affect the check.
- Differential probe, GB-001 vs GB-002a, 1500 steps each: idle, held jump, periodic jump and tap sequences all show 0 differing steps in x, y, vx, vy, state, outcome and pursuer gap. The only visible change is the finish line position.

### 4. No DOM under `src/sim/`; `buildHitbox` gone; `LoopHandles` gone; README has no em dashes: PASS

- `grep -rnE '\b(document|window|canvas|Canvas|navigator|localStorage|requestAnimationFrame|HTMLElement|performance)\b' src/sim/` returns no matches.
- `grep -rn "buildHitbox\|LoopHandles\|courseEndX"` over the repo returns no matches. `startLoop` now returns `void` (`src/app/loop.ts:32-36`).
- `grep -rn "—\|–"` over the repo returns no matches. README uses colons as label separators, and the arrow in "keyboard → `Intent`" is now "to".

### 5. No vault/slide/stumble/pursuer/silhouette/edge-intent behaviour added: PASS

- `src/input/mapInput.ts` is unchanged and still reports held state: `pollIntent(Set{'Space'})` returns `jumpPressed: true`. Held Space still gives 12 takeoffs in 10 s and reaches `escaped` (probe), and 4 apexes in 3 s in the browser.
- Stop-dead collision is unchanged (`collision.ts:56-61` sets `nextVx = 0`). `slideGap` is still non-blocking (`collision.ts:48`), as in GB-001.
- No stumble, pursuer movement, vault or slide logic, and no silhouette module. `pursuerGapM` is still only initialised from `startGapM`.
- The differential probe above shows no gameplay change at all.

## GB-001 follow-ups assigned to GB-002a

| Audit 003 item | Status | Evidence |
| --- | --- | --- |
| #1 finishX on snapshot, draw at finishX (D012) | Fixed | `types.ts:88`, `world.ts:91`, `drawWorld.ts:97-99`; 200 px gap in browser |
| #2 tuning home → `moves.json` (D011) | Fixed | `data/moves/moves.json`, `levelSchema.ts:91-93`, `main.ts:56-57` |
| #4 copy solids in snapshot | Fixed | `world.ts:35-42,92` |
| #5 `buildHitbox`, `LoopHandles`, README em dashes | Fixed | grep: no matches |
| #3 stumble vs stop-dead; edge jump (D013, D014) | Deferred to GB-002b, correctly untouched | check 5 |

## Layer boundaries (ARCHITECTURE.md, D001, D008, D011, D012)

- `app` → `data`, `sim`: `main.ts:19-23` loads both JSON files through `data`. OK.
- `render/drawWorld.ts:19` → `import type { WorldSnapshot }`. It reads `snap.finishX` and `snap.solids` and writes nothing. OK.
- `data/*` → `import type` from `../sim/types.ts` only. No render, input or DOM. OK.
- `sim/**` imports only other `src/sim` files. No DOM. OK.
- New: `src/sim/world.test.ts:20` imports `loadLevel` from `../data/loadLevel.ts`. ARCHITECTURE does not forbid sim → data, and this is test-only, but it points the sim folder at the data layer. Low.
- Tuning numbers: none left in `LevelDef`. `TEST_MOVES` in the test (`world.test.ts:34-40`) duplicates the `moves.json` values, which is fine for a fixture.
- `world.level` and `world.moves` are stored by reference (`world.ts`), so the app could mutate them. Not required to copy. Low.

## VOICE §6 file headers

- All 21 script files (19 under `src/` plus `vite.config.ts` and `vitest.config.ts`) have `@file` matching the file name, `@author BleckWolf25`, `@license UNLICENSED / all rights reserved`, a noun-phrase `@summary` ending in a period, `@since`/`@updated` `01/01/2027`.
- Every edited script file is bumped from 1.0.0 to 1.1.0. The two new files, `loadMoves.ts` and `movesSchema.ts`, start at 1.0.0. Unchanged files stay at 1.0.0. This follows the §6 bump rule.
- Banners all match `// ---------- UPPERCASE LABEL`.
- Lines over 100 chars: `main.ts:11` (116), `types.ts:11` (108), `levelSchema.ts:11` (106), `world.ts:11` (105), `world.ts:66` (103). The first three are within the 110–120 wrap noted for `@description`; all are minor.

## Anti-slop (VOICE §4, §5)

- `loadMoves.ts` is a near-copy of `loadLevel.ts`, and `movesSchema.ts` repeats `isRecord`, `fail` and the error format from `levelSchema.ts`. Small and consistent with the existing pattern. Not worth an abstraction.
- The HUD hint `'[PLACEHOLDER: Space jump · R restart]'` (`drawWorld.ts:38`) still uses a middle dot (§5 default template chrome). Unchanged from GB-001, already noted there.
- Visuals unchanged: flat grey blocks, no neon, cards or gradients. README copy is plain. No banned words.

## Builder's flagged gaps

1. `MovesDef` carries only the GB-001 tuning fields: **Acceptable for Greybox.** The ticket asks for "at least" the GB-001 numbers, and 004 assigns the vault/slide/stumble/pursuer/brake fields to GB-002b.
2. Render colours and `[PLACEHOLDER]` strings stay as constants in `drawWorld.ts`: **Acceptable for Greybox.** Already accepted in 003, and no data file is on the allowed list.
3. Held jump, stop-dead collision and stumble unchanged: **Acceptable for Greybox.** The ticket explicitly says not to change them; they belong to GB-002b (D013, D014).

## Builder claims vs observed

- `pnpm install` / `pnpm test` (5 tests) / `pnpm build` (21 modules) / `pnpm dev` PASS: confirmed.
- Changed-file list of 18, all on the allowed list: confirmed.
- Checks 1, 2, 4, 5: confirmed.
- Check 3: confirmed, except the absolute finish/ground screen positions, which differ from mine while the 200 px gap matches.
- "No `package.json` / lockfile changes" and "did not start GB-002b": confirmed.

## Ranked follow-ups (non-blocking for GB-002a)

1. GB-002b: implement edge-triggered jump/vault/restart in `src/input/mapInput.ts:28-47` (D014) and stumble on head-on contact in `src/sim/collision.ts:56-61` (D013). Both are still GB-001 behaviour, as the ticket requires.
2. Optional: move the tuning-rejection test out of `src/sim/world.test.ts:20,101-128` into a data-layer test so `src/sim` does not import `src/data`.
3. Optional: `src/data/movesSchema.ts:41-52` silently drops unknown keys. Rejecting them would catch typos when GB-002b adds fields.
4. Optional: wrap `src/sim/world.ts:66` (103 chars) and replace the middle dot in `src/render/drawWorld.ts:38`.
