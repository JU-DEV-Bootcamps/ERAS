# Proposal

**Status:** Approved
**Plan:** Approved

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
- `account-information`: replaces the v3 menu requirement with one that includes the Professional, and the v3 profile edit requirement with one that drops Position for the Professional (REMOVED + ADDED); adds the v3 professional info section and its edit form. The v2 requirements do not change.

## Impact

- **Submodules:** FE-React
- **Roles / who can do what:** in v3, the "ERAS Professional" can now open their own Account & Information page (change 704 denied it) and edit their own profile and professional info, as in v2. Every other role is unchanged.
- **API contract:** none. v3 starts calling the existing `GET` and `PUT` `api/v1/users/me/professional-profile` (Professional only) besides the profile endpoints of change 704.
- **Data / migration:** no.
- **Depends on change 704** (`704-port-account-information-to-v3`): this change modifies requirements that 704 adds, so 704 must be archived before this one. Its tests for 704's AC-1, AC-2, AC-20 and AC-10..AC-13 are re-tagged to this change's AC-1, AC-2, AC-5 and AC-17..AC-20, and the tests of 704's AC-3 and AC-19 are rewritten as this change's AC-3 and AC-4.

## Assumptions

- A1: A user with several ERAS roles gets the professional info section only when "ERAS Professional" is their first role in v2's order (Administrator, Officer, Professional), as in v2 and change 704.
- A4: The profile card and the professional info section can each be in edit mode on its own, as in v2.
- A5: The two-column and one-column layout of change 704 (AC-17, AC-18 there) applies to the professional info section as the right panel; no new AC.

## Clarifications

### Session 2026-12-07

- Q: Issue ERAS#705 lists Position in the profile form and both counts; v2 shows a professional info section instead. Which does v3 follow? → A: v2: the professional info section replaces the summary, Position is edited only there, no Active Assessments count (AC-6, AC-21: confirmed; marker removed)
- Q: Empty professional fields and a failed load: as v2 (blank, no message) or as change 704? → A: as change 704: "—" for empty Position, Faculty and Office Hours, and "We couldn't load the professional information." with no Edit (AC-8, AC-9: confirmed; former A2 and A3)
- Settled from the code: with no saved professional data the backend returns an empty professional profile, not an error (AC-8); the backend also requires Faculty (AC-12).
- Status after this session: Clarified

### Session 2026-12-08 (structure only, during /sdd-implement)

- Q: Once 704 was archived, `openspec validate` refused the two MODIFIED blocks, because a MODIFIED block must keep every scenario name of the living requirement and 705 renumbers or reverses 704's scenarios. Fix? → A: REMOVED + ADDED: the menu requirement becomes "The user menu opens Account & Information for every role in v3" and the profile edit requirement "The user edits their own profile in v3, Position aside for professionals"; same AC-1..AC-5 and AC-17..AC-21, same behavior; design.md and tasks.md unchanged. The developer kept `Status: Approved` (no behavior change).

## Validation log

### 2026-12-08 – Round 1 (Professional info section, compared with v2)

