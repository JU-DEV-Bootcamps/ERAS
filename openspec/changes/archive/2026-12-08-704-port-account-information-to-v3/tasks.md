# Tasks

All paths are under `ERAS-FE-React/`. Branch: `feature/704/profilemodule` (parent: `feature/704/profilemodule-v3`). Test titles start with `[704-port-account-information-to-v3/AC-n]`.

## 1. FE-React — foundations

- [x] 1.1 Add `react-hook-form` and `@hookform/resolvers` with exact versions published at least 7 days ago (ADR-0017); verify `npm ci`, `npm audit --audit-level=high` and `npm run build` pass
- [x] 1.2 Write untagged tests for `primaryRole()` and `isExcluded()` in `src/core/auth/access.test.ts` (Administrator > Officer > Professional > Guest; an Officer who is also a Professional is not excluded by `['professional']`) and verify they fail
- [x] 1.3 Implement `primaryRole()` and `isExcluded()` in `src/core/auth/access.ts`, rewrite `roleLabelKey()` in `src/app/shell/role-label.ts` on top of `primaryRole()`; verify 1.2 and the unchanged `role-label.test.ts` pass
- [x] 1.4 Add the `labels.profile` tokens of design D7 to `src/app/theme.ts` and the texts `accountInformation.*`, `shell.userMenuItems.accountInformation` and `shell.titles.accountInformation` to `en.ts`, `es.ts` and `pt-BR.ts`; verify `npm run typecheck` and the i18n key-parity test pass
- [x] 1.5 Write untagged tests for `myProfileSchema` (drops `id`, `sub`, `audit`; accepts null fields and missing counts) in `src/features/account-information/api.test.ts`, `displayValue()` in `display-value.test.ts` and `initials()`/`avatarColor()` in `avatar.test.ts`, and verify they fail
- [x] 1.6 Implement `types.ts`, `schemas.ts`, `api.ts` (`syncUser`, `getMyProfile`, `updateMyProfile`), `display-value.ts`, `avatar.ts` and `test-handlers.ts` in `src/features/account-information/`; verify 1.5 passes

## 2. FE-React — access and user menu

- [x] 2.1 Write `[…/AC-1]` and `[…/AC-2]` in `src/features/account-information/AccountInformationPage.test.tsx` (open the avatar menu, choose "Account and Information", see the page and the header title) for (AC-1) and (AC-2) and verify they fail
- [x] 2.2 Write `[…/AC-3]` in `src/app/shell/AppShell.test.tsx` for (AC-3) and verify it fails
- [x] 2.3 Write `[…/AC-19]` in `src/app/routing/routing.test.tsx` (access denied, and MSW records no profile request) for (AC-19) and verify it fails
- [x] 2.4 Write `[…/AC-20]` in `AccountInformationPage.test.tsx` for (AC-20) and verify it fails
- [x] 2.5 Implement `excludedRoles` and `userMenu` on `AppRoute`, the `/account-and-information` route, `excludedRoles` in `RoleGuard`, the `routes` prop of `UserMenu` from `AppShell`, and a first `AccountInformationPage` with `useMyProfile` (sync then read) for (AC-1), (AC-2), (AC-3), (AC-19), (AC-20); verify 2.1–2.4 and the existing shell and routing tests pass

## 3. FE-React — profile card and summary

- [x] 3.1 Write `[…/AC-21]` in `AccountInformationPage.test.tsx` (the `GET` handler answers 404 until the sync handler has run; assert the call order) for (AC-21) and verify it fails
- [x] 3.2 Write `[…/AC-4]`, `[…/AC-5]`, `[…/AC-7]` and `[…/AC-22]` in `AccountInformationPage.test.tsx` for (AC-4), (AC-5), (AC-7), (AC-22) and verify they fail
- [x] 3.3 Implement `ProfileAvatar` and `ProfileCard` (loading, load error, `canEdit` per design D8), and make `useMyProfile` sync first and ignore a failed sync, for (AC-4), (AC-5), (AC-7), (AC-21), (AC-22); verify 3.1 and 3.2 pass
- [x] 3.4 Write `[…/AC-6]`, `[…/AC-8]` and `[…/AC-9]` in `AccountInformationPage.test.tsx` for (AC-6), (AC-8) and (AC-9) and verify they fail (AC-6 moved here from 3.2: its "—" is checked in the card and the summary)
- [x] 3.5 Implement `InfoTile` and `ProfileSummary` with v2's icons and tones, and "—" for empty values in the card and the summary, for (AC-6), (AC-8) and (AC-9); verify 3.4 passes
- [x] 3.6 Write `[…/AC-17]` and `[…/AC-18]` in `AccountInformationPage.test.tsx` with `setViewportWidth(1280)` and `setViewportWidth(390)` for (AC-17) and (AC-18) and verify they fail
- [x] 3.7 Implement the page layout of design D7 (two columns from `md`, the summary tiles in two columns from `sm`) for (AC-17) and (AC-18); verify 3.6 passes

