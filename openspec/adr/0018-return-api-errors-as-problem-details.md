# ADR-0018: Return every API error as Problem Details

**Status:** Accepted
**Date:** 2026-12-09
**Area:** backend, frontend
**Change:** 722-return-errors-as-problem-details
**Reviewed by:** arun-limachi-jalasoft (2026-12-11)
**Signed by:** arun-limachi-jalasoft (2026-12-11)

## Context

The backend returns errors in several shapes, and each web client needs a special case per endpoint. The shapes in use:
- A plain string: the friendly message written by the action filter `ERAS-BE/src/Eras.Api/Filters/ErrorFilter.cs`.
- `{ code, message }`, for the user manuals (ADR-0004).
- `{ statusCode, message, detailed }`, with a stack trace in `detailed` (`ERAS-BE/src/Eras.Api/Middleware/ExceptionHandlingMiddleware.cs`).
- `{ statusCode, message }`, from the 403 handler.
- Anonymous objects and strings built by hand: 84 error results across 21 controllers.
- The `BaseResponse` envelope.

Some 500 responses carry exception messages. ERAS-FE (Angular, in production) reads `error.message`, `error.title` or a plain string depending on the screen. ERAS-FE-React normalizes the failures into one `ApiError` (ADR-0014). .NET 8 has built-in support for RFC 9457 Problem Details (`AddProblemDetails`, `IExceptionHandler`, status code pages), and `[ApiController]` already answers model-validation errors in that format.

## Decision

Every error response of the API, status 400 to 599, is a Problem Details body (`application/problem+json`, RFC 9457) with `title`, `status` and `detail`, plus these extensions:
- `traceId`, always: the same id the server logs.
- `code`, when the error has a stable error code.
- `errors`, the messages per field, for validation errors.

How the backend produces it:
- One global `IExceptionHandler` maps the exceptions. An `Eras.Error` exception gives its status and friendly message.
- Any other exception gives a generic 500 that carries no exception text, type or stack trace. The full exception is logged with the `traceId`.
- Status code pages give a Problem Details body to any error that has none.

The rules for contributors:
- **Controllers** report an error by throwing an `Eras.Error` exception, or by returning `Problem(...)` or `ValidationProblem(...)`. They never return an anonymous object or a string as an error body.
- **Clients** read `detail`. ERAS-FE reads it through its one error helper. ERAS-FE-React reads it through `ApiError`, which follows ADR-0014. There is no transitional `message` field.

## Alternatives

- Keep the current shapes and teach each client every one of them → every new endpoint adds a special case, and nothing stops internal details from leaking.
- A custom ERAS error envelope (`{ code, message, traceId }`) → it reinvents a standard that .NET, browsers and tools already understand, and model validation would still answer in Problem Details.
- Problem Details plus a temporary `message` field equal to `detail`, for old Angular screens → the backend would carry two contracts. The team chose to migrate every reader in the same change, with an exhaustive check of each screen.

## Consequences

- Clients handle errors in one place. A user can quote the `traceId`, and a developer can find it in the log.
- No response can carry a stack trace or an exception message through the global handler. A new hand-built error body is a review finding.
- Changing the error contract later means changing both clients in the same change (`AGENTS.md` principle 9).
- The messages stay in English, as the backend writes them. ERAS-FE-React keeps showing its own translated texts.
- Follow-up: endpoints that still return `BaseResponse` with `success: false` and status 200 are not errors by status. They keep their shape until a change of their own.
