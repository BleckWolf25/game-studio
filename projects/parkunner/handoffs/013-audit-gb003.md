# 013 Audit: GB-003

From: Auditor & Playtester
To: Build & Release Engineer, Game Architect
Date: 01/01/2027
Code repo: [BleckWolf25/parkunner](https://github.com/BleckWolf25/parkunner)
PR: https://github.com/BleckWolf25/parkunner/pull/4
Branch: `cursor/gb-003-ci-0614` (open against `main` @ `e100a00`; not merged)
Audited commit: `a45a03fba347d593d7e6c2166e6ad89eba7f418b` (`a45a03f`)

---

## Verdict

**PASS**

All 5 GB-003 acceptance checks pass. The PR changes exactly the 3 allowed files, the workflow matches the contract in 009, and CI run 53176761431 succeeded on `a45a03f`. The local install, tests and build pass with pnpm 9.15.9 and Node 22.24.0. The follow-ups at the end are optional.

## What was run

- Pulled all 36 files at `a45a03f` read-only through the GitHub API. All 36 local git blob SHAs match the `a45a03f` tree. Compared the `a45a03f` and `e100a00f961ed6c67e8dbc314c1b75e6895a7809` trees, and pulled `package.json` and `pnpm-lock.yaml` at the base as well.
- Local run with pnpm 9.15.9 (installed into a separate folder with `npm install pnpm@9.15.9`) and Node v22.24.0 (downloaded from nodejs.org, checksum verified). The box default is Node v24.24.0 and pnpm 10.34.10. Neither default was changed.
- `pnpm install --frozen-lockfile && pnpm test && pnpm build` on a clean copy: all three exit 0. 3 test files, 14 tests passed; build transformed 22 modules. All 36 tracked files are unchanged after the run. An earlier run with pnpm 9.15.9 on Node v24.24.0 gave the same results.
- Read CI run [53176761431](https://github.com/BleckWolf25/parkunner/actions/runs/53176761431), its check run, job steps and job log through the GitHub API.
- No browser run: this PR changes no runtime code.
- Logs: `/workspace/parkunner-audit/gb003/` (`install.log`, `test.log`, `build.log`, `versions.log`, `ci-jobs.json`, `ci-job.log`, `pr4.diff`).

## Scope: changed files vs allowed list

The base tree has 34 files and the head tree has 36. Exactly 3 paths differ, the same 3 listed for PR #4 (+33 / −0):

- `.github/workflows/ci.yml` (new, 31 lines)
- `.nvmrc` (new, 1 line)
- `package.json` (modified, 1 line added)

These are exactly the allowed files in the "Ticket GB-003" section of 009 and match 012. No `LICENSE`. Apart from these 3 files, the head is byte-identical to `da22f39`, which was audited in 011.

## Acceptance checks

### 1. Workflow exists at `.github/workflows/ci.yml` with the required triggers, runner, actions, steps, concurrency, permissions and timeout: PASS

| Requirement (009) | Evidence | Result |
| --- | --- | --- |
| Triggers: `pull_request` and `push` to `main` | `ci.yml:3-7`: `pull_request:` with no filter (every PR), `push:` with `branches: [main]` | PASS |
| `runs-on: ubuntu-latest` | `ci.yml:18` | PASS |
| `permissions: contents: read` | `ci.yml:9-10`, set for the whole workflow; the job does not override it. CI log shows `Contents: read`, `Metadata: read` | PASS |
| Concurrency group with `cancel-in-progress: true` | `ci.yml:12-14`: group `${{ github.workflow }}-${{ github.ref }}`, `cancel-in-progress: true` | PASS |
| `timeout-minutes: 10` | `ci.yml:19` | PASS |
| `actions/checkout@v4` | `ci.yml:21` | PASS |
| `pnpm/action-setup@v4` with pnpm 9 | `ci.yml:22-24`: `version: 9.15.9`; agrees with `package.json:6` `"packageManager": "pnpm@9.15.9"`. CI log: `+ pnpm 9.15.9`, `Done in 1.3s using pnpm v9.15.9` | PASS |
| `actions/setup-node@v4` with Node 22 and `cache: pnpm` | `ci.yml:25-28`: `node-version: 22`, `cache: pnpm`. CI used Node 22.24.0 and saved a `node-cache-Linux-x64-pnpm-…` cache | PASS |
| Frozen install, test, build | `ci.yml:29-31` | PASS |

Action pinning: 009 names major-version tags (`actions/checkout@v4`, `pnpm/action-setup@v4`, `actions/setup-node@v4`). It does not require pinning to commit SHAs. All three actions use exactly those tags. Because they are floating major tags, the commits behind them can change; the CI log records the commits used in this run.

The release notes (012) explain why the workflow repeats `9.15.9`: the first run failed because `pnpm/action-setup@v4` rejects a `version: 9` that differs from `packageManager`. The duplicate means a future pnpm upgrade has to change both lines. Removing `ci.yml:23-24` would leave `package.json` as the single source, which is what pnpm/action-setup reads when no version is given. Not blocking.

### 2. `package.json` gains a `packageManager` pin for pnpm 9.x only; lockfile unchanged: PASS

- `package.json:6` adds `"packageManager": "pnpm@9.15.9"`. It is the only change to the file. Dependencies and scripts (`dev`, `build`, `test`, `preview`) are unchanged.
- Install step: `ci.yml:29` runs `pnpm install --frozen-lockfile`.
- `pnpm-lock.yaml` is byte-identical between `e100a00` and `a45a03f`: both git blobs are `aef32b6b6fcfb1bbe0fb360ade1298830dd43006`, and `cmp` on the downloaded files reports no difference. It keeps `lockfileVersion: '9.0'`. After my local install it was still `aef32b6`.

### 3. `.nvmrc` contains `22`: PASS

- `.nvmrc` is exactly `22\n` (3 bytes). It matches `ci.yml:27`.
- The workflow uses `node-version: 22` and does not read `.nvmrc`. 009 allows either and only requires `.nvmrc` to exist with `22`. The two values are currently consistent.

### 4. On a PR or push to `main`, the workflow runs, with install, test and build in that order after setup: PASS

- Run [53176761431](https://github.com/BleckWolf25/parkunner/actions/runs/53176761431): workflow `CI`, event `pull_request`, head SHA `a45a03fba347d593d7e6c2166e6ad89eba7f418b`, branch `cursor/gb-003-ci-0614`, status `completed`, conclusion `success`. Started 17:57:01 and finished about 16 s later (UK time, UTC+0).
- Job `build` (164671057806), steps in order, all `success`:
  1. Set up job
  2. `actions/checkout@v4`
  3. `pnpm/action-setup@v4`
  4. `actions/setup-node@v4`
  5. `pnpm install --frozen-lockfile`
  6. `pnpm test` (14 tests passed)
  7. `pnpm build` (22 modules transformed)
  12–15. Post steps and complete job
- The previous commit `88f522c` on the same PR had a failed run (53176663008), consistent with 012's account of the pnpm version mismatch.
- The combined commit status is `pending` only because the repo publishes no legacy statuses (0 entries); the check runs are the relevant result. A separate `Sourcery review` check was `skipped` because the repo is private.
- The push-to-`main` trigger has not run yet, because the PR is not merged.

### 5. No files outside the three allowed paths are modified: PASS

- See Scope.

## Layer boundaries

- One job, `build`, and no matrix. No secrets, deploy, lint or extra permissions. It uses `pull_request`, not `pull_request_target`.
- Actions: `actions/checkout` and `actions/setup-node` (GitHub) and `pnpm/action-setup` (pnpm). All three are the ones named in 009.
- No app source or data changed.

## VOICE §6 file headers

- VOICE §6 line 160 requires headers on script-type files (`.ts`, `.js`, `.mjs`, `.cjs`, tests, specs, JS/TS configs). YAML, JSON and `.nvmrc` are not in that list, and JSON is explicitly omitted.
- Line 187 adds: "Adapt this documentation pattern to each file, including configurations, even if it's not a web-tech file". Under that line, `ci.yml` could carry a `#` header. It has none. This is a minor documentation nit, not a GB-003 acceptance failure.
- `ci.yml` uses 2-space indentation, LF endings and a single trailing newline, with no line over 100 characters.
- Commits: `a45a03f` is `fix(ci): align action-setup pnpm version with packageManager`. The first commit, `88f522c`, is `GB-003: add CI workflow with Node 22 and pnpm 9`, which is not a Conventional Commit. Minor.

## Anti-slop

- `ci.yml` is 31 lines with no comments, banners or redundant steps. Nothing beyond the spec.

## Release handoff claims vs observed

- 3 changed files; `package.json` only adds the pin; `.nvmrc` is `22`; lockfile unchanged: confirmed.
- Local install, test (14 tests) and build (22 modules) on Node v22.24.0 and pnpm 9.15.9: confirmed with the same versions. The release note's lockfile hash `f72fc249f280868a862cc3a71d68c65f` is the file's MD5 and matches.
- CI green: confirmed for `a45a03f`.
- First CI run failed on the pnpm version mismatch: confirmed that the previous commit's run failed.
- 012 status line says "Producer merges after PASS": consistent with the current studio chain of command (Producer merges game-repo PRs after an Auditor PASS). The older routing line in 009 ("Joao merges") predates that change.

## Ranked follow-ups (non-blocking)

1. Optional, Joao: after merge, consider making the `build` check required on `main`, as 012 suggests. This is a repo setting.
2. Optional: read the pnpm version only from `package.json` by dropping `ci.yml:23-24`, or keep both lines in sync on upgrades. Likewise, `node-version-file: .nvmrc` would make `.nvmrc` the single source for Node 22.
3. Optional, later: the CI log warns that all three v4 actions target the deprecated Node.js 20 and were forced to run on Node.js 24. Upgrading the action versions would need an Architect change to the tags in 009.
