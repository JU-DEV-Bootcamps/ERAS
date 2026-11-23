# Design

## Context

v3 (`ERAS-FE-React`, branch `feature/0008/home`) is a shell: `src/app/pages/HomePage.tsx` is a placeholder with the logout button, `src/app/routing/routes.tsx` opens `'/'` with `roles: []`, `AppProviders` mounts i18n and a `QueryClient`, and `src/core/http/http.ts` (`createHttpClient`) adds the bearer token and logs in again on 401. No feature folder, no UI library and no screen calls the backend yet. Home is the first module, so it also lands the pieces that ADR-0014, ADR-0015 and ADR-0016 (Accepted) leave to "the first change that needs them". Motivation and scope: `proposal.md`.

The v2 reference (read only) is `ERAS-FE/src/app/modules/home-v2/` (`home.component.*`, `summary-details/`, `recent-alerts/`), `shared/components/cards/service-card-readable/` and the constants `core/constants/StatusEvaluation.ts` and `core/constants/alertRiskLevel.ts`.

The backend endpoints Home reads (none change):

| Endpoint | Policy | Response |
|---|---|---|
| `GET api/v1/dashboard/kpis` | `AnyErasRole` | `GetQueryResponse<DashboardKpiDto>`: `{ success, message, body: { totalStudents, totalPollsAnswered, totalEvaluations } }`, each `{ value, percentageChange }` |
| `GET api/v1/evaluations/alerts?PageSize=5&Page=0` (`EvaluationDetailsController`, whose `[Route]` is `api/v1/evaluations`) | `AnyErasRole` | `PagedResult<GetStudentsRecentAlertsResponse>`: `{ count, items: [{ studentId, studentName, riskLevel: 'Low' \| 'Medium' \| 'High', category, date: string \| null, status }] }` |
| `GET api/v1/configurations/{userId}` | `AdminOrOfficer` | `Configurations[]` entities: `{ id, userId, configurationName, serviceProviderId, audit: { createdBy, … }, … }` |
| `GET api/v1/service-providers` | `AdminOrOfficer` | `ServiceProviders[]` entities: `{ id, serviceProviderName, … }` |
| `GET api/v1/cosmic-latte/health?ConfigurationId=<id>` | `AdminOrOfficer` | `CosmicLatteStatus`: `{ status: boolean, dateTime }`; 500 `{ message }` when the check throws |

`userId` is the Keycloak subject (`sub`) of the signed-in user, the same id v2 takes from the Keycloak profile.

## Goals / Non-Goals

**Goals:**
- Build Home in `src/features/home/` for AC-1..AC-17, with the client, error type, provider, theme and lint boundaries of ADR-0014, ADR-0015 and ADR-0016.

**Non-Goals:**
- No shell (header, menu): the existing logout button stays on Home as it is today.
- No refresh of the figures while Home is open, no polling.

## Decisions

### D1. Hand-written API functions on the one client, errors as `ApiError`
**Choice:** `createHttpClient` gets a 30 s timeout and normalizes every failure into `ApiError { status, message, validationErrors }` (`src/core/http/api-error.ts`), from both backend shapes (`{ statusCode, message, detailed }` and `BaseResponse { success, message, validationErrors }`); `detailed` is dropped. `src/features/home/types.ts` declares only the fields Home reads (never `encryptedKey` or `baseURL`), and `api.ts` has one typed function per endpoint taking the client and an `AbortSignal`, with query parameters through axios `params` and `userId` through `encodeURIComponent`.
**Alternative:** let each feature read axios errors → every feature would repeat the two backend shapes and risk showing `detailed`.
**ADR:** ADR-0014

### D9. Every Home response is validated with Zod
**Choice:** install `zod` (exact version, at least 7 days old). `src/features/home/schemas.ts` holds one schema per response, each checked against its interface with `satisfies z.ZodType<…>`, so `types.ts` and the schemas cannot drift. Each function of `api.ts` returns `schema.parse(response.data)`. Object schemas strip unknown keys, so `encryptedKey`, `baseURL` and any other field Home does not declare never reach the app's memory. A response that does not match rejects the query, and its section shows its error message (A4).
**Alternative:** validate only "critical" responses and trust Home's types → Home is the first module and sets the pattern for the rest of v3, and AGENTS.md principle 8 asks to validate all input at the boundary.
**ADR:** ADR-0014

