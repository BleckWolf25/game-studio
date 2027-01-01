# 004 Architect Spec: revised GB-002

From: Game Architect
To: Game Builder
Date: 01/01/2027
Code repo: [BleckWolf25/parkunner](https://github.com/BleckWolf25/parkunner) (`main` @ `fc2ac84`, GB-001 merged; audited `d7c2c5b` PASS in `003-audit-gb001.md`)
Studio docs: `ARCHITECTURE.md`, `DECISIONS.md` (D011–D014), `STATE.md`
Supersedes: `001-architect-spec.md` section "Ticket GB-002" (do not implement the old GB-002 text)
Do not edit `VOICE.md` Section 7.
Do not start work until Joao approves this revision (branch only; not on `main` yet).

---

## Creative protocol

1. Cliché rejected: sprite-sheet / Spine "Vector-like" temp art, and pursuer / stumble / finish logic invented in the renderer (screen overlap, hard-coded finish x). Rejected because the brief bans Nekki art copy and requires headless pursuer gap + stumble speed rules, with render sampling `WorldSnapshot` only (D001/D008/D012/D013).
2. Invert: finish, solids, and pose come only from the snapshot; tuning comes only from `moves.json`.
3. Borrow: stencil / high-contrast chase signage; quiet flat blocks around one readable silhouette + gap.
4. Focal detail: pursuer gap + runner state readability.

---

## Ticket GB-002 — Vault, slide, stumble, pursuer, silhouette (revised)

### Goal

Finish the Greybox playable list on the merged GB-001 base: move all sim tuning into `data/moves/moves.json`, add vault / slide / stumble / pursuer catch-escape, edge-triggered jump/vault/restart intents, `WorldSnapshot.finishX` (and copied solids), procedural articulated silhouette, and a ~30–45 s `greybox-01` course. Fold in audit cleanup that fits this allowed list (snapshot copy, drop dead helpers, README em dashes).

### Rejected cliché (and why)

Rejected: keep GB-001's stop-dead walls + held-Space bunny-hop + finish drawn at the last solid + tuning still inside the level JSON, then slap a sprite on top. That preserves the audit gaps, contradicts D003/D011–D014, and teaches the wrong seams for every later ticket.

### Allowed files (exact; create or edit only these)

- `src/sim/types.ts`
- `src/sim/world.ts`
- `src/sim/tick.ts`
- `src/sim/runner.ts`
- `src/sim/pursuer.ts`
- `src/sim/collision.ts`
- `src/sim/index.ts`
- `src/sim/world.test.ts`
- `src/sim/pursuer.test.ts`
- `src/data/levelSchema.ts`
- `src/data/loadLevel.ts`
- `src/data/movesSchema.ts`
- `src/data/loadMoves.ts`
- `src/data/index.ts`
- `src/input/types.ts`
- `src/input/mapInput.ts`
- `src/render/drawWorld.ts`
- `src/render/silhouette.ts`
- `src/render/index.ts`
- `src/app/main.ts`
- `src/app/loop.ts`
- `data/levels/greybox-01.json`
- `data/moves/moves.json`
- `README.md`

### Data schema / interface contract

Follow `ARCHITECTURE.md` + D011–D014:

1. **Tuning (D011):** Remove `LevelDef.tuning` from types, schema, `greybox-01.json`, and world. Add `MovesDef` + `data/moves/moves.json` + loaders. `createWorld(level, moves)` stores moves on the world (or equivalent) and uses them for all speeds/impulses/hitbox sizes/stumble/pursuer rates. Loader rejects level JSON that still contains `tuning`. No per-level overrides.
2. **Intent (D014):** Same fields. `jumpPressed`, `vaultPressed`, `restartPressed` are **edges** (true only on key-down transition). `slidePressed`, `brakePressed` are **held levels**. Edge/held detection lives in `src/input` (module-local previous key set is allowed). Sim must not read `KeyboardEvent`, `keysDown`, or prior keys.
3. **WorldSnapshot (D012 + audit #4):** Add `finishX: number` from `level.finishX`. Render draws the finish marker at `snap.finishX` only (delete `courseEndX` / rightmost-solid finish).
4. **Solids copy (audit #4):** `snapshot` returns a shallow-copied `solids` array of solid object copies, not `world.level.solids` by reference.
5. **Stumble (D013):** Head-on `obstacle` or non-vaulted `vault` contact enters `stumble` (apply `stumbleSpeedFactor`, close pursuer gap per moves). Do not permanently pin `vx = 0` as a wall. Successful vault clears vault contact without stumble.
6. **Pursuer / outcomes:** Track `pursuerGapM`; `<= catchGapM` → `caught`; `runner` reaches `finishX` without catch → `escaped`.
7. **Silhouette:** `silhouette.ts` maps snapshot pose/state → joint polylines; no sprite sheets / binary art.
8. **Cleanup in-scope (audit #5):** Remove unused `buildHitbox` helper (inline or keep a single shared AABB literal pattern without a dead export). Remove unused `LoopHandles` export type if nothing needs it (keep `startLoop` return shape minimal). Replace README em dashes (`—`) with plain punctuation (colon or hyphen).

### Layer boundary rules

- Same forbidden deps as `ARCHITECTURE.md` / D001 / D008.
- Pursuer, stumble, vault, slide rules live in `sim` only.
- `drawWorld` / `silhouette` read snapshot only; no mutation of world or level JSON.
- Input owns edges; sim never imports input runtime beyond consuming `Intent` values passed into `step`.
- Still no climb, loot, accounts, store UI, speed-strip solids, or `LICENSE` file (D010).

### Build / run / test commands

```
pnpm install
pnpm test
pnpm build
pnpm dev
```

### Acceptance checks

1. `pnpm test` exits 0 and covers: vault near a `vault` solid with vault edge intent succeeds; slide reduces hitbox height; head-on obstacle contact stumbles and reduces `vx` (not permanent stop-dead); gap ≤ catch → `caught`; `x` reaches `finishX` → `escaped`; held jump does **not** re-jump every landing (edge only); `snapshot().finishX === level.finishX`; mutating `snapshot().solids` does not mutate `world.level.solids`.
2. `pnpm build` exits 0. `greybox-01.json` has **no** `tuning` field; `data/moves/moves.json` exists and supplies run/jump/slide/vault/stumble/pursuer numbers. Level loader rejects a level payload that still includes `tuning`.
3. Playable `pnpm dev` course ~30–45 s at nominal pace includes at least one jump, one vault, one slide, and one stumble opportunity before finish; finish marker lines up with escape `finishX`; on catch, `R` (edge) restores spawn, gap, and `playing` in-process under 1 s.
4. On-screen runner is a procedural silhouette (segmented limbs), not a sprite sheet, driven only by `WorldSnapshot`.
5. Import boundary holds: no `document`/`window`/`canvas` under `src/sim/`; `src/render/**` does not apply rules; README has no em dashes; `buildHitbox` and unused `LoopHandles` export are gone.

### Trade-offs / hidden complexity

- Moving tuning out of the level forces a world/schema migration in this ticket; do it first so tests do not keep feeding `LevelDef.tuning`.
- Edge intents need a prev-key set in input: reset that set on restart so a held Space across `R` does not fire a phantom jump edge unless the key actually transitions again (document the chosen behaviour in a one-line comment if non-obvious).
- Stumble vs vault timing is easy to over-tune; keep windows generous and numbers in `moves.json` only.
- Silhouette keyed off state + phase time only; no general animation graph in Greybox.
- Brake without speed-strips may feel weak; do not invent strip solids here.

### Audit follow-ups folded vs deferred

| Audit item | Disposition |
| --- | --- |
| #1 finishX on snapshot + draw at finishX | **Folded** (D012; core GB-002) |
| #2 tuning home → moves.json | **Folded** (D011; core GB-002) |
| #3 stumble vs stop-dead; jump edge | **Folded** (D013, D014; core GB-002) |
| #4 copy solids in snapshot | **Folded** (`src/sim/world.ts` allowed) |
| #5 remove `buildHitbox`, remove `LoopHandles` export, README em dashes | **Folded** (`collision.ts`, `loop.ts`, `README.md` allowed) |

Deferred (out of this ticket or needs Joao):

- Alias imports instead of relative `.ts` paths (repo-wide convention; not a GB-002 behaviour goal).
- `tsconfig.node.json` reference cleanup (not on allowed list as a change target unless already touched; leave alone).
- Render colour / HUD string data files (acceptable Greybox placeholders per audit).
- Climb, speed-strips, touch/gamepad, theme/VOICE §7 (open questions).

### Open questions for Joao (not decided here)

- Original setting / theme name, tone, and urban material palette (`VOICE.md` Section 7 still blank).
- Whether climb shares vault state later or needs its own state.
- Speed-strip boost / brake feel targets for post-Greybox.
- Touch / gamepad bindings beyond keyboard.
- Whether any later milestone should allow sparse per-level tuning overrides (Greybox locked to none).

---

## Routing

- After Joao approves this branch → merge to game-studio `main` → Next bot: Game Builder on **GB-002** only, exact allowed files above.
- After Builder finishes: Auditor & Playtester with `pnpm install && pnpm test && pnpm build && pnpm dev` and the changed-file list.
- Writing / Voice critic: PARKED (Greybox; VOICE §7 blank).
