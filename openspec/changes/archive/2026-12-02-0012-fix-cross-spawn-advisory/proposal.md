# Proposal

**Status:** Approved

## Why

On 2026-12-01 GitHub published the critical advisory [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m) against `cross-spawn` `>= 7.0.0, < 7.1.0` (command injection on Windows when spawning batch files). `ERAS-FE-React` resolves `cross-spawn@7.0.6`, a development-only transitive dependency of `eslint@9.39.5` that has been in the lockfile since change `0004`. Since that day the `npm audit --audit-level=high` gate of ADR-0017 fails in the `gates` workflow of every pull request of `ERAS-FE-React`, including ERAS-FE-React#9 (change `0010-add-v3-shell`) and the Dependabot pull requests, so nothing can merge into `develop`. No code of ours introduced it; the advisory is new. Issue: none (placeholder `0012`).

## What Changes

- **`ERAS-FE-React/package-lock.json` only:** `cross-spawn` moves from `7.0.6` to the newest `7.x` patch release that fixes the advisory (`7.1.2` today; `7.1.0` is the first patched one), with `npm update cross-spawn`. `eslint` already asks for `^7.0.6`, so the range allows it and `package.json` does not change (no `overrides` entry, which would outlive the problem).
- **ADR-0017 exception, recorded here:** the fixed versions were published on 2026-11-28 and 2026-11-29, less than the 7 days ADR-0017 requires. ADR-0017 allows a fix for a known vulnerability earlier, **after a reviewer reads its release notes and diff**. The pull request of `ERAS-FE-React` links the release notes and the diff `7.0.6...<new version>`, and its reviewer confirms they read them.
- No other package in the lockfile changes; if `npm update` moves anything else, that part is undone.

**Out of scope:**
- The Dependabot pull requests (#1 to #8): reviewed one by one under ADR-0017. Once this change merges, they turn green after Dependabot rebases them.
- Upgrading `eslint` to a major version that no longer depends on `cross-spawn@7`.
- Any change to the CI workflow or to the audit level of ADR-0017.
- Shell (change `0010`): ERAS-FE-React#9 only gets `develop` merged into it after this change merges.

## Capabilities

### New Capabilities

### Modified Capabilities

## Impact

- **Sides / submodules:** `ERAS-FE-React` (`package-lock.json` only) and the parent (this change folder, the submodule pointer). `ERAS-BE` and `ERAS-FE` are not touched.
- **Roles / who can do what:** no change for ERAS users. **API contract:** none. **Data / migration:** none.
- **Runtime:** none. `cross-spawn` is a development dependency (`"dev": true` in the lockfile); it is not in the production bundle.
- **CI:** the `gates` workflow of `ERAS-FE-React` passes `npm audit --audit-level=high` again.
- **Risk (low):** a minor update of a dev-only tool used by ESLint; the gates `lint`, `typecheck`, `test:ci` and `build` prove nothing else broke.
- **Rollback:** revert the commit in `ERAS-FE-React` (the audit gate then fails again).

No behavior of ERAS changes, so this change sets `skip_specs: true` (AGENTS.md section 8.1, tooling).

## Validation log
- 2026-12-01 – Skipped: no BE controller or FE change (`ERAS-FE-React/package-lock.json` only, a development dependency; no screen, route, service or behavior of a web client changed).
- Verified 2026-12-01: no gaps, no drift, gates green
