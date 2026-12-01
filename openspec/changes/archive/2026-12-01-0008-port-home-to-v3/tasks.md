# Tasks

## 1. Frontend v3 foundation (FE-React)

- [x] 1.1 Install `@mui/material`, `@emotion/react`, `@emotion/styled`, `@mui/icons-material`, `zod` and `eslint-plugin-boundaries` in `ERAS-FE-React/` with exact versions published at least 7 days ago (check with `npm view <pkg> time`, ADR-0017), and verify `npm ci` and `npm audit --audit-level=high` pass
- [x] 1.2 Write the untagged tests for `ApiError` in `ERAS-FE-React/src/core/http/api-error.test.ts` (both backend error shapes, `detailed` never kept, timeout) and for the timeout in `http.test.ts`, and verify they fail
- [x] 1.3 Implement `src/core/http/api-error.ts`, the 30 s timeout and the error normalization in `src/core/http/http.ts` (D1), and verify the tests from 1.2 pass
- [x] 1.4 Add `HttpClientProvider` and `useHttpClient()` in `src/core/http/http-client-context.tsx`; make `main.tsx` create the client and pass it through `App` to `AppProviders`, with an optional `queryClient` prop (D2); add `auth.userId()` from `tokenParsed.sub` with its untagged test in `auth.test.ts` and `userId` in `Session`; and verify `npm run typecheck` and `npm test -- run src/core src/app` pass
- [x] 1.5 Write `src/app/theme.ts` from `ERAS-FE/src/styles/utils/_theme-*.scss` with breakpoints 0/768/1024 and the typed risk and status label colors (D4); mount `ThemeProvider` and `CssBaseline` in `AppProviders`; and verify `npm run typecheck` and `npm run build` pass
- [x] 1.6 Add the boundaries rules to `eslint.config.js` (D3) and verify `npm run lint` passes, then fails on a throw-away import from `src/features/home` into `src/core` (removed afterwards)
- [x] 1.7 Add the test helpers `src/test/render.tsx` (`renderWithProviders`: i18n, theme, `QueryClient` without retries, HTTP client, session, memory router with `appRoutes`) and `src/test/media.ts` (`setViewportWidth`, a `matchMedia` stub that throws on an unknown query), and verify `npm run typecheck` passes
- [x] 1.8 Update `ERAS-FE-React/AGENTS.md` §4.2 (layers final, ADR-0015), §7.1 step 2 (hand-written `types.ts`/`api.ts`, ADR-0014) and step 8 (MUI and the theme, ADR-0016), the "stop and ask" list of `.claude/skills/eras-fe-react-feature/SKILL.md` and row 11 of `.claude/skills/eras-fe-react-review/SKILL.md`, and verify `npx prettier --check AGENTS.md .claude/skills` passes

## 2. Home (FE-React)

