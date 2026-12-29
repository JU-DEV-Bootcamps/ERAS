# Proposal

**Status:** Approved
**Plan:** Approved

## Why

ERAS v3 (the React client) repeats a request the backend already refused. A Guest (a signed-in user with no ERAS role) who opens Home sees spinners in the sections "Overview" and "Recent Alerts" for about 7 seconds before they show as empty, because each refused request (403) is sent 4 times. Any 400, 403 or 404 answer on any screen behaves the same, although repeating it cannot change the answer. The E2E smoke test of change 727 found it. Issue: JU-DEV-Bootcamps/ERAS#733

## What Changes

- A data request that the backend answers with a 4xx status is sent once; the screen shows its empty or error state on that first answer.
- A data request that fails with no answer (timeout, network failure) or with a 5xx status is still repeated, as today.
- A Guest who opens Home sees the sections "Overview" and "Recent Alerts" stop loading right after the refusal.
- The E2E test of Home no longer expects a failure or a longer wait for the Guest (clean-up with no AC).

**Out of scope:** how many times and how often a request is repeated (unchanged); changing what the backend answers (the 403 answers are correct); a different wait or retry for changes (create, update, delete), which are not repeated today; the v2 client; the existing scenario "Guest opens Home without data" of `home-overview`, which stays as it is (AC-4 here adds only its timing).

## Capabilities

### New Capabilities
- `api-request-retries`: when the v3 client repeats a failed data request and when it does not.

### Modified Capabilities

## Impact

- **Submodules:** FE-React
- **Roles / who can do what:** no change
- **API contract:** none
- **Data / migration:** no

## Clarifications

### Session 2026-12-28

- Evidence, no question asked: "4xx" is every status from 400 to 499, as the issue says. No ERAS endpoint answers 408 or 429 (the only 429 in the backend is inside its own Cosmic Latte client, never sent to v3), so including them changes nothing today (AC-1: unchanged)
- Evidence: the number of repeats and the wait stay as today; only the decision to repeat changes (AC-2, AC-3: unchanged)
- Evidence: the rule applies to every data request of v3; the one query that already opts out of repeats (the Connected Services checks) keeps doing so, and no screen ported so far relies on repeating a 4xx (a user new to ERAS gets their profile by an update request sent first, not by a repeat) (AC-1: unchanged)
- Evidence: a 401 answer already sends the user to the login, so repeating it never mattered and is not covered
- Questions asked: 0 of 5
- Status after this session: Clarified

## Validation log

### 2026-12-28 – Round 1

How to run: `cd ERAS-FE-React && npm run dev` (http://localhost:5173) with the backend running on :80 (the local backend, as in change 706). Hard refresh (Ctrl+F5). Stop the dev server before `npm run e2e`, which needs port 5173.
Users: a Guest (`guest@eras.local`), an Officer, an Administrator and a Professional. Viewport: wide (≥ 1024px). Use the browser's DevTools Network tab to count the requests of a refused call.

| Ref | Scenario (steps) | Expected result | Result (✅/❌/n.a.) | Notes |
|---|---|---|---|---|
| AC-1 | Log in as a Guest, open Home, and in DevTools filter `dashboard/kpis` and `evaluations/alerts`: count the requests | Each refused request is sent once (no repeat in the Network tab); the sections leave their loading state at once | ✅ | |
| AC-2 | Stop the backend for one request only (or make a 500 happen once, e.g. with DevTools blocking and then unblocking) and reload a data screen | The request is sent again and the data appears; no error message if the repeat passes | ✅ | Optional if the 500 cannot be produced without code changes; the test of AC-2 covers it |
| AC-3 | Put DevTools Network in Offline mode for a moment on a data screen, then go back online before the repeats end | The request is sent again and the data appears when the connection returns | ✅ | Optional; the test of AC-3 covers it |
| AC-4 | Log in as a Guest and open Home; time from the page load until the sections show empty | Within about 1 second the Overview and Recent Alerts sections show no spinner, no figure, no alert and no error | ✅ | Before this change it took about 7 seconds |

**Side effects (check each once):**
- Administrator, Officer and Professional still see their data on Home (Overview, Recent Alerts, Connected Services for the first two), with no change in what is shown.
- The User Manuals page still shows the error message of a failed download at once (a download is a change, not a read, so it is never repeated): rename a declared file in `manuals/`, click its download and check that the message appears with no wait. The list is a read: with the manifest missing the backend answers 500, so the list is repeated and its message appears after about 7 seconds, as before this change.
- Account & Information still loads and saves for each role.
- Log out still works, and an expired session still sends the user to the login.

**Errors (check each once):**
- Stop the backend completely and open a data screen: the request is repeated (visible in the Network tab) and the error appears only after the repeats, not at once. This is the expected behavior for a failure with no answer.

**Views (check each once):**
- Wide (≥ 1024px): Home and the sections as before this change, for the Administrator and the Guest.
- Language: not changed by this change; n.a. unless you want to check the Guest message in Spanish.

Result line: fill the Result column per row, and reply with the approval when you agree. The approval line `Approved by <name>, <date>` is written only after that.

**Result of the checks (side effects, errors, views):** reviewed by richardecos-dev on 2026-12-28.
- Side effects: ✅ Home for each role; the error message of a failed download in User Manuals (a missing file and a manual that no longer exists) shows at once; Account & Information loads and saves; Log out works. No error found.
- Errors: ✅ a failure with no answer is repeated and the error appears after the repeats. A 500 could not be produced by hand: the KPI endpoint answers 400 and the alerts endpoint 200 when the database is down, so AC-2 rests on its test.
- Views: ✅ wide. Language: n.a. (not changed by this change).

Approved by richardecos-dev, 2026-12-28

Verified 2026-12-28: no gaps, no drift, gates green
