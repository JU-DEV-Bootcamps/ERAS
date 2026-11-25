# Tasks

## 1. Shell foundation (FE-React)

- [x] 1.1 Write untagged tests in `ERAS-FE-React/src/core/auth/auth.test.ts` for `userName()` (given and family name joined; `name` when they are missing; empty string when the token has neither), add `Auth.userName()` (D4), put `userName` in `Session` and `src/main.tsx`, add a `userName` option to `renderWithProviders` in `src/test/render.tsx`, update `App.test.tsx` and `routing.test.tsx` to the new session field, and verify `npm run typecheck` and `npm test -- run src/core src/app` pass
- [x] 1.2 Copy `ERAS-FE/public/assets/logo/ERAS_Logo_Dark.svg` to `ERAS-FE-React/public/eras-logo.svg` (D6), add the `shell.*` texts (menu entry, title, roles, user menu, menu button) in `en.ts`, `es.ts` and `pt-BR.ts`, and verify `npm test -- run src/core/i18n` passes

## 2. Shell (FE-React)

- [x] 2.1 Write the tests `[0010-add-v3-shell/AC-1]` and `[0010-add-v3-shell/AC-3]` for (AC-1) and (AC-3) in `src/app/shell/AppShell.test.tsx`, one `it()` each, and verify they fail
- [x] 2.2 Add `AppRoute.menu` and `AppRoute.titleKey`, make `buildRouteObjects` return the shell as a layout route (D1, D2), and add `AppShell.tsx` and `SideMenu.tsx` in `src/app/shell/` with the logo and the role-filtered entries for (AC-1) and (AC-3); verify the tests from 2.1 pass and the tests of change 0008 still pass
- [x] 2.3 Write the test `[0010-add-v3-shell/AC-2]` for (AC-2) in `src/app/shell/AppShell.test.tsx` (from `/no-such-page`, pick "Home"; the address is `/home` and the entry has `aria-current="page"`), and verify it fails
- [x] 2.4 Render the entries as `NavLink`s (D2) for (AC-2), and verify the test from 2.3 passes
- [x] 2.5 Write the tests `[0010-add-v3-shell/AC-4]` and `[0010-add-v3-shell/AC-5]` for (AC-4) and (AC-5) in `src/app/shell/AppShell.test.tsx`, plus untagged tests of `role-label.ts` for each role, and verify they fail
- [x] 2.6 Add `AppHeader.tsx` with the title from `useMatches()` and the name and role label, and `role-label.ts` (D2, D4), for (AC-4) and (AC-5); verify the tests from 2.5 pass
- [x] 2.7 Write the tests `[0010-add-v3-shell/AC-6]` and `[0010-add-v3-shell/AC-7]` for (AC-6) and (AC-7) in `src/app/shell/AppShell.test.tsx`, and verify they fail
- [x] 2.8 Add `UserMenu.tsx` (D5) and remove the "Log out" button of `src/features/home/HomePage.tsx` for (AC-6) and (AC-7); update the test of `0008-port-home-to-v3/AC-19` in `HomePage.test.tsx` and `App.test.tsx` to open the user menu first; verify the tests from 2.7 and both updated tests pass
- [x] 2.9 Write the tests `[0010-add-v3-shell/AC-8]` and `[0010-add-v3-shell/AC-9]` for (AC-8) and (AC-9) in `src/app/shell/AppShell.test.tsx` with `setViewportWidth(1280)` and `setViewportWidth(375)`, and verify they fail
- [x] 2.10 Switch the drawer between `permanent` and `temporary` with `useMediaQuery`, show the menu button only below 768px, and hide the name and role from the header below 768px (D3, D4), for (AC-8) and (AC-9); verify the tests from 2.9 pass
- [x] 2.11 Write the tests `[0010-add-v3-shell/AC-10]`, `[0010-add-v3-shell/AC-11]` and `[0010-add-v3-shell/AC-12]` for (AC-10), (AC-11) and (AC-12) in `src/app/shell/AppShell.test.tsx` at 375px, and verify they fail
- [x] 2.12 Open the temporary drawer from the menu button, and close it on `onClose` and on a change of location (D3), for (AC-10), (AC-11) and (AC-12); verify the tests from 2.11 pass and all the tests of `src/` still pass

