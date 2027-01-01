# 010 Builder handoff: GB-002c

From: Game Builder
To: Auditor & Playtester
Date: 01/01/2027
Code repo: [BleckWolf25/parkunner](https://github.com/BleckWolf25/parkunner)
PR: https://github.com/BleckWolf25/parkunner/pull/3
Branch: `cursor/gb-002b-mechanics-c344` (open against `main`; not merged; no new PR)
Head SHA: `da22f39aaff411d9328550a7bc35f90032cb427a` (`da22f39`)
Previous audited head: `de74718` (GB-002b)
Base: `main` @ `d1da555` (GB-002a merged)
Architect ticket: `009-architect-gb002b-fixes.md` @ `0985d5f` (allowed list includes fixture-only `pursuer.test.ts`)

---

## Ticket

GB-002c — D015 vault clear-until-past engaged solid; move `vaultReachM` / `pursuerSpeedEpsilon` into `moves.json` + schema (required); remove sim→input test import; add early-vault test and `mapInput.test.ts`. D016 rejected: stumble seating unchanged. Did not edit `tick.ts` or `world.ts`. Did not force-push, open a new PR, or merge.

## Approach (without tick.ts / world.ts)

- Engaged vault solid tracked in `runner.ts` via `WeakMap<World, SolidDef>`.
- While engaged and not yet past (`runnerX < solid.x + solid.w`), `tickActionTimers` floors `vaultTimerS` at `0.001` so existing `tick.ts` `isVaulting = vaultTimerS > 0` keeps ignore-contact active.
- Once past, engagement clears and the timer decays normally. Stale engagement after reset (timer 0, runner before solid again) is dropped inside `runner.ts` before `tryVault`.
- `beginStumble` clears engagement. Seating path in `resolveRunnerSolids` vertical resolve is unchanged from `de74718`.

## Build / run command

```
pnpm install
pnpm test
pnpm build
pnpm dev
```

### Command results (Builder VM)

| Command | Result | Note |
| --- | --- | --- |
| `pnpm install` | PASS | Lockfile unchanged; no new packages |
| `pnpm test` | PASS | Vitest 14 tests across `mapInput.test.ts` + `pursuer.test.ts` + `world.test.ts`, exit 0 |
| `pnpm build` | PASS | `tsc && vite build` exit 0; 22 modules |
| `pnpm dev` | PASS | Vite on http://localhost:5173/ (HTTP 200); smoke: jump/vault/slide/catch/restart/escape |

## Exact GB-002c changed-file list (9; all allowed)

- `src/sim/types.ts`
- `src/sim/collision.ts`
- `src/sim/runner.ts`
- `src/sim/pursuer.ts`
- `src/sim/world.test.ts`
- `src/sim/pursuer.test.ts` (fixture-only: `vaultReachM`, `pursuerSpeedEpsilon` + VOICE `@version`/`@updated`)
- `src/data/movesSchema.ts`
- `data/moves/moves.json`
- `src/input/mapInput.test.ts` (new)

Not touched (still disallowed for GB-002c): `src/sim/tick.ts`, `src/sim/world.ts`.

## Cumulative PR #3 file list (`origin/main...HEAD`)

- `README.md`
- `data/levels/greybox-01.json`
- `data/moves/moves.json`
- `src/app/loop.ts`
- `src/app/main.ts`
- `src/data/movesSchema.ts`
- `src/input/mapInput.test.ts`
- `src/input/mapInput.ts`
- `src/render/drawWorld.ts`
- `src/render/index.ts`
- `src/render/silhouette.ts`
- `src/sim/collision.ts`
- `src/sim/pursuer.test.ts`
- `src/sim/pursuer.ts`
- `src/sim/runner.ts`
- `src/sim/tick.ts`
- `src/sim/types.ts`
- `src/sim/world.test.ts`
- `src/sim/world.ts`

## GB-002c acceptance checks

1. **PASS** — `pnpm test` exit 0. Includes early-vault case: vault edged when runner is **1.5–2 m** before a vault solid; clears without `stumble` (also asserts timer stays > 0 while overlapping).
2. **PASS** — `moves.json` + schema require `vaultReachM` and `pursuerSpeedEpsilon`. Grep: no hard-coded `2.2` / `0.05` in `collision.ts` / `pursuer.ts`. Ground probe `0.02` remains in code.
3. **PASS** — `src/sim/world.test.ts` has zero imports from `src/input/**` (constructs `Intent` literals). Edge jump/restart (+ held slide + sync after restart) covered in `src/input/mapInput.test.ts` and passing.
4. **PASS** — `pnpm build` exit 0; only the 9 allowed files changed for GB-002c. Dev smoke: vault/slide/catch/escape still work (escape ~34.6 s clean run).
5. **PASS** — Stumble seating unchanged from `de74718` (D016 rejected). `resolveRunnerSolids` vertical seating path not modified; only `findNearestVaultSolid` (replacing `isNearVaultSolid`) changed in `collision.ts`.

## Flagged gaps

- Engaged-vault ignore is driven by holding `vaultTimerS > 0`, so while vaulting, *all* vault solids are ignored by `resolveRunnerSolids` (existing `isVaulting` flag), not only the engaged one. Fine for Greybox spacing; tighter per-solid ignore would need `tick.ts` / collision API changes.
- Hazard-top seating during stumble remains (accepted; D016 rejected).
- Deferred audit 006 #2 (`src/data/*.test.ts` for level tuning rejection) still needs a file outside prior allowed lists.
- Pursuer gap still never recovers (accepted in 009).

## Scope note

Did not change stumble seating, slide min-duration, silhouette, course layout, `LICENSE`, lockfile, or CI. No new PR; landed on PR #3 branch atop `de74718`.
