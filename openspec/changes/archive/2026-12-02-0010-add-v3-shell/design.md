# Design

## Context

v3 (`ERAS-FE-React`, branch `feature/0010/shell`, stacked on `feature/0008/home`) renders each route straight into the page: `src/app/routing/routes.tsx` maps `appRoutes` (`/` redirecting to `/home`, and `/home`) through `RoleGuard`, then adds `/access-denied` and the `*` "not found" route. There is no side menu or header. Home (`src/features/home/HomePage.tsx`) carries its own "Log out" button, which change 0008 added and its AC-19 test clicks (`src/features/home/HomePage.test.tsx`). The session (`src/app/session.tsx`) holds `userId`, `roles`, `roleNames` and `logout`, filled in `src/main.tsx` from `src/core/auth/auth.ts`, but not the user's name. Motivation and scope: `proposal.md`.

The v2 reference (read only) is `ERAS-FE/src/app/core/components/layout/layout.component.*` (a `mat-sidenav` that is `side` and always open from 768px, `over` and closed below, closed on navigation and on backdrop click), `sidebar/sidebar v2/` (logo `ERAS-FE/public/assets/logo/ERAS_Logo_Dark.svg`, entries with `requiredRoles`, Home for the three ERAS roles), `layout/header/header-v2/` (menu button below 768px, the route's `headerTitle`, name and role from 768px) and `layout/user-menu/` (name, role and "Log out"; v2's role label is "ERAS Administrator", "ERAS Student Services Officer", "ERAS Professional" or "Guest", in that order of precedence).

## Goals / Non-Goals

**Goals:**
- A shell around every v3 screen with the side menu, the header and the user menu, for AC-1..AC-12, built with MUI and the theme (ADR-0016).

**Non-Goals:**
- No menu entry for a screen v3 does not have (clarification 2026-11-24); no "Account and Information" or "Platform Settings".
- No collapse button, no notifications icon, no "Use V1" toggle (proposal A1, Out of scope).
- No `users/sync` call (Out of scope, its own change).

## Decisions

### D1. The shell is a layout route around every screen
**Choice:** `buildRouteObjects` in `src/app/routing/routes.tsx` returns one parent route whose element is the new `AppShell` (`src/app/shell/AppShell.tsx`), with every screen as a child rendered through `<Outlet />`: the app routes behind `RoleGuard`, `/access-denied` and `*`. So "Access denied" and "Page not found" sit inside the shell (A2).
**Alternative:** wrap each page in the shell by hand → every module change would have to remember it, and the redirect and error pages would differ.

### D2. Menu entries and screen titles live next to the routes
**Choice:** `AppRoute` gains two optional fields: `titleKey` (the i18n key of the header title, put on the route object's `handle`) and `menu` (`{ labelKey, icon }`). The side menu lists every `appRoutes` entry that has `menu`, filtered with `canAccess(session.roles, entryRoles, session.roleNames)`, where `entryRoles` is the route's `roles` or, for an open route, the three ERAS roles, as v2's `requiredRoles` do. Today only `/home` has `menu` (`labelKey: 'shell.menu.home'`, icon `Home`) and `titleKey: 'shell.titles.home'`. The header reads the title of the deepest matched route with `useMatches()`; "Access denied" and "Page not found" have none (A2). The current entry is a react-router `NavLink`, which marks it with `aria-current="page"` (AC-2).
**Alternative:** a separate menu list in the shell → each module change would edit two places that can drift; v2 keeps menu and routes apart and they did drift (old and new sidebar models).

### D3. One responsive drawer
**Choice:** `AppShell` reads `useMediaQuery(theme.breakpoints.up('sm'))`, as Home does (change 0008, D7). From 768px the side menu is an MUI `Drawer` with `variant="permanent"` beside the content and the header has no menu button (AC-8). Below 768px it is a `Drawer` with `variant="temporary"`, closed by default and not mounted while closed; the header's menu button opens it over the content (AC-10); it closes on `onClose` (backdrop click, Escape: AC-12) and when the location changes (AC-11), as v2 does on `NavigationEnd`. The drawer width comes from `theme.spacing` (v2's 260px is `spacing(65)` with the 4px step).
**Alternative:** CSS-only responsive drawer → jsdom does not evaluate media queries, so AC-8..AC-12 could not be tested (same reason as change 0008, D7).

