# Proposal

**Status:** Approved
**Plan:** Approved

## Why

ERAS v3 (the React client) has no User Manuals page, so a user of v3 cannot find or download the user manuals as they can in v2, and a Guest (a user with no ERAS role) has no entry in the v3 side menu at all. This change ports the page, the last piece of the pilot. Issue: ERAS#706 (parent repository JU-DEV-Bootcamps/ERAS)

## What Changes

- The v3 side menu gains the entry "User Manuals", shown to every signed-in user including a Guest, highlighted while its page is open. The other entries keep their order and their visibility.
- The page "User Manuals" lists the manuals the backend returns, each with its title, language, version and file format (PDF or ODT), and a download button.
- Download saves the file under the file name declared for the manual, through the authenticated backend request and never through a public file address.
- With no manuals the page shows an empty-state message; when the list cannot be loaded it shows an error message instead, never the empty state.
- A failed list or download shows the message of its error code (manifest missing, manifest invalid, file missing, manual not found) and a generic message for any other failure, as v2 does since ERAS#687.

**Out of scope:** any backend change (the list and download endpoints and their error codes already exist and are proven by the BE scenarios of the living spec); preview, upload or editing of manuals; any change to `ERAS-FE` (v2).

## Capabilities

### New Capabilities

### Modified Capabilities
- `user-manuals`: adds the v3 side menu entry, page, list, download and failure messages. The v2 requirements and the BE requirements do not change.

## Impact

- **Submodules:** FE-React
- **Roles / who can do what:** every signed-in user, Guest included, can open and use the page in v3, as in v2. In v3 the side menu lists an open screen only to the three ERAS roles today; this change makes the entry of this page visible to a Guest too, and Home stays hidden from a Guest.
- **API contract:** none. v3 starts calling the existing `GET api/v1/manuals` and `GET api/v1/manuals/{id}/download`, and reads the `code` member of their Problem Details errors.
- **Data / migration:** no.

## Assumptions

- A1: The page shows the manuals in the order received. The backend already returns them in alphabetical order by title (living spec, BE scenario AC-9), so the page does not sort again.
- A2: The page is at the address `/user-manuals` with the header title "User Manuals", as in v2.
- A3: Each item looks like v2's: a book icon, the title, a line "PDF · es · v1.0" (format, language code as the backend returns it, version) and a download button named "Download <title>". The texts of the empty state and of the generic error are v2's ("No user manuals are available yet." and "Could not load the user manuals. Please try again later."). The texts are translated to Spanish and Brazilian Portuguese as every other v3 screen.
- A4: A failed download shows its message above the list and leaves the list on screen, as v2 does.
- A5: The side menu entry sits after Home, as in v2, where User Manuals is the last entry.

## Clarifications

### Session 2026-12-22

- Q: ERAS#706 asks for "an error message"; v2 shows a different message per error code since ERAS#687 and the backend already returns the codes. What does v3 show? → A: the four per-code messages plus the generic one, as v2 (AC-9..AC-12 confirmed; marker removed)
- Settled from the code: the backend returns the language as a code ("es") and the format in capitals ("PDF"), so the page shows them as returned (AC-4 and A3 corrected; they said "English" and "Spanish").
- Status after this session: Clarified

## Validation log

### 2026-12-22 – Round 1 (User Manuals in v3, compared with v2)