How to run: start the local stack (`docker compose up --build`, backend on :8080, Keycloak on :18080) and the v3 client with `cd ERAS-FE-React && npm run dev` (http://localhost:5173). Do a hard refresh (Ctrl+F5). Compare with v2 on http://localhost:4200 with the same user. Users: a Professional, an Officer, an Administrator and a Guest. Viewport: wide (≥ 1024px) and narrow (< 1024px). Keep the browser's Network tab open for the "no request" rows.

| Ref | Scenario (steps) | Expected result | Result | Notes |
|---|---|---|---|---|
| AC-1 | Officer: avatar menu > "Account and Information" | The page opens; header title "Account & Information" | ✅ | |
| AC-2 | Administrator: avatar menu > "Account and Information" | Same as AC-1 | ✅ | |
| AC-3 | Professional: avatar menu > "Account and Information" | The page opens; header title "Account & Information" | ✅ | Replaces 704's "no option" check |
| AC-4 | Professional: type /account-and-information in the address bar | The page opens, no access denied; GET me/profile and GET me/professional-profile are sent | ✅ | |
| AC-5 | Guest: avatar menu > "Account and Information" | Profile card and summary panel open; no Edit button | ✅ | |
| AC-6 | Professional: read the right panel | Professional info in place of the summary: Position, Faculty, Office Hours, Active Interventions (a number), Subjects Taught as chips, Courses Currently Teaching as a table, Edit. No summary panel | ✅ | Compare tile colours, chips and table with v2's professional info |
| AC-7 | Officer: read the right panel; check Network | Summary panel with Position and counts; no professional info section; no request to me/professional-profile | ✅ | |
| AC-8 | Professional with an empty professional profile: read the panel | "—" for Position, Faculty and Office Hours; no chip and no course row | ✅ | Needs a Professional with no saved professional data |
| AC-9 | Professional: stop the backend, then open the page | "We couldn't load the professional information." and no Edit in that section | ✅ | |
| AC-10 | Professional: Edit in the professional info section | Form with Position, Faculty (marked *), Office Hours, Subjects Taught (comma separated), Courses (one per line). No Active Interventions field | ✅ | Compare labels and required marks with v2 |
| AC-11 | Professional: change Faculty to "Science" and Subjects Taught to "Algorithms, Networks"; Save; reload | Section back in view mode with the new values; values kept after reload | ✅ | |
| AC-12 | Professional: clear Faculty | "Faculty is required." under the field; Save disabled | ✅ | |
| AC-13 | Professional: change Faculty, stop the backend, Save | "Your professional information could not be saved. Please try again."; form stays with the typed values | ✅ | Compare the message with v2 |
| AC-14 | Professional: Edit, then Cancel with no changes | Form closes at once; no dialog | ✅ | |
| AC-15 | Professional: change Office Hours to "Tue 14:00-16:00", Cancel, "Discard changes" | Dialog with v2's texts; section returns to view mode with the old Office Hours; no PUT in Network | ✅ | Compare the dialog with v2 |
| AC-16 | Professional: change Office Hours, Cancel, "Keep editing" | Dialog closes; form stays with "Tue 14:00-16:00" | ✅ | |
| AC-17 | Officer: profile card > Edit | Employee ID, Department, Phone, Position and About editable; Name, Email and Role disabled | ✅ | |
| AC-18 | Officer: change Department to "Academic Affairs" and Position to "Lead"; Save; reload | Card shows the new Department; summary shows Position "Lead" after reload | ✅ | |
| AC-19 | Officer: Edit, clear Phone | Save disabled | ✅ | |
| AC-20 | Officer: Edit, change Phone, stop the backend, Save | "We couldn't save the profile."; form stays with the typed values | ✅ | |
| AC-21 | Professional: profile card > Edit; Save; check the PUT me/profile body in Network | No Position field; the body has no position key | ✅ | |

Side effects (check each one):
- SE-1: Home and the side menu look and work as before, for every role; the Professional still sees Home.
- SE-2: For the Officer, Administrator and Guest, the profile card, the form and the summary look and work as in 704's round 3.
- SE-3: The Professional still gets access denied on a page their role does not allow.

Different views (check each one):
- V-1: Professional on a wide screen: the professional info is to the right of the profile card. On a narrow screen: one column, the card above the professional info. The tiles go to two columns at ≥ 768px.
- V-2: Spanish and Portuguese: no English text in the professional info section, the form or the dialog.
- V-1 finding (❌, all roles, wide screen): v2's panels fill the height of the content area (`.container` and both sections `height: 100%` above 1100px), with Edit at the bottom; v3's panels end where their content ends. Fix in tasks 1.15 (test) and 1.16 (fix), design D7.
- V-1 change request (developer): the space below the panels should equal the space above them (24px; v2 leaves 16px). Done in tasks 1.17 (test) and 1.18 (fix), design D7; a deliberate difference from v2.
- V-3: Known differences to judge, not to fix here: the Faculty tile tone (`#D1FAE5` in v3, `#E2F1EC` in v2), the icon square size (40px in v3, 42px in v2) and the layout breakpoint (1024px in v3, 1100px in v2).

Approved by richardecos-dev, 2026-12-08: goal achieved, no side effects, no open errors (21/21 AC rows ✅; the V-1 finding and the spacing request of this round were fixed in tasks 1.15–1.18 and checked; SE-3 n.a., no v3 route denies the Professional yet, covered by the role-guard tests in `routing.test.tsx`; the V-3 differences from v2 accepted).

Verified 2026-12-08: no gaps, no drift, gates green (FE-React lint, typecheck, test 154/154 with 98.51% line coverage, build and openspec validate PASS; 21/21 ACs with exactly one tagged test; 21/21 tasks; linked ADRs 0012, 0014, 0015, 0016 Accepted; design D3 amended to match the code, no `enabled` flag).
