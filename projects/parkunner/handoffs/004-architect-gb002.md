# 004 Architect Spec: revised GB-002 (split)

From: Game Architect
To: Game Builder
Date: 01/01/2027
Code repo: [BleckWolf25/parkunner](https://github.com/BleckWolf25/parkunner) (`main` @ `fc2ac84`, GB-001 merged; audited `d7c2c5b` PASS in `003-audit-gb001.md`)
Studio docs: `ARCHITECTURE.md`, `DECISIONS.md` (D011–D014 owner-approved), `STATE.md`
Supersedes: `001-architect-spec.md` section "Ticket GB-002" (do not implement the old monolithic GB-002 text)
Do not edit `VOICE.md` Section 7.
Joao approved D011–D014 and the GB-002a → GB-002b split. Implement **GB-002a** first; do not start GB-002b until GB-002a is merged and Auditor PASS.

---

## Creative protocol

1. Cliché rejected: sprite-sheet / Spine "Vector-like" temp art, and pursuer / stumble / finish logic invented in the renderer (screen overlap, hard-coded finish x). Rejected because the brief bans Nekki art copy and requires headless pursuer gap + stumble speed rules, with render sampling `WorldSnapshot` only (D001/D008/D012/D013).
2. Invert: finish, solids, and pose come only from the snapshot; tuning comes only from `moves.json`.
3. Borrow: stencil / high-contrast chase signage; quiet flat blocks around one readable silhouette + gap.
4. Focal detail: pursuer gap + runner state readability.

---

## Ticket GB-002a — Moves home, finishX, snapshot/copy cleanup

### Goal

Clean-up only, no new gameplay. Move all sim tuning into `data/moves/moves.json` (D011), add `WorldSnapshot.finishX` and draw the finish from it (D012), copy solids in the snapshot (audit #4), remove `buildHitbox` and the unused `LoopHandles` export, and drop README em dashes (audit #5). Auto-run / jump / restart behaviour stays the same aside from the finish marker lining up with escape.

### Rejected cliché (and why)

Rejected: leave `LevelDef.tuning` in place "until mechanics land," keep drawing finish at the rightmost solid, and ship dead helpers until a big gameplay PR. That prolongs the D003/D011 contract break and mixes cleanup with vault/slide risk.

### Allowed files (exact; create or edit only these)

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

### Data schema / interface contract

1. **Tuning (D011):** Remove `LevelDef.tuning` / `LevelTuning` from types, level schema, and `greybox-01.json`. Add `MovesDef` with at least the GB-001 numbers (`runSpeed`, `gravity`, `jumpVelocity`, `hitboxW`, `hitboxH`) in `data/moves/moves.json` using the same values currently in the level. `createWorld(level, moves)` stores moves on the world; tick/runner/world read moves, not level tuning. Level loader **rejects** JSON that still contains `tuning`. No per-level overrides.
2. **WorldSnapshot (D012):** Add `finishX: number` from `level.finishX`. `drawWorld` draws the finish at `snap.finishX` only (delete `courseEndX` / rightmost-solid finish).
3. **Solids copy (audit #4):** `snapshot().solids` is a shallow-copied array of solid copies, not the live `world.level.solids` reference.
4. **Cleanup (audit #5):** Remove unused `buildHitbox`; remove unused `LoopHandles` export (keep a minimal `startLoop` return if needed); replace README em dashes (`—`) with plain punctuation.
5. **Do not change:** jump held-vs-edge behaviour, stop-dead obstacle collision, pursuer rules, vault/slide/stumble states in gameplay, silhouette art, or Intent edge semantics (those are GB-002b).

### Layer boundary rules

- Same forbidden deps as `ARCHITECTURE.md` / D001 / D008.
- Sim still has no DOM/Canvas; render still reads snapshot only.
- No new gameplay modules (`pursuer.ts`, `silhouette.ts`) in this ticket.
- No `LICENSE` file (D010).

### Build / run / test commands

```
pnpm install
pnpm test
pnpm build
pnpm dev
```

### Acceptance checks

1. `pnpm test` exits 0; existing auto-run and jump coverage still pass after moving tuning to moves; plus asserts `snapshot().finishX === level.finishX` and mutating `snapshot().solids` does not mutate `world.level.solids`.
2. `pnpm build` exits 0. `greybox-01.json` has **no** `tuning` field; `data/moves/moves.json` exists with the former level tuning values. Level loader rejects a payload that still includes `tuning`.
3. `pnpm dev`: auto-run, Space jump, and `R` restart still work as in GB-001; the **only** intentional visible behaviour change is the finish line drawn at `finishX` (55), matching escape, not at the rightmost solid (60).
4. Grep/import: no `document`/`window`/`canvas` under `src/sim/`; `buildHitbox` gone; unused `LoopHandles` export gone; README has no em dashes.
5. No vault/slide/stumble/pursuer/silhouette/edge-intent behaviour added in this ticket.

---

## Ticket GB-002b — Vault, slide, stumble, pursuer, silhouette

### Goal

Mechanics on top of a merged + audited GB-002a: vault, slide, stumble on head-on contact (D013), edge-triggered jump/vault/restart (D014), pursuer catch/escape, procedural articulated silhouette, and a ~30–45 s greybox course. Depends on GB-002a PASS.

### Rejected cliché (and why)

Rejected: keep stop-dead walls + held-Space bunny-hop, invent pursuer overlap in the renderer, and drop in a sprite sheet labeled temporary Vector art. That fights the brief and D013/D014/D005/D008.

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

1. **Intent (D014):** `jumpPressed`, `vaultPressed`, `restartPressed` are **edges**; `slidePressed`, `brakePressed` are **held**. Edge/held detection in `src/input` only (module-local prev keys allowed). Sim never reads raw keys.
2. **MovesDef extension:** Add vault/slide/stumble/pursuer/brake tuning fields per `ARCHITECTURE.md` (`slideHitboxH`, `vaultWindowS`, `slideDurationS`, `stumbleSpeedFactor`, `stumbleDurationS`, `pursuerCloseRate`, `brakeFactor`, …) into schema + `moves.json`. Still no per-level overrides (D011).
3. **Stumble (D013):** Head-on `obstacle` or non-vaulted `vault` contact enters `stumble` (speed loss, pursuer closes). Successful vault clears vault contact without stumble. Do not permanently pin `vx = 0` as a wall.
4. **Pursuer / outcomes:** `pursuerGapM`; `<= catchGapM` → `caught`; reach `finishX` without catch → `escaped`.
5. **Silhouette:** `silhouette.ts` maps snapshot pose/state → joint polylines; `drawWorld` uses it; no sprite sheets / binary art.
6. **Course:** `greybox-01` playable ~30–45 s at nominal pace with jump, vault, slide, and stumble opportunities before finish.

### Layer boundary rules

- Same forbidden deps as `ARCHITECTURE.md` / D001 / D008.
- Pursuer, stumble, vault, slide rules live in `sim` only.
- `drawWorld` / `silhouette` read snapshot only.
- Input owns edges; sim only consumes `Intent` passed into `step`.
- Still no climb, loot, accounts, store UI, speed-strip solids, or `LICENSE` file (D010).

### Build / run / test commands

```
pnpm install
pnpm test
pnpm build
pnpm dev
```

### Acceptance checks

1. `pnpm test` exits 0 and covers: vault near a `vault` solid with vault edge intent succeeds; slide reduces hitbox height; head-on obstacle contact stumbles and reduces `vx` (not permanent stop-dead); gap ≤ catch → `caught`; reach `finishX` → `escaped`; held jump does **not** re-jump every landing (edge only).
2. `pnpm build` exits 0; `moves.json` supplies the extended tuning; finish still comes from `snap.finishX`.
3. Playable `pnpm dev` course ~30–45 s includes at least one jump, one vault, one slide, and one stumble opportunity before finish; on catch, `R` (edge) restores spawn, gap, and `playing` in-process under 1 s.
4. On-screen runner is a procedural silhouette (segmented limbs), not a sprite sheet, driven only by `WorldSnapshot`.
5. Import boundary holds: no `document`/`window`/`canvas` under `src/sim/`; `src/render/**` does not apply rules.

---

## Trade-offs / hidden complexity

- Moving tuning out of the level (002a) forces a world/schema migration before mechanics; do 002a first so 002b tests never feed `LevelDef.tuning`.
- Edge intents need a prev-key set in input: reset that set on restart so a held Space across `R` does not fire a phantom jump edge unless the key actually transitions again (document the chosen behaviour in a one-line comment if non-obvious).
- Stumble vs vault timing is easy to over-tune; keep windows generous and numbers in `moves.json` only.
- Silhouette keyed off state + phase time only; no general animation graph in Greybox.
- Brake without speed-strips may feel weak; do not invent strip solids here.

## Audit follow-ups folded vs deferred

| Audit item | Disposition |
| --- | --- |
| #1 finishX on snapshot + draw at finishX | **Folded into GB-002a** (D012) |
| #2 tuning home → moves.json | **Folded into GB-002a** (D011) |
| #3 stumble vs stop-dead; jump edge | **Folded into GB-002b** (D013, D014) |
| #4 copy solids in snapshot | **Folded into GB-002a** |
| #5 remove `buildHitbox`, remove `LoopHandles` export, README em dashes | **Folded into GB-002a** |

Deferred (out of these tickets or needs Joao):

- Alias imports instead of relative `.ts` paths (repo-wide convention; not a GB-002 behaviour goal).
- `tsconfig.node.json` reference cleanup (not on allowed lists; leave alone).
- Render colour / HUD string data files (acceptable Greybox placeholders per audit).
- Climb, speed-strips, touch/gamepad, theme/VOICE §7 (open questions).

## Open questions for Joao (not decided here)

- Original setting / theme name, tone, and urban material palette (`VOICE.md` Section 7 still blank).
- Whether climb shares vault state later or needs its own state.
- Speed-strip boost / brake feel targets for post-Greybox.
- Touch / gamepad bindings beyond keyboard.
- Whether any later milestone should allow sparse per-level tuning overrides (Greybox locked to none).

---

## Routing

- Next bot: Game Builder on **GB-002a** only (exact allowed files above).
- After GB-002a Builder finishes: Auditor & Playtester with `pnpm install && pnpm test && pnpm build && pnpm dev` and the changed-file list.
- After GB-002a Auditor PASS: Game Builder on **GB-002b** only.
- Writing / Voice critic: PARKED (Greybox; VOICE §7 blank).
