# Proposal

**Status:** Approved
**Plan:** Approved

## Why

The React client (`ERAS-FE-React`, v3) has unit tests (Vitest + MSW) but nothing that opens the real build in a
browser, logs in by role and reaches a screen. Playwright is already the chosen E2E tool (ADR-0012) but it is
not installed, and there is no agreed strategy for what E2E covers, against which environment, with which data
and login. Each module that is ported to v3 needs that base before it can add its critical-flow tests.
Issue: ERAS#727.

## What Changes

- **ERAS-FE-React tooling:** `@playwright/test` and `@msw/playwright` (exact versions, at least 7 days old,
  ADR-0017), a Chromium install step, an `e2e/` folder outside `src/`, and two npm scripts:
  - `npm run e2e`: **mocked mode** (the default). The production build served by `vite preview` on port 5173,
    the API answered by MSW handlers from the Playwright side and the Keycloak endpoints faked by Playwright.
    No backend and no Keycloak are needed.
  - `npm run e2e:fullstack`: **full-stack mode, on demand only.** The same build against a local backend
    whose database is a dedicated PostgreSQL container (`e2e/docker-compose.e2e.yml`), logging in through the
    local Keycloak with the seed users of the four roles.
- **Login helpers** for Administrator, Student Services Officer, Professional and a user with no ERAS role
  (Guest), and **one smoke test** on Home for each role.
- **The E2E strategy** below, written down here for approval and summarized in `ERAS-FE-React/e2e/README.md`.

**Out of scope:** the E2E flows of each module (each module adds its own with its change); running E2E in CI;
a smoke check against production; test data helpers and the Cosmic Latte stub (added by the first module that
needs data); the Playwright MCP and the Playwright Test Agents; visual comparison, accessibility checks and
Lighthouse; any change to `vite.config.ts`, to the app code under `src/`, to `ERAS-BE`, to `ERAS-FE` or to the
Keycloak realm.

## E2E strategy

### What E2E covers

- **Critical flows per module and role**, in a real browser: routes, login, access by role and the main path
  of each screen. E2E **does not prove ACs**: ACs stay proven by the unit tests of each side (AGENTS.md
  section 5.2). E2E tests carry **no AC tag**, and they live in `e2e/*.spec.ts`, outside the `src/**` folder
  where the `FE-React` side of `openspec/sides.conf` looks for AC tags, so `check-impl.sh` never counts them.
- Full stack is the **main** E2E mode: it is the one that proves the real product (real Keycloak, API and
  database). Mocked mode is the fast complement: it needs nothing running, and it covers cases that are hard
  to produce for real (a 500 error, an empty list, a slow answer).

### The two modes

| | Mocked (`npm run e2e`) | Full stack (`npm run e2e:fullstack`) |
|---|---|---|
| App | Production build (`vite build`), served by `vite preview` on 5173 | Same |
| API | MSW handlers through `@msw/playwright`, reusing `src/features/*/test-handlers.ts` | A real backend started for E2E on port 5080 and pointed at the E2E database container, reached through the preview's `/api` proxy. The developer's own backend and database keep running, untouched |
| Login | Keycloak faked by Playwright (`page.route`): an unsigned token with the roles of the role under test | The real local Keycloak (realm `ERAS`, client `eras-fe-react`) with the seed users |
| When it runs | Locally, whenever a developer wants | Locally, **on demand only**: never from `npm run e2e`, `npm test` or the section 8.7 gates |
| Needs | Nothing | Docker (the E2E database container), the local Keycloak, and the E2E backend instance (below) |

- Neither mode adds code to the app: no MSW Service Worker, no test login and no `VITE_` variable reach `dist/`.
- `reuseExistingServer` is off, so E2E always tests the build, never a running `npm run dev`. If port 5173 is
  busy, the run stops with a clear message.
- The backend address for full stack comes from `E2E_BACKEND_URL` (default `http://localhost:5080`, the E2E
  backend instance), read only by an E2E preview configuration (`e2e/vite.preview.config.ts`) that overrides
  the preview proxy. `vite.config.ts` does not change, and the variable never reaches the bundle (it has no
  `VITE_` prefix).

### Login and its security

