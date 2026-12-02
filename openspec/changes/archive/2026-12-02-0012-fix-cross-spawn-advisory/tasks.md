# Tasks

The parent work is on the branch `chore/0012/fixcrossspawnadvisory` from `develop`. The `ERAS-FE-React` work is on a branch with the same name, from its `develop`.

## 1. Preconditions (ERAS-FE-React)

- [x] 1.1 Switch `ERAS-FE-React` to `develop`, pull, and create `chore/0012/fixcrossspawnadvisory`. The user's uncommitted `vite.config.ts` may stay; it is never committed
- [x] 1.2 Run `npm audit --audit-level=high` and verify it fails only on `cross-spawn` (GHSA-ghv9-86vm-4v8m)

## 2. Fix (ERAS-FE-React)

- [x] 2.1 Run `npm update cross-spawn`, and verify with `npm ls cross-spawn` that it resolves a version `>= 7.1.0`, and with `git diff --stat` that only `package-lock.json` changed and only the `cross-spawn` entry moved (any other moved entry is restored)
- [x] 2.2 Run `npm ci` and `npm audit --audit-level=high`, and verify the audit reports no high or critical advisory
- [x] 2.3 Write the release notes link and the diff link (`https://github.com/moxystudio/node-cross-spawn/compare/v7.0.6...v<new version>`) for the reviewer, as ADR-0017 asks, in the hand-off report

## 3. Verification

- [x] 3.1 Run the gates of the `FE-React` side of `openspec/sides.conf` (AGENTS.md section 8.7) with `bash .claude/skills/sdd-verify/scripts/run-gates.sh 0012-fix-cross-spawn-advisory --side FE-React`, and verify `lint`, `test:ci`, `typecheck` and `build` pass
- [x] 3.2 Run `git -C ERAS-FE-React status --short` and verify only `package-lock.json` is changed, apart from the user's local `vite.config.ts`
- [x] 3.3 Run `openspec validate "0012-fix-cross-spawn-advisory" --strict` and verify it passes
