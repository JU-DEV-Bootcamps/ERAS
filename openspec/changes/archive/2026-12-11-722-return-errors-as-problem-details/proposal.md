# Proposal

**Status:** Approved
**Plan:** Approved

## Why

The backend returns errors in at least four shapes: a plain string, `{ statusCode, message, detailed }` with the stack trace in `detailed`, `{ status, message }`, `{ code, message }` and others. Each web client needs a special case per endpoint, and some 500 responses expose internals. Every error should follow one standard, the Problem Details format (RFC 9457), with a trace id that leads to the server log. Issue: ERAS#722 (B2 of ERAS#721)

## What Changes

- Every error response of the API uses the Problem Details format with the content type `application/problem+json`: a title, the status, a detail the user can read and a `traceId`.
- Validation errors (400) list the messages per field.
- Unexpected errors (500) return a generic title and detail, never a stack trace, an exception type or an internal message. The full exception is logged with the same trace id.
- The user manuals errors keep their stable error code.
- Both web clients read the new format. ERAS-FE (Angular, in production) keeps showing the same messages to the user. ERAS-FE-React keeps showing its own translated texts.

**Out of scope** (agreed with the owner of ERAS#715 on 2026-12-08):
- The two Cosmic Latte errors that return the stack trace. The other 16 errors that the Cosmic Latte endpoints build by hand are in scope (Clarifications 2026-12-09).
- Any other leak found by the spike ERAS#714 outside the global error handling.

Both belong to ERAS#715. Successful responses, and errors produced outside the backend (nginx, Keycloak), do not change.

## Capabilities

### New Capabilities
- `api-error-responses`: the format of every error the API returns and how the web clients show it.

### Modified Capabilities
- None. The user manuals requirement "Each manuals failure has its own error code" keeps its behavior. AC-8 proves the code survives the new format.

## Impact

- **Submodules:** BE + FE + FE-React
- **Roles / who can do what:** no change.
- **API contract:** every error body changes to Problem Details. This is a cross-cutting BE↔client contract, so the BE error handling, the ERAS-FE error helper and the ERAS-FE-React `ApiError` move together in this change. The parent ship PR bumps the three pointers together, so BE and FE deploy at the same time (details go to `design.md`).
- **Data / migration:** no

## Assumptions

- A1: No environment shows internal details. #722 asks for no stack trace, and the developers read the details in the log through the `traceId`. This includes Development, even though ERAS#713 allows details there.
- A2: The text the user reads does not change. The `detail` field carries the same friendly message each error has today, for example "Evaluation with Name Main already exists".
- A3: The 500 message is the existing generic message: "An internal error has occurred. Please contact your administrator."
- A4: An error with no body today, such as a 401 or a bare `NotFound()`, gets a Problem Details body with the standard title of its status.
- A5: Responses with status 200 that carry `success: false` are not errors by status, so they keep their shape.

## Clarifications

- 2026-12-09, developer decision on Angular compatibility:
  - The backend does not keep a transitional `message` field. Every web client moves to `detail` in this change.
  - Because nothing protects a screen that is missed, the validation must be exhaustive, with no sampling and no assumptions:
    - **Backend:** every endpoint is in scope. The inventory taken on 2026-12-09 at ERAS-BE 1c26b9b8 has 21 controllers, 111 endpoints, 84 error results built by hand and 34 catch blocks, plus the global error handling, the action error filter and the 403 handler. `design.md` lists every endpoint and every error path. AC-12 proves each one with an automated test.
    - **ERAS-FE (Angular):** every place that reads an API error is in scope: 14 reads in 11 files, plus the shared error helper and its 2 users, plus the user manuals service. `design.md` gives one task per place. `/sdd-validate-impl` triggers the error on every screen by hand and logs the result of each one.
    - **ERAS-FE-React:** the single `ApiError` reader is in scope. Every feature that shows its message is checked by hand.

### Session 2026-12-09

- Q: The Cosmic Latte endpoints build 18 errors by hand, and the agreement leaves the two with the stack trace to ERAS#715. Does #722 convert the other 16? → A: Yes. #715 has no branch, PR or spec yet, so #722 will most likely merge first. #715 then only changes those two errors. (AC-12: changed, marker removed)
- Direct fixes from the code at ERAS-BE 1c26b9b8:
  - AC-2 now uses a student that does not exist (the update-user handler that the old example named is not called by any endpoint).
  - AC-4 now uses the admin-only list of all assessments.
  - AC-5 now uses the 409 of a duplicate feature flag.
  (AC-2, AC-4, AC-5: changed)
- Status after this session: Clarified

### Session 2026-12-09 (during /sdd-plan)

- Q: No React screen shows the API message (they show translated texts, ADR-0014). What does AC-11 prove? → A: The React client reads the new format. Its API error takes the status, the message from `detail` and the validation errors from `errors`, and the screens keep their translated texts. (AC-11: changed, moved to a new requirement)
- Q: What happens to the five endpoints that catch every exception and answer 4xx with the internal message: login 401, reports top and poll top 404, risk count 400, and student answers 404 with the whole exception? → A: Those catch-all blocks are removed. A known business error keeps its status and message. An unexpected one becomes the generic 500 with a `traceId`. No response carries internal text. (AC-12: covered)
- Status after this session: Clarified (the spec changed after its approval, so it needs a new human approval)

## Validation log

### 2026-12-09 – Round 1

How to run: the local stack (`docker compose up --build`, AGENTS.md §3.4). Angular on :4200, React on :5173. Use the seed users of `Keycloak/realm-export.json`.

| Ref | Scenario (steps) | Expected result | Result (✅/❌/n.a.) | Notes |
|---|---|---|---|---|
| AC-1 | As an Officer, create an evaluation named "Main" when one already exists (Evaluations) | Error message "Evaluation with Name Main already exists" | ✅ | Playwright, real backend: duplicate evaluation name → 400 with the friendly detail. |
| AC-2 | Open the student list at `/students/999999` | "Student not found" | ✅ | Playwright, real backend: GET students/999999 → 404 Problem Details. |
| AC-3 | Open a protected page in a private window (no login) | Redirected to login, no broken page | ✅ | Playwright: API without token → 401 Problem Details; Angular without session → Keycloak login, no broken page. |
| AC-4 | As a Professional, open `/assessments` (admin-only list) | Access denied, the message is shown | ✅ | Playwright: professional on admin-only list → 403 with the message; Angular screen gets no data. |
| AC-5 | As an Admin, create a feature flag that already exists | Conflict message "Feature flag … already exists." | ✅ | Playwright, real backend: duplicate feature flag → 409 with the detail. |
| AC-6 | Assessments of a student import with a required field missing (Import students CSV) | Dialog lists the invalid fields | ✅ | Playwright: real backend 400 with errors per field; Angular F15 lists each invalid field (server answer mocked). |
| AC-7 | Trigger an unexpected error (for example stop the database) and read the response | Generic message, the trace id is in the log | ✅ | Playwright, real backend with the database stopped: generic 500, no internals, same traceId in the backend log. |
| AC-8 | Download a manual that does not exist (Manuals page) | Message "This user manual does not exist." | ✅ | Playwright: real backend 404 with code manuals_not_found; Angular F16 shows the message of the code (server answer mocked). |
| AC-9 | Each Angular screen below: force its error and read the message | Shows the message from `detail` | ✅ | Playwright: the 15 Angular screens F2–F16 show the server detail (server answer and list data mocked: the local database is empty). |
| AC-10 | Angular screens with a default text: force an error with no detail | The screen's default text | ✅ | Playwright: F3 with no detail shows the screen default text; the other screens are covered by their specs only. |
| AC-11 | React Profile page: save with a server error | The translated error text of the screen, no raw body | ✅ | Playwright: React profile and professional info forms show the translated text, never the raw server body (server answer mocked). |
| AC-12 | Each endpoint with a 4xx/5xx answer (see design.md inventory) | Problem Details, no stack trace in any response | ✅ | Playwright: 7 hand-built errors on the real backend; the 111 endpoints are covered by the 189 rows of EveryEndpointErrorTests. |

**Angular screens for AC-9 and AC-10** (one row each, from design.md F1–F17):

| Ref | Screen | How to trigger the error | Expected | Result | Notes |
|---|---|---|---|---|---|
| F2 | Settings → configuration card | Save a configuration whose name already exists | Conflict detail shown | ✅ | Playwright, server answer mocked |
| F3 | Settings → Cosmic Latte | Save a configuration with the same name | Conflict detail shown | ✅ | Playwright, server answer mocked |
| F4 | Creatable input (a new option in a form) | Create an option that already exists | Detail shown | ✅ | Playwright, server answer mocked |
| F5 | Assessment detail → delete a student | Remove a student while the assessment has interventions | Toast with "has not removed anything, <detail>" | ✅ | Playwright, server answer mocked |
| F6 | Edit assessment → save with an invalid professional | 409 message shown | `Conflict: <detail>` | ✅ | Playwright, server answer mocked |
| F7 | Edit intervention → save with a conflict | Toast "Update Failed" with detail | `<statusText>: <detail>` | ✅ | Playwright, server answer mocked |
| F8 | New intervention → save with a validation error | Toast "Form Submission Failed" | `<statusText>: <detail>` | ✅ | Playwright, server answer mocked |
| F9 | New assessment → save with a validation error | Toast with detail | `<statusText>: <detail>` | ✅ | Playwright, server answer mocked |
| F10 | Import preview → save answers with an error | Dialog with the detail | Dialog shows detail | ✅ | Playwright, server answer mocked |
| F11 | Import preview → save polls with an error | Dialog with the detail | Dialog shows detail (no extra text when no detail) | ✅ | Playwright, server answer mocked |
| F12 | Evaluation process → import with a poll without answers (400) | Toast "Import failed" with detail | "Poll without answers" | ✅ | Playwright, server answer mocked |
| F13 | New student → add a student whose email exists | Toast with the detail | "A student with that email already exists." | ✅ | Playwright, server answer mocked |
| F14 | Students list → delete a student with related data | Toast with the detail | "Student has related data" | ✅ | Playwright, server answer mocked |
| F15 | Students import with an invalid row | Dialog lists the invalid fields | Field messages shown | ✅ | Playwright, server answer mocked |
| F16 | User manuals → open a manual that is missing on disk | Screen shows the manual error | Code read, message shown | ✅ | Playwright, server answer mocked |
| F17 | Evaluation Processes → Add new → a name that already exists | Shows "Evaluation with Name … already exists" | Detail shown | ✅ | Playwright on real data after the fix (first run showed "Unknown error"; fixed in task 2.19) |

**Pantallas de React (AC-11):** Profile (account information) → save with a server error. The React screens show their own translated texts; the raw server body must not appear anywhere.

Run 2026-12-11: Playwright, 36/36 pass (15 API on the real backend, 19 Angular screens, 2 React forms), against images rebuilt from ERAS-BE `58fbc5ba` and ERAS-FE `f4df1bbb`. Screens used mocked server answers and list data because the local database is empty; a database-to-screen run with real data is planned after the code PRs open.

Approved by Einar Rocha (2026-12-11).

End-to-end run on real data (2026-12-11, after the code PRs opened): F2, F15 and AC-4 (403 Problem Details) pass; AC-1 on screen found F17 ("Unknown error"), fixed in task 2.19. F13 and F14 could not run (the local database has no cohort and none can be created); AC-7 on screen is blocked by the legacy configuration handlers (follow-up).

Verified 2026-12-11: no gaps, no drift, gates green (openspec validate; BE build -warnaserror, format, 2365 tests and 89.7% line coverage with coverlet.runsettings, run in the .NET 8 container; FE lint, 2703 specs, build; FE-React lint, test, typecheck, build).