- **Full stack:** a Playwright setup project, on which only the full-stack project depends, logs in once per
  role through the real Keycloak form and saves the browser state in `e2e/.auth/<role>.json`. That file holds
  only the Keycloak SSO cookie: the app keeps its tokens in memory (ADR-0013), so each test still goes through
  the login redirect, which Keycloak completes without the form. The files are regenerated on every run.
- **Before logging in**, the setup checks that the app, the backend and Keycloak URLs are `localhost` (and
  stops otherwise, so full stack can never log in against Stage or production), that Keycloak answers its
  `.well-known/openid-configuration`, and that the backend answers an API call without a token with 401.
- **Credentials** come from environment variables, never from code. They can be loaded from a git-ignored
  `e2e/.env.e2e`; only `e2e/.env.e2e.sample` is committed, with the variable names and no values. Locally,
  the values are the seed users of `Keycloak/realm-export.json`.
- **Nothing sensitive leaves the machine:** `e2e/.auth/`, `playwright-report/`, `test-results/` and
  `blob-report/` are git-ignored; traces are kept only on failure in the mocked mode (`retain-on-failure`) and never recorded in
  full stack, where a trace would hold the real tokens and the Keycloak session (a failed full-stack test keeps
  a screenshot); no video; no test
  prints a token, a cookie or a `/token` response.
- **Mocked mode:** the fake token is unsigned and exists only under `e2e/`; the real backend rejects it.

### Test data

Decided now, implemented by the first module that needs data (Home and Account need none for the smoke test:
with an empty database each role reaches Home, and Guest sees Home with empty sections, as in v2).

| | Decision |
|---|---|
| Database | A **dedicated, disposable PostgreSQL 15 container** (`e2e/docker-compose.e2e.yml`, bound to `127.0.0.1:5433`), which creates the empty `eras_e2e` database when it starts, with a throwaway local user and password that guard no data. An E2E backend instance on port 5080 points at it through the `POSTGRES_*` environment variables, which the backend reads before `appsettings.json`, and applies the migrations on startup (`Program.cs`), so no backend change. The developer's own backend and database are never touched. This is the same setup CI will use |
| Kind of data | **Synthetic only**, with an `E2E` prefix (for example `E2E Student 001`). Never a copy of production or Stage data: ERAS holds students' personal and risk data. A Cosmic Latte configuration in E2E uses a fake key |
| How it gets in | Through the **API** (the test creates what it needs before acting). Data that only comes from a Cosmic Latte import (polls, answers, evaluation results, alerts) goes through the **real import against a Cosmic Latte stub**, possible because each configuration stores its own `BaseURL`. **No SQL seed**, so nothing depends on the database schema |
| Cleaning | The container and its volume are removed and started again (`down -v`, then `up`) to start from an empty database. Until ERAS#730 is fixed, the database is kept between runs and reset only when a test needs it empty (see Decisions). No test depends on another test or on the order |
| Flags | Feature flags are data (`feature_flag` table): the E2E database has the migration defaults. A test that depends on a flag sets it in its own setup and never assumes a value; a production smoke check only reads them |
| Where it lives | `ERAS-FE-React/e2e/` (`data/`, `stubs/`), owned by the v3 team. The BE team gets no extra work |

### Tags

Tags use Playwright's `tag` option, never the title (titles starting with `[` are reserved for AC keys in unit
tests):

| Tag | Rule |
|---|---|
| `@<feature-folder>` | **Exactly one** per test: the name of the folder in `src/features/` (`@home`, `@account-information`). Later, CI maps a changed folder to its tag |
| `@smoke` | Optional: only the critical flows (the app opens, login, Home). Few and fast |
| `@readonly` | Optional: the test creates, edits and deletes nothing. Only these could ever run as a production smoke check |

No tags for the mode (chosen with the configuration) or the role (part of the test). The Home smoke test is
`@smoke @home @readonly`.

## Capabilities

### New Capabilities

### Modified Capabilities

## Impact

