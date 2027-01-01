# 015 Architect: M1 Vector-feel movement

From: Game Architect  
To: Game Builder (M1-A, M1-C), Animation & Motion Builder (M1-B), Auditor & Playtester, Game Studio Producer  
Date: 01/01/2027  
Code repo: [BleckWolf25/parkunner](https://github.com/BleckWolf25/parkunner) (`main` @ `5db78d8`; no open PRs at spec time)  
Studio: `ARCHITECTURE.md` (M1), `DECISIONS.md` (D017–D024)  
D005 stands: original theme/names/geometry/motion — **do not** copy Nekki art, animation assets, names, or level layouts. Mechanics may feel extremely close to Vector.

Note: Roster may not yet list **Animation & Motion Builder**; Producer should route M1-B to that charter (or an approved stand-in) without changing this contract.

---

## 1. M1 milestone spec

### 1.1 Goal

Ship a playable M1 vertical of Vector-style chase parkour: timing-windowed context vaults and wall-runs, slide-stop chains, lethal fail sequences with tired look-at-screen, double-tap run/brake inside run areas, pursuer catch/escape, and very readable skeletal animation driven only by sim snapshot progress/events.

### 1.2 Input model (D017, D020)

| Action | Keys | Intent field | Semantics |
| --- | --- | --- | --- |
| Jump | `Space`, `ArrowUp` | `jumpPressed` | Edge (fresh down) |
| Slide | `KeyC`, `ArrowDown` | `slideStartPressed` + `slidePressed` | Edge on start; held while down |
| Run | double-tap `ShiftLeft`/`ShiftRight` or `ArrowRight` | `runDoubleTapped` | Edge on valid double-tap; **only accepted by sim inside a run area** |
| Brake | double-tap `ControlLeft`/`ControlRight` or `ArrowLeft` | `brakeDoubleTapped` | Edge; ends run momentum |
| Restart | `KeyR` | `restartPressed` | Edge |
| Vault / wall-run | — | — | **No key**; context + timing vs obstacle height class |

Double-tap: data field `doubleTapWindowS` (start **0.28 s**). Second tap must be a fresh press after release; ignore `KeyboardEvent.repeat`. `preventDefault`/`stopPropagation` only for the game key codes above while the canvas/app has focus (avoid Ctrl browser chords, arrow scroll, Shift sticky-key spam where possible).

**Intent (M1):**

```ts
export interface Intent {
  jumpPressed: boolean;       // edge
  slideStartPressed: boolean; // edge
  slidePressed: boolean;      // held
  runDoubleTapped: boolean;   // edge
  brakeDoubleTapped: boolean; // edge
  restartPressed: boolean;    // edge
}
```

Supersedes Greybox `vaultPressed` and held-Shift brake (D014 surface). Edge discipline remains.

### 1.3 Obstacle height classes (D021) — starting tuning

Heights = obstacle top − standing ground under runner (meters). Numbers are **starting** knobs in `data/moves/heightClasses.json` (required fields).

| Class id | Height range (start) | Typical outcomes |
| --- | --- | --- |
| `low` | 0.80 – 1.40 | Context vault; slide-into → slideStop then slow vault/jump with **no further input** |
| `mid` | 1.40 – 2.20 | Needs jump into vault/clear; mistime → slow wall-run or fail |
| `high` | 2.20 – 3.50 | Wall-run territory (slow if early, fast if late-close) |
| `lethal` | > 3.50 | Fail path: fall → standUp → tiredLook → `lost` |

Each class has distance windows (meters to face) × time windows (seconds) for early / perfect / late / veryLate, authored in data.

### 1.4 Runner state machine

Hierarchical: `locomotion` (idle/walk/run) × `air` × `move` (slide/vault/wallRun/…) × `fail` × `terminal`.

| State id | Enter | Exit | Emits (typical) |
| --- | --- | --- | --- |
| `idle` | spawn; after tiredLose cleared by restart | walk / run | — |
| `walk` | move without run flag | run / jump / slide | — |
| `run` | `runDoubleTapped` **inside run area** while grounded | brake → walk; jump; slide; approach obstacle moves; fail | `runStart` |
| `jump` | jump edge while grounded/allowed | land; wall contact → wallRun*; vault*; failFall | `takeoff` |
| `fall` | walk off ledge / leave contact | land | `fallStart` |
| `land` | touchdown from jump/fall | run/walk/idle | `land` |
| `slide` | slideStart while grounded | release+min duration end; obstacle → slideStop; fail | — |
| `slideStop` | slide into `low`/`mid` needing jump/vault | auto `vaultSlow` or `jump` **with no input**; or lethal → failFall | `slideStop` |
| `vaultSlow` | context / slideStop / early-ish window on `low`/`mid` | clear past obstacle → run/walk | `handPlant`, clear |
| `vaultFast` | late-close window on vaultable face | clear → run | `handPlant` |
| `wallRunSlow` | jump early vs `mid`/`high` | top-out / drop → land/run or lethal → failFall | `wallContact` |
| `wallRunFast` | jump late-close vs `high`/`mid` | same | `wallContact` |
| `failFall` | lethal height / failed early jump / too-high slideStop | standUp | `fallStart` |
| `standUp` | after failFall settles | tiredLook | — |
| `tiredLook` | after standUp | `lost` (instant loss) | `lose` |
| `lost` | tiredLook done; fall off course | restart | `lose` |
| `caught` | pursuer gap ≤ catch | restart | `caught` |
| `escaped` | `x >= finishX` while playing | restart | — |

**Owner examples (must match):**

1. **Slide into jump-needed obstacle:** `slide` → `slideStop` (unique anim) → auto `vaultSlow` or auto jump, **no input**. If class `lethal` / too high: `failFall` → `standUp` → `tiredLook` → `lost`.
2. **Jump too early:** `wallRunSlow`. If too high: same lethal sequence.
3. **Jump too late (close):** depending on distance/timing → `wallRunFast` or none (usually `wallRunSlow` if medium-late).

Authored trajectories in `data/moves/trajectories/*.json` drive positions during vault/wall-run/slideStop/fail (sim integrates; anim follows `moveProgress`).

### 1.5 Physics approach (D018)

- Fixed `dt = 1/60`, headless, no DOM.
- Kinematic capsule/AABB + contact classification (ground, wall face, ledge).
- Momentum, accel/brake curves, gravity, friction from `MovesDef` (all **required**, D011).
- Moves play parametric trajectories (not impulse soup from a rigid-body solver).
- Replay: Intent log → identical stateId/event sequences and positions within float epsilon (`1e-4` m).

### 1.6 Run areas (D022)

`LevelDef.runAreas: Array<{ x: number; w: number }>`.  
Working rule: spawn `idle`→`walk`; ignore `runDoubleTapped` outside areas; once `run`, keep run across the course until brake/fail/caught/slideStop-ended-to-walk. **Joao should confirm** (open question).

### 1.7 Lose / catch / escape (D023)

- `lost`: after tiredLook completes; or y below killY; or out of bounds.
- `caught`: pursuer gap ≤ `catchGapM` (keep close-rate while slow / in fail states).
- `escaped`: reach `finishX` while `playing`.
- Restart: in-process < 1 s (D009).

Greybox stumble-as-primary (D013) is superseded by classed outcomes; pursuer remains. D015 clear-until-past applies to the **engaged** obstacle during context vault (fix multi-vault pass-through when courses densify — known 011 gap). D016 rejected seating stays rejected (no mandatory anti-seat).

### 1.8 Animation contract (D024)

- Rig: `data/anim/rig.json` (bones, lengths, pivots, rest pose).
- Clips: `data/anim/clips/*.json` (keyed joint angles/positions vs normalized 0..1).
- Anim FSM: `data/anim/animStates.json` maps `stateId` + events → clipId, blendInS, interruptible.
- Unique clips at least for: run, walk, jump, land, slide, **slideStop**, **vaultSlow**, **vaultFast**, **vaultFromSlide**, **wallRunSlow**, **wallRunFast**, failFall, standUp, **tiredLook**, caught, escaped.
- Blend: cross-fade durations per transition; pose blend or simple inertialization.
- Optional cheap IK: snap hand/foot bones toward `contacts.handPlant` / `footPlant` when events fire.
- **No root motion.** Sim position is truth (D019).

### 1.9 WorldSnapshot / events (verbatim — implement in `src/sim/worldSnapshot.ts`)

```ts
/** Discrete events emitted this sim tick (order stable, append-only within the tick). */
export type SimEventType =
  | 'takeoff'
  | 'handPlant'
  | 'footPlant'
  | 'wallContact'
  | 'land'
  | 'stumble'
  | 'slideStop'
  | 'fallStart'
  | 'standUp'
  | 'lose'
  | 'caught'
  | 'runStart'
  | 'brakeStart'
  | 'vaultStart'
  | 'wallRunStart';

export interface SimEvent {
  type: SimEventType;
  /** Optional obstacle index in level.solids, if relevant. */
  solidIndex?: number;
}

export type HeightClassId = 'low' | 'mid' | 'high' | 'lethal' | 'none';

export type RunnerStateId =
  | 'idle'
  | 'walk'
  | 'run'
  | 'jump'
  | 'fall'
  | 'land'
  | 'slide'
  | 'slideStop'
  | 'vaultSlow'
  | 'vaultFast'
  | 'wallRunSlow'
  | 'wallRunFast'
  | 'failFall'
  | 'standUp'
  | 'tiredLook'
  | 'lost'
  | 'caught'
  | 'escaped';

export type Outcome = 'playing' | 'caught' | 'escaped' | 'lost';

export interface ContactPoints {
  handPlant: { x: number; y: number } | null;
  footPlant: { x: number; y: number } | null;
  wallNormal: { x: number; y: number } | null;
}

export interface WorldSnapshot {
  timeS: number;
  dtFixed: number;
  outcome: Outcome;
  finishX: number;
  pursuerGapM: number;
  solids: Array<{
    x: number;
    y: number;
    w: number;
    h: number;
    kind: string;
    heightClass: HeightClassId;
  }>;
  runAreas: Array<{ x: number; w: number }>;
  runner: {
    x: number;
    y: number;
    vx: number;
    vy: number;
    facing: 1 | -1;
    stateId: RunnerStateId;
    previousStateId: RunnerStateId;
    stateTimeS: number;
    /** 0..1 progress through the active authored move; 0 when N/A. */
    moveProgress: number;
    grounded: boolean;
    onWall: boolean;
    heightClass: HeightClassId;
    hitbox: { x: number; y: number; w: number; h: number };
    contacts: ContactPoints;
  };
  /** Events raised during the last completed fixed step. */
  events: SimEvent[];
}
```

Anim/render must tolerate unknown future event types by ignoring them.

### 1.10 Test course layout (data description → `data/levels/m1-vector-01.json`)

Segmented original course (~45–70 s clean). Must exercise every state/outcome ≥ once:

1. Spawn pad + **run area A** (teach double-tap run).  
2. `low` vaultable wall (context vault).  
3. `low`/`mid` slide-into (slideStop → auto vault).  
4. `mid` early-jump → wallRunSlow.  
5. `high` late-close → wallRunFast.  
6. `lethal` too-high (slide-stop path) → fail sequence.  
7. `lethal` early-jump path → fail sequence.  
8. Gap/fall-off kill plane.  
9. Brake teaching zone (double-tap brake).  
10. Second run area after walk stretch (run ignored outside).  
11. Finish + pursuer pressure segment (brake/stumble-speed to catch).  

All geometry original (D005).

---

## 2. Tickets

### Shared ownership / merge order

File sets for M1-A / M1-B / M1-C are **disjoint**. The only cross-ticket couplings:

| Shared path / contract | Owner | Merge order / rule |
| --- | --- | --- |
| `src/sim/worldSnapshot.ts` (+ re-export from `src/sim/types.ts` / `index.ts`) | **M1-A** | M1-A merges first. M1-B **must not** edit; `import type` / fixtures only. |
| `package.json`, `pnpm-lock.yaml` | **M1-A** (only if a pin/deps change is forced) | No new deps by default. M1-B rebases only if A actually changes these. |
| Public render entry signature (not a dual-owned file) | **M1-B** implements; **M1-A** only calls | Keep forever: `export function drawWorld(ctx: CanvasRenderingContext2D, snapshot: WorldSnapshot): void` from `src/render/index.ts`. |

**Not shared / no dual ownership:** `src/app/main.ts`, `src/app/loop.ts`, `src/app/debugOverlay.ts`, `README.md` → **M1-A only**. `src/render/**`, `src/anim/**`, `data/anim/**`, `fixtures/snapshots/**`, optional `src/app/animPreview.ts` → **M1-B only**. `data/levels/m1-vector-01.json` → **M1-C only**. `data/moves/**` + `src/data/**` → **M1-A only** (`src/data` = TS loaders/schemas; `data/moves` = JSON; do not confuse with `data/levels` or `data/anim`). `fixtures/replays/**` → **M1-A only** (disjoint from `fixtures/snapshots/**`).

Overlap check: no common paths remain between A/B/C lists. M1-A does **not** own any `src/render/**` file.

---

### Ticket M1-A — Sim, input, moves data, replay (Game Builder)

#### Goal

Replace Greybox auto-run/E-vault with M1 Intent, kinematic FSM, height-class outcomes (owner examples), run areas, pursuer/lose/escape, moves data, and deterministic replay tests. Temporary **debug overlay** (state name, hitboxes, timing windows, events) lives in `src/app/debugOverlay.ts`, drawn **after** `drawWorld` from main/loop, toggled by a key or query flag — not by editing `src/render/**`.

#### Rejected cliché

Drop Matter/Box2D and “ragdoll into walls,” or keep Greybox E-vault + auto-run. Fights authored Vector timing and D017–D021.

#### Allowed files (exact)

- `src/sim/worldSnapshot.ts` (new)
- `src/sim/types.ts`
- `src/sim/world.ts`
- `src/sim/tick.ts`
- `src/sim/runner.ts`
- `src/sim/fsm.ts` (new)
- `src/sim/trajectory.ts` (new)
- `src/sim/collision.ts`
- `src/sim/pursuer.ts`
- `src/sim/replay.ts` (new)
- `src/sim/index.ts`
- `src/sim/world.test.ts`
- `src/sim/fsm.test.ts` (new)
- `src/sim/replay.test.ts` (new)
- `src/sim/pursuer.test.ts`
- `src/input/types.ts`
- `src/input/mapInput.ts`
- `src/input/mapInput.test.ts`
- `src/input/index.ts`
- `src/data/levelSchema.ts`
- `src/data/loadLevel.ts`
- `src/data/movesSchema.ts`
- `src/data/loadMoves.ts`
- `src/data/index.ts`
- `data/moves/moves.json`
- `data/moves/heightClasses.json` (new)
- `data/moves/trajectories/vaultSlow.json` (new)
- `data/moves/trajectories/vaultFast.json` (new)
- `data/moves/trajectories/wallRunSlow.json` (new)
- `data/moves/trajectories/wallRunFast.json` (new)
- `data/moves/trajectories/slideStop.json` (new)
- `data/moves/trajectories/failFall.json` (new)
- `src/app/main.ts`
- `src/app/loop.ts`
- `src/app/debugOverlay.ts` (new; debug viz only)
- `README.md`
- `fixtures/replays/*.json` (new Intent logs)

Do **not** edit `src/render/**`, `data/anim/**`, `src/anim/**`, `fixtures/snapshots/**`, or M1-C’s `data/levels/**`. Call the existing public render entry unchanged.

#### Contract

Implement Intent + WorldSnapshot verbatim; emit events; height classes; D017 controls; replay bit-stability within epsilon.

Stable render call (M1-A must keep using this exact signature; do not change `src/render`):

```ts
export function drawWorld(
  ctx: CanvasRenderingContext2D,
  snapshot: WorldSnapshot
): void;
```

Loop order: `drawWorld(ctx, snapshot)` then optional `drawDebugOverlay(ctx, snapshot)`.

#### Layer rules

D001/D008/D011/D018–D023. No anim package. No `src/render/**` edits. No new npm deps.

#### Commands

```
pnpm install --frozen-lockfile
pnpm test
pnpm build
pnpm dev
```

#### Acceptance checks (8)

1. Replay: slide-into jump-needed `low`/`mid` → `slideStop` then auto vault/jump with **zero** jump/slide intent afterward.  
2. Replay: too-high / `lethal` slide-stop or early-jump → `failFall`→`standUp`→`tiredLook`→`lost` with `lose` event.  
3. Replay: early jump → `wallRunSlow`; late-close → `wallRunFast` (or documented none→slow per distance table).  
4. Double-tap run accepted inside run area and **ignored** outside; brake double-tap emits `brakeStart` and ends run.  
5. No `vaultPressed`; vault/wall-run occur from context only.  
6. `pnpm test` includes Intent-log replays for the owner examples; positions deterministic within `1e-4`.  
7. `worldSnapshot.ts` matches 015 verbatim public fields; snapshot solids/runAreas are copies.  
8. `pnpm build` + `pnpm dev` smoke: can run, slide, fail lethal, restart < 1 s; pursuer can catch; debug overlay toggles without touching `src/render/**`.

---

### Ticket M1-B — Rig, clips, anim FSM, renderer (Animation & Motion Builder)

#### Goal

Original skeletal animation + Canvas renderer driven only by `WorldSnapshot` (+ fixtures). Develop against `fixtures/snapshots/*.json` **without** waiting on M1-A merge for day-to-day work. Keep the public `drawWorld(ctx, snapshot)` entry so M1-A’s `main`/`loop` keep working unchanged when B merges (sample pose **inside** render/anim; do not change the export signature).

#### Rejected cliché

Vector-like sprite sheet / ripped Nekki clips, or root-motion animation dragging the body. Violates D005/D019/D024.

#### Allowed files (exact)

- `src/anim/rig.ts` (new)
- `src/anim/clips.ts` (new)
- `src/anim/animFsm.ts` (new)
- `src/anim/samplePose.ts` (new)
- `src/anim/index.ts` (new)
- `src/anim/samplePose.test.ts` (new)
- `src/anim/animFsm.test.ts` (new)
- `data/anim/rig.json` (new)
- `data/anim/animStates.json` (new)
- `data/anim/clips/idle.json` (new)
- `data/anim/clips/walk.json` (new)
- `data/anim/clips/run.json` (new)
- `data/anim/clips/jump.json` (new)
- `data/anim/clips/land.json` (new)
- `data/anim/clips/slide.json` (new)
- `data/anim/clips/slideStop.json` (new)
- `data/anim/clips/vaultSlow.json` (new)
- `data/anim/clips/vaultFast.json` (new)
- `data/anim/clips/vaultFromSlide.json` (new)
- `data/anim/clips/wallRunSlow.json` (new)
- `data/anim/clips/wallRunFast.json` (new)
- `data/anim/clips/failFall.json` (new)
- `data/anim/clips/standUp.json` (new)
- `data/anim/clips/tiredLook.json` (new)
- `data/anim/clips/caught.json` (new)
- `data/anim/clips/escaped.json` (new)
- `fixtures/snapshots/*.json` (new; hand-authored or recorded)
- `src/render/drawWorld.ts`
- `src/render/silhouette.ts` (replace or delete usage; may remove stick helper)
- `src/render/drawSkeleton.ts` (new)
- `src/render/index.ts`
- `src/app/animPreview.ts` (new file only; optional harness; must not be required for `pnpm test`)

Must **not** edit `src/sim/**` (except `import type` of published snapshot types), `src/input/**`, `src/data/**`, `data/moves/**`, `data/levels/**`, `src/app/main.ts`, `src/app/loop.ts`, `src/app/debugOverlay.ts`, `fixtures/replays/**`.

#### Contract

Consume WorldSnapshot fields/events; map each outcome to a distinct readable clip; IK optional to contact points; no root motion.

**Must preserve** the public render entry so M1-A’s loop stays valid:

```ts
export function drawWorld(
  ctx: CanvasRenderingContext2D,
  snapshot: WorldSnapshot
): void;
```

Internal pose sampling / blending is allowed inside `src/render` + `src/anim`; do not require `main`/`loop` to pass a pose argument.

#### Layer rules

D001/D008/D019/D024/D005. No new npm deps. Own all of `src/render/**`.

#### Commands

```
pnpm install --frozen-lockfile
pnpm test
pnpm build
pnpm dev
```

(Integration uses M1-A’s main/loop calling `drawWorld`. Before A merges: tests + optional `animPreview`.)

#### Acceptance checks (6)

1. Fixture snapshot stream advances `moveProgress` / `stateId` → pose updates; unit tests assert joint samples change per clip.  
2. Distinct clips for slideStop, vaultSlow, vaultFast, wallRunSlow, wallRunFast, tiredLook (file present + FSM mapping).  
3. On `handPlant`/`footPlant` events, pose uses contact points (IK or snap) within a documented tolerance.  
4. Renderer draws skeleton + level solids from snapshot only; no sim imports beyond types; **`drawWorld(ctx, snapshot)` signature unchanged**.  
5. `pnpm test` + `pnpm build` pass with no files outside allowed list.  
6. Visual smoke (dev or preview): run/slide/vault/wall-run/fail poses are distinguishable at a glance (Joao playtest checklist).

---

### Ticket M1-C — M1 course data (Game Builder; parallel OK)

#### Goal

Author `data/levels/m1-vector-01.json` per §1.10 against the locked LevelDef schema in 015 / M1-A. Disjoint from M1-B; parallel with M1-A if schema is treated as frozen here.

#### Rejected cliché

Copy a Vector campaign layout. D005.

#### Allowed files

- `data/levels/m1-vector-01.json` (new)
- `data/levels/m1-vector-01.md` (new optional layout notes; no IP references to Nekki stages)

#### Contract

Solids carry `heightClass`; `runAreas` present; killY/finishX/pursuer set; segments cover §1.10 list.

#### Commands

Validate by M1-A loader once merged: `pnpm test` (level load tests) / `pnpm dev`.

#### Acceptance checks (5)

1. JSON loads under M1-A schema (required fields).  
2. Includes ≥1 of each height class and ≥2 run areas.  
3. Includes lethal fail opportunity and finish beyond pursuer pressure.  
4. Original geometry only.  
5. Clean-run target band documented in the optional md (45–70 s starting guess).

If Producer prefers fewer parallel runs, fold M1-C into M1-A and delete this ticket’s scheduling.

---

## 3. Joao's playtest review (by hand)

After M1-A+B integrated on a build:

1. **Double-tap run** only works on painted run pads; outside, nothing.  
2. **Double-tap brake** visibly kills run; pursuer closes if you linger slow.  
3. Slide into mid wall → **unique stop pose**, then auto vault/jump **without pressing jump**.  
4. Same setup on a too-high wall → fall, stand, **tired look at screen**, instant loss.  
5. Jump early into a tall wall → **slow** wall run; early into lethal → fail sequence.  
6. Jump late/close → **fast** wall run (or clearly weaker/none when too late).  
7. Each outcome’s animation is readable in one glance (weight, not Greybox sticks).  
8. Restart after loss/catch feels < 1 s, no reload.  
9. Controls: Space/Up jump, C/Down slide; Shift/Right run; Ctrl/Left brake — comfortable? Any sticky-key or browser chord pain?  
10. Nothing on screen looks like ripped Vector art/levels.

---

## 4. Trade-offs / hidden complexity

- **Parallel tickets on one repo:** contract churn on `WorldSnapshot` hurts M1-B; freeze the verbatim block; Architect amends via new handoff if fields must change.  
- **Animation authoring in JSON** is slow vs a proper tool; acceptable for M1, painful later.  
- **Float drift** in long replays — use fixed dt, avoid `Math.random`, compare with epsilon.  
- **“Equal to Vector”** is an asymptote; M1 ships the owner examples + classed FSM, not parity with every Nekki edge case.  
- **IP:** feel is fine; likeness of art/anim/levels is not (D005).  
- **Ctrl/Shift** on Windows/browsers — document and test preventDefault; may need alternate keys later (open if Joao hates it).  
- **Engaged-vault-only ignore** (011 gap) becomes mandatory when M1-C packs obstacles tighter.

---

## 5. Open questions for Joao

1. Confirm **D022**: spawn idle/walk; run only from run areas; momentum persists across non-run ground until brake/fail — OK?  
2. Theme / VOICE §7 / copy still blank — any M1 placeholder naming beyond `[PLACEHOLDER]`?  
3. Ctrl/Shift double-taps tolerable, or prefer different brake/run keys after one playtest?  
4. Keep pursuer intensity from Greybox numbers as M1 start, or retune before playtest build?

---

## Routing

1. Producer updates STATE / BOARD for M1; add Animation & Motion Builder to roster if missing.  
2. Launch **M1-A** and **M1-B** in parallel (disjoint files; stable `drawWorld(ctx, snapshot)`); **M1-C** parallel or folded into A.  
3. M1-A merges first (owns snapshot contract). M1-B merges without touching `main`/`loop` if the render signature is preserved → Auditor → Joao playtest checklist → Producer playtest build.
