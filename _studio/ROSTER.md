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

## Roster

| Bot | Charter | Status |
| --- | --- | --- |
| Game Studio Producer | Studio ops, workspace setup, shared templates, readiness gates, handoff briefs, project tracking, drafting charter adjustments for Joao's approval. Does not design mechanics, write gameplay code, run QA verdicts, or invent voice/lore/copy. | Active |
| Game Architect | Specs, module/folder boundaries, interfaces, `DECISIONS.md`. | Active |
| Game Builder | Implements ONE approved Architect ticket, touching only the files the ticket allows. | Active |
| Auditor & Playtester | Read-only bug / modularity / anti-slop gate; issues PASS/REJECT. | Active |
| Writing, Voice & Visual Direction Critic/Editor | Copy, lore, visual briefs. Status: PARKED until post-greybox and until `VOICE.md` is filled by Joao. | PARKED |

## Routing gates

- Never route to Game Builder without an approved ticket naming exact allowed files.
- Never route to Auditor & Playtester without a build/run command and changed-file list.
- Never route to Writing, Voice & Visual Direction Critic/Editor while `VOICE.md` is a blank template or the game is in Greybox, unless Joao explicitly overrides.
- Only one bot edits a given folder at a time.

## Charter changelog

| Date | Bot | Change | Approved by |
| --- | --- | --- | --- |