- **Sides (openspec/sides.conf):** FE-React only (`ERAS-FE-React`), test tooling. BE and FE: none.
- **Files (ERAS-FE-React):** `package.json` and `package-lock.json` (two dev dependencies and the `e2e`,
  `e2e:fullstack` scripts), `.gitignore`, `e2e/**` (new: the mocked and full-stack Playwright configurations,
  preview configuration, fixtures, login helpers, smoke tests, `docker-compose.e2e.yml`, `tsconfig.json`,
  `.env.e2e.sample`, `README.md`),
  the `typecheck` script extended to `e2e/`, an `e2e/**` block in `eslint.config.js` (Node globals, no React
  rules), and `AGENTS.md` section 3.3 (the two commands). The root `tsconfig.json` does not change.
- **Roles / who can do what:** no change.
- **API contract:** none.
- **Data / migration:** none. The E2E database container uses the existing startup migrations.
- **Production build:** unchanged; task 4.2 proves no MSW or test login code is in `dist/`.
- **Risk:** low. The two technical unknowns are checked first and come back to the reviewer if they fail:
  keycloak-js accepting the fake token in mocked mode (it checks the `nonce`; checked in task 2.1), and the
  backend migrating an empty E2E database (task 3.1).
- **Rollback:** `git revert` of the ERAS-FE-React commit.

No behavior changes, so this change sets `skip_specs: true` (AGENTS.md section 8.1, tooling).

## Decisions

Taken with the developer on 2026-12-14 and 2026-12-15, for the reviewer to confirm:

- **Fake Keycloak at the network level** (`page.route`) rather than a build flag that swaps the login: no test
  code in the app and the tested build is the production one.
- **`@msw/playwright` 0.7.0** to reuse the existing MSW handlers (checked 2026-12-14: published 2026-09-28,
  official `mswjs` organization, MIT, `peerDependencies: msw >=3`, we have `msw` 3.0.7). Fallback: plain
  `page.route` with the same handler functions, behind the same fixture.
- **Full stack on demand**, as the issue says, with a **setup project** instead of `globalSetup`.
- **Port 5173** for the preview, so the `eras-fe-react` client needs no new redirect URI.
- **No ADR:** Playwright is already decided in ADR-0012; this change applies it. The strategy lives here and is
  promoted to an ADR if later modules need it.
- **E2E is not a gate** of `openspec/sides.conf`: the gates prove ACs, E2E does not. Revisited with CI.
- **`e2e/` is linted and type-checked** with its own `tsconfig.json`, and **all E2E files live in `e2e/`**,
  both Playwright configurations included (the scripts pass `-c`), so the root `tsconfig.json` does not change.
  An `e2e/**` block in `eslint.config.js` turns off the React rules there (`react-hooks` mistakes Playwright's
  fixture function `use` for a React hook) and `no-empty-pattern` (a fixture with no dependencies must declare
  `{}`, which Playwright reads), and uses Node globals; every other rule stays as strict as in `src/`.
  (Agreed with the developer on 2026-12-15, while preparing task 1.3.)
- **The E2E database is a dedicated container**, not a second database on the developer's PostgreSQL
  (agreed with the developer on 2026-12-17 after the first try of task 3.1). Two findings decided it: the
  backend does not create a missing database (`AppDbContext.MigrateAsync` runs the view drop scripts before
  EF's `Database.MigrateAsync`, so it fails with `database "eras_e2e" does not exist`), so a shared server would
  need a `createdb` with each developer's own PostgreSQL password; and machines differ (the developer's machine
  runs a PostgreSQL 18 Windows service and the ERAS Docker PostgreSQL 15, both on port 5432). A container
  creates its database on start, needs no personal secret, works the same on every machine, and is what CI
  will run. The E2E backend runs as a second instance on port 5080, so nobody stops their own backend.
- **No backend change for the empty-database crash (ERAS#730):** on a new E2E database the first backend start
  applies every migration and then stops with `42P07`; the second start works. The E2E database is therefore
  prepared once (container up, backend started twice) and **kept between runs**; a full reset (`down -v`) is
  done only when a test needs an empty database, and is followed by the same two starts. The Home smoke test
  only reads, so it does not need an empty database on every run. When ERAS#730 is fixed, the README drops
  the second start and the strategy's "empty on every run" applies as written. (Agreed with the developer on
  2026-12-17.)
