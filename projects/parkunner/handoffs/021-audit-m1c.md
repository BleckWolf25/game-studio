# 021 Audit: M1-C

From: Auditor & Playtester
To: Game Builder, Game Architect, Game Studio Producer
Date: 01/01/2027
Code repo: [BleckWolf25/parkunner](https://github.com/BleckWolf25/parkunner)
PR: https://github.com/BleckWolf25/parkunner/pull/7
Branch: `cursor/m1c-course-data-3ca6` (open against `main` @ `5db78d8`; not merged)
Audited commit: `c448ced3530dd9b0421582f6603486e6e5624e56` (`c448ced`)

---

## Verdict

**PASS**

All 5 M1-C acceptance checks pass. PR #7 adds exactly the 2 allowed files, both hash-verified, and CI `build` is green on `c448ced`. The level loads through the real `loadLevel` and `createWorld` on parkunner `main` `e08d98e`. The Builder's clean-run, sloppy-run and lethal claims reproduce within timing noise. One design point needs a decision, but it does not block: the brake teaching zone can be skipped, and skipping it is faster and leaves more gap. The follow-ups below are optional.

## What was run

- Pulled `data/levels/m1-vector-01.json` and `data/levels/m1-vector-01.md` at `c448ced` read-only through the GitHub API. Local `git hash-object`: `c43f6787baed913fb39f31c61e7800f072c5122f` and `0949aeb794c8e0924146b2fb49889e19d314f367`, both equal to the PR file SHAs and the `c448ced` tree.
- Pulled all 60 blobs of parkunner `main` `e08d98e`. All 60 local blob hashes match the tree. `e08d98e` is tree-identical to M1-A head `f2b3d2b` (0 differing paths).
- Overlay build: `main` `e08d98e` plus the two PR files, in `/workspace/parkunner-audit/m1c/build/`. Node v22.24.0, pnpm 9.15.9. `pnpm install --frozen-lockfile && pnpm test && pnpm build`: all exit 0; 5 test files, 115 tests passed; 34 modules built. No test loads `m1-vector-01.json`.
- Node harness `/workspace/parkunner-audit/m1c/harness.mjs` loads the level with the real `loadLevel` and steps the sim at 1/60 s. Actions fire when the runner passes a set x. Logs: `probe1.log` to `probe16.log`, `probe-geom.log`.
- Headless Chrome (`puppeteer-core`, `/usr/bin/google-chrome`) on `pnpm dev` port 5194, with real `keydown`/`keyup`: Space taps, held C, and Shift/Ctrl double-taps about 130 ms apart. Actions fire on the runner x read from the snapshot. Scratch copy `/workspace/parkunner-audit/m1c/play/` only: `main.ts` imports `data/levels/m1-vector-01.json`, and `loop.ts` stores the last snapshot on `window.__auditSnap`. Diff: `play-main.diff`. Nothing was committed to parkunner.
- Evidence: `/workspace/parkunner-audit/m1c/` (`build.log`, `playtest.log`, `vite.log`, `shots/*.png`).

## Scope, staleness, CI

- PR #7: 1 commit (`c448ced`, parent `5db78d8`), 2 files added: `data/levels/m1-vector-01.json` (+199) and `data/levels/m1-vector-01.md` (+108). These are exactly the allowed files in the 015 M1-C ticket. No code, fixtures or `main.ts` changed.
- Against `main` `e08d98e`: `main` differs from `5db78d8` only by the 45 M1-A files. None is under `data/levels/`, and `data/levels/` on `main` holds only `greybox-01.json`. GitHub reports `mergeable: true`, `mergeable_state: clean`. The PR is stale only in its base label; it has no conflict.
- CI on `c448ced`: `build` (id `164708873117`) `completed / success`; `Sourcery review` skipped. As 018 says, CI runs on a tree whose `main.ts` does not load this level, so CI proves nothing about the level itself. The loader proof is the local run below.

## Acceptance checks (015 M1-C)

| # | Check | Result | Evidence |
| --- | --- | --- | --- |
| 1 | JSON loads under M1-A schema (required fields) | **PASS** | `loadLevel` accepts all 9 top-level keys and all solid fields. `createWorld` accepts every declared height class. Negative probes: a `tuning` field is rejected (`levelSchema.ts`), a missing `finishX` is rejected, and `solids[7]` relabelled `mid` is rejected by `createWorld` ("declared mid, but 1.10 m above ground is low"). |
| 2 | ≥1 of each height class and ≥2 run areas | **PASS** | `low` x 36, 50, 164, 290, 344; `mid` x 70, 108, 306, 360; `high` x 133, 324; `lethal` x 175.8, 200. 5 run areas: 5–19, 73–87, 152–171, 206–220, 262–274. |
| 3 | Lethal fail opportunity and finish beyond pursuer pressure | **PASS** | Slide into x 175.8 from the floor: `slide` → `slideStop` → `failFall` → `standUp` → `tiredLook` → `lost`. Walking, jumping or running into it from the floor also ends `lost`. Walking or jumping into the hanging block x 200 ends `lost`. Finish x 376 comes after the five pressure obstacles at x 290–360. |
| 4 | Original geometry only | **PASS** | No Nekki stage names or copied layouts found. The layout follows the 015 §1.10 segment list with its own geometry. Name is `[PLACEHOLDER: M1 course 01]`. |
| 5 | Clean-run target band documented in the optional md (45–70 s) | **PASS** | `m1-vector-01.md:104` gives the band and the measured 57.68 s. |

## Level coherence

- Units are metres throughout. Ground tops are at y 1; the deck at x 110–136 has its top at y 3; ground bottoms are at y −5. `killY` −4 is below every ground top and above the bottoms.
- Measured heights match the declared classes: low 1.0–1.4, mid 1.6–2.0, high 3.0 (from the deck) and 3.2, lethal 4.5 from the floor. The hanging block x 200 has its bottom at y 1.95, leaving 0.95 m of clearance. Slide height is 0.7 m and standing height is 1.6 m, so a slide passes under and a walk or jump hits it.
- Gaps: x 222–226 (4 m), then 1.7 m gaps at 246–247.7, 249.2–250.9 and 252.4–254.1. `finishX` 376 ≤ `lengthM` 384. Pursuer `startGapM` 80 > `catchGapM` 1.5.
- Run areas: a run double-tap at runner x 4.5 is ignored; at x 4.9 (centre past 5) it is accepted; at x 19.2 it is ignored. This matches 018.

## Builder claims (018) reproduced

| Claim | 018 | Node probe | Chrome |
| --- | --- | --- | --- |
| Clean run escapes | 57.68 s, x 376.1, gap 12.6 m | `escaped` 57.58 s, x 376.13, gap 12.57 m (doc line: early jump at x 103 → `wallRunSlow`, brake at x 242) | `escaped` 57.47 s, gap 13.5 m |
| Brake at x 20 and walk | `caught` 23.88 s | `caught` 23.88 s, x 69.4 | `caught` 24.07 s |
| Miss the jump at high wall x 324 | `caught` 54.77 s | `caught` 54.67 s, x 323.4 | `caught` 54.82 s |
| Brake at x 350 and walk | `caught` 57.72 s | `caught` 57.70 s, x 359.63 | not run |
| Lethal slide into x 175.8 from the floor | `lost` 29.57 s | `lost` 29.82 s; `slide` → `slideStop` → `failFall` → `standUp` → `tiredLook` → `lost`, one `lose` | `lost` 29.98 s, same sequence |
| Miss the jump at gap x 222 | `lost` 33.83 s, y −4.18 | `lost` 34.27 s, y −4.18 | not run |

Other sloppy variants, Node, each one mistake on the doc line:

- Never run in A: `caught` 22.43 s. Miss the run in B: `caught` 29.32 s. No slide at x 70: `caught` 29.73 s. No jump at x 108: `caught` 33.27 s.
- No jump, or an early jump, at x 133: `caught` 36.00 s.
- No jump from the step, or an early jump from the step (x 165): `lost` 29.47 s / 29.48 s at x 174.3.
- No slide under x 200, or a jump into it: `lost` 33.43 s. Miss a pad jump: `lost` 38.77 s.
- Brake early at x 230: `caught` 55.55 s. Miss the run in E: `caught` 47.75 s. Miss the jump at x 306: `caught` 52.65 s.
- Late run in A (x 12), late run in B (x 80) and late run in E (x 270) still escape, with gaps of 5.1, 5.1 and 4.05 m.

The small time differences from 018 come from where each run places its inputs. The outcomes and the order of magnitude match.

## Difficulty and fairness

- The clean line can be done with real key events. Chrome, driven by position, escaped with the doc line. The tightest spots:
  - Jump from the step at x 164–171: works for a press at about x 168.5–170.3, roughly 0.2 s at 8 m/s. Missing it or jumping early is `lost`.
  - Brake before the pads: x 236–243.7 escapes. At x 234 or earlier the runner is caught later. At x 244 or later the runner falls into a pad gap (`lost`).
  - Slide under x 200: a slide at x 194–199 with the key held at least 50 ticks works. A slide at x 192 or earlier ends before the block, and the runner is `lost`.
- Slack is thin but real. A late run in A, B or E still escapes.
- **Brake zone is optional and skipping it pays.** Without braking, the runner jumps the pads at run speed: one jump at about x 244.6 clears the first two gaps and lands on the second pad, and a second jump clears the last gap. Node: `escaped` 53.92 s, gap 35.26 m. Chrome: `escaped` 53.90 s, gap 35.49 m. The doc line with the brake ends with 12.57 m. So the "brake teaching zone" (`m1-vector-01.md:65-67`) rewards not braking, and a faster clean line exists outside the documented one.
- A later jump at the mid wall x 108 (press at about x 105–106) gives `vaultFast` instead of `wallRunSlow`. With the brake at x 243.7 this escapes in 56.43 s with 18.46 m left. This is an alternative line, not a fault.
- No unreachable section or soft-lock found. Every failed state ends in `caught` or `lost`, and restart is in-process. Run areas show only in the debug overlay until M1-B draws them (018 gap), so in normal play the player cannot see where a run double-tap will work.

## The .md against the JSON

Positions, sizes, counts, run areas, gaps, finish and pursuer values in `m1-vector-01.md` match `m1-vector-01.json`. One wording slip: line 106 says "jump the four gaps; brake before the pads", which puts the brake after the gaps. Section 9 (line 67) says to brake before the pads, and that is the line that was measured.

## Anti-slop and VOICE

- VOICE §6 file headers are not required on `.json` or `.md` ("omit on … `.json`, `.md` unless the project adds them"). Neither file has one, which is fine. The JSON uses double quotes and a trailing newline.
- VOICE §4: the md is plain and specific, with numbers and consequences. No slop patterns found.
- Course layout: the segments differ in kind (vault, slide-stop, wall-runs, step, slide-under, gaps, pads, pressure). The pressure stretch repeats low/mid vaults from the opening, but with different sizes and spacing. No copy-paste sections or uniform spacing found.

## 019 rulings

- D025 (events) and the `runner.state` shim do not touch level data.
- D026: `startGapM` 80 and `catchGapM` 1.5 are level data, as D026 requires. Pursuer strength is still open for Joao. The clean line leaves 12.6 m of 80 m, and the no-brake line leaves about 35 m.
- M1-D: `main.ts` on `e08d98e` still loads `fixtures/replays/test-course.json` (`src/app/main.ts:28`). Switching it to this level is M1-D, so this is not an M1-C finding.
- The 019 addendum covers M1-B clips and tolerance only.

## Action items (ranked, none block merge)

1. **Brake zone** (`data/levels/m1-vector-01.json` pads at lines 43–58; `m1-vector-01.md:65-69`): running over the pads skips the brake and finishes faster with about 35 m of gap. If the brake should matter, widen the pad gaps past the running jump distance, or accept the shortcut. This is a design call for the Architect or Joao.
2. **Doc order** (`data/levels/m1-vector-01.md:106`): "jump the four gaps; brake before the pads" reads as brake after the gaps. Put the brake before the gap jumps.
3. **Fast alternative line** (`data/levels/m1-vector-01.md:104`): record that a later jump at x 108 (`vaultFast`) beats the documented early-jump line, 56.43 s and 18.46 m against 57.58 s and 12.57 m, so the documented 57.68 s is one clean line and not the fastest.
4. **Measurement base** (`data/levels/m1-vector-01.md:102`): the md cites the M1-A branch at `f2b3d2b`. That tree is identical to `main` `e08d98e`, so the numbers hold, but the reference could name `main`.
