# Proposal

**Status:** Approved
**Plan:** Approved

## Why

ERAS v3 (`ERAS-FE-React`) is a permanent second web client next to v2 (ADR-0012), and its screens are ported from v2 one module at a time. Home is the first. Today v3's Home is a placeholder ("You are signed in.").

v2's Home (`ERAS-FE`, `modules/home-v2`) shows an overview of key figures, the most recent student alerts and the connected services. Until now only its mobile layout was specified (`home-mobile-view`, side `FE`).

This change specifies what Home shows and for whom, so v3 can build it test first. Issue: none (placeholder `0008`; rename the folder when an issue exists, before approval).

## What Changes

- **v3's Home shows four things:**
  - an Overview with three key figures (number of students, polls answered, evaluations), each with its percentage change against the previous period;
  - when the figures were last updated;
  - the 5 most recent alerts;
  - the connected services, the same sections as v2's Home.
- **Who opens Home and what each role sees** is stated per role.
- **Home stays usable when one of its data requests fails.**
- **Layout:** one column below 768px; three columns from 768px.
- **Address:** Home lives at `/home`, and `/` leads there, as in v2 (AC-18).

**Out of scope:**
- The Recent Alerts page that "View All" opens, and any other module. Until a later change ports it, the "View All" link of Home (AC-12) leads to the "not found" screen of v3.
- v2's switch between its old and new Home (feature flag `home`).
- Any change to `ERAS-FE` or `ERAS-BE`, including the backend's rules on who may read each piece of data.
- The existing `home-mobile-view` requirements, which stay with v2.

## Capabilities

### New Capabilities
- `home-overview`: what the Home screen shows (key figures, last update, recent alerts, connected services), to which role, and how it lays out on small and large screens.

### Modified Capabilities

## Impact

- **Submodules:** FE-React. `ERAS-FE` and `ERAS-BE` are read-only references.
- **Roles / who can do what:**
  - The backend does not change.
  - In v3, as in v2, Home opens for every signed-in user. A Guest (no ERAS role) sees Overview and Recent Alerts empty, without an error message, when the backend refuses them the data (AC-4), and can log out from Home (AC-19). For the three ERAS roles, a refused request still shows its error (A4).
  - Connected services follow the backend's existing rule: only Administrators and Officers see them; a Professional gets no Connected Services section and v3 does not request it (AC-14).
- **API contract:** none. v3 reads existing endpoints of the backend (details in `design.md`).
- **Data / migration:** no.
- **Plan:** `design.md` will be needed. Home is the first v3 module that calls the backend and shows MUI screens, so it builds the client, error handling, provider and theme of ADR-0014, ADR-0015 and ADR-0016.

## Assumptions

- A1: Only v2's current Home (`home-v2`) is ported, and v3 always shows it. The flag that switches v2 between its old and new Home is not ported.
- A2: The English texts are v2's texts (titles, column names, tooltips, status labels), translated into neutral Spanish and Brazilian Portuguese as every v3 text is.
- A3: Each section loads its own data when Home opens and shows a loading indicator meanwhile. "Last Updated" refers to the moment the key figures were loaded; returning to Home in the same session may reuse them, as v2 does.
- A4: A failed request shows an error message in its own section only. AC-15 covers the key figures; the alerts and services sections behave the same way.
- A5: Alert dates are shown as a short date in the user's language (v2 shows `Nov 20, 2026` in English).
- A6: From 768px to 1023px, Home uses the wide layout, as v2 does for screens of 768px and wider.

## Clarifications

### Session 2026-11-20

- Q: What does a Guest see when opening Home? → A: the "access denied" screen; the route requires one of the three ERAS roles (AC-4: changed, moved to its own requirement)
- Q: What does the "View All" link do while the Recent Alerts page is not ported? → A: Home shows "View All" linking to `/recent-alerts`, as v2 does (AC-12: changed)
- Q: What does a Professional see in place of Connected Services? → A: no section, and no request for service configurations (AC-14: changed)
- Status after this session: Clarified

### Session 2026-11-20 (reopened after approval)

- Q: Should v3 show Home at `/home` and send `/` there, as v2 does? → A: yes, found in manual validation; an unknown address keeps showing "not found" (AC-18: added)
- Status after this session: Draft, reopened by the user; Status and Plan need approval again

### Session 2026-11-20 (reopened after manual validation, round 1)