### D4. The user's name and role label
**Choice:** `Auth` gains `userName()`, which joins the token's `given_name` and `family_name` (strings only), falls back to `name`, then to an empty string; `main.tsx` puts it in the session as `userName`. `src/app/shell/role-label.ts` (new) returns the i18n key of the role to show, in v2's order of precedence: administrator, officer, professional, else guest (`shell.roles.*`). From 768px the header shows the name and the role (AC-4, AC-5); below 768px they are shown only inside the user menu (AC-9).
**Alternative:** read the profile with `keycloak.loadUserProfile()` as v2 does → one more request to Keycloak at start-up for data the token already carries.

### D5. The user menu holds "Log out"; Home loses its button
**Choice:** `src/app/shell/UserMenu.tsx` (new): an `IconButton` with the `AccountCircle` icon, labelled "User menu", opening an MUI `Menu` with the name, the role and a "Log out" item that calls `session.logout()` (AC-6). The "Log out" button of `HomePage.tsx` is removed (AC-7). The AC-19 test of change 0008 (`HomePage.test.tsx`) and `src/app/App.test.tsx` now open the user menu before choosing "Log out"; the behavior of `0008-port-home-to-v3/AC-19` does not change, so it keeps its key.
**Alternative:** keep Home's button as well → two "Log out" controls on Home, and AC-7 fails.

### D6. The ERAS logo is a static file
**Choice:** copy `ERAS-FE/public/assets/logo/ERAS_Logo_Dark.svg` (35 KB, no script, no external link) to `ERAS-FE-React/public/eras-logo.svg` and show it as an `<img alt="ERAS">` at the top of the side menu. It is a brand image, not an icon, so ADR-0016's rule that icons come from `@mui/icons-material` does not apply to it. The menu entry icons do come from `@mui/icons-material`.
**Alternative:** draw the logo as a React component → 35 KB of SVG paths inside the bundle, which is already over the size warning.
**ADR:** ADR-0016

### D7. The shell looks like v2 (manual validation, round 1)
**Choice:** the eight points of the round 1 log in `proposal.md`, with the exact values of v2's `sidebar.component-v2.scss`, `layout.component.scss`, `header-v2.component.scss` and `styles/utils/index.scss`. Every value is a token of `src/app/theme.ts` (`palette.labels.shell`), never written in a component (ADR-0016):
- Side menu: background `#117473`; the logo on it with 24px × 20px padding and a divider in white at 25% opacity; entries in white, 15px, weight 500, with the *Rounded* icons of `@mui/icons-material` (`HomeRounded`), the same icons v2 draws with the "Material Symbols Rounded" font; the active entry with background `#144d4d`, 8px corners, 56px high and 95% wide, and `rgba(19, 91, 92, 0.5)` on hover.
- User icon (round 2): v2's own picture, copied as `public/user-avatar.svg` from `ERAS-FE/public/assets/icons/avatarPlaceholder.svg` (804 bytes, no script), 23 × 21px on the bottom edge of a 32px circle filled with `#144d4d`, as v2's `.main-button`; no grey button background. Like the logo (D6), it is v2's image, not an MUI icon: `PersonOutlineRounded` was tried first and did not look the same (smaller and centred), so the developer asked for v2's exact picture.
- Header: 84px high with a bottom border `#d1d0d0` (64px below 768px); the title 28px, weight 500, colour `#144d4d`; the name 14px, weight 600, colour `#313030`, and the role 14px, weight 450, colour `#605e5e`, left-aligned, one above the other; the user icon in `#144d4d`.
**Alternative:** approximate with MUI's default colours → that is what round 1 rejected.
**ADR:** ADR-0016

## Changes by layer

### Frontend v3 (`ERAS-FE-React/`)