### D2. TanStack Query hooks and the client through context
**Choice:** `src/core/http/http-client-context.tsx` exports `HttpClientProvider` and `useHttpClient()`. `main.tsx` creates the client and passes it to `App`, which passes it to `AppProviders`. Home's hooks are `use-dashboard-kpis.ts`, `use-recent-alerts.ts` and `use-connected-services.ts`. The KPI query uses `staleTime: Infinity`, so returning to Home in the session reuses the figures and their load time, as v2's cache does (A3); "Last Updated" is the query's `dataUpdatedAt`. `AppProviders` also accepts an optional `queryClient`, so tests pass one without retries.
**Alternative:** a module-level client imported by the hooks → tests could not swap it, which ADR-0015 rules out.
**ADR:** ADR-0015

### D3. Boundaries lint
**Choice:** add `eslint-plugin-boundaries` (exact version, published at least 7 days ago, ADR-0017) with the elements `app`, `session` (`src/app/session.tsx`), `core`, `features` and `shared`. `features` may import `shared`, `core` and `session`; a feature never imports another feature; `core` imports neither `app` nor `features`; `app` may import everything. The existing `no-restricted-imports` rule for `src/core` stays (no refactor).
**Alternative:** wait for a second feature → ADR-0015 assigns it to the first change that needs it, and this change creates the first feature folder.
**ADR:** ADR-0015

### D4. MUI, one theme copied from v2
**Choice:** install `@mui/material`, `@emotion/react`, `@emotion/styled` and `@mui/icons-material` (exact versions, at least 7 days old). `src/app/theme.ts` copies the colors, typography, sizes and breakpoints of `ERAS-FE/src/styles/utils/_theme-*.scss`, with breakpoints `xs: 0`, `sm: 768`, `md: 1024`. The risk and status label colors of v2's `StatusEvaluation.ts` and `alertRiskLevel.ts` become typed entries of the theme palette (module augmentation), so no component writes a color. `AppProviders` mounts `ThemeProvider` and `CssBaseline`.
**Alternative:** keep the label colors as constants in the feature → ADR-0016 forbids colors written by hand in components.
**ADR:** ADR-0016

### D5. Who sees what, decided in the UI
**Choice:** the Home route is open to every signed-in user (`roles: []`), as in v2, so a Guest opens Home too (AC-4, D12). On Home, `canAccess(session.roles, ['officer'], session.roleNames)` (an Administrator passes) decides whether Connected Services is rendered. The section is not rendered for a Professional, so its queries never run (AC-14).
**Alternative:** render the section and hide it on 403 → the request goes out and the backend logs a denial for every Professional.

### D6. Connected services: one health query per configuration, a failure is INACTIVE
**Choice:** `useConnectedServices` reads the configurations (by `session.userId`) and the providers, then runs one health query per configuration with `useQueries` and `retry: false`. A rejected check or `status: false` shows "INACTIVE"; the card's creator is the configuration's `audit.createdBy`, and the provider name is matched by `serviceProviderId`. If the configurations or providers fail, the section shows its error (A4).
**Alternative:** v2's `forkJoin` of all checks → one failed check empties the whole list. v2 also shows the provider's creator; the spec names the configuration's creator.

### D7. Layout by `useMediaQuery`
**Choice:** `HomePage` reads `useMediaQuery(theme.breakpoints.up('sm'))` and renders a CSS grid with `gridTemplateColumns` `1fr` (below 768px) or `repeat(3, 1fr)`; Recent Alerts gets `gridColumn: 'span 2'` on the wide layout, and its table sits in a `TableContainer` with `overflowX: 'auto'`, so a narrow screen scrolls the table, not the page. A 768–1023px screen uses the wide layout (A6).
**Alternative:** responsive `sx` objects → they compile to media queries that jsdom does not evaluate, so AC-16 and AC-17 could not be tested.

### D8. Texts and formats
**Choice:** every text goes under `home.*` in `en.ts`, `es.ts` and `pt-BR.ts`, with v2's English (A2). "Last Updated" is a pure function `formatLastUpdated(loadedAt, now, t, language)`: "Just Now" under 10 s, `{{n}}s ago`, `{{n}}m ago`, else the time of day with `Intl.DateTimeFormat(language, { timeStyle: 'short' })`. Alert dates use `Intl.DateTimeFormat(language, { dateStyle: 'medium' })` (`Nov 20, 2026` in English, A5). Status labels map `InProgress` to "In Progress", the other known values to themselves, and anything else to "New". Each section shows one generic translated error message, never the backend's message.
**Alternative:** show the backend's message → it is English only and can carry internals.

