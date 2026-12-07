# Proposal

**Status:** Draft

## Why

In ERAS v3 (the React client) the "ERAS Professional" cannot open Account & Information: change 704 ported the page for the other roles and left the Professional out until its professional info exists. A Professional should see and correct their own profile in v3 as in v2. Issue: ERAS#705 (sub-issue of ERAS#702)

## What Changes

- The v3 user menu offers "Account and Information" to the "ERAS Professional" too, and the page's address no longer shows them the access denied page.
- For the Professional, the page shows the professional info section in place of the summary panel, as in v2: Position, Faculty, Office Hours, Active Interventions (read-only), Subjects Taught, Courses Currently Teaching and Edit.
- Edit in that section opens a form for Position, Faculty (required), Office Hours, Subjects Taught and Courses that saves through the backend, with the same unsaved-changes confirmation as the profile form.
- The Professional's profile edit form has no Position field, because their position is edited in the professional info section, as in v2.
- The profile card, profile edit form, summary panel and layout of change 704 are reused; nothing is duplicated for the Professional.

**Out of scope:** any backend change; any change to `ERAS-FE` (v2); photo upload; an Active Assessments count for the Professional (v2 does not show it in the professional info section).

## Capabilities

### New Capabilities

### Modified Capabilities
- `account-information`: the v3 menu requirement now includes the Professional; the v3 profile edit requirement drops Position for the Professional; adds the v3 professional info section and its edit form. The v2 requirements do not change.

## Impact

- **Submodules:** FE-React
- **Roles / who can do what:** in v3, the "ERAS Professional" can now open their own Account & Information page (change 704 denied it) and edit their own profile and professional info, as in v2. Every other role is unchanged.
- **API contract:** none. v3 starts calling the existing `GET` and `PUT` `api/v1/users/me/professional-profile` (Professional only) besides the profile endpoints of change 704.
- **Data / migration:** no.
- **Depends on change 704** (`704-port-account-information-to-v3`): this change modifies requirements that 704 adds, so 704 must be archived before this one. Its tests for 704's AC-1, AC-2, AC-20 and AC-10..AC-13 are re-tagged to this change's AC-1, AC-2, AC-5 and AC-17..AC-20, and the tests of 704's AC-3 and AC-19 are rewritten as this change's AC-3 and AC-4.

## Assumptions

- A1: A user with several ERAS roles gets the professional info section only when "ERAS Professional" is their first role in v2's order (Administrator, Officer, Professional), as in v2 and change 704.
- A2: Empty Position, Faculty and Office Hours show "—", as the empty fields of change 704 (AC-6 there); v2 shows them blank.
- A3: When the professional profile cannot be loaded, v3 shows "We couldn't load the professional information." and no Edit in that section (AC-9); v2 only logs the error. This follows change 704's load error (AC-7 there).
- A4: The profile card and the professional info section can each be in edit mode on its own, as in v2.
- A5: The two-column and one-column layout of change 704 (AC-17, AC-18 there) applies to the professional info section as the right panel; no new AC.

## Clarifications
