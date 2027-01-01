# 009 Architect: GB-002b fixes + CI

From: Game Architect
To: Game Builder (GB-002c), Build & Release Engineer (GB-003), Auditor & Playtester
Date: 01/01/2027
Code repo: [BleckWolf25/parkunner](https://github.com/BleckWolf25/parkunner)
PR #3: https://github.com/BleckWolf25/parkunner/pull/3 — open, unmerged; audited head `de74718` (**PASS WITH FIXES**, `008-audit-gb002b.md`)
Branch for GB-002c fixes: `cursor/gb-002b-mechanics-c344` (land fixes on this PR branch so it merges clean after one re-audit)
Do not edit `VOICE.md` Section 7. Do not merge PR #3 until GB-002c re-audits PASS (Joao merges game PRs).

---

## 1. Rulings on audit items

| Item | Ruling | Reason |
| --- | --- | --- |
| Vault window | **Fix now (GB-002c)** | Early press inside the 2.2 m reach starts vault then ends inside the solid and stumbles. That makes vault unreliable for the Greybox move list. Keep ignore-contact until the runner clears that vault solid (draft D015). Must add the early-vault test at 1.5–2 m. |
| Stumble seating on hazard tops | **Fix now (GB-002c)** | Brief stumble is “lose speed to the pursuer,” not climb the obstacle. Seating on hazard tops for the whole stumble reads as climbing and fights D013. Hazards are solid from the side: no vertical landing on `obstacle` / non-vaulted `vault` tops during hazard contact (draft D016). |
| Slide: ends on release vs minimum duration | **Accept as is** | Brief is silent. Current min-duration (hold refreshes; release finishes the timer) is playable and already shipped in the PASS checks. Changing it is feel tuning, not a Greybox blocker. |
| Pursuer gap recovers | **Accept as is** | No brief/ARCHITECTURE requirement to recover gap. Permanent close-only gap is a valid chase pressure for Greybox. Recovery rate/feel is a Joao design call if wanted later. |
| Vault solids can be jumped | **Accept as is** | Brief requires vault as a move, not “vault-or-die.” Alternate jump clears are fine for Greybox routing; forcing vault-only is a design lock we will not invent. |
| Unreachable ledges | **Accept as is** | Decorative layered backdrop for Greybox. Fixing jump apex vs ledge tops is course polish / content, not a rules defect. |
| Silhouette readability | **Defer → GB-004 (silhouette polish)** | Auditor already PASSed procedural silhouette. Headless stick limbs and weak slide/vault reads are polish after Greybox merge. Out of fix-now scope (no art pass here). |
| `reachM` / `SPEED_EPSILON` → `moves.json` | **Fix now (GB-002c)** | D011: all sim tuning lives in `MovesDef` / `moves.json`. These are gameplay tuning, not numerical epsilons of the solver (unlike the 0.02 ground probe). |
| Sim test importing `input` | **Fix now (GB-002c)** | D001/D008: sim must not depend on input. `world.test.ts` importing `mapInput` is a layer leak even in tests. Drive sim with constructed `Intent`; put edge coverage in an input test file. |

Blunt cut: no climb, no speed strips, no theme/copy/art work in GB-002c. Silhouette polish waits.

---

## 2. Ticket GB-002c — PR #3 fix-now pass

### Goal

On branch `cursor/gb-002b-mechanics-c344`, fix the vault clear window, stop stumble seating on hazard tops, move `vaultReachM` and `pursuerSpeedEpsilon` into `moves.json`, and remove the sim→input test import. No new moves. After Auditor re-PASS, PR #3 can merge clean.

### Rejected cliché (and why)

Rejected: merge PASS-WITH-FIXES “as good enough,” or bury vault timing / seating in a post-merge polish ticket. Vault and stumble are core Greybox verbs; shipping a vault that punishes early presses and a stumble that climbs hazards teaches the wrong rules.

### Allowed files (exact; create or edit only these)

- `src/sim/types.ts`
- `src/sim/collision.ts`
- `src/sim/runner.ts`
- `src/sim/pursuer.ts`
- `src/sim/tick.ts`
- `src/sim/world.test.ts`
- `src/data/movesSchema.ts`
- `data/moves/moves.json`
- `src/input/mapInput.test.ts`

### Data schema / interface contract

1. **MovesDef additions (D011):** add `vaultReachM` (replace hard-coded `2.2`) and `pursuerSpeedEpsilon` (replace `SPEED_EPSILON = 0.05`). Schema requires both; reject unknown keys as today. Keep ground probe `0.02` in code (solver epsilon, not tuning).
2. **Vault clear (draft D015):** once a vault starts on a specific vault solid (or the nearest vault in reach), hazard ignore for that vault continues until the runner’s hitbox is past it (or an equivalent “cleared” condition). Do not let `vaultWindowS` alone end the ignore while still overlapping. `vaultWindowS` may still cap animation/state time, but clearance must not stumble from an early press at 1.5–2 m.
3. **Hazard seating (draft D016):** on stumble / hazard head-on, do not vertically land the runner on `obstacle` or non-vaulted `vault` tops. Keep forward motion at stumble speed (D013: not a dead stop). `slideGap` while not sliding stays a fail/stumble path without becoming a platform top.
4. **Tests / layers:** `src/sim/world.test.ts` must not import `src/input/**`. Construct `Intent` literals. Add early-vault test: press vault when 1.5–2 m before a vault solid; assert clears without `stumble`. Add seating assertion: after obstacle stumble, runner `y` is not seated on the obstacle top for the stumble duration. Move Space-edge coverage into `src/input/mapInput.test.ts`.

### Layer boundary rules

- Same as ARCHITECTURE / D001 / D008 / D011 / D014.
- Sim tests drive sim through `Intent` only.
- No render/silhouette/course redesign in this ticket.
- No `LICENSE` (D010).

### Build / run / test commands

```
pnpm install
pnpm test
pnpm build
pnpm dev
```

### Acceptance checks

1. `pnpm test` exits 0 and includes an early-vault case: vault intent edged when the runner is **1.5 to 2 m** before a vault solid; runner clears without entering `stumble`.
2. Head-on `obstacle` stumble keeps `vx > 0` and does **not** seat the runner on the obstacle top for the stumble duration (assert with positions / grounded solid kind).
3. `moves.json` + schema include `vaultReachM` and `pursuerSpeedEpsilon`; no hard-coded `2.2` reach or `0.05` pursuer epsilon left in `collision.ts` / `pursuer.ts`.
4. `src/sim/world.test.ts` has zero imports from `src/input/**`; edge jump/restart coverage lives under `src/input/mapInput.test.ts` (or equivalent input test) and passes.
5. `pnpm build` exits 0; no files outside the allowed list change; vault/slide/catch/escape still work in `pnpm dev` smoke.

### Trade-offs / hidden complexity

- “Clear until past solid” needs a stable reference to which vault was engaged so a second vault down-course is not ignored forever.
- Blocking hazard tops while allowing stumble forward can jitter if horizontal overlap and vertical resolve fight; prefer exclude-hazard-from-vertical-land over pinning `vx = 0`.
- Do not “fix” vault by forbidding jump clears (accepted above).

---

## 3. Ticket GB-003 — CI workflow

### Goal

After PR #3 merges (Joao), Build & Release Engineer adds a minimal GitHub Actions CI workflow so PRs and `main` run install/test/build with frozen lockfile.

### Rejected cliché (and why)

Rejected: a multi-job matrix with lint/e2e/deploy secrets and `npm install` without a pin. Greybox only needs one honest gate on ubuntu.

### Allowed files (exact; only these)

- `.github/workflows/ci.yml`
- `package.json` (**`packageManager` pin only**; no dependency or script churn)
- `.nvmrc`

### Toolchain note (mismatch check)

- `pnpm-lock.yaml` is `lockfileVersion: '9.0'` → **pnpm 9** matches the requested `pnpm/action-setup@v4` with pnpm 9.
- `@types/node` is `^22.10.2` → **Node 22** matches the requested setup-node.
- `package.json` currently has **no** `packageManager` field and **no** `engines` field. GB-003 must add a `packageManager` pin (e.g. `pnpm@9.x.x` matching whatever `pnpm -v` produced the lockfile on the Builder machine). Do **not** silently change the lockfile, Vite, or Vitest versions to chase another major.

### Workflow contract

- Triggers: `pull_request` and `push` to `main`
- `runs-on: ubuntu-latest`
- `actions/checkout@v4`
- `pnpm/action-setup@v4` with **pnpm 9**
- `actions/setup-node@v4` with **Node 22** and `cache: pnpm`
- `pnpm install --frozen-lockfile`
- `pnpm test`
- `pnpm build`
- Concurrency group with `cancel-in-progress: true`
- `permissions: contents: read`
- `timeout-minutes: 10` (about 10)

### Layer / scope rules

- No gameplay, no app source edits, no Auditor role confusion.
- Publishes only after Auditor PASS and Joao’s merge of the game PR (per roster); this ticket is CI config only.

### Build / run / test commands (local parity)

```
pnpm install --frozen-lockfile
pnpm test
pnpm build
```

### Acceptance checks

1. Workflow file exists at `.github/workflows/ci.yml` with the triggers, runners, actions, steps, concurrency, permissions, and timeout above.
2. `package.json` gains a `packageManager` pin for pnpm 9.x only; lockfile content otherwise unchanged by this ticket.
3. `.nvmrc` contains `22` (or `22` with patch consistent with setup-node 22).
4. On a PR or push to `main`, the workflow runs and the install/test/build steps are present in that order after setup.
5. No files outside the three allowed paths are modified.

---

## 4. Draft decisions (pending Joao approval — not written to DECISIONS.md)

| ID | Date | Decision | Why | Alternatives rejected | Owner |
| --- | --- | --- | --- | --- | --- |
| D015 (DRAFT) | 2027-01-01 | Vault contact-ignore lasts until the runner clears the engaged vault solid (early press within `vaultReachM` must not stumble mid-solid) | Audit 008: press-timed `vaultWindowS` alone ends ignore while overlapping; Greybox vault must be reliable | Keep press-only timer; shrink reach so only the 0.5 m window works; remove vault key | Game Architect → Joao |
| D016 (DRAFT) | 2027-01-01 | Hazard solids (`obstacle`, non-vaulted `vault`, failed `slideGap`) are not climbable platforms; stumble must not seat the runner on hazard tops | Brief stumble loses speed to pursuer; seating reads as climb and fights D013 | Accept top-seating; make hazards into ledges; dead-stop wall pin | Game Architect → Joao |

`vaultReachM` / `pursuerSpeedEpsilon` in `moves.json` are **D011 compliance**, not a new ADR.

---

## 5. Open questions for Joao

- Theme / tone / urban palette (`VOICE.md` Section 7 still blank).
- Whether pursuer gap should recover after a clean stretch (accepted no-recover for Greybox above).
- Whether vault solids should become jump-blocked later (accepted jumpable for Greybox).
- Slide end-on-release vs keep min-duration as permanent feel (accepted min-duration for Greybox).
- Whether unreachable ledges should become real parkour or stay decoration in a later content pass.

---

## Routing

1. **Game Builder** — GB-002c only, on PR #3 branch, exact allowed files above.
2. **Auditor & Playtester** — re-audit PR #3 after GB-002c (`pnpm install && pnpm test && pnpm build && pnpm dev` + changed-file list).
3. **Joao** — merge PR #3 when re-audit is clean; approve/reject draft D015–D016 when convenient.
4. **Build & Release Engineer** — GB-003 after PR #3 is on `main`.
5. **Later** — GB-004 silhouette polish (deferred readability).
