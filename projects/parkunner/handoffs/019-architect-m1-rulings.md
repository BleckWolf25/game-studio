# 019 Architect: M1 rulings (shim, events D025, pursuer D026, M1-D)

- **From:** Game Architect
- **To:** Game Builder (M1-A / M1-D), Animation & Motion Builder (M1-B), Auditor & Playtester, Game Studio Producer
- **Date:** 01/01/2027
- **Status:** Locked rulings against M1-A PR #5
- **Evidence:** Builder handoff `016-builder-m1a.md`; parkunner PR #5 head `71c5f0fa3df646a179f107e522ab7e8e136e8cc5` (READ ONLY)

## Verified facts (PR #5 @ 71c5f0f)

| Claim | Code |
| --- | --- |
| Optional never-populated `state` on the types re-export | `src/sim/types.ts` intersects published snapshot with `runner.state?: …`. Sim snapshot builders never set it. `worldSnapshot.ts` has no `state`. |
| Greybox silhouette still reads it | `src/render/silhouette.ts` does `const { x, y, state } = snap.runner` (imports from `types.ts`). |
| Events = last completed fixed step only | `tick.ts` clears `world.events` each step; `loop.ts` may run 0..N steps then one `snapshot(world)` for `drawWorld` → multi-step frames lose earlier events; 0-step frames re-draw the same last-step `events` (repeats). |
| Pursuer close / threshold / gaps | **Not hardcoded in TS.** `data/moves/moves.json` has required `pursuer.closeRateMps` (3.5) and `pursuer.speedEpsilonMps` (0.05); close when `vx < runSpeedMps - speedEpsilonMps` (`runSpeedMps` is 8 in locomotion data). `LevelDef.pursuer.startGapM` / `catchGapM` are level data. Gap never recovers. Lose sequence blocks `caught`. |
| Runtime course | `src/app/main.ts` loads `fixtures/replays/test-course.json` with an explicit M1-C placeholder comment. |

**Minimal adjustment:** D026 does **not** require a fresh extraction of close-rate / epsilon / gaps — those already live under D011-compliant data at this head. Values and lose-sequence behaviour are still ACCEPTED as stated below. Field path is `runner.state` (not a top-level `snapshot.state`).

---

## 1. Temporary `runner.state` shim — ACCEPT with sunset

**Ruling:** ACCEPT the optional, never-populated `runner.state` on the `WorldSnapshot` type re-exported from `src/sim/types.ts` **only as a temporary M1 shim**.

| Rule | Detail |
| --- | --- |
| Comment | M1-A must mark it `/** @deprecated M1 shim, removed in M1-D; never populated */`. |
| Runtime | Must stay unpopulated (sim never writes it). |
| M1-B | Must stop reading `snapshot.runner.state` / any `state` alias in `src/render/**`. Use 015 / D025 contract fields (`stateId`, contacts, progress, tick-stamped events). |
| M1-D | Deletes the shim from `types.ts` (and `worldSnapshot.ts` only if it ever appears there — it does not at 71c5f0f). |

**Reason:** Removing it now breaks `main`'s build because M1-A merges first and render ownership is M1-B's. A silent optional field in the contract must not survive M1.

---

## 2. New ticket M1-D — Runtime course + shim delete + forced brake (Game Builder)

The one post-parallel ticket allowed by 015. **Runs after M1-B and M1-C are both merged.** (M1-C is merged to parkunner `main` as `d8e2c65`; audit `021` @ game-studio `1b8f00d`.)

### Goal

Switch `src/app/main.ts` to load `data/levels/m1-vector-01.json` at runtime (`fixtures/replays/test-course.json` stays a test fixture only). Delete the `runner.state` shim from `src/sim/types.ts` (and `worldSnapshot.ts` if present). Per **D027**, force braking on `m1-vector-01` via **level geometry only** (no sim or moves tuning changes), apply the 021 doc fixes to `m1-vector-01.md`, and add brake-skip / brake-forced Intent-log replays.

### Rejected cliché

Leave the game booting on a replay fixture forever; keep a deprecated contract field “just in case”; leave the brake teaching zone skippable; scripted speed triggers or forced slowdown zones that take control from the player.

### Allowed files (exact)

- `src/app/main.ts`
- `src/sim/types.ts`
- `src/sim/worldSnapshot.ts` — **only if** the shim lives there at M1-D time (it did not at 71c5f0f)
- `data/levels/m1-vector-01.json`
- `data/levels/m1-vector-01.md`
- `fixtures/replays/m1-brake-skip.json` (new)
- `fixtures/replays/m1-brake-forced.json` (new)
- `src/sim/replay.test.ts`

Do **not** edit `src/render/**`, `src/anim/**`, `data/anim/**`, `data/moves/**`, or unrelated levels.

### Contract

- Runtime entry loads validated `m1-vector-01` via existing level loader.
- Published `WorldSnapshot` has **no** `state` field anywhere in the type graph used by render.
- `drawWorld(ctx, snapshot)` signature unchanged.
- Brake is forced by geometry after the pads (D027); pursuer budget still lets the braked clean route escape with a positive gap.
- `m1-vector-01.md` matches the JSON and includes the 021 wording fixes below.

