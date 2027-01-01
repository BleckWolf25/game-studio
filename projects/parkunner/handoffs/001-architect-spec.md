# 001 Architect Spec: parkunner Greybox tickets

From: Game Architect
To: Game Builder
Date: 01/01/2027
Code repo: [BleckWolf25/parkunner](https://github.com/BleckWolf25/parkunner) (empty except README; create only paths listed per ticket)
Studio docs: `projects/parkunner/ARCHITECTURE.md`, `DECISIONS.md`, `STATE.md`
Voice/code conventions: `VOICE.md` Sections 5–6 (file headers, banners, Conventional Commits, 2-space TS baseline)
Do not edit `VOICE.md` Section 7.
Do not start GB-002 until GB-001 is Auditor PASS (or Joao overrides).

---

## Creative protocol (Greybox)

1. Cliché rejected: Unity/Godot-style `PlayerController` that owns movement, collision, animation, and key reads in one type, with the level living as an editor scene and the runner as a flipbook sprite. Rejected because the brief requires a headless fixed-timestep sim, JSON levels, and a render layer that can be swapped without touching rules.
2. Invert: rules run with no Canvas; the screen only samples `WorldSnapshot`. Levels are plain JSON AABBs, not scene nodes.
3. Borrow: industrial stencil / high-contrast chase signage (silhouette on layered blocks), not SaaS card UI.
4. Focal detail: readable pursuer gap + runner state; everything else quiet flat geometry for Greybox.

---

## Ticket GB-001 — Scaffold seams + auto-run / jump loop

### Goal

Stand up the parkunner repo as TypeScript + Vite + pnpm with the five-module layout, ship one handcrafted greybox level JSON, and make a playable headless loop: auto-run, jump, AABB solids, Keyboard → `Intent`, Canvas draw from `WorldSnapshot` only, and in-process restart under 1 s.

### Rejected cliché (and why)

Rejected: single `game.ts` / `main.ts` that mixes `requestAnimationFrame`, `keydown`, physics, and `fillRect` in one file with hard-coded platforms. That blocks later vault/slide/pursuer work and violates the brief's swap-render-without-touching-rules goal.

### Allowed files (exact; create as needed; touch nothing else)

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

### Data schema / interface contract

Implement contracts from `ARCHITECTURE.md`:

- `Intent`: at least `jumpPressed`, `restartPressed` (other intent fields may exist as `false` stubs).
- `LevelDef` + loader that rejects invalid JSON with a clear error string (file name + field).
- `createWorld` / `step` / `reset` / snapshot helper.
- Fixed `dtFixed = 1/60`.
- Runner Greybox states required in this ticket: `run` | `jump` (others may be typed but unused).
- `outcome` stays `'playing'` until a later ticket adds catch/escape; optional early `finishX` → `'escaped'` is allowed if cheap.

### Layer boundary rules

- `src/sim/**` must not import DOM, Canvas, Vite client APIs, or `src/render/**` / `src/input/**`.
- `src/render/**` must not call `step` / `reset` or write sim fields; draw only from a snapshot object.
- `src/input/**` must not apply physics or change world state.
- No game rules inside `drawWorld`.
- Follow VOICE §6 headers/banners on every new `.ts` file; `@license` = `UNLICENSED` / all rights reserved until release (D010; no `LICENSE` file); `@since` / `@updated` = `01/01/2027`.

### Build / run command

```
pnpm install
pnpm test
pnpm dev
```

### Acceptance checks

1. `pnpm test` exits 0 and includes at least one headless test: after N fixed steps with no jump, runner `x` increases; with `jumpPressed` on ground, `vy` becomes upward and state becomes `jump`.
2. `pnpm dev` serves a Canvas view of `greybox-01` solids + runner placeholder; Space (or mapped jump) jumps; runner auto-runs right without a horizontal move key.
3. Pressing R (restart) returns the runner to spawn and clears vertical velocity without reloading the browser tab; measured interaction feels under 1 s.
4. Grep/import check: no `document`/`window`/`canvas` usage under `src/sim/`.
5. Level geometry for the course lives in `data/levels/greybox-01.json` (not hard-coded arrays inside `drawWorld`).

### Trade-offs / hidden complexity

- AABB-only collision is enough for Greybox but will need careful vault/slide hitbox sizes in GB-002; keep hitbox separate from draw silhouette early.
- Fixed 1/60 with a frame accumulator can spiral if `step` gets heavy; keep GB-001 step cheap (no allocations in the hot path beyond necessity).
- Stubbing unused intent fields now avoids rewriting the input contract when vault/slide land.

---

## Ticket GB-002 — Vault, slide, stumble, pursuer, silhouette

### Goal

Finish the Greybox playable list on top of GB-001: vault, slide, stumble (speed loss), pursuer gap catch/escape, moves JSON tuning, and a procedural articulated silhouette driven only by snapshot state. Level length target: about 30–45 s at nominal run speed.

### Rejected cliché (and why)

Rejected: drop-in sprite sheet / Spine pack labeled as temporary "Vector-like" art, and pursuer logic that only checks screen-space overlap in the renderer. Rejected because the brief bans copying Nekki art and requires pursuer gap + stumble speed rules inside the headless sim.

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

- Full `Intent` fields used: jump, vault, slide, brake (brake may only slow `vx`; speed-strips still out of scope).
- Runner states used: `run` | `jump` | `vault` | `slide` | `stumble` | `caught` | `escaped`.
- `MovesDef` JSON supplies tuning; stumble reduces speed and shrinks pursuer gap per brief.
- Pursuer: sim tracks `pursuerGapM`; `catchGapM` → `caught`; reach `finishX` without catch → `escaped`.
- `silhouette.ts` maps snapshot pose/state → joint polylines; no asset binaries required.

### Layer boundary rules

- Same forbidden deps as ARCHITECTURE.md / GB-001.
- Pursuer and stumble rules live in `sim`, never in `render`.
- `silhouette.ts` reads snapshot only.
- Still no climb, loot, accounts, or store UI.

### Build / run command

```
pnpm install
pnpm test
pnpm dev
```

### Acceptance checks

1. `pnpm test` covers: vault succeeds near a `vault` solid when vault intent is pressed in window; slide changes hitbox height; stumble reduces `vx`; gap ≤ catch threshold sets `caught`; `x >= finishX` sets `escaped`.
2. Playable `greybox-01` run of roughly 30–45 s at nominal pace includes at least one jump, one vault, one slide, and one stumble opportunity before the finish.
3. On catch, restart (`R` or restart intent) restores spawn, gap, and `playing` in-process under 1 s.
4. On-screen runner is a procedural silhouette (segmented limbs), not a sprite sheet, still driven only by `WorldSnapshot`.
5. Import boundary still holds: `src/sim/**` free of DOM/Canvas; `src/render/**` does not mutate world rules.

### Trade-offs / hidden complexity

- Vault/slide timing windows are easy to over-tune into pixel-perfect misery; keep windows generous for Greybox and put numbers in `moves.json`.
- Articulated silhouette can turn into a mini animation system; GB-002 should key poses off state + phase time only, not a general animation graph.
- Brake without speed-strips may feel weak; do not invent strip solids until a later ticket.

---

## Routing

- Next bot for GB-001: Game Builder (one ticket at a time; only allowed files).
- After Builder finishes a ticket: Auditor & Playtester with build/run command + changed-file list from the ticket.
- Writing / Voice critic: PARKED (Greybox; VOICE §7 blank).
