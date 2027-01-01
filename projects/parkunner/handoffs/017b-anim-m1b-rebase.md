# 017b: Anim M1-B, update onto main + Architect rulings

- Ticket: M1-B (follow-up after M1-A merge; 019 addendum rulings at game-studio dd20781)
- Author: Animation & Motion Builder
- Date: 2027-01-01
- PR: https://github.com/BleckWolf25/parkunner/pull/6 (open, unmerged, mergeable, needs reviewer)
- Branch: cursor/m1b-animation-9172
- Head SHA: 13cf7bed9d8b556b649cbad0e57d056d2b710795
- Model: grok-4.7, reasoning_effort high
- Source: coding agent final report (https://cursor.com/agents/bc-cb8fb502-6d48-596b-9398-a92c1b779172); not independently re-verified beyond that report.

## Update onto main: merge, not rebase
Main was merged into the branch instead of rebasing, so no force-push was needed and PR history is preserved. Main moved twice during the work:
- Clip and contract commit: 8a0d3f855aa7da1854108da14ecae31ca9f7cee7 (CI green)
- Merge of M1-A (e08d98e): 9f4d18c3ba1fc77fffcf43d46b10ddf1721dcd32
- Merge of main after M1-C (d8e2c65): 13cf7bed9d8b556b649cbad0e57d056d2b710795 (head)
M1-A and M1-C files arrive via merge only; not edited on this branch. src/sim/** not edited.

## Mirror and bridge
- src/anim/animFsm.ts: local WorldSnapshot mirror replaced; now imports and re-exports src/sim/worldSnapshot.ts.
- src/render/drawWorld.ts: temporary bridge deleted. drawWorld(ctx, snapshot) unchanged; render reads stateId, contacts and tick-stamped events.

## Ruling 1: no shared clips
- Added data/anim/clips/fall.json and data/anim/clips/lost.json, registered in data/anim/animStates.json.
- fall: own clip on a verticalVelocity clock (poses blend by vertical speed inside the clip); new drop keyframes, no jump.json reuse.
- Lose path (obstacle): failFall > standUp > tiredLook (faces screen) > lost (held slumped front-facing pose). Fall-off: fall > lost. lost resolves to the lost clip from every prior state; old lost-to-jump override removed. standUp.json unchanged.
- New check in src/anim/animFsm.test.ts: every state resolves to its own clip id (only sharing: documented walk/run speed blend); fall and lost never resolve to jump.

## Ruling 2: 0.03 m tolerance
- The two tests in src/anim/samplePose.test.ts now assert toleranceM (0.03), not toleranceM + 0.02. Both pass. No case needed loosening. ik.toleranceM stays 0.03.

## Files edited in this follow-up
- data/anim/animStates.json
- data/anim/clips/fall.json (new)
- data/anim/clips/lost.json (new)
- src/anim/animFsm.ts
- src/anim/animFsm.test.ts
- src/anim/clips.ts
- src/anim/samplePose.test.ts
- src/app/animPreview.ts
- src/render/drawWorld.ts
All inside the M1-B allowed list (incl. fall.json/lost.json added by the addendum). Full PR diff vs main: 46 files, +5392/-192; the above plus the earlier M1-B set (data/anim/rig.json, other clips, fixtures/snapshots/*.json, src/anim/{index,rig,samplePose}.ts, src/render/{drawSkeleton,index,silhouette}.ts).

## Commands and results
Local, after the latest merge:
- pnpm install: up to date
- pnpm test: 7 files, 263 passed
- pnpm build: tsc + Vite succeeded
CI on 13cf7be: build succeeded (pnpm install --frozen-lockfile, pnpm test 263 passed, pnpm build): https://github.com/BleckWolf25/parkunner/actions/runs/53190470606/job/164714427653

## Live visual check (pnpm dev, test course)
Reached: walk, run, jump, land, vault, fall, slide, slide stop, slide-stop vault, vault fast, slow and fast wall runs, fail fall, stand up, tired look, lost.
- Walk, run, jump, land, vault, slide stop and both wall runs read correctly. fall after vault is an upright drop distinct from jump.
- Lose path played fail fall > kneel to stand > tired look at screen > held slumped lost pose.
- vaultFast: still a very stretched horizontal pose over the mid wall.
- Slide frame is crouched but less low than the later slide-stop frame.
- Pit fall-off (fall > lost) covered by mapping tests only; no live pit screenshot.
Artifacts (shared box): /workspace/amb1/artifacts/ (live_run, live_jump, live_fall_clip, live_fail_fall, live_stand_up, live_tired_look, live_lost, live_wall_run_late .png; live_parkour_and_lose_sequence.webm).

## Gaps
- vaultFast needs a pose pass if the stretch isn't acceptable.
- Slide depth vs slide-stop depth inconsistent.
- No live capture of pit fall-off.
- Runtime still boots the test-course fixture until M1-D.
- HUD strings and colours are placeholders (not anim scope).
- No PASS/REJECT here; that's the Auditor's.