| Layer | Change | Files | ACs |
|---|---|---|---|
| Bootstrap | The shell as a layout route (D1); `AppRoute.titleKey` and `AppRoute.menu` (D2); `AppShell`, `SideMenu`, `AppHeader`, `UserMenu` and `role-label.ts` (new); `userName` in the session | `src/app/routing/routes.tsx`, `src/app/shell/` (new), `src/app/session.tsx`, `src/main.tsx` | AC-1..12 |
| Core | `Auth.userName()` (D4); the `shell.*` texts in the three languages | `src/core/auth/auth.ts`, `src/core/i18n/{en,es,pt-BR}.ts` | AC-1..12 |
| Feature | Home's "Log out" button removed (D5) | `src/features/home/HomePage.tsx` | AC-7 |
| Static | The ERAS logo (D6) | `public/eras-logo.svg` (new) | AC-1, AC-3 |
| Tooling | Found while implementing task 2.2: the boundaries rule of change 0008 (D3) did not let `src/app` import the test helpers of `src/test`, which features may import; `test` is added to what `app` may import | `eslint.config.js` | AC-1..12 |
| Tests | `renderWithProviders` takes `userName`; the 0008 AC-19 test, `App.test.tsx` and `routing.test.tsx` follow the shell | `src/test/render.tsx`, `src/features/home/HomePage.test.tsx`, `src/app/App.test.tsx`, `src/app/routing/routing.test.tsx` | AC-6 |

## API contract

No API change.

## Data and migration

No schema change.

## Test strategy

Every AC test renders the real route table through `renderWithProviders` (MSW answers Home's requests with the handlers of change 0008), with `setViewportWidth` for the screen width.

| AC | Side | Layer / project | Planned test (file › name) |
|---|---|---|---|
| AC-1 | FE-React | `src/app/shell/AppShell.test.tsx` | `[0010-add-v3-shell/AC-1] shows the logo and only the Home entry to an Officer` |
| AC-2 | FE-React | `src/app/shell/AppShell.test.tsx` | `[0010-add-v3-shell/AC-2] opens Home from its menu entry and marks it as current` |
| AC-3 | FE-React | `src/app/shell/AppShell.test.tsx` | `[0010-add-v3-shell/AC-3] shows a Guest the logo but no Home entry` |
| AC-4 | FE-React | `src/app/shell/AppShell.test.tsx` | `[0010-add-v3-shell/AC-4] shows the title, the name and the role in the header` |
| AC-5 | FE-React | `src/app/shell/AppShell.test.tsx` | `[0010-add-v3-shell/AC-5] names a user without an ERAS role Guest` |
| AC-6 | FE-React | `src/app/shell/AppShell.test.tsx` | `[0010-add-v3-shell/AC-6] logs out from the user menu` |
| AC-7 | FE-React | `src/app/shell/AppShell.test.tsx` | `[0010-add-v3-shell/AC-7] shows no Log out outside the user menu on Home` |
| AC-8 | FE-React | `src/app/shell/AppShell.test.tsx` | `[0010-add-v3-shell/AC-8] keeps the side menu beside the content on a 1280px screen` |
| AC-9 | FE-React | `src/app/shell/AppShell.test.tsx` | `[0010-add-v3-shell/AC-9] hides the side menu and compacts the header on a 375px screen` |
| AC-10 | FE-React | `src/app/shell/AppShell.test.tsx` | `[0010-add-v3-shell/AC-10] opens the side menu over the content from the menu button` |
| AC-11 | FE-React | `src/app/shell/AppShell.test.tsx` | `[0010-add-v3-shell/AC-11] closes the side menu when an entry is picked` |
| AC-12 | FE-React | `src/app/shell/AppShell.test.tsx` | `[0010-add-v3-shell/AC-12] closes the side menu when the user taps outside it` |

Untagged tests: `auth.test.ts` (`userName` from the token's names, its fallbacks), `role-label.test.ts` (the order of precedence). AC-12 clicks the drawer's backdrop, which has no role or text, so that one test finds it by MUI's class `MuiBackdrop-root`. Coverage gate: at least 15% of lines (AGENTS.md §8.7).

## Risks / Trade-offs

- [Tests of change 0008 change in this change (AC-19, `App.test.tsx`)] → their AC keys and assertions stay; only the way to reach "Log out" changes, and `check-impl.sh 0008-port-home-to-v3 --final` runs again in the verification.
- [Every page now renders inside the shell, so a page's own `main` sits inside the shell's content area] → the shell's content area is a `div`, so each page keeps exactly one `main` landmark.
- [The token lacks `given_name` and `family_name` in some realm] → the fallbacks `name` and empty string keep the header working; the role is still shown.

## Follow-ups

- Each module change adds its menu entry and title through `AppRoute.menu` and `AppRoute.titleKey`; the eras-fe-react-feature skill can name this in its step 2 when the second module lands.
- v2's `users/sync` at login (proposal, Out of scope): its own change.
- The language switcher: v3 has three languages but no way to pick one; not in v2's shell.
