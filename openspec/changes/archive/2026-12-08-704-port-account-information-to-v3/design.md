# Design

## Context

v3 (`ERAS-FE-React`) has a shell (change 0010) and one feature, Home (change 0008). This change adds the second feature, `features/account-information/`, ported from v2's `ERAS-FE/src/app/modules/profile/components/account-information/` (the components `profile-card`, `profile-summary` and `profile-edit-form`; `professional-info*` belong to ERAS#705). See `proposal.md` for why and `specs/account-information/spec.md` for AC-1..AC-22.

What v3 already gives, and this change reuses:
- `src/app/routing/routes.tsx`: `appRoutes` with `roles`, `titleKey` and a side-menu entry; `RoleGuard` sends a denied user to `/access-denied`.
- `src/app/shell/UserMenu.tsx`: the avatar menu (name, role, "Log out"); `AppShell` passes `routes` to `SideMenu` only.
- `src/core/auth/access.ts` `canAccess()`: an allow-list where the Administrator passes every check. It cannot say "everyone but the Professional, Guest included" (AC-3, AC-19, AC-20).
- `src/app/shell/role-label.ts` `roleLabelKey()`: the role order Administrator → Officer → Professional → Guest, which v2's `UserDataService.getUserRole()` also uses.
- `src/core/http/` (`HttpClient`, `ApiError`), the `parse()` + Zod pattern of `features/home/api.ts`, TanStack Query hooks, `src/test/render.tsx` (`renderWithProviders` renders the real route table and shell), `src/test/media.ts` (`setViewportWidth`), MSW.
- `src/app/theme.ts` `palette.labels` for every color and size copied from v2.

Backend, used as is (`ERAS-BE/src/Eras.Api/Controllers/UsersController.cs`, base `api/v1/users`):
- `POST sync` (any authenticated user): upserts the `eras_users` row from the token. v2 calls it at sign-in; v3 never has (AC-21).
- `GET me/profile` (any authenticated user): `MyProfileDTO`, or 404 when the user has no row.
- `PUT me/profile` (`ErasPolicies.AnyErasRole`, so a Guest gets 403, hence AC-22): `UpdateUserProfileRequest` and returns `ErasUserDTO` (without the counters).

## Goals / Non-Goals

**Goals:**
- One shared page for every role but the Professional, built from small pieces that ERAS#705 reuses (AC-1..AC-22).
- Pixel values taken from v2's SCSS, kept in the theme.

