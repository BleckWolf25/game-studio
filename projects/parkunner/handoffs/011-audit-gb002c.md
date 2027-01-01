# 011 Audit: GB-002c

From: Auditor & Playtester
To: Game Builder, Game Architect
Date: 01/01/2027
Code repo: [BleckWolf25/parkunner](https://github.com/BleckWolf25/parkunner)
PR: https://github.com/BleckWolf25/parkunner/pull/3
Branch: `cursor/gb-002b-mechanics-c344` (open against `main`; not merged)
Audited commit: `da22f39aaff411d9328550a7bc35f90032cb427a` (`da22f39`), one commit on top of `de74718` (audited in `008-audit-gb002b.md`)

---

## Verdict

**PASS**

All 5 GB-002c acceptance checks pass on re-run. Since `de74718`, exactly the 9 allowed files changed, and `pursuer.test.ts` changed only in its fixture and header. An early vault press anywhere inside the 2.2 m reach now clears the vault solid without a stumble, in the sim and in headless Chrome. `vaultReachM` and `pursuerSpeedEpsilon` are required fields in `moves.json`, and neither literal is left in sim code. No sim test imports `src/input`. Nothing regressed against 008. Stumble seating is unchanged, which is correct because Joao rejected D016.

The Builder's gap is real: while a vault is in progress, every vault solid is ignored, not only the engaged one. I reproduced a pass-through on a synthetic level. It cannot happen on greybox-01, where vault solids are 97.6 m and 101.4 m apart. It does not block. It goes to the Architect for later courses.

## What was run

- Read `da22f39` read-only through the GitHub API. All 34 files were pulled at `da22f39`, and all 34 local git blob SHAs match the `da22f39` tree (`tree-blobs.txt`, `local-blobs.txt`). PR commits: `93f10df` → `de74718` → `da22f39`.
- `pnpm install`: exit 0. Lockfile blob unchanged (`aef32b6`).
- `pnpm test`: exit 0. 14 tests (`mapInput.test.ts` 4, `pursuer.test.ts` 1, `world.test.ts` 9).
- `pnpm build`: exit 0. 22 modules.
- `pnpm dev --port 5192 --strictPort`: ready in 144 ms. `GET /` and `/src/app/main.ts` returned HTTP 200.
- Headless Chrome at 1280×720 with key holds of 100–150 ms, reusing the 008 play scripts against port 5192, plus a new early-vault browser run.
- Node probes driving `src/sim` through the real `mapInput.ts`: `probe1`–`probe4`, including a side-by-side comparison with `de74718`.
- Logs, probes and screenshots: `/workspace/parkunner-audit/gb002c/`.

## Scope: changed files vs allowed list

`diff -rq` between the `de74718` and `da22f39` trees shows exactly 9 changed paths:

`data/moves/moves.json`, `src/data/movesSchema.ts`, `src/input/mapInput.test.ts` (new), `src/sim/collision.ts`, `src/sim/pursuer.test.ts`, `src/sim/pursuer.ts`, `src/sim/runner.ts`, `src/sim/types.ts`, `src/sim/world.test.ts`.

- All 9 are on the GB-002c allowed list in 009 (as amended in `0985d5f`), and they match the 010 list.
- `pursuer.test.ts` changes only the header (`@version` 1.0.0 → 1.0.1) and adds `vaultReachM: 2.2` and `pursuerSpeedEpsilon: 0.05` to its `MOVES` fixture. No logic or assertion changed. This is fixture-only, as allowed.
- `tick.ts`, `world.ts`, `src/render/**`, `greybox-01.json`, `README.md`, `mapInput.ts` and `loop.ts` are byte-identical to `de74718`.
- Cumulative PR #3 against `main`: 19 files, all within the union of the GB-002b and GB-002c allowed lists. No `LICENSE`.

## Acceptance checks

### 1. `pnpm test` exits 0 and includes an early-vault case at 1.5–2 m before a vault solid, clearing without stumble: PASS

- Exit 0, 14 tests.
- `world.test.ts:104` "clears an early vault pressed 1.5 to 2 m before the solid without stumbling": spawn x=18, vault at x=20, so the press is 2.0 m before the solid measured left to left, or 1.4 m from the runner's front. It asserts no `stumble` on any step, `vaultTimerS > 0` while overlapping, and that the runner gets past the solid.
- My sweep on one isolated vault solid at x=20, with a 150 ms `E` tap (`probe1.log`):

| Press, runner front to solid | `de74718` | `da22f39` |
| --- | --- | --- |
| 2.07 m | vault starts, then stumble, gap 6.15 | clean vault, gap 10 |
| 1.80 m | vault starts, then stumble | clean vault |
| 1.53 m | vault starts, then stumble | clean vault |
| 1.27 m | vault starts, then stumble | clean vault |
| 1.13 m | vault starts, then stumble | clean vault |
| 0.87 m | vault starts, then stumble | clean vault |
| 0.60–0.07 m | clean vault | clean vault |
| ≥ 2.33 m (outside reach) | no vault, stumble | no vault, stumble |
| after contact | no vault, stumble | no vault, stumble |

- On greybox-01, a sim run that presses `E` when the front is within 1.5, 1.8, 2.0 or 2.2 m of each vault solid escapes in 34.68 s with gap 10 and no stumble. Pressing at 2.4–2.5 m, outside the reach, still stumbles at all three vault solids and ends `caught`.
- Browser: `E` pressed at a front distance of 1.93, 1.93 and 1.80 m before the three vault solids escaped in 34.49 s with gap 10. Pressed at 1.53 m three times, it escaped in 34.47 s with gap 10. Pressed at 2.47–2.53 m, it was `caught` at x=262.14 (`play3.log`).
- After a reset mid-vault, a later early vault still clears (probe2). The stale-engagement cleanup works.

### 2. `moves.json` and schema include `vaultReachM` and `pursuerSpeedEpsilon`; no hard-coded 2.2 reach or 0.05 pursuer epsilon left: PASS

- `moves.json` adds `vaultReachM` 2.2 and `pursuerSpeedEpsilon` 0.05. `types.ts` adds both to `MovesDef`.
- Schema probe: missing `vaultReachM` is rejected ("missing required moves field"). Missing `pursuerSpeedEpsilon` is rejected. `vaultReachM` 0 and `pursuerSpeedEpsilon` -1 are rejected. An unknown key is still rejected.
- `collision.ts:160-166` takes `reachM: number` with no default. `pursuer.ts:30` reads `world.moves.pursuerSpeedEpsilon`. `SPEED_EPSILON` is gone.
- `grep` for `2.2` or `0.05` in `src/` finds only `loop.ts:46` (the 0.05 s frame clamp) and silhouette drawing proportions. Neither is sim tuning.
- The ground probe `0.02` stays in `collision.ts`, as 009 allows.

### 3. `world.test.ts` has zero imports from `src/input/**`; edge coverage lives in `src/input/mapInput.test.ts` and passes: PASS

- `world.test.ts:19-22` imports only vitest and `./types.ts`, `./world.ts`, `./tick.ts`. `pursuer.test.ts` has no input import either.
- `mapInput.test.ts` (4 tests, passing) covers: the Space edge, the KeyR edge, slide held, and no jump edge after `syncInputEdges` with Space still held.
- The old sim-level "held Space does not re-jump on landing" test was removed from `world.test.ts`. The input edge is now tested, but no test checks that the sim does not re-jump while `jumpPressed` stays false. I checked that behaviour in the browser instead (see regressions). Low.

### 4. `pnpm build` exits 0; no files outside the allowed list change; vault, slide, catch and escape still work in `pnpm dev`: PASS

- Build exits 0. Scope is as above.
- Browser smoke: vault, slide, caught (idle and brake) and escaped all observed. Details are in the regression section.

### 5. Stumble seating unchanged from `de74718` (D016 rejected): PASS

- `collision.ts` lines 17–156, which include the whole of `resolveRunnerSolids`, are identical to `de74718`. Only `isNearVaultSolid` was replaced by `findNearestVaultSolid`.
- Idle differential, `de74718` vs `da22f39`, until both are caught: 0 differing steps in x, y, vx, state, outcome and gap. Both seat the runner at y=2.3 on the obstacle and y=2.5 on the vault, and both are caught at 11.55 s.
- Browser: idle into the obstacle, seated on top at rx 36.03 with the silhouette bottom lifted (`shots/06-stumble-on-obstacle-top.png`), the same as 008.
- DECISIONS.md D016 reads "REJECTED: hazard solids must not seat the runner on their tops during stumble. Current behaviour stays: stumble may seat on hazard tops". Seating is not a finding.

## Regressions against 008

| 008 result | `da22f39` | Status |
| --- | --- | --- |
| Edge jump: Space held 3 s gives 1 takeoff; three taps give 3; Space held across `R` gives 0 after restart | same (1, 3, 0) | OK |
| Brake only while held; brake from spawn gets caught | caught, `shots/04-brake-caught.png` | OK |
| Held slide stays on; slide continues about 0.58 s after release | 586 ms after release; a 100 ms tap gives about 590 ms total | OK (accepted in 009) |
| Stumble not a dead stop (vx 2.8, about 3 m progress) | identical idle trajectory to `de74718` | OK |
| Caught by idle at x=82.0, 11.55 s; caught by brake | same | OK |
| `R` after catch restores spawn, gap 10, `playing` in about 160 ms, no reload | 162 ms, navigations 1 | OK |
| Competent run escapes in about 34.5 s, gap 10 | 34.45 s and 34.46 s, gap 10 | OK |
| Silhouette from snapshot only | `src/render/**` byte-identical to `de74718` | OK |
| Layers: no DOM in sim; render reads snapshot only | confirmed; sim tests no longer import input | OK, improved |

## VOICE §6 file headers

- All script files have `@file` matching the file name, `@author BleckWolf25`, `@license UNLICENSED / all rights reserved`, a noun-phrase `@summary`, and `@updated 01/01/2027`.
- Bumps: `movesSchema.ts`, `collision.ts`, `runner.ts`, `types.ts` and `world.test.ts` go from 1.2.0 to 1.3.0. `pursuer.ts` goes from 1.0.0 to 1.1.0. `pursuer.test.ts` goes from 1.0.0 to 1.0.1, a patch for a fixture-only change. The new `mapInput.test.ts` starts at 1.0.0. Unchanged files keep their versions. This follows the bump rule.

## Anti-slop

- No render, silhouette or course changes since `de74718`. The 008 notes still apply: headless stick figure, weak vault and slide poses, repeated course pattern. Silhouette polish is deferred to GB-004 by 009.
- The `WeakMap<World, SolidDef>` in `runner.ts:23` keeps vault engagement outside `World`. It works, but the state is hidden from `World` and `reset`, and needs the stale-engagement cleanup (`runner.ts:36-44`). A field on `World` would be plainer. Low.

## 008 items: fixed vs still open

| 008 item | Status |
| --- | --- |
| #1 vault window too narrow | **Fixed** (D015). Early press inside the reach clears. |
| #2 stumble seating on hazard tops | **Closed as accepted.** Joao rejected D016; behaviour unchanged. |
| #3 silhouette readability | **Deferred** to GB-004 by 009. |
| #4 slide end on release | **Closed as accepted** in 009 (minimum duration stays). |
| #4 gap recovery | **Closed as accepted** in 009 for Greybox. Still listed as a later Joao call. |
| #4 vault solids jumpable | **Closed as accepted** in 009. |
| #4 unreachable ledges | **Closed as accepted** in 009 (decoration). |
| #5 `reachM` / `SPEED_EPSILON` in code | **Fixed.** Both are required `moves.json` fields. |
| #5 sim test imports input | **Fixed.** |

## Builder's flagged gaps

| Gap | Finding | Decision |
| --- | --- | --- |
| While vaulting, every vault solid is ignored, not only the engaged one | Confirmed in code: `tick.ts:69` sets `isVaulting = vaultTimerS > 0`, and `collision.ts` skips every `vault` solid while that is true. The engagement in `runner.ts` only keeps the timer above 0. Reproduced on a synthetic level: a second vault solid at x 20.6 w 1.2, entirely inside the engaged solid's span (x 20–22.4), is passed with no vault press, no stumble and gap 10 (`probe4.log`). If the second solid extends past the engaged one, the runner passes through it while vaulting and then stumbles once the engaged solid is cleared (`probe3.log`, second solid at 21.5). greybox-01 vault solids: x 58 w 2.4, x 158 w 2.6, x 262 w 2.5. The gaps between them are 97.6 m and 101.4 m. One vault lasts at most about 5 m of travel (2.2 m reach + 2.6 m solid + 0.6 m hitbox, plus at most about 0.5 m of leftover `vaultWindowS` after clearing). So no second vault solid can be reached mid-vault on greybox-01. | **Does not block. Goes to the Architect** for any later course that places vault solids within about 5 m of each other. |
| Stumble seating remains | Confirmed unchanged. | Accepted (D016 rejected). |
| Deferred audit 006 #2 | Still not done. | Acceptable; the file is outside the allowed lists. |
| Gap never recovers | Confirmed. | Accepted in 009. |

## Builder claims vs observed

- install / test (14 tests) / build (22 modules) / dev PASS: confirmed.
- 9 changed files, all allowed; `pursuer.test.ts` fixture-only: confirmed.
- Early vault at 1.5–2 m clears without stumble: confirmed, and it holds across the whole reach.
- Required `vaultReachM` / `pursuerSpeedEpsilon`, no literals left: confirmed.
- No sim test imports input; `mapInput.test.ts` passes: confirmed.
- Stumble seating unchanged: confirmed by identical collision body and identical idle trajectory.
- Clean escape about 34.6 s: confirmed (34.45–34.49 s in the browser).
- Gap about all vault solids being ignored while vaulting: confirmed and reproduced on a synthetic level; not reachable on greybox-01.

## Ranked follow-ups (non-blocking)

1. **Architect, later courses:** decide whether vault contact-ignore should apply only to the engaged solid (`tick.ts:69`, `collision.ts` vault skips). Needed only if a course puts vault solids within about 5 m of each other. It would need `tick.ts` or collision API changes.
2. **Low, Builder:** move the engaged-vault reference from the `WeakMap` (`runner.ts:23`) onto `World`, and clear it in `reset`, so the stale-engagement cleanup is not needed.
3. **Low, Builder:** add a sim-level test that a held `jumpPressed: false` after a jump does not re-jump on landing, to replace the coverage removed from `world.test.ts`.
4. **Deferred:** silhouette readability (GB-004) and the data-layer tuning-rejection test (audit 006 #2).
