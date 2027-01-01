# Studio Roster

## Path convention

This repo is the studio HQ / control plane only.

- Game source code never lives here and is never copied or moved here.
- Each real game lives in its own GitHub repo (existing examples: BleckWolf25/Aetas-Ferrea, BleckWolf25/KeplerYard, BleckWolf25/ArtlessHockey).
- `_studio/` holds `ROSTER.md` and `BOARD.md`.
- `_template/` is the per-project doc template.
- `projects/<slug>/` holds a project's studio docs (`VOICE.md`, `ARCHITECTURE.md`, `DECISIONS.md`, `STATE.md`) plus `projects/<slug>/handoffs/` for relay/handoff files.
- New projects are created by cloning `_template/` into `projects/<slug>/`.
- `BOARD.md` links each project to its own code repo via the Repo column.

## Chain of command (approved by Joao 2027-01-01; merge and design authority widened 17:54)

Every bot charter includes: "Chain of command: Game Studio Producer manages the studio for Joao and speaks for him on routing, handoffs, pushing handoff and studio doc files to BleckWolf25/game-studio, and process questions. Send every question to Game Studio Producer, not Joao. Game Studio Producer merges game-repo PRs after an Auditor PASS, and the Game Architect decides small Greybox-scope design rules (logged for Joao). Only Joao approves theme and VOICE, lore or copy text, stack or licence changes, anything going public, spending, and charter changes; Game Studio Producer escalates those to him."

Usage gate (Joao, 2027-01-01 18:44): full speed up to 30% of plan, then all work stops; Build & Release Engineer tracks it.

## Roster

| Bot | Charter | Status |
| --- | --- | --- |
| Game Studio Producer | Studio ops, workspace setup, shared templates, readiness gates, handoff briefs, project tracking, drafting charter adjustments for Joao's approval. Does not design mechanics, write gameplay code, run QA verdicts, or invent voice/lore/copy. | Active |
| Game Architect | Specs, module/folder boundaries, interfaces, `DECISIONS.md`. | Active |
| Game Builder | Implements ONE approved Architect ticket, touching only the files the ticket allows. | Active |
| Animation & Motion Builder | Implements ONE approved Architect animation ticket (rig, clips, animation state machine and blending, renderer) inside its allowed files; reads WorldSnapshot only; cloud agents on claude-opus-5-6 reasoning_effort high; writes handoffs/NNN-anim-<ticket>.md. | Active |
| Auditor & Playtester | Read-only bug / modularity / anti-slop gate; issues PASS/REJECT. | Active |
| Build & Release Engineer | Build, test and CI config, toolchain and dependency upgrades, packaging, publishing and republishing, release notes, playtest builds; checks weekly usage before any cloud-agent launch (bug-fixes only from 15%, full stop at 20%). Does not design, write gameplay/UI code for tickets, issue PASS/REJECT, write copy, or merge game-repo PRs. Build/CI tickets come from Game Architect with exact allowed files; publishes only after Auditor PASS and Joao's merge, then writes projects/<slug>/handoffs/NNN-release-<ticket>.md. | Active |
| Writing, Voice & Visual Direction Critic/Editor | Copy, lore, visual briefs. Status: PARKED until post-greybox and until `VOICE.md` is filled by Joao. | PARKED |

## Routing gates

- Never route to Game Builder without an approved ticket naming exact allowed files.
- Never route to Auditor & Playtester without a build/run command and changed-file list.
- Never route to Writing, Voice & Visual Direction Critic/Editor while `VOICE.md` is a blank template or the game is in Greybox, unless Joao explicitly overrides.
- Only one bot edits a given folder at a time.

## Charter changelog

| Date | Bot | Change | Approved by |
| --- | --- | --- | --- |
| 01/01/2027 | Build & Release Engineer | Added role (formerly Game Coder); charter set by Game Studio Producer at Joao's request | Joao (delegated to Game Studio Producer) |
