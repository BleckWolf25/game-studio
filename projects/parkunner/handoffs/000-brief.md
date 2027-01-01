# 000 Brief: parkunner

From: Joao (owner)
To: Game Architect
Date: 01/01/2027
Code repo: [BleckWolf25/parkunner](https://github.com/BleckWolf25/parkunner)
Studio docs: BleckWolf25/game-studio, projects/parkunner/

Owner's scope, copied verbatim:

Scope (vertical slice to calibrate the studio pipeline):
- Original 2D side-scrolling parkour chase runner heavily inspired by Vector's core loop (auto-run, vault/jump/climb, slide, speed-strip boost, brake, obstacle stumble losing speed to a pursuer, high-contrast silhouette runner over layered urban backgrounds, handcrafted data-driven level files).
- Original theme, names, and level geometry (do not copy Nekki IP, art, or levels).
- Zero live-service bloat (no loot boxes, currencies, trails store, or accounts).
- Core architectural goal: strict separation between headless simulation (fixed timestep, momentum, hitboxes, pursuer gap, state machine), data-driven level/move JSON, input mapping, and procedural 2D articulated silhouette rendering so animations/assets/engine can be swapped later without touching rules.
- First milestone (Greybox): one short playable handcrafted level (30 to 45 seconds) with run, jump, vault, slide, stumble, pursuer catch/escape, and instant restart under 1 second.
