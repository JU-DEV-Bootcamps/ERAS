# Proposal

**Status:** Approved
**Plan:** Approved

## Why

ERAS v3 (`ERAS-FE-React`) has its first module, Home (change `0008-port-home-to-v3`), but no application shell: there is no side menu to move between screens, no header with the screen's title and the signed-in user, and the only "Log out" is a button inside Home. v2 (`ERAS-FE`) wraps every screen in a shell with a side menu, a header and a user menu, and adapts it to mobile screens (capability `mobile-layout`, side `FE`).

Every module ported after Home needs that shell, so it comes next. Issue: none (placeholder `0010`; rename the folder when an issue exists, before approval).

## What Changes

- **A side menu** with the ERAS logo and one entry per screen that v3 has (today only "Home"), filtered by the user's role as in v2. Each later change that ports a screen adds its entry.
- **A header** with the title of the current screen and the signed-in user's name and role.
- **A user menu** in the header with the user's name and role and "Log out". Home's own "Log out" button moves into it.
- **Desktop:** the side menu stays beside the content.
- **Mobile (below 768px):** the side menu is hidden behind a menu button, opens over the content, and closes when the user picks a page or taps outside; the header shows only the menu button, the title and the user menu, as v2 does.

**Out of scope:**
- The screens the menu points to beyond Home, and the "Account and Information" and "Platform Settings" screens of v2's user menu: each comes with its own change, which also adds its menu entry. Until then the menus show no entry for them.
- v2's old side menu and old header, and the feature flags that switch between them (`newSidebar`, `home`); v2's "Use V1" toggle.
- The notifications icon of v2's header, which has no behavior in v2.
- v2's call that registers the signed-in user in the backend at login (`users/sync`). v3 does not make it today; it is backend data, not layout, and gets its own change (decided in the clarifications).
- Any change to `ERAS-FE` or `ERAS-BE`; the existing `mobile-layout` requirements stay with v2.

## Capabilities

### New Capabilities
- `app-shell`: the frame around every v3 screen: the side menu and who sees each entry, the header with the screen's title and the user, the user menu with "Log out", and how the shell adapts to small and large screens.

### Modified Capabilities

## Impact

- **Submodules:** FE-React. `ERAS-FE` and `ERAS-BE` are read-only references.
- **Roles / who can do what:**
  - No new permission. The side menu lists each entry only for the roles v2 lists it for: "Home" for the three ERAS roles, not for a Guest.
  - Every signed-in user, Guest included, can log out from the user menu. On Home this replaces the button of change 0008, so the test of `0008-port-home-to-v3/AC-19` is updated to reach "Log out" through the user menu; that AC's behavior does not change.
- **API contract:** none.
- **Data / migration:** no.
- **Plan:** `design.md` will be needed: the shell wraps the route table of v3 and moves Home's "Log out".

## Assumptions

- A1: v3 ports v2's current shell: the new side menu (logo and a list of entries, with no collapse button) and the second header. v2's older shell is not ported.
- A2: The header's title is the title of the current screen as v2 names it ("Home" for Home). "Access denied" and "Page not found" are shown inside the shell, with no title in the header.
- A3: The user's name is the first and last name of their signed-in profile; the role shown is "ERAS Administrator", "ERAS Student Services Officer", "ERAS Professional" or "Guest", as in v2, translated like every v3 text.
- A4: Every new text is in English, neutral Spanish and Brazilian Portuguese, as every v3 text is.

## Clarifications

### Session 2026-11-24

- Q: Should the menus show v2's entries whose screens v3 does not have yet? → A: no; only the screens v3 has (today "Home"), and each change that ports a screen adds its entry (AC-1: changed)
- Q: Should this change register the user in the backend at login, as v2 does with `users/sync`? → A: no; it stays out of scope and gets its own change (no AC change)
- Status after this session: Clarified

## Validation log

### 2026-11-24 – Round 1

Manual check of the v3 shell. Run: `npm run dev` in `ERAS-FE-React` and open http://localhost:5173, with the backend reachable as in change 0008. Users: `admin@eras.local`, `officer@eras.local`, `professional@eras.local`, `guest@eras.local`. Compare each screen with v2 at http://localhost:4200.

| Ref | Scenario (steps) | Expected result | Result (✅/❌/n.a.) | Notes |
|---|---|---|---|---|
| AC-1 | Log in as the Officer on a wide window | Side menu with the ERAS logo and only the entry "Home" | ✅ | The logo is not totaly visible, could be because the background of the layout is white |
| AC-2 | Open `/xyz` ("Page not found"), then pick "Home" | Home opens at `/home` and its entry is marked | ✅ | |
| AC-3 | Log in as the Guest | Side menu with the logo and no "Home" entry | ✅ | Private window per user |
| AC-4 | Officer on a wide window | Header with "Home", the user's name and "ERAS Student Services Officer" | ✅ | |
| AC-5 | Guest on a wide window | Header with the user's name and "Guest" | ✅ | |
| AC-6 | Open the user menu and choose "Log out" | The menu shows name and role; the session ends | ✅ | |
| AC-7 | Look at Home | No "Log out" outside the user menu | ✅ | |
| AC-8 | Window of 1280px | Side menu always beside the content, no menu button | ✅ | |
| AC-9 | DevTools device mode at 375px | No side menu, content full width; header with menu button, title and user menu, without name or role | ✅ | |
| AC-10 | At 375px, press the menu button | The side menu opens over the content | ✅ | |
| AC-11 | At 375px on `/xyz`, open the menu and pick "Home" | Home opens and the menu closes | ✅ | |
| AC-12 | At 375px with the menu open, tap outside it | The menu closes and the screen does not change | ✅ | |

