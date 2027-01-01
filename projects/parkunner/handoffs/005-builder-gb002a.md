# 005 Builder handoff: GB-002a

From: Game Builder
To: Auditor & Playtester
Date: 01/01/2027
Code repo: [BleckWolf25/parkunner](https://github.com/BleckWolf25/parkunner)
PR: https://github.com/BleckWolf25/parkunner/pull/2
Branch: `cursor/gb-002a-cleanup-c344` (open against `main`; not merged)
Head SHA: `c70ee990db907d2d7a84080fada4351815104c33` (`c70ee99`)
Base: `main` @ `fc2ac84` (GB-001 merged)

---

## Ticket

GB-002a — Moves home, finishX, snapshot/copy cleanup (from `004-architect-gb002.md`). No new gameplay. Did not start GB-002b.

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
| `pnpm test` | PASS | Vitest 5 tests, exit 0 |
| `pnpm build` | PASS | `tsc && vite build` exit 0; 21 modules |
| `pnpm dev` | PASS | Vite served http://localhost:5173/ (HTTP 200); playable |

## Exact changed-file list

- `src/sim/types.ts`
- `src/sim/world.ts`
- `src/sim/tick.ts`
- `src/sim/runner.ts`
- `src/sim/collision.ts`
- `src/sim/index.ts`
- `src/sim/world.test.ts`
- `src/data/levelSchema.ts`
- `src/data/loadLevel.ts`
- `src/data/movesSchema.ts`
- `src/data/loadMoves.ts`
- `src/data/index.ts`
- `src/render/drawWorld.ts`
- `src/app/main.ts`
- `src/app/loop.ts`
- `data/levels/greybox-01.json`
- `data/moves/moves.json`
- `README.md`

## GB-002a acceptance checks

1. **PASS** — `pnpm test` exit 0. Existing auto-run and jump coverage still pass with tuning in `MovesDef`. Asserts `snapshot().finishX === level.finishX`. Mutating `snapshot().solids` does not mutate `world.level.solids`. Loader rejects a payload that still includes `tuning`.
2. **PASS** — `pnpm build` exit 0. `greybox-01.json` has no `tuning` field. `data/moves/moves.json` holds the former level values (`runSpeed` 8, `gravity` 28, `jumpVelocity` 11, `hitboxW` 0.6, `hitboxH` 1.6). Level loader rejects `tuning`.
3. **PASS** — `pnpm dev`: auto-run, Space jump, and `R` restart still work as in GB-001. Finish line drawn at `finishX` 55 (ground continues to 60). Browser: finish screen x ≈243–246 vs ground end ≈440 (~200 px ≈ 5 m at 40 px/m). Escaped HUD appears at the finish.
4. **PASS** — no `document`/`window`/`canvas` under `src/sim/`; `buildHitbox` gone; `LoopHandles` export gone; README has no em dashes.
5. **PASS** — no vault/slide/stumble/pursuer/silhouette/edge-intent behaviour added.

## Flagged gaps / notes

- `MovesDef` currently carries only the GB-001 tuning fields; ARCHITECTURE lists additional vault/slide/stumble/pursuer fields for GB-002b.
- Render colours / HUD `[PLACEHOLDER]` strings remain top-of-file constants in `drawWorld.ts` (acceptable Greybox per audit; no data file on the allowed list).
- Jump held-vs-edge, stop-dead obstacle collision, and stumble remain unchanged (deferred to GB-002b / D013 / D014).

## Scope note

Did not start GB-002b. Did not edit other studio docs. Did not touch files outside the GB-002a allowed list in parkunner. No `package.json` / lockfile changes.
