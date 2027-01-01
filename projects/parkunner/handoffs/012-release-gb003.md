# 012 — Release handoff: GB-003 (CI)

- **From:** Build & Release Engineer
- **To:** Game Studio Producer → Auditor & Playtester
- **Date:** 2027-01-01
- **Ticket:** GB-003 (spec: `009-architect-gb002b-fixes.md`, section "Ticket GB-003")
- **Status:** PR open, CI green, **not merged** (awaiting audit; Producer merges after PASS)

## Pull request
- **PR:** https://github.com/BleckWolf25/parkunner/pull/4
- **Branch:** `cursor/gb-003-ci-0614`
- **Base:** `main` @ `e100a00`
- **Head SHA:** `a45a03fba347d593d7e6c2166e6ad89eba7f418b`
- **Diff:** +33 / −0 across 3 files

## Changed files (allowed list only)
1. `.github/workflows/ci.yml` (new): triggers on `pull_request` and `push` to `main`. Runs on ubuntu-latest with `permissions: contents: read`, `timeout-minutes: 10` and concurrency with `cancel-in-progress: true`. Steps are `actions/checkout@v4`, `pnpm/action-setup@v4` (pnpm 9.15.9), `actions/setup-node@v4` (Node 22, `cache: pnpm`), `pnpm install --frozen-lockfile`, `pnpm test` and `pnpm build`.
2. `package.json`: only adds `"packageManager": "pnpm@9.15.9"`. No dependency or script changes.
3. `.nvmrc`: `22`.

`pnpm-lock.yaml` is unchanged.

## pnpm pin
The pin is `pnpm@9.15.9`. The lockfile is `lockfileVersion: '9.0'`, which is the pnpm 9 format, and 9.15.9 is the latest pnpm 9 release and reads it without rewriting. The first CI run failed because `pnpm/action-setup@v4` rejects a workflow `version: 9` that doesn't exactly match `packageManager` `pnpm@9.15.9`, so the workflow now pins `version: 9.15.9`. That's still pnpm 9. Where the ticket and the brief differed, the stricter exact `9.x.y` pin was kept.

## Verification
Local (Node v22.24.0, pnpm 9.15.9):

| Command | Result |
|---|---|
| `pnpm install --frozen-lockfile` | pass, lockfile hash unchanged (`f72fc249f280868a862cc3a71d68c65f`) |
| `pnpm test` | pass: 3 files, 14 tests passed |
| `pnpm build` (`tsc && vite build`) | pass: 22 modules |

CI: green. https://github.com/BleckWolf25/parkunner/actions/runs/53176761431 (install, test with 14 passed, build)

## Release notes
There are no gameplay changes. parkunner now runs a CI gate (frozen install, tests, type-check plus build) on every PR and every push to main. It's recommended that Joao enables branch protection on `main` requiring this check after merge. That's a repo setting, not a file.

## Not in scope / not done
- No merge, no publish and no playtest build. The playtest build comes after the audit, per the Producer.
- No real-device test, since this change has no runtime code.