Side effects and other views to check in this round:
- Home (change 0008) still shows its three sections and the Guest's empty Home; "Log out" is reached through the user menu.
- "Access denied" and "Page not found" show inside the shell, with no title in the header.
- Change the browser language to Spanish and Portuguese: the menu, the header and the role follow it.
- Visual parity with v2: the side menu (colour, logo, entries, active entry) and the header (title, name and role, icons, height).

**Round 1 result (developer, 2026-11-24): request changes.** The developer marked every AC row ✅ (AC-1 to AC-12): no functional failure. They ask for eight visual changes, so the shell looks like v2; the values come from v2's `sidebar.component-v2.scss`, `layout.component.scss`, `header-v2.component.scss` and `styles/utils/index.scss`:
1. Side menu background `#117473` instead of white.
2. The logo shows on that background (white, with "Early Risk Assistance Solution"), with 24px × 20px padding and a white line at 25% opacity below it.
3. Entries in white, 15px, weight 500, with white rounded icons.
4. The active entry with background `#144d4d`, 8px corners, 56px high and 95% wide; on hover `rgba(#135b5c, 0.5)`.
5. Header title 28px, weight 500, colour `#144d4d`.
6. User name 14px, weight 600, colour `#313030`, and role 14px, weight 450, colour `#605e5e`, left-aligned, one above the other.
7. The user icon in `#144d4d`.
8. Header 84px high with a bottom border `#d1d0d0`; 64px on a screen below 768px.

### 2026-11-24 – Round 2

Manual check after the round 1 visual changes (tasks 2.13 to 2.15). Run as in Round 1: `npm run dev` in `ERAS-FE-React`, http://localhost:5173, with the backend reachable as in change 0008. Compare each screen with v2 at http://localhost:4200. Only the ACs these changes affect are listed; the AC rows of round 1 that were not re-checked stay as they were.

| Ref | Scenario (steps) | Expected result | Result (✅/❌/n.a.) | Notes |
|---|---|---|---|---|
| AC-1 | Log in as the Officer on a wide window | Side menu with the ERAS logo and only "Home"; background `#117473` as v2 | ✅ | Round 1 points 1 and 2 |
| AC-2 | Pick "Home" from the side menu | The active entry is `#144d4d` with rounded corners, 56px high | ✅ | Round 1 point 4 |
| AC-3 | Log in as the Guest | Side menu with the logo and no "Home" entry | ✅ | |
| AC-4 | Officer on a wide window | Title "Home" in `#144d4d` at 28px; name and role left-aligned, one above the other | ✅ | Round 1 points 5 and 6 |
| AC-5 | Guest on a wide window | Name and "Guest" left-aligned | ✅ | Round 1 point 6 |
| AC-6 | Open the user menu and choose "Log out" | The user icon is a 32px circle in `#144d4d` with a white outlined person, as v2 | ✅ | Round 1 point 7 and the icon note below |
| AC-8 | Window of 1280px | Side menu beside the content; header 84px high with a `#d1d0d0` bottom border | ✅ | Round 1 point 8 |
| AC-9 | DevTools device mode at 375px | Header 64px high with the menu button, title and user icon | ✅ | Round 1 point 8 |
| AC-10 | At 375px, press the menu button | The side menu opens over the content with the v2 colours | ✅ | |
| AC-11 | At 375px, open the menu and pick "Home" | Home opens and the menu closes | ✅ | |
| AC-12 | At 375px with the menu open, tap outside it | The menu closes and the screen does not change | ✅ | |

Visual points to compare with v2 (round 1 items 1 to 8). Round 2 also checks the user icon: v2 draws a 32px circle with `#144d4d` background and a person outline in white (`avatarPlaceholder.svg`), while v3 shows a filled `AccountCircle`. The notification bell of v2's header is a decorative icon with no behaviour; it is not added, as the proposal's Out of scope says.

**Round 2 request (developer, 2026-11-24): change the user icon now, within this round.** v3 shows a filled `AccountCircle` (35px) on a light grey round button; v2 shows a 32px circle filled with `#144d4d` and a person outline in white (`avatarPlaceholder.svg`, 23 × 21px). The developer had reported it before the round started, so it is fixed in this round (task 2.16) instead of opening a third one.

**Round 2 result:** approved; every row ✅ (AC-1 to AC-6, AC-8 to AC-12), with the user icon fixed within the round.

Approved by richardecos-dev, 2026-11-24

Verified 2026-11-24: no gaps, no drift, gates green