### 021 doc fixes (required in `m1-vector-01.md`)

Take these from audit 021 action items 2–4:

1. **Line 106 order:** `"jump the four gaps; brake before the pads"` reads as brake after the gaps. Put the brake before the gap jumps.  
2. **x 108 late-jump line at 104:** record that a later jump at x 108 (`vaultFast`) beats the documented early-jump line, 56.43 s and 18.46 m against 57.58 s and 12.57 m, so the documented 57.68 s is one clean line and not the fastest.  
3. **Naming main at 102:** the md cites the M1-A branch at `f2b3d2b`. That tree is identical to `main` `e08d98e`, so the numbers hold, but the reference could name `main`.

### Commands

```
pnpm install --frozen-lockfile
pnpm test
pnpm build
pnpm dev
```

### Acceptance checks

1. `pnpm build` passes; grep / type check shows **no** `state` on the published snapshot runner type (`worldSnapshot.ts` + `types.ts` re-export).  
2. `pnpm dev` boots into `data/levels/m1-vector-01.json` (not `fixtures/replays/test-course.json`).  
3. Repo grep shows **no** `snapshot.runner.state` / `.state` reads against the snapshot runner in `src/`.  
4. Replay `fixtures/replays/m1-brake-skip.json` (run straight over the brake pads) ends in fail, lose, or caught — **does not escape**.  
5. Replay `fixtures/replays/m1-brake-forced.json` (brakes in the zone and continues) **escapes with a positive pursuer gap**.  
6. Every other existing replay still passes; any replay the geometry change affects is updated and **named in the Builder handoff**.  
7. `m1-vector-01.md` matches the JSON (including D027 geometry and the three 021 doc fixes).  
8. M1-D touches only its allowed files.

---

## 3. D025 — Frame-aggregated tick-stamped events (contract change NOW)

**Problem:** Exposing only the last step’s events loses or repeats events when a render frame covers 0 or 2+ sim steps (`loop.ts` @ 71c5f0f).

**New semantics (supersedes 015 §1.9 “events raised during the last completed fixed step” for the render-facing snapshot):**

- `WorldSnapshot.events` = every event emitted by every sim step since the previous snapshot handed to render, **in order**, each stamped with its sim `tick` (add `tick: number` to `SimEvent` if missing).
- Sim appends per-step events to a **pending buffer**.
- App loop drains that buffer **exactly once** per render frame when building the snapshot passed to render.
- `drawWorld(ctx, snapshot)` signature **unchanged**.
- Frame with 0 steps → empty `events` array. Frame with 2 steps → both steps’ events, no repeats across frames.
- Headless replay / per-step tests **still see per-step events** (do not break Intent-log assertions that inspect step-local event lists).

**M1-B rule:** Hand and foot placement (IK targets) must come from continuous contact fields in the snapshot (`contacts`, `stateId`, `moveProgress`, etc.), **never** from events. Events are only one-shot triggers (clip starts, impacts, later dust/sound). Render must dedupe by `(tick, type)`.

**Reason:** Render rate and sim rate are decoupled; placement must be correct on any frame.

---

## 4. D026 — Pursuer M1 starting values + data home

| Aspect | Ruling |
| --- | --- |
| Close 3.5 m/s when runner under ~8 m/s | ACCEPTED as M1 starting values (implemented as `closeRateMps` vs `runSpeedMps - speedEpsilonMps`). |
| Never recovers | ACCEPTED for M1 (consistent with earlier audit ruling). |
| No catch during lose sequence | CORRECT — lose sequence always plays out (`pursuer.ts` returns false while failing). |
| Hardcoded numbers / D011 | **Adjusted:** at 71c5f0f these are already required fields in `data/moves/moves.json` (`pursuer.closeRateMps`, `pursuer.speedEpsilonMps`) and level `pursuer.startGapM` / `catchGapM`. M1-A must **keep** them required with loader + test; no new extraction ticket unless a literal reappears. Threshold stays tied to `runSpeedMps` unless Joao later wants a separate field. |
| Pursuer strength | Remains an open question for Joao (already raised in 015). |

---

## Exact change lists

### M1-A (on PR #5 branch, within existing 015 allowed files)

1. **Shim:** Deprecate-comment the optional `runner.state` on the `types.ts` re-export (`/** @deprecated M1 shim, removed in M1-D; never populated */`); keep unpopulated.  
2. **D025:** Implement pending event buffer + per-render-frame drain; add `tick: number` on `SimEvent`; update `worldSnapshot.ts` types/docs (events = all steps since last drained snapshot, ordered, tick-stamped). Keep per-step event visibility for headless replay.  
3. **D025 tests:** 2-steps-per-frame keeps both events; 0-step frame empty; no repeats across frames.  
4. **D026:** Confirm / keep required `moves.pursuer.*` + level gap fields + tests (already present at 71c5f0f — no further move unless literals appear).

