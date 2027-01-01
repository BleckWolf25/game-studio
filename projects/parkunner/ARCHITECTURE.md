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
| `sim` | `src/sim/` | Fixed-timestep headless world: runner momentum/state machine, hitboxes, pursuer gap, stumble/catch/escape, restartable world state. No DOM, Canvas, or input APIs. | `createWorld(level, moves)`, `step(world, intent, dtFixed)`, `reset(world)`, `WorldSnapshot` (read-only view) |
| `data` | `src/data/` + `data/` | Load/validate handcrafted level JSON and move/tuning JSON. Pure parse + schema checks. | `loadLevel(json)`, `loadMoves(json)`, `LevelDef`, `MovesDef` |
| `input` | `src/input/` | Map raw keyboard (and later pads) into discrete `Intent` for one frame. No physics, no animation. | `pollIntent(keysDown): Intent` |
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
- Shared mutable god-objects (`Game`, `PlayerController`) that own physics + sprites + keys
- New engine frameworks or ECS libraries in Greybox (keep the five folders above)

Tiny helpers allowed only when reused by more than one call site in the same module (e.g. AABB overlap in `sim/collision.ts`). Do not invent a shared `engine/` crate.

## Data flow

1. `app` loads `data/levels/greybox-01.json` (+ moves JSON) via `data` into `LevelDef` / `MovesDef`.
2. `app` calls `sim.createWorld(...)`.
3. Each animation frame: sample keys → `input.pollIntent` → accumulate real time → while accumulator ≥ `dtFixed` (1/60 s), `sim.step(world, intent, dtFixed)` → then `render.drawWorld(ctx, snapshot(world))`.
4. Restart (`KeyR` or catch outcome): `sim.reset(world)` (or recreate from same `LevelDef`); must return to playable control in under 1 s without a full page reload.
5. `WorldSnapshot` carries runner pose/state, pursuer gap, solids AABBs for debug draw, and outcome flags (`playing` | `caught` | `escaped`). Render never writes back.

### Greybox contracts (schemas)

`Intent` (per sim step):

```ts
{
  jumpPressed: boolean;
  vaultPressed: boolean;
  slidePressed: boolean;
  brakePressed: boolean;
  restartPressed: boolean;
}
```

`LevelDef` (JSON):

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

`MovesDef` (JSON): tuning numbers only (speeds, jump impulse, vault window, slide duration, stumble speed penalty, pursuer close rate). No code paths.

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
  solids: LevelDef['solids'];
  outcome: 'playing' | 'caught' | 'escaped';
}
```

## Open questions

- Original setting/theme name and urban material palette (VOICE.md Section 7 still blank; Greybox uses high-contrast silhouette over flat layered blocks only).
- Climb (mentioned in overall scope) is out of Greybox; confirm whether climb shares vault state or needs its own state later.
- Speed-strip boost / brake feel targets (in overall scope, not required to ship Greybox playable list).
- Touch/gamepad bindings beyond keyboard (Greybox = keyboard only).
- License file not yet in `BleckWolf25/parkunner` (other owner games use MIT; Greybox tickets assume MIT until Joao says otherwise).
- Whether articulated silhouette bone count / joint file format ships in GB-002 or stays procedural code until Vertical Slice.