- [x] 2.1 Write the tests `[0008-port-home-to-v3/AC-1]`, `[0008-port-home-to-v3/AC-2]` and `[0008-port-home-to-v3/AC-3]` for (AC-1), (AC-2) and (AC-3) in `ERAS-FE-React/src/features/home/HomePage.test.tsx`, one `it()` each, and verify they fail
- [x] 2.2 Implement `src/features/home/types.ts`, `schemas.ts` (D9), `api.ts`, `use-dashboard-kpis.ts`, `use-recent-alerts.ts` and `HomePage.tsx` with the three section titles and the logout button; point the `'/'` route at it and delete `src/app/pages/HomePage.tsx`; update `src/app/App.test.tsx` to the new Home; and verify the tests from 2.1 pass for (AC-1), (AC-2) and (AC-3)
- [x] 2.3 Write the test `[0008-port-home-to-v3/AC-4]` for (AC-4) in `src/features/home/HomePage.test.tsx` (access denied heading, no section, no request) and verify it fails (superseded by 2.33 after the spec reopened AC-4)
- [x] 2.4 Set `roles: ['administrator', 'officer', 'professional']` on the Home route in `src/app/routing/routes.tsx` for (AC-4) and verify the test from 2.3 passes (superseded by 2.35 after the spec reopened AC-4)
- [x] 2.5 Write the tests `[0008-port-home-to-v3/AC-5]` and `[0008-port-home-to-v3/AC-6]` for (AC-5) and (AC-6) in `src/features/home/OverviewSection.test.tsx` and verify they fail
- [x] 2.6 Implement `OverviewSection.tsx` and `KpiCard.tsx` (value, `Math.abs` of the change with `%`, an up arrow for zero or more, a down arrow below zero) and the `home.*` texts in the three languages for (AC-5) and (AC-6), and verify the tests from 2.5 pass
- [x] 2.7 Write the test `[0008-port-home-to-v3/AC-7]` for (AC-7) in `src/features/home/OverviewSection.test.tsx` and verify it fails
- [x] 2.8 Add the MUI `Tooltip` with v2's three tooltip texts on each focusable figure title for (AC-7) and verify the test from 2.7 passes
- [x] 2.9 Write the test `[0008-port-home-to-v3/AC-8]` for (AC-8) in `src/features/home/OverviewSection.test.tsx`, plus untagged tests of `formatLastUpdated` for each threshold, and verify they fail
- [x] 2.10 Implement `src/features/home/format-last-updated.ts` and the "Last Updated" chip from the KPI query's `dataUpdatedAt` (D2, D8) for (AC-8) and verify the tests from 2.9 pass
- [x] 2.11 Write the tests `[0008-port-home-to-v3/AC-9]` and `[0008-port-home-to-v3/AC-10]` for (AC-9) and (AC-10) in `src/features/home/RecentAlertsSection.test.tsx` and verify they fail
- [x] 2.12 Implement `RecentAlertsSection.tsx` (MUI table in a scrolling `TableContainer`, risk and status chips with theme colors, medium date in the user's language) and `status-label.ts` for (AC-9) and (AC-10), and verify the tests from 2.11 pass
- [x] 2.13 Write the tests `[0008-port-home-to-v3/AC-11]` and `[0008-port-home-to-v3/AC-12]` for (AC-11) and (AC-12) in `src/features/home/RecentAlertsSection.test.tsx` and verify they fail
- [x] 2.14 Add the empty-alerts message and the "View All" link (react-router `Link` to `/recent-alerts`) for (AC-11) and (AC-12), and verify the tests from 2.13 pass
- [x] 2.15 Write the test `[0008-port-home-to-v3/AC-13]` for (AC-13) in `src/features/home/ConnectedServicesSection.test.tsx` (health check `status: true` for "Main", 500 for "Backup") and verify it fails
- [x] 2.16 Implement the configurations, providers and health schemas and functions in `schemas.ts` and `api.ts`, `use-connected-services.ts` (D6), `ConnectedServicesSection.tsx` and `ServiceCard.tsx` for (AC-13), and verify the test from 2.15 passes
- [x] 2.17 Write the test `[0008-port-home-to-v3/AC-14]` for (AC-14) in `src/features/home/HomePage.test.tsx` (no section, MSW records no request to `configurations`, `service-providers` or `cosmic-latte`) and verify it fails
- [x] 2.18 Render Connected Services only when `canAccess(session.roles, ['officer'], session.roleNames)` (D5) for (AC-14) and verify the test from 2.17 passes
- [x] 2.19 Write the test `[0008-port-home-to-v3/AC-15]` for (AC-15) in `src/features/home/HomePage.test.tsx` (KPIs answer 500, alerts answer 200) and verify it fails
- [x] 2.20 Add a loading indicator and the translated error message to each section (A3, A4, D8) for (AC-15) and verify the test from 2.19 passes
- [x] 2.21 Write the tests `[0008-port-home-to-v3/AC-16]` and `[0008-port-home-to-v3/AC-17]` for (AC-16) and (AC-17) in `src/features/home/HomePage.test.tsx` with `setViewportWidth(375)` and `setViewportWidth(1280)`, and verify they fail
- [x] 2.22 Implement the grid of `HomePage.tsx` with `useMediaQuery(theme.breakpoints.up('sm'))` (D7) for (AC-16) and (AC-17), and verify the tests from 2.21 pass
- [x] 2.23 Write the untagged tests of D9 in `src/features/home/api.test.ts` (a KPI response with a missing field rejects; a configuration answered with `encryptedKey` and `baseURL` is parsed without them) and verify they pass
- [x] 2.24 Write the test `[0008-port-home-to-v3/AC-18]` for (AC-18) in `src/features/home/HomePage.test.tsx` (an Officer opens `/`; the router address becomes `/home` and "Overview" is shown), with `renderWithProviders` in `src/test/render.tsx` returning its router, and verify it fails
- [x] 2.25 Move Home to `/home` and add the `/` redirect with `replace` in `src/app/routing/routes.tsx` (D10) for (AC-18), and verify the test from 2.24 and the tests of AC-1 to AC-17 pass
- [x] 2.26 Update the test `[0008-port-home-to-v3/AC-11]` in `src/features/home/RecentAlertsSection.test.tsx` to expect "No data available." (D11, round 1 point 4), and verify it fails
- [x] 2.27 Show the empty state of Recent Alerts as an icon and "No data available." centered, with the text in the three languages (D11) for (AC-11), and verify the test from 2.26 passes
- [x] 2.28 Write an untagged test in `src/features/home/HomePage.test.tsx` that Connected Services spans the whole row at 1280px (D11, round 1 point 5), and verify it fails
- [x] 2.29 Make Connected Services span the whole row (`span="all"`) (D11), and verify the test from 2.28 and the test of (AC-17) pass
- [x] 2.30 Restyle `KpiCard.tsx` with its icon, the grey capital title, the large bold number with the change beside it, elevation and the larger radius (D11, round 1 points 1 and 2), and verify the tests of (AC-5), (AC-6) and (AC-7) still pass
- [x] 2.31 Put Recent Alerts inside a `Card` with its header and a grey `View All` without underline (D11, round 1 point 3), and verify the tests of (AC-9) to (AC-12) still pass
- [x] 2.32 In `src/app/theme.ts`, set the page background to `#f5f8f7`, add the soft icon tones, and give the "Last Updated" chip its light and dark turquoise (D11, round 1 points 6 and 7), and verify `npm run build` and all tests pass

- [x] 2.33 Rewrite the test `[0008-port-home-to-v3/AC-4]` in `src/features/home/HomePage.test.tsx`: a Guest opens `/home`, the KPIs and alerts answer 403, and Home shows "Overview" and "Recent Alerts" with no figure, no table and no error message, and no "Connected Services"; verify it fails (AC-4)
- [x] 2.34 Write the test `[0008-port-home-to-v3/AC-19]` in `src/features/home/HomePage.test.tsx`, with a `logout` option in `renderWithProviders` (`src/test/render.tsx`): a Guest on Home chooses "Log out" and the session's logout runs once; verify it fails (AC-19)
- [x] 2.35 Open the Home route to every signed-in user (`roles: []`) in `src/app/routing/routes.tsx`, and add `isGuest` and the 403 rule of D12 to `HomePage.tsx`, `OverviewSection.tsx` and `RecentAlertsSection.tsx` for (AC-4) and (AC-19); verify the tests from 2.33 and 2.34 pass, and the tests of AC-1 to AC-3, AC-14, AC-15 and AC-18 still pass
- [x] 2.36 Restyle `ServiceCard.tsx` as round 2 asks (D11): the `CloudDone` icon on its light blue square, the name in bold, the details in grey, rounder corners, and the ACTIVE / INACTIVE chip with the light and dark colours that `src/app/theme.ts` gains for it; verify the test of (AC-13) still passes
- [x] 2.37 Lay the service cards out in `ConnectedServicesSection.tsx` as a grid of three columns from 768px and one column below (D11, round 2 point 4), and verify the tests of (AC-13), (AC-16) and (AC-17) still pass
## 3. Verification

- [x] 3.1 FE-React gates pass in `ERAS-FE-React/` (AGENTS.md section 8.7, `openspec/sides.conf`): `npm run lint`, `npm run typecheck`, `npm run test:ci` (coverage >= 15% of lines), `npm run build`, and `npm audit --audit-level=high`
- [x] 3.2 The AC traceability check (AGENTS.md section 8.6), `bash .claude/skills/sdd-implement/scripts/check-impl.sh 0008-port-home-to-v3 --final`, shows exactly 1 test per AC on FE-React, and `openspec validate 0008-port-home-to-v3 --strict` passes
- [x] 3.3 After AC-18, run the gates of 3.1 and the checks of 3.2 again and verify they all pass
- [x] 3.4 After the round 1 changes and AC-4 and AC-19, run the gates of 3.1 and the checks of 3.2 again and verify they all pass
- [x] 3.5 After the round 2 changes, run the gates of 3.1 and the checks of 3.2 again and verify they all pass

## Traceability
| AC | Scenario | Side | Test |
|----|----------|------|------|
| AC-1 | Administrator opens Home | FE-React | src/features/home/HomePage.test.tsx › [0008-port-home-to-v3/AC-1] shows Overview, Recent Alerts and Connected Services to an Administrator |
| AC-2 | Officer opens Home | FE-React | src/features/home/HomePage.test.tsx › [0008-port-home-to-v3/AC-2] shows Overview, Recent Alerts and Connected Services to an Officer |
| AC-3 | Professional opens Home | FE-React | src/features/home/HomePage.test.tsx › [0008-port-home-to-v3/AC-3] shows Overview and Recent Alerts to a Professional |
| AC-4 | Guest opens Home without data | FE-React | src/features/home/HomePage.test.tsx › [0008-port-home-to-v3/AC-4] shows a Guest Overview and Recent Alerts empty, without an error |
| AC-5 | Key figures with their change | FE-React | src/features/home/OverviewSection.test.tsx › [0008-port-home-to-v3/AC-5] shows the three key figures with their change and an up arrow |
| AC-6 | A negative change points down without its sign | FE-React | src/features/home/OverviewSection.test.tsx › [0008-port-home-to-v3/AC-6] shows a negative change without its sign and a down arrow |
| AC-7 | Each figure explains itself | FE-React | src/features/home/OverviewSection.test.tsx › [0008-port-home-to-v3/AC-7] explains Number of Students when its title is focused |
| AC-8 | Figures just loaded | FE-React | src/features/home/OverviewSection.test.tsx › [0008-port-home-to-v3/AC-8] shows Last Updated: Just Now for figures loaded 3 seconds ago |
| AC-9 | Five most recent alerts | FE-React | src/features/home/RecentAlertsSection.test.tsx › [0008-port-home-to-v3/AC-9] lists the five most recent alerts with their columns |
| AC-10 | Status names are readable | FE-React | src/features/home/RecentAlertsSection.test.tsx › [0008-port-home-to-v3/AC-10] shows In Progress and New as readable statuses |
| AC-11 | No recent alerts | FE-React | src/features/home/RecentAlertsSection.test.tsx › [0008-port-home-to-v3/AC-11] shows a message when there are no recent alerts |
| AC-12 | View All | FE-React | src/features/home/RecentAlertsSection.test.tsx › [0008-port-home-to-v3/AC-12] links View All to /recent-alerts |
| AC-13 | Active and inactive services | FE-React | src/features/home/ConnectedServicesSection.test.tsx › [0008-port-home-to-v3/AC-13] shows an active and an inactive service of the Officer |
| AC-14 | Professional and Connected Services | FE-React | src/features/home/HomePage.test.tsx › [0008-port-home-to-v3/AC-14] leaves out Connected Services for a Professional and does not request it |
| AC-15 | Key figures cannot be loaded | FE-React | src/features/home/HomePage.test.tsx › [0008-port-home-to-v3/AC-15] shows the Overview error and still lists the alerts |
| AC-16 | One column on a phone | FE-React | src/features/home/HomePage.test.tsx › [0008-port-home-to-v3/AC-16] lays Home out in one column on a 375px screen |
| AC-17 | Three columns on a wide screen | FE-React | src/features/home/HomePage.test.tsx › [0008-port-home-to-v3/AC-17] lays Home out in three columns on a 1280px screen |
| AC-18 | The root address leads to Home | FE-React | src/features/home/HomePage.test.tsx › [0008-port-home-to-v3/AC-18] sends the root address to /home and shows Home |
| AC-19 | Guest logs out from Home | FE-React | src/features/home/HomePage.test.tsx › [0008-port-home-to-v3/AC-19] lets a Guest log out from Home |