How to run: local stack (`docker compose up --build`, backend on :8080, Keycloak on :18080) and the v3 client with `cd ERAS-FE-React && npm run dev` (http://localhost:5173). Hard refresh (Ctrl+F5). Compare with v2 on http://localhost:4200 with the same user. Users: an Administrator, an Officer, a Professional and a Guest. Viewport: wide (≥ 1024px) and narrow (< 1024px). For AC-9 to AC-13 the backend must fail in the way the scenario says (remove or rename the manifest or a file in `manuals/`; use an undeclared id in the URL). Open the browser's Network tab to check the download request.

Scope: the page and the side menu of v3 only. Tasks 1.21 (visual parity with v2) and 2.2 (AC traceability) are what this round checks by hand; 2.2 is the verification group and was closed by `/sdd-verify` after this round.

| Ref | Scenario (steps) | Expected result | Result (✅/❌/n.a.) | Notes |
|---|---|---|---|---|
| AC-1 | Log in as a Professional; in the side menu, pick "User Manuals" | The page opens at /user-manuals, the header shows "User Manuals", the entry is highlighted | ✅ | |
| AC-2 | Log in as a Guest (no ERAS role) | The side menu shows only "User Manuals" (no "Home"); picking it opens the page | ✅ | |
| AC-3 | Log in as an Officer; read the side menu | "Home" then "User Manuals", in that order; only the open page is highlighted | ✅ | |
| AC-4 | Open the page with the two manuals of `manuals/` | Each item shows its title, "PDF · es · v1.0" style line (format, language code, version) and a download button; order as the backend sends it (alphabetical by title) | ✅ | |
| AC-5 | Empty the manifest (no manuals declared) and open the page | "No user manuals are available yet." and no item | ✅ | Restore the manifest after the check |
| AC-6 | Make the list request fail without a known code (e.g. stop the backend) and open the page | "Could not load the user manuals. Please try again later." and no empty-state text | ✅ | |
| AC-7 | Click the download button of the PDF manual | The file is saved as the declared name (e.g. `manual-de-usuario-eras-v2.pdf`); the request carries the Bearer token | ✅ | |
| AC-8 | Click the download button of the ODT manual | The file is saved under its declared name and opens | ✅ | |
| AC-9 | Rename `manifest.json` (or delete it) and open the page | "The list of user manuals is not available right now. Please contact support." | ✅ | Restore the manifest after the check |
| AC-10 | Write an invalid format (e.g. `docx`) in the manifest and open the page | "The list of user manuals is set up incorrectly. Please contact support." | ✅ | Restore the manifest after the check |
| AC-11 | Rename one declared file in `manuals/` and click its download | "The file of this manual is not available right now. Please contact support."; no file saved | ✅ | Restore the file after the check |
| AC-12 | Remove a manual's entry from the manifest while the page is open, then click its download | "This manual no longer exists. Reload the page to see the current manuals."; no file saved; the list stays | ✅ | Reload after the check |
| AC-13 | Make the download fail without a code (e.g. stop the backend after the list loads) and click download | "Could not load the user manuals. Please try again later."; no file saved | ✅ | |
| AC-14 | After AC-11 or AC-12, restore the file and click the download of the other manual | The error message disappears and the other manual is saved | ✅ | |

**Side effects (check each once):**
- v2 is unchanged: its User Manuals page and its side menu look and behave as before (the v3 change touches nothing in `ERAS-FE`).
- The other v3 menu entries keep their order and visibility for each role; Home stays hidden from a Guest.
- Home and Account & Information in v3 still load (the shell change could affect them).
- The Log out in the user menu still works.

**Views (check each once):**
- Wide (≥ 1024px): the side menu stays beside the content; the page lists the manuals in one column.
- Narrow (< 768px): the side menu is hidden and opens over the content; the page and its buttons fit without horizontal scroll.
- Language: switch to Spanish and to Portuguese if the app offers it; the page and the menu entry show the translated text, and the file name and the code are not translated.

**Findings of the round (visual parity, side effects of the shell and Home found while validating):**

| Ref | Finding (v3 compared with v2) | Fix | Result (✅/❌/n.a.) | Notes |
|---|---|---|---|---|
| F-1 | Side menu: the icon touches the text; v2 has 16px at each side of an entry and 16px between icon and text | New tokens `menu.itemPaddingX` and `menu.iconGap` (16px each) in `theme.ts`, used by `SideMenu.tsx` | ✅ | Affects every menu entry, not only User Manuals |
| F-2 | Home key figure cards: the title text runs under the icon; v2 keeps the width of the longest title word | `KpiCard.tsx`: the text block no longer has `minWidth: 0` | ✅ | Existing Home tests stay green; jsdom cannot test layout, so no new test |
| F-3 | Home key figure cards: no minimum size, so they shrink until the content overlaps; v2 stops at its content width and the row scrolls | New token `kpiCardMinWidth` (250px) in `theme.ts`, used as `minWidth` of `KpiCard.tsx` | ✅ | Grid left as `repeat(3, 1fr)` (an existing Home test asserts it) |

Not changed on purpose: v2 draws the menu icons with Material Symbols Rounded (outlined) and v3 with MUI filled icons. Matching them needs a new font dependency, which a separate change decides (AGENTS.md §7.2).

Environment note: the first attempt to validate failed because the local backend read `UserManuals:Path` from the container default `/app/manuals`; it is a local setup issue (set the path with user-secrets), not a defect of the change.

**Visual parity with v2 (task 1.21):** compare the list item (icon, title, meta line, download button), the spacing and border of the list, and the two error messages side by side. Report every difference with a screenshot or a description; the fix goes back to `sdd-implement`.

**Result of the checks (side effects, views, visual parity):** reviewed by richardecos-dev on 2026-12-23.
- Side effects: ✅ v2 unchanged; other v3 menu entries keep order and visibility per role; Home and Account & Information load; Log out works.
- Views: ✅ wide and narrow. Language (es, pt-BR): n.a. — not checked in this round.
- Visual parity with v2 (task 1.21): ✅ no open differences, after fixes F-1, F-2 and F-3.

Approved by richardecos-dev, 2026-12-23

Verified 2026-12-23: no gaps, no drift, gates green
