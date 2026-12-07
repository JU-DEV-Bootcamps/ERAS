# Proposal

**Status:** Approved
**Plan:** Approved

## Why

ERAS v3 (the React client) has no Account & Information page yet, so an Administrator or a Student Services Officer cannot see or correct their own profile there as they can in v2. This change ports the page for both roles with one shared page, as v2 does. Issue: ERAS#704 and ERAS#703 (sub-issues of ERAS#702)

## What Changes

- The user menu of v3 gains the option "Account and Information", which opens the page "Account & Information".
- The page shows a profile card (initials avatar, full name, email, Employee ID, Department, Phone, Role, About, Edit) and a summary panel (Position, Active assessments and Active interventions as "<n> Ongoing").
- Edit turns the profile card into a form where the user changes Employee ID, Department, Phone, Position and About and saves them; name, email and role stay read-only.
- Cancel with unsaved changes asks for confirmation before discarding them, as in v2.
- The page shows one column on a narrow screen and two columns on a wide one, as in v2.

**Out of scope:** the professional info section of the "ERAS Professional" role and the hiding of its Position field (ERAS#705, next change); "Subjects taught" and photo upload; any backend change; any change to `ERAS-FE` (v2).

## Capabilities

### New Capabilities

### Modified Capabilities
- `account-information`: adds the v3 page, its profile card, summary panel and profile edit form for the Administrator and the Student Services Officer. The existing v2 requirements (professional info, Position for professionals) do not change.

## Impact

- **Submodules:** FE-React
- **Roles / who can do what:** in v3, the "ERAS Administrator", the "ERAS Student Services Officer" and a Guest can open their own profile, as in v2; the "ERAS Professional" cannot open the page in v3 until ERAS#705 adds the professional info section (it keeps v2). No backend change; only the user's own profile is read or saved.
- **API contract:** none; v3 uses the existing user sync request and the existing `GET` and `PUT` of the current user's profile (details go to design.md)
- **Data / migration:** no

## Assumptions

- A3: The edit form keeps v2's rules: Employee ID (at most 50 characters), Department (at most 100) and Phone (at most 20) are required; Position (at most 100) and About (at most 2000) are optional; Save stays disabled while the form is invalid or saving.
- A4: The page title in the header is "Account & Information", as v2's header shows.

## Clarifications

### Session 2026-12-03

- Q: Until ERAS#705, what does an "ERAS Professional" get in v3? → A: no "Account and Information" option and access denied on the page's address; ERAS#705 opens it with the professional info section (AC-3: changed; AC-19: added)
- Q: What does v3 do when saving the profile fails? → A: shows "We couldn't save the profile." and keeps the form open with the typed values; departs from v2, which shows no message (AC-13: changed)
- Q: How does v3 show empty fields? → A: "—" in every empty field of the profile card and the summary panel, as issue ERAS#702 AC 5 asks; departs from v2, whose card shows them blank (AC-6: changed)
- Q: Can a Guest open the page in v3? → A: yes, as in v2, with the profile card and the summary panel (AC-20: added)
- Confirmed from v2 (former A1): the summary counts come from the current user's profile response itself (its active assessments and active interventions counters, computed by the backend), not from the assessments or interventions endpoints the issue names.
- Confirmed from v2 (former A6): a user with several ERAS roles counts as the first of "ERAS Administrator", "ERAS Student Services Officer" and "ERAS Professional" they hold, else Guest; v2 decides the role, and so whether the professional info replaces the summary, in that order, and the v3 header already uses it.
- Direct fix: AC-4 names the online status dot of the avatar, which v2 shows and issue ERAS#702 AC 3 asks for.
- Status after this session: Clarified

### Session 2026-12-03 (raised while planning)

- Q: v3 never asks the backend to sync the user's stored profile (v2 does at sign-in), so a user new to ERAS gets 404 on the profile; what does the page do? → A: the page sends the sync request once when it opens, before reading the profile, and reads it even if the sync fails (AC-21: added). Moving the sync to v3's startup is a follow-up.
- Q: The backend refuses a Guest's save (only ERAS roles may save), so what does a Guest get? → A: the profile card and summary read-only, with no "Edit" button (AC-22: added)
- Status after this session: Clarified (the spec was Approved; it needs a new human approval)

## Validation log

### 2026-12-04 – Round 1 (Officer profile and edit form, compared with v2)

| Ref | Scenario (steps) | Expected result | Result | Notes |
|---|---|---|---|---|
| AC-10 | Open Edit and look at the labels | v2 labels and titles are bold (Roboto 500/700) | ❌ | Roboto was never loaded in index.html. Fixed in 4.9. |
| AC-10 | Look at the required fields | Employee ID, Department and Phone show * | ❌ | No mark. Fixed in 4.7 (tests) and 4.8. |
| AC-12 | Empty Employee ID and leave the field | Message "Employee ID is required." under the field | ❌ | Message was "This field is required", without the field name, and shown only while typing. Fixed in 4.8. |
| AC-10 | Edit form avatar | No online dot, as v2 | ❌ | The dot was shown. Fixed in 4.8. |
| AC-10 | About field | Starts at two rows, as v2 | ❌ | Starts at four rows. Fixed in 4.8. |

Approved: see round 3 (the fixes of this round were checked there).

### 2026-12-04 – Round 2 (Cancel with unsaved changes, compared with v2)

| Ref | Scenario (steps) | Expected result | Result | Notes |
|---|---|---|---|---|
| AC-15 | Change Phone, press Cancel, then "Discard changes" | v2 dialog: white header, grey body with a red warning icon, plain cancel, red pill confirm, Inter | ❌ | Different structure, buttons and font. Fixed in 4.10 (test) and 4.11 (ConfirmDialog, Inter). |
| AC-16 | Change Phone, press Cancel, then "Keep editing" | Same dialog; the form stays open | ❌ | Same dialog. Fixed in 4.11. |

Approved: see round 3 (the fixes of this round were checked there).

### 2026-12-04 – Round 3 (full manual check, pending)

How to run: `cd ERAS-FE-React && npm run dev` (http://localhost:5173). Do a hard refresh (Ctrl+F5) so the fonts load. Compare with v2 on http://localhost:4200 with the same user. Users: Officer (officer@eras.local), Administrator, a Guest, and a Professional. Viewport: wide (≥ 1024px) and narrow (< 1024px).

| Ref | Scenario (steps) | Expected result | Result | Notes |
|---|---|---|---|---|
| AC-1 | Officer: avatar menu > "Account and Information" | The page opens; header title "Account & Information" | ✅ |  |
| AC-2 | Administrator: avatar menu > "Account and Information" | Same as AC-1 | ✅ |  |
| AC-3 | Professional: open the avatar menu | Only name, role and "Log out"; no "Account and Information" | ✅  |  |
| AC-4 | Officer: read the profile card | Initials on v2 colour, online dot, name, email, Employee ID, Department, Phone, Role, About, Edit | ✅ | Compare colours and sizes with v2 |
| AC-5 | Administrator: read the Role | "ERAS Administrator" | ✅ |  |
| AC-6 | Empty fields (a user with empty Department) | "—" in the card and the summary | ✅ |  |
| AC-7 | Simulate a failed load (backend stopped) | "We couldn't load the profile information." and no Edit | ✅ |  |
| AC-8 | Officer: read the summary | Position, "X Ongoing" for assessments and interventions | ✅ | Compare icons and tones with v2 |
| AC-9 | User with no open work | "0 Ongoing" for both counts | ✅ |  |
| AC-10 | Click Edit | Form with Employee ID, Department, Phone, Position, About editable; Name, Email, Role disabled; * on Employee ID, Department, Phone | ✅ | Compare with v2 screenshot |
| AC-11 | Change Department and Position, Save, reload | Values kept after reload; summary Position updated | ✅ |  |
| AC-12 | Empty Phone | Save disabled; "Phone is required." appears when leaving the field | ✅ |  |
| AC-13 | Save with the backend stopped | "We couldn't save the profile." and the form stays with typed values | ✅ | v3 shows a message; v2 does not (approved in clarify) |
| AC-14 | Cancel with no changes | Closes at once, no dialog | ✅ |  |
| AC-15 | Change Phone, Cancel, "Discard changes" | Closes; old Phone shown; no request sent | ✅ | Compare the dialog with v2 screenshot |
| AC-16 | Change Phone, Cancel, "Keep editing" | Dialog closes; form stays with the new Phone | ✅ |  |
| AC-17 | Wide screen (≥ 1024px) | Card left, summary right | ✅ |  |
| AC-18 | Narrow screen (< 1024px) | Card above the summary | ✅ | Known difference: v2 switches at 1100px |
| AC-19 | Professional: type /account-and-information | Access denied page; no profile request | ✅ |  |
| AC-20 | Guest: avatar menu > "Account and Information" | Card and summary open | ✅ |  |
| AC-21 | Open the page as a user with no stored profile | Profile shows after the sync (no load error) | ✅ | Checked with a new Keycloak user with no roles (Guest), signed in to v3 for the first time: the profile showed. |
| AC-22 | Guest: read the card | No Edit button | ✅ |  |

Side effects to check: Home and the side menu still look and work as before (the font now loads on every screen); the Professional still sees Home.

Approved by richardecos-dev, 2026-12-04: goal achieved, no side effects, no open errors (22/22 rows ✅; the fixes of rounds 1 and 2 were checked in this round).

Verified 2026-12-04: no gaps, no drift, gates green (FE-React lint, typecheck, test, build and openspec validate PASS; 22/22 ACs with exactly one tagged test; 32/32 tasks).
