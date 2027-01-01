# ARCHITECTURE

## Project/repo link

- Project: `parkunner`
- Repo: [BleckWolf25/parkunner](https://github.com/BleckWolf25/parkunner)

## Engine & language

- Engine: custom headless sim + browser host (Vite); Canvas 2D draw only (no Unity / Godot / Bevy for Greybox)
- Language: TypeScript (ES modules, strict)

## Run/build command

```
pnpm install
pnpm test
pnpm dev
```

## Module map

Greybox only. Seams for this chase-runner, not a general engine.

| Module | Folder | Responsibility | Public interface |
| --- | --- | --- | --- |
| `sim` | `src/sim/` | Fixed-timestep headless world: runner momentum/state machine, hitboxes, pursuer gap, stumble/catch/escape, restartable world state. No DOM, Canvas, or input APIs. | `createWorld(level, moves)`, `step(world, intent, dtFixed)`, `reset(world)`, `snapshot(world): WorldSnapshot` |
| `data` | `src/data/` + `data/` | Load/validate handcrafted level JSON and move/tuning JSON. Pure parse + schema checks. | `loadLevel(json)`, `loadMoves(json)`, `LevelDef`, `MovesDef` |
| `input` | `src/input/` | Map raw keyboard into discrete `Intent`. Owns previous-frame key set for edges. No physics, no animation. | `pollIntent(keysDown): Intent` (may keep module-local prev keys) |
| `render` | `src/render/` | Draw layered urban backdrop placeholders + procedural silhouette from `WorldSnapshot` only. No mutation of sim state. | `drawWorld(ctx, snapshot)` |
| `app` | `src/app/` | Boot Vite entry, fixed-step accumulator loop, wire input → sim → render, handle restart request. | `main` bootstrap only |

## Boundaries & forbidden dependencies

Allowed edges (→ means "may import"):

- `app` → `sim`, `data`, `input`, `render`
- `render` → `sim` types/snapshot only (type-only or read-only snapshot helpers); never calls `step` / `reset`
- `input` → nothing from `sim` / `render` / `data` except shared intent types living in `input` or a tiny `src/sim/types.ts` intent mirror owned by sim
- `data` → no `render`, no `input`, no Canvas/DOM
- `sim` → no `render`, no `input`, no DOM/Canvas/`window`/`document`

Forbidden:

- Game rules, collision response, pursuer logic, or restart policy inside `render` or `input`
- Reading keyboard or pointer state inside `sim` or `render`
- Hard-coded level geometry in `sim` or `render` (levels come from `data/` JSON)
- Sim tuning numbers hard-coded in `sim` or buried in `LevelDef` (D011: tuning only in `MovesDef` / `data/moves/moves.json`)
- Shared mutable god-objects (`Game`, `PlayerController`) that own physics + sprites + keys
- New engine frameworks or ECS libraries in Greybox (keep the five folders above)

Tiny helpers allowed only when reused by more than one call site in the same module (e.g. AABB overlap in `sim/collision.ts`). Do not invent a shared `engine/` crate.

## Data flow

1. `app` loads `data/levels/greybox-01.json` and `data/moves/moves.json` via `data` into `LevelDef` / `MovesDef`.
2. `app` calls `sim.createWorld(level, moves)`.
3. Each animation frame: sample keys → `input.pollIntent` (edges for jump/vault/restart; levels for slide/brake) → accumulate real time → while accumulator ≥ `dtFixed` (1/60 s), `sim.step(world, intent, dtFixed)` → then `render.drawWorld(ctx, snapshot(world))`.
4. Restart (`KeyR` edge or catch outcome): `sim.reset(world)` (same `LevelDef` + `MovesDef`); must return to playable control in under 1 s without a full page reload.
5. `WorldSnapshot` carries runner pose/state, pursuer gap, **copied** solids AABBs, `finishX`, and outcome flags (`playing` | `caught` | `escaped`). Render never writes back.

### Greybox contracts (schemas)

`Intent` (per sim step; produced by input):

```ts
{
  // Edge: true only on the step the key transitions down (D014)
  jumpPressed: boolean;
  vaultPressed: boolean;
  restartPressed: boolean;
  // Level: true while held
  slidePressed: boolean;
  brakePressed: boolean;
}
```

`LevelDef` (JSON in `data/levels/`; geometry and course markers only — no tuning, D011):

```ts
{
  id: string;
  name: string;
  lengthM: number;
  spawn: { x: number; y: number };
  solids: Array<{ x: number; y: number; w: number; h: number; kind: 'ground' | 'ledge' | 'obstacle' | 'vault' | 'slideGap' }>;
  finishX: number;
  pursuer: { startGapM: number; catchGapM: number };
}
```

`MovesDef` (JSON in `data/moves/moves.json`; sole home for sim tuning, D011):

```ts
{
  runSpeed: number;
  gravity: number;
  jumpVelocity: number;
  hitboxW: number;
  hitboxH: number;
  slideHitboxH: number;
  vaultWindowS: number;
  slideDurationS: number;
  stumbleSpeedFactor: number; // multiply vx on stumble (< 1)
  stumbleDurationS: number;
  pursuerCloseRate: number; // gap shrink per second while slower / stumbling, etc.
  brakeFactor: number; // multiply runSpeed while brake held
}
```

No per-level tuning overrides in Greybox. Course files do not carry a `tuning` object; loaders must reject `LevelDef.tuning` if present.

`WorldSnapshot` (sim → render):

```ts
{
  timeS: number;
  runner: {
    x: number; y: number; vx: number; vy: number;
    state: 'run' | 'jump' | 'vault' | 'slide' | 'stumble' | 'caught' | 'escaped';
    facing: 1;
    hitbox: { x: number; y: number; w: number; h: number };
  };
  pursuerGapM: number;
  finishX: number; // D012: render draws finish here
  solids: LevelDef['solids']; // shallow-copied array of solid copies; never the live level array
  outcome: 'playing' | 'caught' | 'escaped';
}
```

### Collision / stumble (D013)

- Head-on overlap with `obstacle`, or with `vault` while not in a successful vault window, enters `stumble`: apply `stumbleSpeedFactor` to `vx` and let pursuer gap close per `MovesDef` (do not pin `vx = 0` as a permanent wall).
- Successful vault (vault intent edge inside window near a `vault` solid) clears that contact without stumble.
- `slideGap` remains non-blocking only while sliding (or as GB-002 documents); standing run that fails to slide should stumble or block per the same stumble rule when treated as an obstacle contact.

## Open questions

- Original setting/theme name and urban material palette (VOICE.md Section 7 still blank; Greybox uses high-contrast silhouette over flat layered blocks only).
- Climb (mentioned in overall scope) is out of Greybox; confirm whether climb shares vault state or needs its own state later.
- Speed-strip boost / brake feel targets (in overall scope, not required to ship Greybox playable list).
- Touch/gamepad bindings beyond keyboard (Greybox = keyboard only).
- No licence file in `BleckWolf25/parkunner` for now (all rights reserved until release; licence decided at release per D010).
- Whether a later milestone needs sparse per-level tuning overrides (Greybox: none, D011).
