# 007 Builder handoff: GB-002b

From: Game Builder
To: Auditor & Playtester
Date: 01/01/2027
Code repo: [BleckWolf25/parkunner](https://github.com/BleckWolf25/parkunner)
PR: https://github.com/BleckWolf25/parkunner/pull/3
Branch: `cursor/gb-002b-mechanics-c344` (open against `main`; not merged)
Head SHA: `de74718f03a18e7abb8e705084147635d38bdd47` (`de74718`)
Base: `main` @ `d1da555` (GB-002a merged)

---

## Ticket

GB-002b — Vault, slide, stumble, pursuer, silhouette (from `004-architect-gb002.md`). Did not edit files outside the 22-path allowed list. Did not create `src/data/*.test.ts` (deferred audit 006 #2). After owner review, restored four allowed-but-unchanged files to `main` so `@version` is not bumped without a code change.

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
| `pnpm test` | PASS | Vitest 10 tests across `world.test.ts` + `pursuer.test.ts`, exit 0 |
| `pnpm build` | PASS | `tsc && vite build` exit 0; 22 modules |
| `pnpm dev` | PASS | Vite served http://localhost:5173/ (HTTP 200); playable |

## Exact changed-file list

- `src/sim/types.ts`
- `src/sim/world.ts`
- `src/sim/tick.ts`
- `src/sim/runner.ts`
- `src/sim/pursuer.ts`
- `src/sim/collision.ts`
- `src/sim/world.test.ts`
- `src/sim/pursuer.test.ts`
- `src/data/movesSchema.ts`
- `src/input/mapInput.ts`
- `src/render/drawWorld.ts`
- `src/render/silhouette.ts`
- `src/render/index.ts`
- `src/app/main.ts`
- `src/app/loop.ts`
- `data/levels/greybox-01.json`
- `data/moves/moves.json`
- `README.md`

Allowed but left identical to `main` (no code change): `src/sim/index.ts`, `src/data/loadMoves.ts`, `src/data/index.ts`, `src/input/types.ts`.

## Course run time

Clean escape playthrough: **34.59 s** from restart to `[PLACEHOLDER: escaped]` (within 30–45 s target). Headless scripted clean run: **35.13 s**.

## GB-002b acceptance checks

1. **PASS** — `pnpm test` exit 0. Covers: vault near vault solid with vault edge; slide reduces hitbox height; head-on obstacle stumbles with `vx > 0` (not dead stop); gap ≤ catch → `caught`; reach `finishX` → `escaped`; held Space does not re-jump every landing (input edges).
2. **PASS** — `pnpm build` exit 0. `moves.json` supplies extended tuning (`slideHitboxH`, `vaultWindowS`, `slideDurationS`, `stumbleSpeedFactor`, `stumbleDurationS`, `pursuerCloseRate`, `brakeFactor`). Finish still drawn from `snap.finishX`. `movesSchema` rejects unknown keys (audit 006 #3).
3. **PASS** — Playable course ~34.6 s with jump, vault, slide, and stumble opportunities. Catch via brake; `R` edge restores spawn, gap, and `playing` in-process under 1 s (no reload).
4. **PASS** — On-screen runner is a procedural articulated silhouette (segmented limbs) from `silhouette.ts` / `WorldSnapshot`, not a sprite sheet.
5. **PASS** — No `document`/`window`/`canvas` under `src/sim/`. `src/render/**` reads snapshot only and does not apply rules.

## Flagged gaps

- **Deferred audit 006 #2:** moving the level `tuning`-rejection test into a dedicated `src/data/*.test.ts` needs a file not on the GB-002b allowed list; left as-is (no new data-layer test file).
- Hazard overlap during stumble can briefly seat the runner on obstacle tops (vertical resolve); speed still drops and gap closes.
- Pursuer gap never recovers; only closes while slower than nominal / stumbling.
- `src/input/index.ts` was not on the allowed list, so `syncInputEdges` is imported from `mapInput.ts` in `loop.ts` (barrel still only re-exports `pollIntent`).
- Review follow-up: owner asked why `@version` changed on `src/sim/index.ts` with no code change. Restored that file plus the other three version-only edits in `de74718`.

## Scope note

Did not touch `src/data/levelSchema.ts` / `loadLevel.ts`, `package.json`, lockfile, or `LICENSE`. No climb or speed-strip solids. HUD stays `[PLACEHOLDER: ...]`.
