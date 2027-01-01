# DECISIONS

ADR-style decision log. Append one row per locked decision. Do not rewrite history; supersede with a new ID if needed.

| ID | Date | Decision | Why | Alternatives rejected | Owner |
| --- | --- | --- | --- | --- | --- |
| D001 | 2027-01-01 | Strict layer split: headless `sim`, JSON `data`, `input` intents, `render` snapshot draw, thin `app` glue | Brief core architectural goal; VOICE seed 3 (reopen two files and know where movement/physics/rendering live) | PlayerController / scene-tree god object owning physics + sprites + keys | Joao (brief) / Game Architect |
| D002 | 2027-01-01 | Fixed-timestep headless simulation owns momentum, hitboxes, pursuer gap, runner state machine | Brief Greybox + architectural goal; fair arcade restarts need deterministic steps | Variable-dt physics inside render frame; engine-body callbacks as rules | Joao (brief) |
| D003 | 2027-01-01 | Levels and move tuning are handcrafted data-driven JSON files | Brief; swap levels without touching rules | Unity/Godot editor scenes as source of truth; hard-coded geometry in draw code | Joao (brief) |
| D004 | 2027-01-01 | No live-service bloat (loot boxes, currencies, trails store, accounts) | Brief scope | Live-ops meta layer around the runner | Joao (brief) |
| D005 | 2027-01-01 | Original theme, names, and level geometry only; do not copy Nekki IP, art, or levels | Brief | Port Vector art/levels/names | Joao (brief) |
| D006 | 2027-01-01 | Greybox stack: TypeScript + Vite + pnpm + Canvas 2D host | Code repo is empty (README only); brief needs headless sim + JSON + swappable render; VOICE §6 baseline is JS/TS; browser restart & Auditor playtest stay simple | Unity (ArtlessHockey pattern; fights headless JSON swap); Godot scene tree mixing logic/draw; Bevy/Rust (KeplerYard pattern; heavier than this 2D Greybox) | Game Architect |
| D007 | 2027-01-01 | Module folders `src/sim`, `src/data`, `src/input`, `src/render`, `src/app` plus `data/levels` (and `data/moves`) | Greybox needs exact Builder file lists and forbidden imports | Flat `src/` soup; premature shared `engine/` package for hypothetical games | Game Architect |
| D008 | 2027-01-01 | `Intent` is the only input→sim contract; `WorldSnapshot` is the only sim→render contract | Enforces D001; lets silhouette/assets swap later without touching rules | Render reads mutable world fields; sim polls `KeyboardEvent` | Game Architect |
| D009 | 2027-01-01 | Instant restart resets sim world from the same loaded level in-process (<1 s), no full page reload | Brief Greybox acceptance; VOICE seed 4 (arcade restarts under a second) | `location.reload()`; multi-second soft fade / checkpoint menus | Joao (brief) / Game Architect |
| D010 | 2027-01-01 | Assume MIT license headers for new parkunner sources until Joao overrides | Owner games (KeplerYard, ArtlessHockey, WhatDogBreed, DailyDash) use MIT; VOICE §6 file header needs `@license` | Leave files unlicensed; invent another SPDX id | Game Architect |
