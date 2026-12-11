# ADR summary

The rules in force, one entry per **Accepted** ADR, grouped by Area (first Area of the ADR). Read this first when
you are new to ERAS or when you review a change; open the ADR for the reasons and the alternatives. The index with
every status is in [README.md](README.md). `/sdd-adr` keeps this file in sync and `check-adr.sh` checks it.

## backend

### [ADR-0004](0004-read-user-manuals-from-repository-files.md): Read user manuals from files managed in the repository
Rule: keep manuals as files in `manuals/` at the root of the parent repository, declared in `manifest.json`; the backend only reads them (folder from `UserManuals:Path`) through its own read-only endpoints, never as attachments or static frontend files. Changes go through a reviewed PR and the pipeline validates the folder; the same approach applies to other read-only, developer-maintained reference files.

### [ADR-0018](0018-return-api-errors-as-problem-details.md): Return every API error as Problem Details
Rule: every API error (400–599) is an `application/problem+json` body (RFC 9457) with `title`, `status`, `detail` and `traceId`, plus `code` and `errors` when they apply; one global `IExceptionHandler` maps exceptions and an unknown one gives a generic 500 with no internals. Controllers throw an `Eras.Error` or return `Problem(...)`/`ValidationProblem(...)`, never a string or anonymous object; clients read `detail`.

## frontend

### [ADR-0010](0010-use-jspdf-autotable-for-vector-pdf-tables.md): Use jspdf-autotable to build vector PDF tables in the frontend
Rule: build PDF tables in the frontend from plain columns and rows with `jspdf-autotable` on top of `jspdf` (real text, headers repeated on every page), loaded with a dynamic `import()`; new table exports do not use DOM snapshots.

### [ADR-0012](0012-adopt-react-as-the-second-web-client-and-its-stack.md): Adopt React as the second web client and its stack
Rule: ERAS v3 is a permanent second web client in `ERAS-FE-React` (side `FE-React`), built with React 19, TypeScript strict and Vite, React Router, TanStack Query, React Hook Form + Zod, react-i18next (en, es, pt-BR; English first), keycloak-js and Axios, tested with Vitest, React Testing Library and MSW; a library is installed by the first change that uses it, and the lint, typecheck, test (≥ 15%) and build gates block every pull request.

### [ADR-0014](0014-call-the-backend-from-the-react-client-through-hand-written-axios-services.md): Call the backend from the React client through hand-written axios services, without code generators
Rule: v3 calls the backend only through reviewed source code on the one client of `src/core/http/` (no Orval or other generator); failures become `ApiError` and the backend's `detailed` stack trace is never kept, shown or logged; each feature owns its DTO `interface`s in `types.ts` and typed calls in `api.ts`, validates critical responses with Zod and tests them with MSW.

### [ADR-0015](0015-keep-server-state-in-tanstack-query-and-fix-the-layers-of-the-react-client.md): Keep server state in TanStack Query and fix the layers of the React client
Rule: server data lives only in TanStack Query hooks of each feature (no global store, no copies in `useState`); the HTTP client reaches screens through `HttpClientProvider` / `useHttpClient()`; the layers `app`, `core`, `features/<feature>`, `shared` are final, a feature never imports another, and a boundaries lint plugin enforces it.

### [ADR-0016](0016-use-mui-with-one-theme-as-the-ui-library-of-the-react-client.md): Use MUI with one theme as the UI library of the React client
Rule: v3 uses only MUI, styled through one theme in `src/app/theme.ts` that copies v2's tokens and breakpoints (768px, 1024px) and is the single source of colors, typography, spacing and breakpoints; adjustments use `sx` or `styled()`, icons come from `@mui/icons-material`, and no other styling system (Tailwind, CSS modules, Sass) or component kit is added.

