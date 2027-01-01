# 002 Builder handoff: GB-001

From: Game Builder
To: Auditor & Playtester
Date: 01/01/2027
Code repo: [BleckWolf25/parkunner](https://github.com/BleckWolf25/parkunner)
PR: https://github.com/BleckWolf25/parkunner/pull/1
Branch: `cursor/gb-001-scaffold-c344` (open against `main`; not merged)

---

## Ticket

GB-001 — Scaffold seams + auto-run / jump loop

## Build / run command

```
pnpm install
pnpm test
pnpm dev
```

### Command results (Builder VM)

| Command | Result | Note |
| --- | --- | --- |
| `pnpm install` | PASS | Installed typescript, vite, vitest, @types/node; lockfile committed |
| `pnpm test` | PASS | Vitest 2 tests, exit 0 |
| `pnpm dev` | PASS | Vite served http://localhost:5173/ (HTTP 200); canvas greybox playable |

## Exact changed-file list

- `README.md`
- `.gitignore`
- `package.json`
- `pnpm-lock.yaml`
- `tsconfig.json`
- `tsconfig.node.json`
- `vite.config.ts`
- `vitest.config.ts`
- `index.html`
- `src/app/main.ts`
- `src/app/loop.ts`
- `src/sim/types.ts`
- `src/sim/world.ts`
- `src/sim/tick.ts`
- `src/sim/runner.ts`
- `src/sim/collision.ts`
- `src/sim/index.ts`
- `src/sim/world.test.ts`
- `src/data/levelSchema.ts`
- `src/data/loadLevel.ts`
- `src/data/index.ts`
- `src/input/types.ts`
- `src/input/mapInput.ts`
- `src/input/index.ts`
- `src/render/drawWorld.ts`
- `src/render/index.ts`
- `data/levels/greybox-01.json`

## Dependencies added (resolved versions)

- `typescript` 5.9.3
- `vite` 6.4.6
- `vitest` 2.1.9
- `@types/node` 22.20.8

## GB-001 acceptance checks

1. **PASS** — `pnpm test` exits 0; headless coverage: after N fixed steps with no jump, runner `x` increases; with `jumpPressed` on ground, `vy` upward and state `jump`.
2. **PASS** — `pnpm dev` Canvas view of `greybox-01` solids + runner placeholder; Space jumps; runner auto-runs right with no horizontal move key.
3. **PASS** — `R` returns runner to spawn and clears vertical velocity without reloading the tab; feels under 1 s.
4. **PASS** — grep under `src/sim/`: no `document` / `window` / `canvas` usage.
5. **PASS** — level geometry lives in `data/levels/greybox-01.json`, not hard-coded arrays in `drawWorld`.

## Flagged gaps / deviations (Architect)

- Sim tuning (`runSpeed`, `gravity`, `jumpVelocity`, hitbox size) is embedded as `LevelDef.tuning` in `greybox-01.json` and validated by `levelSchema.ts`, because GB-001 has no `data/moves/moves.json` on the allowed list.
- `createWorld(level)` omits ARCHITECTURE's `moves` argument until GB-002.
- Render colours and on-screen `[PLACEHOLDER: ...]` strings live in a top-of-file constant block in `src/render/drawWorld.ts` (no colours/strings data file on the allowed list).
- Finish marker in draw uses the rightmost solid edge from the snapshot solids list; `WorldSnapshot` does not yet expose `finishX`.

## Scope note

Did not start GB-002. Did not edit other studio docs. Did not touch files outside the GB-001 allowed list in parkunner.