- [x] 2.13 Add the shell tokens of D7 to `src/app/theme.ts` (`palette.labels.shell`: side menu background, text, hover and active colours, divider, header title, name, role and border colours, font weights, header heights), and verify `npm run typecheck` and `npm run build` pass
- [x] 2.14 Restyle `SideMenu.tsx` and the drawer paper of `AppShell.tsx` with the round 1 points 1 to 4 (D7), with `HomeRounded` as the Home icon, and verify the tests of (AC-1), (AC-2), (AC-3), (AC-8), (AC-10) and (AC-11) still pass
- [x] 2.15 Restyle `AppHeader.tsx` and `UserMenu.tsx` with the round 1 points 5 to 8 (D7), and verify the tests of (AC-4), (AC-5), (AC-6) and (AC-9) still pass
- [x] 2.16 Draw the user icon of `UserMenu.tsx` as v2 does (D7, round 2): v2's `avatarPlaceholder.svg` copied as `public/user-avatar.svg`, on the bottom edge of a 32px circle filled with the header icon colour, sizes from new tokens of `src/app/theme.ts`; verify the test of (AC-6) still passes
## 3. Verification

- [x] 3.1 FE-React gates pass in `ERAS-FE-React/` (AGENTS.md section 8.7, `openspec/sides.conf`): `npm run lint`, `npm run typecheck`, `npm run test:ci` (coverage >= 15% of lines), `npm run build`, and `npm audit --audit-level=high`
- [x] 3.2 The AC traceability check (AGENTS.md section 8.6) shows exactly 1 test per AC on FE-React for this change (`bash .claude/skills/sdd-implement/scripts/check-impl.sh 0010-add-v3-shell --final`) and still for change 0008 (`... 0008-port-home-to-v3 --final`), and `openspec validate 0010-add-v3-shell --strict` passes
- [x] 3.3 After the round 1 changes, run the gates of 3.1 and the checks of 3.2 again and verify they all pass
- [x] 3.4 After the round 2 change, run the gates of 3.1 and the checks of 3.2 again and verify they all pass

## Traceability
| AC | Scenario | Side | Test |
|----|----------|------|------|
| AC-1 | An ERAS role sees its entries | FE-React | src/app/shell/AppShell.test.tsx › [0010-add-v3-shell/AC-1] shows the logo and only the Home entry to an Officer |
| AC-2 | Picking an entry opens its screen | FE-React | src/app/shell/AppShell.test.tsx › [0010-add-v3-shell/AC-2] opens Home from its menu entry and marks it as current |
| AC-3 | A Guest does not see Home in the side menu | FE-React | src/app/shell/AppShell.test.tsx › [0010-add-v3-shell/AC-3] shows a Guest the logo but no Home entry |
| AC-4 | Title, name and role in the header | FE-React | src/app/shell/AppShell.test.tsx › [0010-add-v3-shell/AC-4] shows the title, the name and the role in the header |
| AC-5 | A Guest is named Guest | FE-React | src/app/shell/AppShell.test.tsx › [0010-add-v3-shell/AC-5] names a user without an ERAS role Guest |
| AC-6 | Log out from the user menu | FE-React | src/app/shell/AppShell.test.tsx › [0010-add-v3-shell/AC-6] logs out from the user menu |
| AC-7 | Home has no Log out of its own | FE-React | src/app/shell/AppShell.test.tsx › [0010-add-v3-shell/AC-7] shows no Log out outside the user menu on Home |
| AC-8 | Side menu beside the content on a wide screen | FE-React | src/app/shell/AppShell.test.tsx › [0010-add-v3-shell/AC-8] keeps the side menu beside the content on a 1280px screen |
| AC-9 | Compact header and hidden side menu on a phone | FE-React | src/app/shell/AppShell.test.tsx › [0010-add-v3-shell/AC-9] hides the side menu and compacts the header on a 375px screen |
| AC-10 | The menu button opens the side menu over the content | FE-React | src/app/shell/AppShell.test.tsx › [0010-add-v3-shell/AC-10] opens the side menu over the content from the menu button |
| AC-11 | Picking an entry closes the side menu | FE-React | src/app/shell/AppShell.test.tsx › [0010-add-v3-shell/AC-11] closes the side menu when an entry is picked |
| AC-12 | Tapping outside closes the side menu | FE-React | src/app/shell/AppShell.test.tsx › [0010-add-v3-shell/AC-12] closes the side menu when the user taps outside it |