**Non-Goals:**
- The professional info section, its endpoint `me/professional-profile` and the hidden Position field (ERAS#705).
- Syncing the user at v3 start-up (Follow-ups).

## Decisions

### D1. One feature folder, built from reusable pieces
**Choice:** `src/features/account-information/` with one page and four presentational pieces that do not know the role:
- `AccountInformationPage`: the two-column layout and the choice of what the right panel shows. ERAS#705 adds its branch here.
- `ProfileAvatar`: the initials, the color hashed from the name (v2's `AVATAR_COLORS` and its hash) and the online dot. The card and the form use it.
- `ProfileCard`: the read view, with `canEdit` deciding the "Edit" button.
- `InfoTile`: an icon square in a tone, an uppercase label and a value. ERAS#705's professional info reuses it.
- `ProfileSummary`: three `InfoTile`s.
- `ProfileEditForm`: the form, with `ConfirmDialog`.

A helper `display-value.ts` turns an empty value into "—" (AC-6).
**Alternative:** one component per role, as the issues read literally. Rejected: v2 has one page, and the roles differ only in the right panel and the Edit button.

### D2. A route can exclude roles, and the user menu lists routes
**Choice:**
- `AppRoute` gains `excludedRoles?: RoleKey[]` and `userMenu?: { labelKey; icon }`.
- `src/core/auth/access.ts` gains `primaryRole(userRoles, roleNames)`, which returns `'administrator' | 'officer' | 'professional' | 'guest'` in v2's order, and `isExcluded(userRoles, excludedRoles, roleNames)`, which is true when the primary role is in the list.
- `RoleGuard` also denies an excluded user, without rendering the page, so no request is sent (AC-19).
- `AppShell` passes `routes` to `UserMenu`, which lists each route that has a `userMenu` entry the user may open, above "Log out" (AC-1..AC-3, AC-20).
- `roleLabelKey()` is rewritten on top of `primaryRole()`, keeping the same results, so the role order lives in one place.
- The route is `/account-and-information` (v2's path) with `roles: []`, `excludedRoles: ['professional']`, `titleKey: 'shell.titles.accountInformation'` and a `userMenu` entry with `PersonIcon` (v2's `person`).

**Alternative:** `roles: ['administrator', 'officer']`. Rejected: it denies the Guest (AC-20). A hard-coded menu item in `UserMenu` was also rejected: the item and its guard would then hold the access rule twice.
**Note:** no ADR. This is the v3 counterpart of v2's per-route rules, and ERAS#705 drops the exclusion of this route.

### D3. Server state: one query that syncs and then reads, one mutation that invalidates it
**Choice:**
- `api.ts` holds the calls: `syncUser(client, signal)` (`POST /users/sync`), `getMyProfile(client, signal)` (`GET /users/me/profile`, parsed by `myProfileSchema`) and `updateMyProfile(client, body)` (`PUT /users/me/profile`).
- `useMyProfile()` is a `useQuery` with key `['account-information', 'profile']` and `staleTime: 0`. Its `queryFn` awaits `syncUser` and ignores a failure there, as v2 does, then returns `getMyProfile`. Every opening of the page therefore syncs first (AC-21).
- `useUpdateMyProfile()` is a `useMutation` that invalidates that query on success. v2 also reloads the summary after a save, because the `PUT` answer has no counters (AC-11).

**Alternative:** a separate sync query or effect. Rejected: two hooks to coordinate for one ordered pair of calls. Syncing at v3 start-up is the right long-term home and is listed under Follow-ups.
**ADR:** ADR-0014, ADR-0015

### D4. Zod keeps only the fields the page uses
**Choice:** `myProfileSchema` declares `firstName`, `lastName`, `email`, `role` (strings), `employeeId`, `department`, `phone`, `position` and `about` (`string | null`, optional), and `activeAssessmentsCount` and `activeInterventionsCount` (number, optional). That drops `id`, `sub`, `isSynced` and `audit`. A missing count shows "0 Ongoing" (AC-9), and an empty or null field shows "—" (AC-6). The `PUT` answer is not parsed, because the page reads the profile again.
**ADR:** ADR-0014

### D5. The form uses React Hook Form with a Zod schema
**Choice:**
- `react-hook-form` and `@hookform/resolvers` are installed. This is the first v3 form, and ADR-0012 names the pair. Each version is exact and published at least 7 days earlier (ADR-0017).
- `profileFormSchema` keeps v2's rules: `employeeId` required and at most 50 characters, `department` required and at most 100, `phone` required and at most 20, `position` at most 100, `about` at most 2000, each value trimmed. The error texts come from i18n.
- Name, email and role are disabled `TextField`s outside the form values (AC-10).
- "Save" is disabled while the form is invalid or the mutation is pending (AC-12, `mode: 'onChange'`).
- The body sends the five fields (AC-11). A failed save shows an `Alert` with `accountInformation.edit.saveError`, and the form stays mounted with its values (AC-13).

**ADR:** ADR-0012, ADR-0017

### D6. Unsaved changes: the form's own dirty state and a MUI Dialog
**Choice:** "Cancel" closes at once when `formState.isDirty` is false (AC-14). Otherwise it opens `ConfirmDialog` with v2's texts: title "Unsaved changes", text "You have unsaved changes. If you leave now, they will be lost.", and the buttons "Discard changes" and "Keep editing". Discard closes the form without a request (AC-15); Keep editing closes only the dialog (AC-16). The dialog lives in the feature, and it moves to `src/shared/` when a second feature needs it.
**Validation round 2:** the dialog is the generic `ConfirmDialog` (title, message, confirm and cancel texts), drawn as v2's shared `ModalDeleteConfirmationComponent` with the tokens of `labels.confirmDialog`: a white header, a divider, a grey body with the red warning icon, and a white footer with a plain cancel and a red pill confirm, all in Inter. `index.html` loads Inter with v2's weights (400, 500, 700). It replaces `UnsavedChangesDialog`; v2 also uses this dialog to confirm deletions, which is why it is generic.

### D7. The page's look comes from v2's SCSS, through the theme
**Choice:** `palette.labels` gains a `profile` group (`ProfileTokens`) with v2's values:
- **Sections:** white, radius 16px, padding 32px, gap 24px, page padding 24px 0 16px.
- **Text:** title color `#1e293b`, label color `#64748b`, About color `#475569`, divider `#f3f4f6`. Labels are 12px, weight 600, letter spacing 0.04em, uppercase. Values are 14px, weight 500 in the card and 600 in a tile.
- **Avatar:** 96px with initials at 24px bold, white. The online dot is 16px `#22c55e` with a 2px white border, at 2px from the edge. The color list is v2's `AVATAR_COLORS`.
- **Name and email:** name 24px bold with line height 36px; email 14px.
- **Tiles:** 40px square with radius 10px and a 22px icon. The tones are blue `#dbeafe`/`#2563eb`, green `#d1fae5`/`#047857` and purple `#f3e8ff`/`#9333ea`. The icons are `WorkIcon`, `AssignmentTurnedInIcon` and `VolunteerActivismIcon`.
- **Form:** the read-only fields use border `#e2e8f0` and text `#94a3b8`.

**Breakpoints:**
- Layout: v2 goes from two columns (`minmax(320px,1fr) minmax(0,3fr)`) to one column at 1100px. The theme's closest breakpoint is `md` (1024px), so v3 uses two columns from 1024px (AC-17, AC-18).
- Tiles: v2 shows two columns down to 700px; v3 shows them from `sm` (768px).

**Font (validation round 1):** v3's theme named Roboto but `index.html` never loaded it, so v3 showed the system font and v2's bold labels and titles looked lighter. `index.html` now loads Roboto with v2's link and weights (300, 400, 500). The fix applies to every v3 screen, which brings Home and the shell closer to v2 too.
**ADR:** ADR-0016

### D8. A Guest reads, an ERAS role edits
**Choice:** `canEdit = canAccess(roles, ['administrator', 'officer', 'professional'], roleNames)`, the same test `HomePage` uses for `isGuest`. A Guest gets the card with no "Edit" button (AC-22), plus the summary (AC-20).

### D9. The card shows the role the backend stores
**Choice:** the Role value is `profile.role` as `GET me/profile` returns it, as v2 does (AC-4, AC-5). After the sync this matches the token's role.

## Changes by layer

### Frontend v3 (`ERAS-FE-React/`)

| Piece | Change | Files | ACs |
|---|---|---|---|
| Dependencies | add `react-hook-form`, `@hookform/resolvers` (exact, ≥ 7 days old) | `package.json`, `package-lock.json` | AC-10..AC-13 |
| Core auth | `primaryRole()`, `isExcluded()` | `src/core/auth/access.ts` | AC-3, AC-19, AC-20 |
| Route | `excludedRoles`, `userMenu` on `AppRoute`; the account route; `RoleGuard` gets `excludedRoles` | `src/app/routing/routes.tsx`, `src/app/routing/RoleGuard.tsx` | AC-1..AC-3, AC-19, AC-20 |
| Shell | `UserMenu` lists `userMenu` routes; `AppShell` passes `routes`; `roleLabelKey` on `primaryRole` | `src/app/shell/UserMenu.tsx`, `AppShell.tsx`, `role-label.ts` | AC-1..AC-3, AC-20 |
| Theme | `labels.profile` tokens | `src/app/theme.ts` | AC-4, AC-8, AC-17 |
| Texts | `accountInformation.*`, `shell.userMenuItems.accountInformation`, `shell.titles.accountInformation` in en, es, pt-BR | `src/core/i18n/en.ts`, `es.ts`, `pt-BR.ts` | all |
| Types / schemas / API | `MyProfile`, `UpdateMyProfileBody`; `myProfileSchema`; `syncUser`, `getMyProfile`, `updateMyProfile` | new `src/features/account-information/types.ts`, `schemas.ts`, `api.ts` | AC-4, AC-9, AC-11, AC-21 |
| Hooks | `useMyProfile`, `useUpdateMyProfile` | new `use-my-profile.ts`, `use-update-my-profile.ts` | AC-7, AC-11, AC-13, AC-21 |
| Helpers | `displayValue()` ("—"), `initials()`, `avatarColor()` | new `display-value.ts`, `avatar.ts` | AC-4, AC-6 |
| Components | `AccountInformationPage`, `ProfileAvatar`, `ProfileCard`, `InfoTile`, `ProfileSummary`, `ProfileEditForm`, `ConfirmDialog`; `profileFormSchema` in `profile-form.ts` | new files under `src/features/account-information/` | AC-4..AC-18, AC-20..AC-22 |

## API contract

No API change. v3 uses these existing endpoints:

| Endpoint | Policy | Request | Response | Status codes the page handles |
|---|---|---|---|---|
| `POST api/v1/users/sync` | authenticated | empty | ignored | any (a failure is ignored) |
| `GET api/v1/users/me/profile` | authenticated | none | `MyProfileDTO` | 200; any other answer is the load error (AC-7) |
| `PUT api/v1/users/me/profile` | `AnyErasRole` | `{ employeeId, department, phone, position, about }` | `ErasUserDTO` (not read) | 200; any other answer is the save error (AC-13) |

- **v3 types:** `src/features/account-information/types.ts` mirrors only the fields used (ADR-0014).
- **Ownership:** the backend reads and saves the caller's own row, taken from the token. The page never sends a user id.

## Data and migration

No schema change.

## Test strategy

All tests are Vitest + React Testing Library + MSW, and render the real route table with `renderWithProviders` (`src/test/render.tsx`). MSW handlers for sync, `GET` and `PUT` go in a new `src/features/account-information/test-handlers.ts`.

| AC | Side | File | Planned test (file › name) |
|---|---|---|---|
| AC-1 | FE-React | page | `AccountInformationPage.test.tsx` › `[704-port-account-information-to-v3/AC-1] an officer opens the page from the user menu` |
| AC-2 | FE-React | page | `AccountInformationPage.test.tsx` › `[704-port-account-information-to-v3/AC-2] an administrator opens the page from the user menu` |
| AC-3 | FE-React | shell | `src/app/shell/AppShell.test.tsx` › `[704-port-account-information-to-v3/AC-3] a professional has no Account and Information option` |
| AC-19 | FE-React | routing | `src/app/routing/routing.test.tsx` › `[704-port-account-information-to-v3/AC-19] a professional who opens the address gets access denied without a profile request` |
| AC-20 | FE-React | page | `AccountInformationPage.test.tsx` › `[704-port-account-information-to-v3/AC-20] a guest opens the page with the card and the summary` |
| AC-4 | FE-React | page | `AccountInformationPage.test.tsx` › `[704-port-account-information-to-v3/AC-4] the profile card shows the saved profile` |
| AC-22 | FE-React | page | `AccountInformationPage.test.tsx` › `[704-port-account-information-to-v3/AC-22] a guest sees the card without Edit` |
| AC-5 | FE-React | page | `AccountInformationPage.test.tsx` › `[704-port-account-information-to-v3/AC-5] the administrator's role is shown` |
| AC-6 | FE-React | page | `AccountInformationPage.test.tsx` › `[704-port-account-information-to-v3/AC-6] empty fields show a dash` |
| AC-7 | FE-React | page | `AccountInformationPage.test.tsx` › `[704-port-account-information-to-v3/AC-7] a failed load shows the error and no Edit` |
| AC-21 | FE-React | page | `AccountInformationPage.test.tsx` › `[704-port-account-information-to-v3/AC-21] the page syncs the user before reading the profile` |
| AC-8 | FE-React | page | `AccountInformationPage.test.tsx` › `[704-port-account-information-to-v3/AC-8] the summary shows position and counts` |
| AC-9 | FE-React | page | `AccountInformationPage.test.tsx` › `[704-port-account-information-to-v3/AC-9] missing counts show zero` |
| AC-17 | FE-React | page | `AccountInformationPage.test.tsx` › `[704-port-account-information-to-v3/AC-17] two columns on a wide screen` |
| AC-18 | FE-React | page | `AccountInformationPage.test.tsx` › `[704-port-account-information-to-v3/AC-18] one column on a narrow screen` |
| AC-10 | FE-React | form | `ProfileEditForm.test.tsx` › `[704-port-account-information-to-v3/AC-10] edit opens the form with the current values` |
| AC-11 | FE-React | form | `ProfileEditForm.test.tsx` › `[704-port-account-information-to-v3/AC-11] saved values are shown after saving` |
| AC-12 | FE-React | form | `ProfileEditForm.test.tsx` › `[704-port-account-information-to-v3/AC-12] save is disabled while a required field is empty` |
| AC-13 | FE-React | form | `ProfileEditForm.test.tsx` › `[704-port-account-information-to-v3/AC-13] a failed save keeps the form open with a message` |
| AC-14 | FE-React | form | `ProfileEditForm.test.tsx` › `[704-port-account-information-to-v3/AC-14] cancel without changes closes the form` |
| AC-15 | FE-React | form | `ProfileEditForm.test.tsx` › `[704-port-account-information-to-v3/AC-15] discarding unsaved changes sends nothing` |
| AC-16 | FE-React | form | `ProfileEditForm.test.tsx` › `[704-port-account-information-to-v3/AC-16] keep editing leaves the form open` |

- The page and form files are under `src/features/account-information/`.
- **Layout checks:** AC-17 and AC-18 use `setViewportWidth(1280)` and `setViewportWidth(390)` and assert the grid's column template on the page's layout container, as the Home and shell tests do.
- **Untagged helper tests:** `access.test.ts` (`primaryRole`, `isExcluded`), `avatar.test.ts`, `display-value.test.ts`, `api.test.ts` (the schema drops unknown keys). The existing `role-label.test.ts` must still pass unchanged.

Coverage gate: FE-React ≥ 15% (AGENTS.md §8.7).

## Risks / Trade-offs

- **The page syncs on every opening**, one extra `POST` each time. → It is cheap and idempotent, and v2 does the same per session. It goes away when the sync moves to start-up (Follow-ups).
- **`RoleGuard` and `routes.tsx` are shared by every screen**, so the change could affect other routes. → `excludedRoles` is optional and absent on every other route, and the existing routing tests must stay green.
- **The breakpoint differs from v2:** v2 changes layout at 1100px, v3 at 1024px. → This comes from ADR-0016's breakpoints and only affects screens 1024 to 1099px wide. `/sdd-validate-impl` checks it against v2.
- **A new dependency** (`react-hook-form`). → ADR-0012 already chose it, and the versions follow ADR-0017.

## Follow-ups

- Move `POST users/sync` to v3's start-up, as v2 does at sign-in, and drop it from this page (D3).
- ERAS#705 removes `excludedRoles: ['professional']` from this route and adds the professional info branch to `AccountInformationPage`, reusing `InfoTile`. If no route uses `excludedRoles` after that, it can be removed.
- v2's user menu also lists "Platform settings" for some roles. The new `userMenu` route entry is where its v3 port goes.