### [ADR-0017](0017-guard-the-react-client-dependencies-against-supply-chain-attacks.md): Guard the React client's dependencies against supply-chain attacks
Rule: v3 keeps exact versions and a committed lockfile, adopts a version only after 7 days (reviewed security fixes earlier), installs in CI with `npm ci --ignore-scripts`, gates pull requests on `npm audit --audit-level=high` and pins GitHub Actions by SHA; Dependabot runs weekly with a 7-day cooldown, grouped minor/patch, separate majors and at most 5 open PRs, and nothing merges without review.

## auth

### [ADR-0005](0005-limit-professional-access-to-students-of-assigned-assessments.md): Limit a professional's access to students of their assigned assessments
Rule: a professional only reaches students of assessments whose `AssignedProfessionals` holds their Keycloak sub; Administrator and Officer are not limited and Guest is denied. One Application-layer resolver enforces it (a violation is a `BussinessException` 403), and `StudentsController` declares a policy on every action, checked by a reflection test.

### [ADR-0009](0009-limit-professional-profile-to-professionals.md): Limit the professional profile endpoints to the ERAS Professional role
Rule: the endpoints `GET` and `PUT api/v1/users/me/professional-profile` declare the policy `ProfessionalOnly`, which requires only the `ERAS Professional` role; Administrator, Officer and Guest get 403. This is an exception to "Administrator passes every check" (AGENTS.md §4.3) and applies only to endpoints that declare `ProfessionalOnly`.

### [ADR-0013](0013-authenticate-the-react-client-with-its-own-keycloak-public-client.md): Authenticate the React client with its own Keycloak public client, PKCE and in-memory tokens
Rule: v3 logs in through its own public Keycloak client in each environment (authorization code + PKCE S256, redirect, no check-sso iframe), keeps tokens only in memory, refreshes them before expiry and reads roles from the same roles resource as v2; the client has exact web origins and v2's audience mapper, so the backend accepts its tokens unchanged.

## data

### [ADR-0002](0002-store-short-id-lists-in-array-columns.md): Store short lists of identifiers in PostgreSQL array columns
Rule: store a short list of ids that has no attributes of its own in an array column of the owning row (`text[]` or `integer[]`, filtered with `.Contains`). Use a join table only when the relation carries its own data, needs referential integrity or is queried from the other side at scale.

### [ADR-0003](0003-match-text-search-ignoring-accents-in-the-application.md): Match text searches ignoring case and accents in the application, not in SQL
Rule: compare names in the application with `SearchTextNormalizer` (trim, remove accents, lowercase) on both sides; a blank search keeps the plain SQL paging. Any new accent-insensitive text search uses the same helper.

### [ADR-0006](0006-show-the-imported-identifier-as-the-student-sis-id.md): Show the imported identifier as the student's SIS ID
Rule: a student's SIS ID is `Student.Uuid` when the student is imported and `StudentProfile.SisId` when registered by hand, otherwise there is none; the identifier ERAS generates is never returned as a SIS ID. The rule lives in the mapper that builds the profile response, and no new identifier column is added.

## process

### [ADR-0007](0007-split-agent-rules-per-sub-project.md): Split agent rules per sub-project, one rule one home
Rule: backend and frontend rules live only in `ERAS-BE/AGENTS.md` and `ERAS-FE/AGENTS.md`; the root `AGENTS.md` keeps every heading as a pointer, the submodule files keep the same section numbers and never link to the parent by relative path.

### [ADR-0008](0008-review-and-sign-adrs-before-accepting.md): Review and sign an ADR before it is accepted
Rule: an ADR is reviewed like a PR with the checklist in `README.md`; anyone with write access reviews and signs, one sign-off is enough, and the result is recorded in `Reviewed by` and `Signed by`. Only a human accepts; skills never fill those fields.

### [ADR-0011](0011-declare-the-sdd-sides-in-one-registry.md): Declare the SDD sides in one registry
Rule: declare every side (the backend and each web client) once in `openspec/sides.conf`; scripts, skills and rules read it and never name a client by hand, and a `**Side:**` value names whole registered sides joined with ` + `. Adding or removing a client is one `[section]` there plus that client's own `AGENTS.md` (ADR-0007).
