# Design

## Context

Change 704 (`704-port-account-information-to-v3`, code in ERAS-FE-React PR #12, not yet in `develop`) built the v3 page `src/features/account-information/` for every role but the Professional. This change opens it to the Professional and adds v2's professional info section. See `proposal.md` for why and `specs/account-information/spec.md` for AC-1..AC-21.

What 704 gives, and this change reuses (paths in `ERAS-FE-React/`):
- `src/app/routing/routes.tsx`: the route `/account-and-information` with `roles: []` and `excludedRoles: ['professional']`; `RoleGuard` and `UserMenu` both honour `excludedRoles` through `canOpen()` in `src/core/auth/access.ts`.
- `src/core/auth/access.ts` `primaryRole()`: v2's role order (Administrator → Officer → Professional → Guest).
- `AccountInformationPage.tsx`: the two-column grid, the profile `Panel` and the summary `Panel`, `canEdit` for the card.
- `InfoTile.tsx` (icon square in a tone, uppercase label, value), with the tones `blue`, `green`, `purple` of `palette.labels.profile.tile.tones` in `src/app/theme.ts`.
- `ProfileEditForm.tsx` + `profile-form.ts` (`createProfileFormSchema`, `profileFormValues`): React Hook Form + Zod, "Save" disabled while invalid, the save error `Alert`, `ConfirmDialog` for unsaved changes.
- `display-value.ts` ("—"), `api.ts` / `schemas.ts` / `types.ts` (the Zod `parse` pattern), `use-my-profile.ts` / `use-update-my-profile.ts` (TanStack Query), `test-handlers.ts` (MSW).

v2 reference (`ERAS-FE/src/app/modules/profile/components/account-information/`): `account-information.component.html` shows `app-professional-info` (or its edit form) in place of `app-profile-summary` when `isProfessional()`; `professional-info/` and `professional-info-edit-form/` hold the section; `profile-edit-form` drops Position for a Professional.

Backend, used as is (`ERAS-BE/src/Eras.Api/Controllers/UsersController.cs`, base `api/v1/users`):
- `GET me/professional-profile` and `PUT me/professional-profile`, policy `ErasPolicies.ProfessionalOnly` (other roles get 403). `ProfessionalProfileDTO`: `position`, `faculty`, `officeHours`, `subjectsTaught: string[]`, `courses: { code, name }[]`. With nothing saved yet, `GET` returns an empty profile, not 404 (AC-8). `PUT` takes the whole profile, position included, and returns it.
- `ProfessionalProfileValidator`: Faculty required (≤ 200), Office Hours ≤ 200, each subject ≤ 200, course code required (≤ 20), course name required (≤ 200). A rule broken there comes back as an error, which the form shows as the save error (AC-13).
- `UpdateUserProfileCommandHandler` already keeps the stored Position of a Professional whatever `PUT me/profile` sends; v3 still sends none (AC-21), as v2.

## Goals / Non-Goals

**Goals:**
- Open the page to the Professional (AC-1..AC-5) and show the professional info section in place of the summary (AC-6..AC-9).
- The professional info form with v2's fields and rules (AC-10..AC-16), and the profile form without Position for the Professional (AC-17..AC-21).
- Reuse 704's pieces; the new pieces do not know the role, as in 704's D1.

**Non-Goals:**
- Removing the now unused `excludedRoles` mechanism (Follow-ups).
- Length checks in the professional info form that v2 does not have; the backend's rules stand behind the save error.

## Decisions

### D1. The route stops excluding the Professional
**Choice:** delete `excludedRoles: ['professional']` from the `/account-and-information` route in `routes.tsx` and update its comment. `RoleGuard` and `UserMenu` then let the Professional through with no other change (AC-3, AC-4). The `excludedRoles` support itself stays, unused, as 704's follow-up allowed.
**Alternative:** also remove `excludedRoles` from `AppRoute`, `RoleGuard`, `UserMenu` and `access.ts` now. → A refactor of shared routing code that no AC needs (principle 7); listed under Follow-ups.

### D2. The page picks the right panel by the primary role
**Choice:** `AccountInformationPage` computes `isProfessional = primaryRole(roles, roleNames) === 'professional'`. When true, the right `Panel` (labelled "Professional information") holds the new `ProfessionalInfoSection`; otherwise it keeps `ProfileSummary` (AC-6, AC-7). The same flag goes to `ProfileEditForm` as `showPosition={!isProfessional}` (AC-21). The page keeps one `isEditing` state for the card and the section has its own, so each panel edits on its own, as in v2 (A4).
**Alternative:** `canAccess(roles, ['professional'])`. → It is true for an Administrator who also holds the Professional role, while v2 shows that user the summary (A1).

### D3. Professional profile: one query, asked only by the Professional's section, and one mutation
**Choice:**
- `api.ts` gains `getMyProfessionalProfile(client, signal)` (`GET /users/me/professional-profile`, parsed by `professionalProfileSchema`) and `updateMyProfessionalProfile(client, body)` (`PUT /users/me/professional-profile`, answer not read).
- New `use-my-professional-profile.ts`: `useQuery` with key `['account-information', 'professional-profile']`, `refetchOnWindowFocus: false`, as `useMyProfile`, and no `enabled` flag: only `ProfessionalInfoSection` calls it, and the page mounts that section only when `isProfessional` (D2). A non-professional therefore never sends the request, which the backend would refuse with 403 anyway (AC-7). (Amended during `/sdd-verify`: the plan first named an `enabled` flag, which the mounting rule makes redundant.)
- New `use-update-my-professional-profile.ts`: `useMutation` that invalidates that key on success, so the section shows what the backend stored (AC-11).
- `professionalProfileSchema` reads `position`, `faculty`, `officeHours` as `string | null`, optional, and `subjectsTaught` and `courses` as arrays defaulting to `[]`; a missing value shows "—" or no chip / row (AC-8).
**Alternative:** fetch inside `useMyProfile`. → It would couple two endpoints with different policies in one query and a failure of one would hide the other (AC-9 vs 704's AC-7).
**ADR:** ADR-0014, ADR-0015

### D4. The professional info section: view and edit, from small pieces
**Choice:** new files under `src/features/account-information/`:
- `ProfessionalInfoSection.tsx`: owns the query and the `isEditing` state; shows the view, the edit form, the loading state or the load error "We couldn't load the professional information." with no Edit (AC-9).
- `ProfessionalInfo.tsx`: four `InfoTile`s in a two-column grid as v2's `.info-grid`: Position (`CloudDoneIcon`, blue), Faculty (`SchoolIcon`, green), Office Hours (`ScheduleIcon`, new `yellow` tone), Active Interventions (`AssignmentTurnedInIcon`, purple) from `MyProfile.activeInterventionsCount` (0 when missing), read-only; then "Subjects Taught" as chips and "Courses Currently Teaching" as a table (Course Code, Course Name); then "Edit" (AC-6, AC-8).
- `ProfessionalInfoEditForm.tsx` + `professional-form.ts`: React Hook Form + Zod as 704's D5. Fields: Position, Faculty (required, message "Faculty is required." from the existing `accountInformation.edit.required`), Office Hours, Subjects Taught (multiline, "comma separated") and Courses (multiline, "one per line: CODE - Course Name"), v2's labels. `toProfessionalBody()` splits subjects on commas and courses on lines and the first " - ", trimming and dropping blanks, as v2's `parseSubjects` / `parseCourses` (AC-10, AC-11). "Save" disabled while invalid or pending (AC-12); a failed save shows v2's "Your professional information could not be saved. Please try again." and keeps the form (AC-13). Cancel: closes at once when not dirty, otherwise 704's `ConfirmDialog` with the same unsaved-changes texts (AC-14..AC-16).
**Alternative:** generalise `ProfileEditForm` to take a field list. → The two forms differ in fields, parsing, endpoint and messages; a shared form would be a configuration engine for two callers. The shared parts (`ConfirmDialog`, `InfoTile`, `displayValue`, theme tokens) are already reused.
**ADR:** ADR-0012, ADR-0016

### D5. The profile form drops Position for the Professional
**Choice:** `ProfileEditForm` gets `showPosition: boolean`. `createProfileFormSchema` and `profileFormValues` take the same flag and leave `position` out when false; `UpdateMyProfileBody.position` becomes optional, so the body has no `position` key (AC-21). The page passes `true` for every other role, so AC-17..AC-20 keep their behaviour.
**Alternative:** send the stored position unchanged. → The backend ignores it anyway, but v2 and AC-21 say no position value is sent.

### D6. Theme and texts
**Choice:**
- `src/app/theme.ts`: `ProfileTone` gains `yellow` (`#FEF9C3` / `#854D0E`, v2's `.icon-yellow`); `ProfileTokens` gains `professional` with v2's values: section gap 28px, tile grid gap 24px 32px, section title 500 weight with letter spacing -0.04em and 16px below, chip padding 6px 14px, radius 999px, `#DBEAFE` / `#1E40AF`, 10px gap; table header `#F8FAFC` with 12px 16px padding, cell 14px 16px padding with top border `#F1F5F9`, 8px end radius, course code weight 600.
- `src/core/i18n/en.ts`, `es.ts`, `pt-BR.ts`: `accountInformation.professional.*` (region label, the four labels, the two section titles, the two table headers, the five form labels, `loadError`, `saveError`, `edit`).
**ADR:** ADR-0016

### D7. The panels fill the content height on a wide screen (validation round 1)
**Choice:** v2's `.container` and both sections have `height: 100%` above 1100px, so the panels reach the bottom of the content area and Edit sits at the bottom; below that, `height: auto`. In v3 the shell's content column already spans the screen height, but it is not a flex container, so `AccountInformationPage` gives its grid `minHeight: calc(100vh - <palette.labels.shell.header.height>)` on a wide screen only (`md`, design D7 of 704) and nothing on a narrow one. The grid's single row stretches, the panels with it, and the card and section push Edit down as they already do. It applies to every role, since the layout is shared.
**Alternative:** make the shell's content column a flex column and let the page grow. → It changes the shared shell for one page; the page-only rule reads the same header token the shell uses.
**Spacing (developer's request, same round):** v2's page padding is `24px 0 16px`; v3 uses `24px 0` (`labels.profile.page.padding`), so the space below the panels equals the space above them. A deliberate difference from v2.
**ADR:** ADR-0016

## Changes by layer

### Frontend v3 (`ERAS-FE-React/`)

| Piece | Change | Files | ACs |
|---|---|---|---|
| Route | drop `excludedRoles: ['professional']` from `/account-and-information` | `src/app/routing/routes.tsx` | AC-1..AC-5 |
| Theme | `yellow` tone, `labels.profile.professional` tokens | `src/app/theme.ts` | AC-6 |
| Texts | `accountInformation.professional.*` in en, es, pt-BR | `src/core/i18n/en.ts`, `es.ts`, `pt-BR.ts` | AC-6..AC-16 |
| Types / schemas / API | `ProfessionalProfile`, `UpdateMyProfessionalProfileBody`; `professionalProfileSchema`; `getMyProfessionalProfile`, `updateMyProfessionalProfile`; `UpdateMyProfileBody.position` optional | `types.ts`, `schemas.ts`, `api.ts` under `src/features/account-information/` | AC-6, AC-8, AC-11, AC-21 |
| Hooks | `useMyProfessionalProfile`, `useUpdateMyProfessionalProfile` | new `use-my-professional-profile.ts`, `use-update-my-professional-profile.ts` | AC-6, AC-7, AC-9, AC-11, AC-13 |
| Form rules | `createProfessionalFormSchema`, `professionalFormValues`, `toProfessionalBody`; `showPosition` in `createProfileFormSchema` / `profileFormValues` | new `professional-form.ts`; `profile-form.ts` | AC-10..AC-12, AC-21 |
| Components | `ProfessionalInfoSection`, `ProfessionalInfo`, `ProfessionalInfoEditForm` (new); `AccountInformationPage` picks the right panel; `ProfileEditForm` gets `showPosition` | `src/features/account-information/` | AC-6..AC-21 |
| Test support | MSW handlers for `GET` / `PUT me/professional-profile` and a `professionalProfile()` builder | `test-handlers.ts` | all |

## API contract

No API change. v3 starts using these existing endpoints:

| Endpoint | Policy | Request | Response | Status codes the page handles |
|---|---|---|---|---|
| `GET api/v1/users/me/professional-profile` | `ProfessionalOnly` | none | `ProfessionalProfileDTO` | 200; any other answer is the load error (AC-9) |
| `PUT api/v1/users/me/professional-profile` | `ProfessionalOnly` | `{ position, faculty, officeHours, subjectsTaught: string[], courses: { code, name }[] }` | `ProfessionalProfileDTO` (not read) | 200; any other answer is the save error (AC-13) |

- **v3 types:** `types.ts` mirrors only those fields (ADR-0014).
- **Ownership:** the backend reads and saves the caller's own profile from the token; the page sends no user id.

## Data and migration

No schema change.

## Test strategy

Vitest + React Testing Library + MSW, rendering the real route table with `renderWithProviders` (`src/test/render.tsx`), as 704. The ACs that 704's tests already prove are **re-tagged** (only the tag changes); AC-3 and AC-4 rewrite 704's AC-3 and AC-19 tests, whose behaviour flips.

| AC | Side | Layer / project | Planned test (file › name) |
|---|---|---|---|
| AC-1 | FE-React | page | `src/features/account-information/AccountInformationPage.test.tsx` › `[705-port-professional-account-information-to-v3/AC-1] an officer opens the page from the user menu` (re-tag of 704/AC-1) |
| AC-2 | FE-React | page | `AccountInformationPage.test.tsx` › `[705-port-professional-account-information-to-v3/AC-2] an administrator opens the page from the user menu` (re-tag of 704/AC-2) |
| AC-3 | FE-React | shell | `src/app/shell/AppShell.test.tsx` › `[705-port-professional-account-information-to-v3/AC-3] a professional opens the page from the user menu` (replaces 704/AC-3) |
| AC-4 | FE-React | routing | `src/app/routing/routing.test.tsx` › `[705-port-professional-account-information-to-v3/AC-4] a professional who opens the address gets the page and its profile request` (replaces 704/AC-19) |
| AC-5 | FE-React | page | `AccountInformationPage.test.tsx` › `[705-port-professional-account-information-to-v3/AC-5] a guest opens the page with the card and the summary` (re-tag of 704/AC-20) |
| AC-6 | FE-React | page | `AccountInformationPage.test.tsx` › `[705-port-professional-account-information-to-v3/AC-6] a professional sees the professional info instead of the summary` |
| AC-7 | FE-React | page | `AccountInformationPage.test.tsx` › `[705-port-professional-account-information-to-v3/AC-7] an officer sees the summary and no professional info request` |
| AC-8 | FE-React | page | `AccountInformationPage.test.tsx` › `[705-port-professional-account-information-to-v3/AC-8] empty professional info shows dashes and no subjects or courses` |
| AC-9 | FE-React | page | `AccountInformationPage.test.tsx` › `[705-port-professional-account-information-to-v3/AC-9] a failed professional info load shows the error and no Edit` |
| AC-10 | FE-React | form | `src/features/account-information/ProfessionalInfoEditForm.test.tsx` › `[705-port-professional-account-information-to-v3/AC-10] edit opens the professional info form with the current values` |
| AC-11 | FE-React | form | `ProfessionalInfoEditForm.test.tsx` › `[705-port-professional-account-information-to-v3/AC-11] saved professional info is shown after saving` |
| AC-12 | FE-React | form | `ProfessionalInfoEditForm.test.tsx` › `[705-port-professional-account-information-to-v3/AC-12] save is disabled while faculty is empty` |
| AC-13 | FE-React | form | `ProfessionalInfoEditForm.test.tsx` › `[705-port-professional-account-information-to-v3/AC-13] a failed save keeps the professional info form open with a message` |
| AC-14 | FE-React | form | `ProfessionalInfoEditForm.test.tsx` › `[705-port-professional-account-information-to-v3/AC-14] cancel without changes closes the professional info form` |
| AC-15 | FE-React | form | `ProfessionalInfoEditForm.test.tsx` › `[705-port-professional-account-information-to-v3/AC-15] discarding unsaved professional info changes sends nothing` |
| AC-16 | FE-React | form | `ProfessionalInfoEditForm.test.tsx` › `[705-port-professional-account-information-to-v3/AC-16] keep editing leaves the professional info form open` |
| AC-17 | FE-React | form | `src/features/account-information/ProfileEditForm.test.tsx` › `[705-port-professional-account-information-to-v3/AC-17] edit opens the form with the current values` (re-tag of 704/AC-10) |
| AC-18 | FE-React | form | `ProfileEditForm.test.tsx` › `[705-port-professional-account-information-to-v3/AC-18] saved values are shown after saving` (re-tag of 704/AC-11) |
| AC-19 | FE-React | form | `ProfileEditForm.test.tsx` › `[705-port-professional-account-information-to-v3/AC-19] save is disabled while a required field is empty` (re-tag of 704/AC-12) |
| AC-20 | FE-React | form | `ProfileEditForm.test.tsx` › `[705-port-professional-account-information-to-v3/AC-20] a failed save keeps the form open with a message` (re-tag of 704/AC-13) |
| AC-21 | FE-React | form | `ProfileEditForm.test.tsx` › `[705-port-professional-account-information-to-v3/AC-21] a professional's profile form has no position and sends none` |

- The ProfessionalInfoEditForm tests render the page as a Professional and open the section's Edit, as 704's form tests do for the card.
- **Untagged helper tests:** `professional-form.test.ts` (`toProfessionalBody` splits subjects and courses, drops blanks, keeps " - " inside a course name); `api.test.ts` gains a case that `professionalProfileSchema` defaults missing lists to `[]`.
- 704's other tagged tests (its AC-4..AC-9, AC-14..AC-18, AC-21, AC-22) keep their 704 keys: their requirements are not modified here.

Coverage gate: FE-React ≥ 15% (AGENTS.md §8.7).

## Risks / Trade-offs

- [This change sits on 704's unmerged code] → The ERAS-FE-React branch of 705 is cut from `develop` only after PR #12 merges, and this change is archived only after 704 (proposal, Impact).
- [Re-tagging moves 704's keys] → After the re-tag, `check-impl.sh 704-port-account-information-to-v3` would count 0 tests for 704's AC-1, AC-2, AC-3, AC-10..AC-13, AC-19 and AC-20. 704 must be archived (its traceability checked) before 705's implementation lands, which the branch order above already gives.
- [`AccountInformationPage` and `ProfileEditForm` are shared by every role] → `showPosition` defaults to the current behaviour for non-professionals, and 704's tests for the Officer, Administrator and Guest must stay green.
- [The professional green tone differs slightly from v2 (`#E2F1EC` there, `#D1FAE5` in v3's summary tone)] → v3 reuses its existing tone; `/sdd-validate-impl` compares it with v2 and a new tone is added only if the developer asks.
- [A course line without " - " is sent with an empty name and the backend refuses it] → Same as v2; the user sees the save error (AC-13).

## Follow-ups

- Remove the unused `excludedRoles` support (`AppRoute`, `RoleGuard`, `UserMenu`, `canOpen` / `isExcluded` in `src/core/auth/access.ts`) once no route needs it (D1).
- Issue ERAS#705 describes a different page (Position in the profile form, Active Assessments for the Professional); the clarification chose v2. Update the issue text so it matches this change.
