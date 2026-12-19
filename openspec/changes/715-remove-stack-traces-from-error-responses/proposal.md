# Proposal

**Status:** Approved
**Plan:** Approved

## Why

The backend still sends internal details to clients: two Cosmic Latte errors return the full stack trace, four report endpoints put raw exception text (database messages, .NET exception type names) in the error detail, and import jobs store raw exception text and return it in the import status responses (no screen shows it today, but anyone who reads those responses does). ERAS#722 moved every error to Problem Details and left these locations, found by the spike ERAS#714, to this issue. Issue: ERAS#715 (implementation of ERAS#713, scope from ERAS#714)

## What Changes

- The two Cosmic Latte endpoints that list polls and poll names answer an unreadable Cosmic Latte response with a Problem Details error that has a fixed message and no stack trace.
- The report endpoints for top students, poll average, poll count and risk count answer an unexpected failure with the generic 500 error and a `traceId`, never with the exception text. A missing evaluation keeps its 400 with a clean friendly message, never "Failed:" or an exception type name.
- The report count summary answers an unexpected failure with the generic 500 error instead of 200 with `success: false` and the exception text.
- A failed import job, and each failed student of an import, store and return a fixed message the user can read, never the exception text. The full exception goes to the server log.
- Endpoints that answer some known errors with their message (assessment updates and attachments, feature flags, Cosmic Latte imports) only pass on the message of a known business error. Any other exception becomes the generic 500.
- Assessment and intervention updates no longer answer a cancelled or timed-out operation with 409 and its exception text: their known conflicts keep 409 and their message, and any other cancellation becomes the generic 500.
- Validation errors on assessment and intervention updates read as plain messages, without a severity label or a stray `$`.

**Out of scope:**
- Import error messages already stored before this change: they are not rewritten.
- The `error_description` of the `WWW-Authenticate` header on a 401 (token expiry text): standard and low risk (ERAS#714 §5). Follow-up.
- Model validation through FluentValidation as 500, and the `ArgumentException`s thrown on purpose that answer 500 (follow-ups of ERAS#722).
- Server logs that contain usernames or full exceptions (ERAS#714 §5): logs are not client responses.
- Swagger and `ASPNETCORE_ENVIRONMENT` per environment: deployment configuration, not code (ERAS#714 §8 item 6).

## Capabilities

### New Capabilities
- None.

### Modified Capabilities
- `api-error-responses`: adds requirements so that errors built from a caught exception, stored import errors and the report errors carry no internal details.

## Impact

- **Submodules:** BE
- **Roles / who can do what:** no change.
- **API contract:** no new field or endpoint. The four report endpoints answer an unexpected failure with 500 instead of 400 or 404, the report count summary with 500 instead of 200 (the home page totals stay empty, as today on a failure), and the text of some `detail` and `errorMessage` values changes. ERAS-FE already shows `detail` and the import `errorMessage` as text, so no client code changes (ERAS#714 §7).
- **Data / migration:** no.

## Assumptions

- A2: The unreadable Cosmic Latte response keeps its status 400 and its message "Error deserializing response from Cosmic Latte API"; only the stack trace and the internal text go.
- A4: The 500 detail is the existing generic message "An internal error has occurred. Please contact your administrator."
- A5: A known business error is an ERAS business exception thrown on purpose with a message for the user. Its status and message do not change.

## Clarifications

### Session 2026-12-17

- Q: What should the report count summary answer when it fails (today 200, `success: false`, exception text)? → A: The generic 500 Problem Details error with a `traceId`, like the other reports. (AC-5: changed, marker removed)
- Q: What should a report answer when its evaluation does not exist (today 400 "Failed: Evaluation with ID 5 not found.")? → A: Keep 400, with the clean detail "Evaluation with ID 5 not found." (AC-4: changed)
- Q: Which texts does a failed import store? → A: Job: "The import failed. Please try again or contact your administrator." Student: "Could not save this student's answers." A business error keeps its own friendly message. (AC-6, AC-7, AC-8: confirmed; was A3)
- Q: Does Development show detailed errors? → A: No, in no environment, as decided in ERAS#722; developers read the details in the log through the `traceId`. (was A1)
- Direct fix from the code at ERAS-BE 0ba36722: AC-4 named "a poll with no answers", but that case succeeds; the report "not found" today is a missing evaluation and answers 400, not 404. (AC-4: changed)
- Status after this session: Clarified

### Session 2026-12-18

- Review of PR ERAS#731: the requirement "Endpoint-built errors pass on business messages only" was false for the three `catch (OperationCanceledException)` of `AssessmentsController`, which answer any cancellation, a timeout included, with 409 and its text. → They move into this change: the conflicts thrown on purpose become a 409 `BussinessException`, the catches go, and any other cancellation is the generic 500. (AC-13: added; out-of-scope item removed)
- Status after this session: Clarified; the spec and the plan changed after approval, so both need a human approval again.