- Q: How should a Guest experience Home, now that the "access denied" screen leaves them without a way to log out (round 1, finding 8)? → A: as in v2: they open Home, v3 requests the data as for any user, and a refusal (403) leaves the section empty without an error message, only for a user with no ERAS role; any other failure, and any refusal to an ERAS role, still shows the error. This replaces the session 1 answer on Guest (AC-4: changed, its requirement replaced; AC-19: added)
- Status after this session: Draft, reopened by the user; Status and Plan need approval again

## Validation log

### 2026-11-20 – Round 1

Manual check of the FE-React screens (run: backend on port 80 with a temporary `target: 'http://localhost'` in `ERAS-FE-React/vite.config.ts`, `npm run dev`, http://localhost:5173). Each row is one AC; the developer marks the result.

| Ref | Scenario (steps) | Expected result | Result (✅/❌/n.a.) | Notes |
|---|---|---|---|---|
| AC-1 | Log in as `admin@eras.local` and open Home | Overview, Recent Alerts and Connected Services shown |✅| |
| AC-2 | Log in as `officer@eras.local` and open Home | Overview, Recent Alerts and Connected Services shown |✅| |
| AC-3 | Log in as `professional@eras.local` and open Home | Overview and Recent Alerts shown, no Connected Services |✅| |
| AC-4 | Log in as `guest@eras.local` (no ERAS role) | "Access denied" screen, no Home sections |✅| |
| AC-5 | Overview figures with their percentage and arrow | Three figures with values, % and up arrow for 0 or more |❌ | |
| AC-6 | A figure with a negative change | Down arrow and the % without its sign | | Only if the data has a negative change |
| AC-7 | Point at or tab to "Number of Students" | Tooltip with the v2 explanation | | |
| AC-8 | Right after opening Home | "Last Updated: Just Now" | | |
| AC-9 | Recent Alerts with data | Five alerts with student id, name, risk, category, date and status | | Needs alerts in the database |
| AC-10 | Alerts with status InProgress and an unknown one | "In Progress" and "New" |✅| Needs data; may be n.a. |
| AC-11 | No alerts in the database | "There are no recent alerts." | | |
| AC-12 | Click "View All" | Opens `/recent-alerts`, which shows "not found" for now |✅| Expected until the Recent Alerts page is ported |
| AC-13 | Officer with a configuration | Each service with ACTIVE or INACTIVE | | Needs a configuration |
| AC-14 | Professional opens Home | No Connected Services and no requests to `configurations`, `service-providers` or `cosmic-latte` (DevTools Network) | | |
| AC-15 | Overview fails (for example, stop the backend after loading) | Overview shows its error; Recent Alerts still lists | | Optional |
| AC-16 | DevTools device mode at 375px | One column, no horizontal page scroll; only the alerts table scrolls | | |
| AC-17 | Window of 1280px or wider | Three figures in one row; Recent Alerts spans two columns | | |
| AC-18 | Open `localhost:5173` | Address becomes `/home` and Home is shown |✅| Back does not return to `/` |

Side effects and error views to check, also in this round:
- Session: the token is accepted, and a 401 does not loop (known issue, see design Follow-ups).
- Other roles and languages: change the browser language to Spanish and Portuguese; the texts follow it.
- Neighbouring routes: `/` and unknown addresses (for example `/xyz`) show "Page not found".


**Round 1 result (developer, 2026-11-20): request changes.** The AC checks raised no functional failure. The developer asks for seven visual changes, so Home looks like v2:
1. An icon in each figure card, in soft colors on the right: a group of people (turquoise), a bar chart in a square (blue), a clipboard with a check (purple).
2. The figure card: a small grey title in capitals, a large bold number with the % beside it, a shadow and no border, rounder corners.
3. Recent Alerts inside a white card whose header holds the title and a grey "View All" without underline.
4. The empty state: an icon and "No data available." centered.
5. Connected Services below, across the whole width; the third column next to Recent Alerts stays empty.
6. The "Last Updated" chip: light turquoise background and dark turquoise text.
7. The page background: v2's neutral-95 (`#f5f8f7`).

Out of this round, by the developer's decision: the font (Inter) and the logout in a top bar.

New finding (8): a Guest lands on "Access denied", which has no logout button, so they cannot sign out to try another user. Workaround for testing: a private window per user, or sign out at `http://localhost:18080/realms/ERAS/account`. Decision pending: AC-19 in this change, or the shell change.

### 2026-11-23 – Round 2

Manual check after the D11 visual changes (tasks 2.26 to 2.32), the Guest behavior (AC-4 and AC-19, tasks 2.33 to 2.35) and the `/home` address (AC-18). Run as in Round 1: `npm run dev` in `ERAS-FE-React`, http://localhost:5173, with the backend reachable as in Round 1. Only the ACs that these changes affect are listed; the Round 1 rows that were not checked stay open.

| Ref | Scenario (steps) | Expected result | Result (✅/❌/n.a.) | Notes |
|---|---|---|---|---|
| AC-4 | Log in as `guest@eras.local` and open `/home` | Overview and Recent Alerts shown with no figures, no alerts and no error message; no Connected Services | ✅ | Needs the backend to refuse the Guest with 403, which it does today |
| AC-19 | As the Guest on Home, click "Log out" | The session ends and the login page of Keycloak appears | ✅ | Use a private window to keep the other users' sessions |
| AC-5 | Overview figures for an ERAS user (Administrator or Officer) | Three figures with their value, %, and up arrow, with the icon on the right | ✅ | Round 1 marked ❌ with no note; see the open question in the report |
| AC-6 | A figure with a negative change | Down arrow and the % without its sign | ✅ | Only if the data has a negative change |
| AC-7 | Point at or tab to "Number of Students" | Tooltip with the v2 explanation | ✅ | |
| AC-8 | Right after opening Home | "Last Updated: Just Now" in the turquoise chip | ✅ | Check the colours against v2 |
| AC-9 | Recent Alerts with data | Five alerts in the card, with student id, name, risk, category, date and status | ✅ | Needs alerts in the database |
| AC-11 | No alerts in the database | "No data available." with the icon, centred | ✅ | Text changed in D11 |
| AC-12 | Click "View All" | Opens `/recent-alerts` (not found for now), grey and without underline in the card header | ✅ | Expected until the Recent Alerts page is ported |
| AC-14 | Log in as `professional@eras.local` | No Connected Services, and Connected Services now spans the whole row when it exists | | |
| AC-16 | DevTools device mode at 375px | One column, no horizontal page scroll; only the alerts table scrolls | ✅ | |
| AC-17 | Window of 1280px or wider | Three figures in one row; Recent Alerts spans two columns; Connected Services below across the whole row | ✅ | |
| AC-18 | Open `localhost:5173` | Address becomes `/home` | ✅ | |

Visual points to compare with v2 (D11), round 1 items 1 to 7: icons in the figure cards, figure card style, Recent Alerts inside a card, empty state, Connected Services below, chip colours, page background. Out of scope by the developer's decision: the font (Inter) and the top-bar logout.

**Round 2 result (developer, 2026-11-23): request changes.** The other rows raised no failure. The developer asks for five visual changes in the Connected Services card, so it looks like v2:
1. An icon: a cloud with a check, blue, on a light blue rounded square, at the top left.
2. The ACTIVE / INACTIVE chip: small, with a light background and dark bold capital text (light green and dark green for ACTIVE).
3. The configuration name in bold.
4. A fixed card width, about a third of the row, instead of the whole row.
5. Rounder corners and the details ("Service", "Created by") in grey.

Not requested: the light square behind the "Polls Answered" and "Evaluations" icons. "Created by" keeps the configuration's creator, as AC-13 states.

### 2026-11-23 – Round 3

Manual check of the Connected Services card after the round 2 changes (tasks 2.36 and 2.37). Run as in Round 2. Only the ACs that these changes affect are listed.

| Ref | Scenario (steps) | Expected result | Result (✅/❌/n.a.) | Notes |
|---|---|---|---|---|
| AC-13 | Log in as `officer@eras.local` with a configuration; compare the card with v2 | Each service with its name, provider, creator and ACTIVE or INACTIVE chip | ✅ | Round 2 points 1 to 5 |
| AC-13 | The card's icon, chip colours, bold name, grey details and corners match v2 | Visually the same as v2's card | ✅ | Points 1 to 5 of Round 2 |
| AC-13 | Reload the page (F5) on Home with a configuration | The card is still shown after the reload | ✅ | Briefly reported on 2026-11-23 and withdrawn by the developer: the card stays after a reload |
| AC-17 | Window of 1280px or wider | Connected Services cards in a grid of three, one third of the row each | ✅ | Round 2 point 4 |
| AC-16 | DevTools device mode at 375px | The cards in one column, no horizontal page scroll | ✅ | |
| AC-14 | Log in as `professional@eras.local` | No Connected Services section | ✅ | Unchanged |

Note for the developer: if the card disappears on reload, open DevTools → Network after the reload and record the status of `configurations/…`, `service-providers` and `cosmic-latte/health`, and whether the request was made at all. This is the open question for the report.

**Round 3 result:** approved; all rows ✅.

Approved by richardecos-dev, 2026-11-23

Verified 2026-11-23: no gaps, no drift, gates green