### D10. Home at /home, the root address redirects there
**Choice:** `appRoutes` in `src/app/routing/routes.tsx` gets Home at `path: '/home'`, open to every signed-in user (D5), and `path: '/'` renders `<Navigate to="/home" replace />`. `replace` keeps `/` out of the history, so Back does not return to it. Unknown addresses keep the existing "not found" route. `renderWithProviders` returns its memory router, so a test can read the current address (AC-18).
**Alternative:** keep Home at `/` → v2 lives at `/home` (`ERAS-FE/src/app/app.routes.ts`), so links and bookmarks would differ between the clients.

### D11. Home looks like v2 (manual validation, round 1)
**Choice:** the seven visual points of the round 1 log in `proposal.md`, with MUI and the theme only (ADR-0016):
- Figure icons from `@mui/icons-material` (`Groups`, `BarChart`, `AssignmentTurnedIn`), the same Material icons v2 draws as images, in soft tones that the theme defines next to the label colors.
- `KpiCard`: an `overline` title in grey capitals, a large bold number with the change beside it, `elevation` instead of a border, and a larger `shape.borderRadius`.
- Recent Alerts inside a `Card` whose header holds the title and a grey `View All` with `underline="none"`; the empty state is an icon and "No data available." centered (v2's text, in the three languages).
- Connected Services spans the whole row (`span="all"`), below Recent Alerts, so the third column next to the alerts stays empty, as in v2. AC-17 still holds: Recent Alerts spans two of the three columns.
- The "Last Updated" chip uses the light turquoise of the theme with dark turquoise text, and the page background is v2's neutral-95 `#f5f8f7`.
- Round 2 (Connected Services card): a `CloudDone` icon, blue on a light blue rounded square, at the top left; the ACTIVE / INACTIVE chip small, with a light background and dark bold capital text from the theme; the configuration name in bold; the details in grey (`text.secondary`); rounder corners; and a card one third of the row wide on a wide screen (the cards sit in a grid of three columns, one column below 768px).
**Alternative:** copy v2's icon images to `public/` → ADR-0016 says icons come from `@mui/icons-material`, and v2's images are Material icons anyway.
**ADR:** ADR-0016

### D12. A Guest sees Home empty, as in v2
**Choice:** `HomePage` computes `isGuest`, true when `canAccess(session.roles, ['administrator', 'officer', 'professional'], session.roleNames)` is false, and passes it to `OverviewSection` and `RecentAlertsSection`. Their queries run for every user, as in v2. When a query fails with an `ApiError` of status 403 and `isGuest` is true, the section shows no content and no error message (AC-4); any other failure, and any 403 to a user with an ERAS role, still shows the section's error (A4, AC-15). Connected Services is not rendered for a Guest (D5). The logout button already on Home lets a Guest sign out (AC-19); `renderWithProviders` takes a `logout` function so the test can watch it.
**Alternative:** do not request the data for a Guest → no refused requests, but the user chose v2's behavior so that a backend that later opens these endpoints to a Guest needs no v3 change. Hiding every 403 → a misconfigured ERAS role would see empty sections without a hint.

## Changes by layer

### Frontend v3 (`ERAS-FE-React/`)

| Layer | Change | Files | ACs |
|---|---|---|---|
| Bootstrap | Home route at `/home`, open to every signed-in user, and `/` redirecting to it (D5, D10); `App` and `AppProviders` take the HTTP client (and an optional `QueryClient`) and mount `HttpClientProvider`, `ThemeProvider` and `CssBaseline`; `main.tsx` creates the client; the session gets `userId`; the placeholder `src/app/pages/HomePage.tsx` is removed | `src/app/routing/routes.tsx`, `src/app/App.tsx`, `src/app/AppProviders.tsx`, `src/app/session.tsx`, `src/main.tsx`, `src/app/theme.ts` (new) | AC-1..4, AC-18 |
| Core | Timeout and `ApiError`; `HttpClientProvider`/`useHttpClient`; `auth.userId()` from `tokenParsed.sub`; the `home.*` texts | `src/core/http/http.ts`, `src/core/http/api-error.ts` (new), `src/core/http/http-client-context.tsx` (new), `src/core/auth/auth.ts`, `src/core/i18n/{en,es,pt-BR}.ts` | AC-5..15 |
| Feature | Types, Zod schemas (D9), API functions, query hooks, `HomePage`, `OverviewSection`, `KpiCard`, `RecentAlertsSection`, `ConnectedServicesSection`, `ServiceCard`, `formatLastUpdated`, `statusLabel` | `src/features/home/` (new folder) | AC-1..17 |
| Tests | `renderWithProviders` (providers, memory router, session, `QueryClient` without retries) and `setViewportWidth` (a `matchMedia` stub for `min-width`/`max-width` queries) | `src/test/render.tsx` (new), `src/test/media.ts` (new) | AC-1..17 |
| Tooling | `eslint-plugin-boundaries` rules; MUI and Zod dependencies | `eslint.config.js`, `package.json`, `package-lock.json` | — |
| Docs | §4.2 (the layers are final, ADR-0015), §7.1 step 2 (hand-written `types.ts`/`api.ts`, ADR-0014) and step 8 (MUI and the theme, ADR-0016); the "stop and ask" list of the feature skill and row 11 of the review skill no longer cite pending ADRs | `AGENTS.md`, `.claude/skills/eras-fe-react-feature/SKILL.md`, `.claude/skills/eras-fe-react-review/SKILL.md` | — |

## API contract

No API change. v3 reads the five existing endpoints listed in Context; the types in `src/features/home/types.ts` mirror only the fields Home uses.

## Data and migration

No schema change.

## Test strategy

Every test renders through `renderWithProviders` and answers HTTP with MSW (`setupServer`, `onUnhandledRequest: 'error'`), never by mocking axios. Role names come from the same `roleNames` as `routing.test.tsx`.

| AC | Side | Layer / project | Planned test (file › name) |
|---|---|---|---|
| AC-1 | FE-React | `src/features/home/HomePage.test.tsx` | `[0008-port-home-to-v3/AC-1] shows Overview, Recent Alerts and Connected Services to an Administrator` |
| AC-2 | FE-React | `src/features/home/HomePage.test.tsx` | `[0008-port-home-to-v3/AC-2] shows Overview, Recent Alerts and Connected Services to an Officer` |
| AC-3 | FE-React | `src/features/home/HomePage.test.tsx` | `[0008-port-home-to-v3/AC-3] shows Overview and Recent Alerts to a Professional` |
| AC-4 | FE-React | `src/features/home/HomePage.test.tsx` | `[0008-port-home-to-v3/AC-4] shows a Guest Overview and Recent Alerts empty, without an error` |
| AC-5 | FE-React | `src/features/home/OverviewSection.test.tsx` | `[0008-port-home-to-v3/AC-5] shows the three key figures with their change and an up arrow` |
| AC-6 | FE-React | `src/features/home/OverviewSection.test.tsx` | `[0008-port-home-to-v3/AC-6] shows a negative change without its sign and a down arrow` |
| AC-7 | FE-React | `src/features/home/OverviewSection.test.tsx` | `[0008-port-home-to-v3/AC-7] explains Number of Students when its title is focused` |
| AC-8 | FE-React | `src/features/home/OverviewSection.test.tsx` | `[0008-port-home-to-v3/AC-8] shows Last Updated: Just Now for figures loaded 3 seconds ago` |
| AC-9 | FE-React | `src/features/home/RecentAlertsSection.test.tsx` | `[0008-port-home-to-v3/AC-9] lists the five most recent alerts with their columns` |
| AC-10 | FE-React | `src/features/home/RecentAlertsSection.test.tsx` | `[0008-port-home-to-v3/AC-10] shows In Progress and New as readable statuses` |
| AC-11 | FE-React | `src/features/home/RecentAlertsSection.test.tsx` | `[0008-port-home-to-v3/AC-11] shows a message when there are no recent alerts` |
| AC-12 | FE-React | `src/features/home/RecentAlertsSection.test.tsx` | `[0008-port-home-to-v3/AC-12] links View All to /recent-alerts` |
| AC-13 | FE-React | `src/features/home/ConnectedServicesSection.test.tsx` | `[0008-port-home-to-v3/AC-13] shows an active and an inactive service of the Officer` |
| AC-14 | FE-React | `src/features/home/HomePage.test.tsx` | `[0008-port-home-to-v3/AC-14] leaves out Connected Services for a Professional and does not request it` |
| AC-15 | FE-React | `src/features/home/HomePage.test.tsx` | `[0008-port-home-to-v3/AC-15] shows the Overview error and still lists the alerts` |
| AC-16 | FE-React | `src/features/home/HomePage.test.tsx` | `[0008-port-home-to-v3/AC-16] lays Home out in one column on a 375px screen` |
| AC-17 | FE-React | `src/features/home/HomePage.test.tsx` | `[0008-port-home-to-v3/AC-17] lays Home out in three columns on a 1280px screen` |
| AC-18 | FE-React | `src/features/home/HomePage.test.tsx` | `[0008-port-home-to-v3/AC-18] sends the root address to /home and shows Home` |
| AC-19 | FE-React | `src/features/home/HomePage.test.tsx` | `[0008-port-home-to-v3/AC-19] lets a Guest log out from Home` |

Untagged tests: `src/features/home/api.test.ts` (a malformed KPI response rejects; `encryptedKey` and `baseURL` are not in the parsed configurations), `api-error.test.ts` (both backend shapes, `detailed` dropped, timeout), `http.test.ts` (timeout set), `formatLastUpdated` (each threshold), `auth.test.ts` (`userId`), `i18n.test.ts` (same keys in the three languages, existing). AC-16's "no horizontal scroll" is proven in jsdom by the one-column grid and the scrolling table container; `/sdd-validate-impl` checks it by hand at 375px. Coverage gate: at least 15% of lines (AGENTS.md §8.7).

## Risks / Trade-offs

- [A Guest makes two requests the backend refuses with 403, as in v2] → accepted by the user (D12); the backend logs the denials, and v3 shows nothing for them.

- [A strict schema rejects a response the backend legitimately changes, for example a new risk level] → the section shows its error instead of wrong data, and the schema is updated in a change; `riskLevel` and `status` are plain strings in the schemas (unknown values fall back to their default label and color), so only a missing or mistyped field rejects.
- [The newest MUI, Zod or boundaries release is younger than 7 days] → install the newest version that is at least 7 days old (`npm view <pkg> time`) and record it in the task.
- [MUI and Emotion add weight to the bundle] → `npm run build` stays a gate; import components by name (tree-shaken).
- [Tests depend on the `matchMedia` stub] → it handles only `min-width`/`max-width` in px, which is what `theme.breakpoints.up()` produces; an unknown query throws, so it cannot pass silently.
- [Removing the placeholder Home breaks `App.test.tsx`] → the test keeps checking the logout button and answers Home's requests with MSW.
- [Not checking the configurations' owner on the client] → the backend scopes by the `userId` in the path, as v2 does; v3 sends only the signed-in user's own `sub`.

## Follow-ups

- The backend returns `encryptedKey` and `baseURL` of every configuration to the browser (`GET api/v1/configurations/{userId}` returns the entity). That is a BE change for its own owner; v3 does not type or read those fields.
- v2's services card shows the provider's creator instead of the configuration's, and one failed health check empties its whole list (`service-card-readable.component.ts`). Report this to the v2 team.
- A v3 shell (header, menu, language switcher) and the move of the logout button into it.
- `ERAS-FE-React/AGENTS.md` has no §4.3 naming v3's implementation of the cross-cutting contracts (root `AGENTS.md` §4.3). Add it with the shell, or in a docs change.
- The Recent Alerts page that "View All" opens (proposal, Out of scope).
- SDD tooling (parent repository): the skills say a replaced task is struck through as `~~1.2~~ (replaced by 1.5)`, and `verify-gate.sh` and `check-archive.sh` ignore such a line, but `.claude/skills/sdd-plan/scripts/check-plan.sh` (line 81) rejects it as malformed. This change marks 2.3 and 2.4 "(superseded by …)" instead. Align the checker with the skills in a tooling change.
- Out of round 1 of the manual validation, by the developer's decision: load v2's font (Inter; v2 loads it from Google Fonts) and move the logout button into a top bar of a v3 shell.
- Found while implementing: `npm run build` warns that the one JavaScript chunk is larger than 500 kB (794 kB, 251 kB gzip) since MUI arrived. Split by route (lazy screens) when the second module lands.
- Found while implementing: the theme names Roboto, as v2 does, but v3 does not load the font (v2 loads it from Google Fonts in `index.html`); the browser falls back to its sans-serif font. Self-hosting it is a dependency decision for its own change.
- Found in manual validation: the alerts path was planned as `evaluation-details/alerts`, taken from the controller's class name and v2's service name, while its `[Route]` is `api/v1/evaluations`; the MSW mock repeated the mistake, so the tests passed. Fixed in this change. The future `eras-fe-react-api` skill must take every path from the controller's `[Route]` and action attributes, never from a class or service name.
- Found in manual validation: on a 401, `src/core/http/http.ts` (change 0004) calls `auth.login()` again with no guard, so a token the backend always rejects (for example, a Keycloak client without the `api-client` audience mapper) makes v3 redirect in a loop instead of showing an error. Fix it in its own change.
- Found while implementing: "Last Updated" is computed when Home opens and does not tick while Home stays open (v2 recomputes it only on change detection). A live clock is not in the spec.