**Allowed-list check (015 M1-A):** All of the above stay inside `src/sim/**` (listed files), `src/app/loop.ts` / `main.ts` / `debugOverlay.ts`, `src/data/**`, `data/moves/**`, `fixtures/replays/**`, `README.md`. Event drain belongs in `loop.ts` + sim buffer helpers in `world.ts` / `tick.ts` / `worldSnapshot.ts` — all allowed. **No** `src/render/**` edits. Flag: none of the M1-A follow-ups above leave the 015 list.

### M1-B

1. Stop reading `snapshot.runner.state` (or any shim alias) in `src/render/**`.  
2. IK / placement from continuous contact fields (`contacts`, progress, `stateId`), never from events.  
3. Events as deduped one-shot triggers only; dedupe by `(tick, type)`.  
4. Keep `drawWorld(ctx, snapshot)` signature.  
5. Update snapshot fixtures to include tick-stamped multi-step event arrays.

### M1-C

None.

### M1-D

As §2 above (extended for D027 + 021 doc fixes), after M1-B **and** M1-C merge.

**Final allowed-file list:** `src/app/main.ts`, `src/sim/types.ts`, `src/sim/worldSnapshot.ts` (shim only if present), `data/levels/m1-vector-01.json`, `data/levels/m1-vector-01.md`, `fixtures/replays/m1-brake-skip.json`, `fixtures/replays/m1-brake-forced.json`, `src/sim/replay.test.ts`.

---

## Decisions logged

- **D025** — frame-aggregated tick-stamped `WorldSnapshot.events` (see `DECISIONS.md`).  
- **D026** — pursuer M1 starting values + data-required fields; no recovery; no catch during lose (see `DECISIONS.md`).  
- **D027** — m1-vector-01 must force braking via level geometry only (see `DECISIONS.md`).

---

## Addendum: M1-B rulings (2027-01-01)

Evidence: parkunner PR #6 head `0a8f8f1aa79e0374e1d970d059dc75a3074890f1`; handoff `017-anim-m1b.md`.

### 1. Shared clips REJECTED for M1

At this head, `fall` maps to clip `jump` (vertical-speed clock) and `lost` holds `tiredLook` or, via override from some prior states, reuses `jump`. That breaks D024 (unique clip per outcome) and the owner's lose intent: failed fall → stand-up → tired look at the screen → held lost.

**Ruling:** M1-B must add dedicated `data/anim/clips/fall.json` and `data/anim/clips/lost.json`. `standUp.json` already exists at 0a8f8f1 — keep it; do not invent a second stand-up file. `fall` may blend two or more poses by vertical speed **inside its own clip**, but must not reuse jump keyframes. Lose sequence animation: `fall` → `standUp` → `tiredLook` (look at screen) → held `lost` pose; **no jump reuse** anywhere on that path (including fall-off → lost overrides).

**015 allowed list:** Ticket M1-B's exact clip list names `failFall` / `standUp` / `tiredLook` but **not** `fall.json` or `lost.json`. Ownership of `data/anim/**` is already M1-B, but the exact allowed list does not name these two files — **they are hereby added to M1-B's allowed list.** Update the M1-B clip-per-outcome mapping in `animStates.json` (and loaders/tests as needed).

**New acceptance check:** no two outcome states resolve to the same clip id, apart from explicitly listed pure-locomotion sharing (e.g. documented walk/run speed-blend pairs only).

### 2. Contact tolerance 0.03 m REQUIRED

Documented contract (`ik.toleranceM: 0.03`) stands. The two tests that allow `toleranceM + 0.02` (0.05 m) must be tightened to **0.03 m**. If a case truly cannot reach 0.03 m, the Builder reports it in the handoff instead of loosening the test; Architect rules then.

---

## Addendum: D027 forced brake on m1-vector-01 (2027-01-01)

Evidence: audit `021-audit-m1c.md` @ game-studio `1b8f00d`; parkunner `main` `d8e2c65`; `data/levels/m1-vector-01.json` pads (lines 43–58); `data/levels/m1-vector-01.md` §9.

**Issue:** the brake zone can be skipped. Running straight over the pads escapes faster (~53.9 s with ~35 m gap left), so braking is never forced.

**D027:** Braking **MUST** be forced on `m1-vector-01`. 015 requires the test course to exercise every state and outcome; an always-optional brake is not exercised. Vector-style design: momentum is a risk the player must manage.

| Rule | Detail |
| --- | --- |
| Fix scope | **Level geometry only** — no sim or moves tuning changes. |
| Layout | After the brake pads, add a section that cannot be survived at run speed but can be cleared after braking (e.g. lethal-height wall or drop that full speed overshoots into fail/lose, while a braked approach reaches a clearable slide-stop or slow vault). Builder picks exact numbers from current tuning. |
| Pursuer | Braked clean route must still **escape with a positive gap**. |
| Rejected | Scripted speed trigger or forced slowdown zone (takes control from the player; hides the skill). |

Owner: Game Builder under **M1-D** (§2 extended above). Also apply 021 doc fixes 2–4 in `m1-vector-01.md` in the same ticket.