- **Firefox** is configured as an optional project and is not run by default.
- **The tests of this change are written by hand.** The Playwright MCP and Test Agents come later (follow-ups).
- **Approval:** the issue asks for the tech lead and QA. With the team's current capacity, one approval is
  enough; the approver and this reason are recorded below.

## Follow-ups

- **E2E in CI:** mocked mode on every pull request with `@smoke` plus the tags of the changed modules (all of
  them when `src/core`, `src/app` or `src/shared` change); a nightly run of the whole mocked suite on
  `develop`, only when `develop` changed since the last green nightly run (it tests what is merged, so it does
  not include open pull requests, and it catches two merged pull requests that break each other); the whole
  suite in full-stack mode as a gate before each deploy; Actions pinned to a commit SHA (ADR-0017).
- **Production smoke:** only `@readonly` tests, after each deploy, with a dedicated test account.
- **Playwright Test Agents** (planner, generator, healer) and the Playwright MCP: a trial on Home with this
  change's fixtures, then an ADR and a change if it works.
- **Configurable backend URL for `npm run dev`**, so developers stop editing the proxy of `vite.config.ts` by
  hand.
- **Cosmic Latte stub and data helpers:** with the first module whose E2E needs poll data.
- **Backend cannot start on an empty database** (found by task 3.1 on 2026-12-17; ERAS#730; ERAS-BE; not needed
  by this change, which works around it, see Decisions):
  migration `20260728183134_UpdateAnswerTextMaxLenght` creates the two SQL views by running the `Views/Ups`
  scripts, and `AppDbContext.MigrateAsync` runs those scripts again right after the migrations with a plain
  `CREATE VIEW`, so the first start on an empty database applies every migration and then crashes with
  `42P07: relation "verasevaluationdetails" already exists`. Existing databases (developers, Stage, production)
  never see it because that migration already ran there; a new environment, a new developer with an empty
  database and every E2E or CI run do. The second start works. Applied migrations are never edited (AGENTS.md
  section 9), so the fix belongs in `MigrateAsync` or in the `Views/Ups` scripts, in its own change.
- **Do not retry 4xx answers** (found by this change's smoke test on 2026-12-17; GitHub issue pending): the app
  uses TanStack Query's default of 3 retries with backoff (`src/app/AppProviders.tsx`), so it retries a 403 that
  will never change and a Guest sees spinners for about 7 seconds before Home's empty sections (10.3 s against
  about 3 s for the other roles). The unit tests turn retries off (`src/test/render.tsx`), so they cannot see it.
  It changes observable behavior, so it needs its own change with a spec: retry network and 5xx errors only, and
  one query-client factory shared by the app and the tests. Until then `e2e/home.spec.ts` waits longer for the
  Guest and marks the check "stops loading within the default wait" with `test.fail`, which turns red by itself
  ("expected to fail, but passed") once the fix lands.

## Approval

- Approved by: richardecos-dev, 2026-12-15 (strategy and tasks)
- Note: one approval instead of the tech lead and QA named in the issue, because of the team's current capacity.

## Validation log

### 2026-12-18 – Round 1

How to run: `ERAS-FE-React/e2e/README.md` (mocked mode needs nothing; full stack needs the local Keycloak, the E2E
database container and the E2E backend on 5080).

| Ref | Scenario (steps) | Expected result | Result (✅/❌/n.a.) | Notes |
|---|---|---|---|---|
| QA-1 | `npm run e2e` | The signed-in roles reach Home with the sections of their role; Guest sees Home with empty sections and no error | ✅ | 5 passed in Chromium and in Firefox; the Guest `test.fail` reports the known 403 retry delay |
| QA-2 | `npm run e2e:fullstack` against the local stack | The stack checks pass and each seed role logs in through the real Keycloak and reaches Home | ✅ | Run by the developer on their machine; 10 passed (setup 5, Home 5) |

- Approved by richardecos-dev, 2026-12-21: ran `npm run e2e` and `npm run e2e:fullstack` locally.
- Verified 2026-12-21: no gaps, no drift, gates green (`openspec validate --strict`, `check-impl.sh --final`, `check-adr.sh --change`, `run-gates.sh` FE-React lint, test, typecheck and build on the merged `de3a3dd`).