## 4. FE-React — edit form

- [x] 4.1 Write `[…/AC-10]` and `[…/AC-12]` in `src/features/account-information/ProfileEditForm.test.tsx` for (AC-10) and (AC-12) and verify they fail
- [x] 4.2 Implement `profile-form.ts` (`profileFormSchema` with v2's rules) and `ProfileEditForm` (read-only name, email and role; five editable fields; Save disabled while invalid or pending), opened by "Edit", for (AC-10) and (AC-12); verify 4.1 passes
- [x] 4.3 Write `[…/AC-11]` and `[…/AC-13]` in `ProfileEditForm.test.tsx` (MSW records the `PUT` body; a 500 answer) for (AC-11) and (AC-13) and verify they fail
- [x] 4.4 Implement `useUpdateMyProfile` (invalidate the profile query on success) and the save error `Alert` for (AC-11) and (AC-13); verify 4.3 passes
- [x] 4.5 Write `[…/AC-14]`, `[…/AC-15]` and `[…/AC-16]` in `ProfileEditForm.test.tsx` for (AC-14), (AC-15) and (AC-16) and verify they fail
- [x] 4.6 Implement `UnsavedChangesDialog` and the Cancel flow on `formState.isDirty` for (AC-14), (AC-15) and (AC-16); verify 4.5 passes
- [x] 4.7 Write the regression tests of validation round 1 (untagged, v2 parity) in `ProfileEditForm.test.tsx`: Employee ID, Department and Phone are marked required, an emptied required field shows "<Field> is required." and a too long one "<Field> must have at most <n> characters.", and the form's avatar has no online dot; verify they fail
- [x] 4.8 Fix: mark the required fields, use v2's validation texts in the three languages, show the error once a field is left, drop the online dot from the form's avatar and give About v2's two rows; verify 4.7 passes
- [x] 4.9 Fix: load Roboto (300, 400, 500) in `index.html` as v2 does, so labels and titles take v2's weights on every v3 screen (design D7); verify `npm run build` passes and the page matches v2 in `/sdd-validate-impl`
- [x] 4.10 Write the regression test of validation round 2 (untagged, v2 parity) in `src/features/account-information/ConfirmDialog.test.tsx`: a generic confirmation shows its title, a warning icon, its message and its two buttons, and each button calls its own action; verify it fails
- [x] 4.11 Fix: replace `UnsavedChangesDialog` with the generic `ConfirmDialog` drawn as v2's shared `ModalDeleteConfirmationComponent` (white header, divider, grey body with the red warning icon, white footer, transparent cancel and red pill confirm, Inter) with tokens in `labels.confirmDialog`, and load Inter (400, 500, 700) in `index.html` as v2 does; verify 4.10 and the tests of (AC-15) and (AC-16) pass

## 5. Verification

- [x] 5.1 FE-React gates of AGENTS.md §8.7 pass in `ERAS-FE-React/`: `npm run lint`, `npm run typecheck`, `npm run test:ci` (coverage ≥ 15%), `npm run build`, `npm audit --audit-level=high`
- [x] 5.2 `bash .claude/skills/sdd-implement/scripts/check-impl.sh 704-port-account-information-to-v3 --final` shows exactly 1 test per AC on FE-React, and `openspec validate 704-port-account-information-to-v3 --strict` passes
- [x] 5.3 The page is compared with v2 for an Administrator, an Officer, a Guest and a Professional (access denied) in `/sdd-validate-impl`, and each difference the developer reports is fixed; verify the developer approves

## Traceability
| AC | Scenario | Side | Test |
|----|----------|------|------|
| AC-1 | Officer opens the page from the user menu | FE-React | src/features/account-information/AccountInformationPage.test.tsx › [704-port-account-information-to-v3/AC-1] an officer opens the page from the user menu |
| AC-2 | Administrator opens the page from the user menu | FE-React | src/features/account-information/AccountInformationPage.test.tsx › [704-port-account-information-to-v3/AC-2] an administrator opens the page from the user menu |
| AC-3 | A professional does not get the menu option | FE-React | src/app/shell/AppShell.test.tsx › [704-port-account-information-to-v3/AC-3] a professional has no Account and Information option |
| AC-4 | The profile card shows the saved profile | FE-React | src/features/account-information/AccountInformationPage.test.tsx › [704-port-account-information-to-v3/AC-4] the profile card shows the saved profile |
| AC-5 | The Administrator's role is shown as such | FE-React | src/features/account-information/AccountInformationPage.test.tsx › [704-port-account-information-to-v3/AC-5] the administrator's role is shown |
| AC-6 | Empty fields show a placeholder | FE-React | src/features/account-information/AccountInformationPage.test.tsx › [704-port-account-information-to-v3/AC-6] empty fields show a dash |
| AC-7 | The profile cannot be loaded | FE-React | src/features/account-information/AccountInformationPage.test.tsx › [704-port-account-information-to-v3/AC-7] a failed load shows the error and no Edit |
| AC-8 | The summary panel shows position and counts | FE-React | src/features/account-information/AccountInformationPage.test.tsx › [704-port-account-information-to-v3/AC-8] the summary shows position and counts |
| AC-9 | Missing counts are shown as zero | FE-React | src/features/account-information/AccountInformationPage.test.tsx › [704-port-account-information-to-v3/AC-9] missing counts show zero |
| AC-10 | Edit opens the form with the current values | FE-React | src/features/account-information/ProfileEditForm.test.tsx › [704-port-account-information-to-v3/AC-10] edit opens the form with the current values |
| AC-11 | Saved values are shown after saving | FE-React | src/features/account-information/ProfileEditForm.test.tsx › [704-port-account-information-to-v3/AC-11] saved values are shown after saving |
| AC-12 | Save is disabled while a required field is empty | FE-React | src/features/account-information/ProfileEditForm.test.tsx › [704-port-account-information-to-v3/AC-12] save is disabled while a required field is empty |
| AC-13 | A failed save keeps the form open | FE-React | src/features/account-information/ProfileEditForm.test.tsx › [704-port-account-information-to-v3/AC-13] a failed save keeps the form open with a message |
| AC-14 | Cancel without changes closes the form | FE-React | src/features/account-information/ProfileEditForm.test.tsx › [704-port-account-information-to-v3/AC-14] cancel without changes closes the form |
| AC-15 | Discarding unsaved changes | FE-React | src/features/account-information/ProfileEditForm.test.tsx › [704-port-account-information-to-v3/AC-15] discarding unsaved changes sends nothing |
| AC-16 | Keeping the edit | FE-React | src/features/account-information/ProfileEditForm.test.tsx › [704-port-account-information-to-v3/AC-16] keep editing leaves the form open |
| AC-17 | Two columns on a wide screen | FE-React | src/features/account-information/AccountInformationPage.test.tsx › [704-port-account-information-to-v3/AC-17] two columns on a wide screen |
| AC-18 | One column on a narrow screen | FE-React | src/features/account-information/AccountInformationPage.test.tsx › [704-port-account-information-to-v3/AC-18] one column on a narrow screen |
| AC-19 | A professional cannot open the page by its address | FE-React | src/app/routing/routing.test.tsx › [704-port-account-information-to-v3/AC-19] a professional who opens the address gets access denied without a profile request |
| AC-20 | A Guest opens the page as in v2 | FE-React | src/features/account-information/AccountInformationPage.test.tsx › [704-port-account-information-to-v3/AC-20] a guest opens the page with the card and the summary |
| AC-21 | A user new to ERAS sees their profile | FE-React | src/features/account-information/AccountInformationPage.test.tsx › [704-port-account-information-to-v3/AC-21] the page syncs the user before reading the profile |
| AC-22 | A Guest sees the profile card without Edit | FE-React | src/features/account-information/AccountInformationPage.test.tsx › [704-port-account-information-to-v3/AC-22] a guest sees the card without Edit |
