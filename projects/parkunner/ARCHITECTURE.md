# ARCHITECTURE

## Project/repo link

- Project: `parkunner`
- Repo: [BleckWolf25/parkunner](https://github.com/BleckWolf25/parkunner)

## Milestone

- **M1 — Vector-feel movement**: deterministic kinematic runner + hierarchical FSM, context vault/wall-run, run areas, lethal fail sequences, pursuer catch/escape, skeletal animation synced to sim progress/events. Original motion only (D005). See `handoffs/015-architect-m1-vector-movement.md`.

## Engine & language

- Engine: custom headless fixed-timestep kinematic sim + Vite browser host; Canvas 2D skeletal render (no Unity / Godot / Bevy; **no** Matter.js / Box2D / Planck — D018)
- Language: TypeScript (ES modules, strict)
- Package manager: pnpm 9 / Node 22 (`packageManager` pin)

## Run/build command

```
pnpm install --frozen-lockfile
pnpm test
pnpm build
pnpm dev
```

## Module map

| Module | Folder | Responsibility | Public interface |
| --- | --- | --- | --- |
| `sim` | `src/sim/` | Deterministic kinematic character controller, hierarchical FSM, collision/contacts, authored move playback, pursuer, outcomes, replay. No DOM/Canvas/input APIs. | `createWorld`, `step`, `reset`, `snapshot`, replay helpers |
| `data` | `src/data/` + `data/` | Load/validate level, moves/tuning, trajectories, height-class windows. No anim asset ownership. | `loadLevel`, `loadMoves`, schemas |
| `input` | `src/input/` | Edges, held slide, double-tap run/brake, `preventDefault` for game keys only | `pollIntent`, `syncInputEdges` |
| `anim` | `src/anim/` | Rig pose evaluation, clip playback, anim FSM, blends; reads snapshot only | `samplePose(snapshot, animState)` |
| `render` | `src/render/` | Canvas draw of level + skeletal pose from anim sample; no rules | `drawWorld(ctx, snapshot, pose)` |
| `app` | `src/app/` | Boot, fixed-step loop, wire input→sim→anim→render, restart | `main` / `startLoop` |

## Boundaries & forbidden dependencies

Allowed edges:

- `app` → `sim`, `data`, `input`, `anim`, `render`
- `anim` → `sim` **types/snapshot only** (or fixture JSON matching that contract)
- `render` → `anim` pose types + snapshot types; never `step`/`reset`
- `input` → own types (+ Intent mirror); never sim runtime
- `data` → no render/anim/input/DOM
- `sim` → no render/anim/input/DOM

Forbidden:

- Rigid-body engine packages for the runner (D018)
- Animation root motion moving the sim body (D019)
- Raw keyboard in sim (D001/D008/D020)
- Nekki / Vector art, animation assets, names, or level layouts (D005)
- Hard-coded move tuning outside `data/moves/**` (D011)
- New npm deps unless a ticket justifies (M1 default: none)

## Data flow

1. Load `data/levels/m1-vector-01.json`, `data/moves/**`, (render path) `data/anim/**`.
2. `createWorld(level, moves)`.
3. Each frame: keys → `Intent` → fixed `dt` steps → `WorldSnapshot` → anim samples pose from snapshot → render draws.
4. Restart in-process under 1 s (D009).
5. Replay tests feed an Intent log through `step` and assert states/events/positions.

## Contracts (M1)

Verbatim types live in parkunner as `src/sim/worldSnapshot.ts` (owned by ticket **M1-A**). Summary:

- **Intent:** jump edge; slide start edge + held; run/brake double-tap edges; restart edge. No `vaultPressed`.
- **LevelDef:** solids with `heightClass`, `runAreas[]`, spawn, finishX, pursuer, kill planes.
- **MovesDef / trajectories:** all speeds, gravity, double-tap window, height-class window tables, authored curves for vault/wall-run/slide-stop/fail sequences — required fields, no silent defaults (D011).
- **WorldSnapshot:** see 015 (stateId, previousState, stateTime, moveProgress, contacts, events[], …).

## Open questions

- Theme / VOICE §7 / copy (Joao).
- Confirm D022 off-area / spawn idle-walk assumption.
- Licence still UNLICENSED until release (D010).
- Touch/gamepad later.
