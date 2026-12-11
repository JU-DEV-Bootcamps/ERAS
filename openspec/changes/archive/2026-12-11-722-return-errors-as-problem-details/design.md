# Design

## Context

See `proposal.md` (Why) and `specs/api-error-responses/spec.md` (AC-1..AC-12). The facts below were read at ERAS-BE `1c26b9b8`, ERAS-FE `fd2a8f2c` and ERAS-FE-React `7f90244`.

**Backend.** Errors are produced in five places today:
- `src/Eras.Api/Filters/ErrorFilter.cs`:
  - An action filter registered in `Program.cs` (`options.Filters.Add<ErrorFilter>()`).
  - It catches **every exception thrown inside an action**.
  - An `IErasException` (from `Eras.Error`) gives its `StatusCode` and `FriendlyMessage`. The body is a plain string, or `ErrorCodeResponse { code, message }` for an `IErrorCodeException` (user manuals).
  - Any other exception is wrapped in `CriticalException`: 500 with `Resources.GeneralMessage` ("An internal error has occurred. Please contact your administrator.").
  - It logs through the exception's `LogException()`.
- `src/Eras.Api/Middleware/ExceptionHandlingMiddleware.cs` (class `ExceptionHandlerMiddleware`):
  - It sees only exceptions outside an action.
  - It maps `KeyNotFoundException` to 404, `UnauthorizedAccessException` to 401, `ArgumentException` to 400 and anything else to 500.
  - It writes `{ statusCode, message = ex.Message, detailed = ex.StackTrace }`.
- `src/Eras.Api/Middleware/ErasAuthorizationMiddlewareResultHandler.cs`: on 403 it writes `{ statusCode, message }` with "You do not have permission to access this resource.". On 401 it defers to the default handler (empty body).
- `[ApiController]` on every controller:
  - Model-validation failures are already a `ValidationProblemDetails` (400, `errors`).
  - Results with no body (`NotFound()`, `Unauthorized()`, `BadRequest()`) already become Problem Details through the client error mapping.
- 84 error results built by hand in 21 controllers, and 34 `catch` blocks. They are listed per endpoint in "Endpoint inventory".

**Thrown exceptions** (`throw new` in `src/` and `Eras.Error/`):

| Exception | Count |
|---|---|
| `NotFoundException` | 37 |
| `KeyNotFoundException` | 32 |
| `BussinessException` | 27 |
| `InvalidOperationException` | 16 |
| `Exception` | 13 |
| `ArgumentException` | 13 |
| `NotSupportedException` | 8 |
| `NotImplementedException` | 7 |
| `OperationCanceledException` | 6 |
| `InvalidCastException` | 5 |
| `DatabaseCustomException` | 4 |
| `ArgumentNullException` | 3 |
| `JsonException` | 2 |
| `FileNotFoundException` | 2 |
| `ExistingEvaluationNameException` | 2 |
| FluentValidation `ValidationException`, `InvalidDataException`, `HttpRequestException`, `ArgumentOutOfRangeException`, `ApplicationException` | 1 each |

**Tests.** `test/Eras.Api.Tests` uses xUnit and Moq and calls the controller actions directly. There is no in-memory host. Tests that assert today's shapes:
- `Filters/ErrorFilterTests.cs`
- `Middleware/ExceptionHandlingMiddlewareTests.cs`
- `Middleware/ErasAuthorizationMiddlewareResultHandlerTests.cs`
- the error assertions in 24 files under `Controllers/`

**ERAS-FE (Angular).** It has no translations: screens show the backend message as it comes. The places that read an API error:
- `core/utils/helpers/http-error-message.ts` (`getHttpErrorMessage`), used by `settings/configuration-card` and `settings/cosmic-latte.component.ts`.
- 14 reads in 11 files: the list is in "Changes by layer".
- `core/services/api/user-manuals.service.ts`, which reads `code`.

**ERAS-FE-React.**
- `src/core/http/api-error.ts` (`toApiError`) reads `message` and `validationErrors`.
- No screen shows the API message: they show their own i18n texts (ADR-0014, `ERAS-FE-React/AGENTS.md` §7.2).

## Goals / Non-Goals

**Goals:**
- One error pipeline that writes Problem Details with a `traceId` for every error status (AC-1..AC-8, AC-12).
- Every hand-built error result of the 111 endpoints converted, every catch-all removed, each proven by one row of the AC-12 test (AC-12).
- The ERAS-FE readers moved to `detail` with one task per place (AC-9, AC-10), and the React `ApiError` reading the new format (AC-11).

**Non-Goals:**
- Changing which exception a handler throws. The only exception is the login (D6), which stops leaking the Keycloak response.
- Translating backend messages.
- Changing successful responses or the `BaseResponse` envelope of 200 answers.

## Decisions

### D1. One Problem Details pipeline from the .NET 8 built-ins
**Choice:** A new `src/Eras.Api/Errors/ProblemDetailsSetup.cs` holds two extension methods, which `Program.cs` and the test host both use:
- `AddErasProblemDetails(IServiceCollection)` registers `AddProblemDetails` with a `CustomizeProblemDetails` that always sets the `traceId` extension, and `AddExceptionHandler<ErasExceptionHandler>()`.
- `UseErasProblemDetails(WebApplication)` calls `UseExceptionHandler()` and `UseStatusCodePages()`. They run before CORS, authentication and the controllers, so a 401 challenge or a bare 404 gets a body.

The `traceId` is `Activity.Current?.Id ?? HttpContext.TraceIdentifier`, the value the default factory uses.
**Alternative:** Write the JSON by hand in a middleware, as today → it duplicates what the framework does, and model validation would still use the built-in format.
**ADR:** ADR-0018

### D2. One exception handler replaces the error filter and the middleware
**Choice:** A new `src/Eras.Api/Errors/ErasExceptionHandler.cs : IExceptionHandler` decides the response:
- An `IErasException` gives its `StatusCode` and its `FriendlyMessage` as `detail`. When it is an `IErrorCodeException`, it also gives `code` as an extension.
- `KeyNotFoundException` gives 404, with the standard title of the status and no detail.
- `ArgumentException` (and its subclasses `ArgumentNullException`, `ArgumentOutOfRangeException`) and `UnauthorizedAccessException` are **not** mapped: they fall into the generic 500. Inside an action they were a 500 before (the error filter), and they are server faults: an argument bug, or a file-system permission error on the attachments or manuals folder. A 400 would blame the user's input and a 401 would look like an expired session to the clients' auth handling. An input error the API means to report is an explicit `Problem(...)` 400 or a `BussinessException` (D4, D5).
- Anything else gives 500 with the title "An unexpected error occurred" and `detail` = `Resources.GeneralMessage`.

It logs like today:
- An `IErasException` logs through `LogException()` (its severity).
- A `KeyNotFoundException` is logged at Warning with the exception and `TraceId`.
- Any other exception, `ArgumentException` and `UnauthorizedAccessException` included, is logged at Error with the exception and `TraceId`.

`ErrorFilter`, `ErrorCodeResponse` and `ExceptionHandlerMiddleware` are deleted, together with their registrations in `Program.cs`.
**Alternative:** Keep `ErrorFilter` and only change its body → two places would still decide errors, and exceptions outside actions would keep the old middleware.

### D3. The 403 handler writes Problem Details
**Choice:** `ErasAuthorizationMiddlewareResultHandler` writes the 403 through `IProblemDetailsService.TryWriteAsync` (a client whose `Accept` takes no JSON still gets the 403, with no body, instead of an exception), with the detail "You do not have permission to access this resource.". It keeps the audit log. The 401 path stays with the default handler; status code pages (D1) give it a body.
**Alternative:** Leave the 403 to status code pages → the specific detail that AC-4 requires would be lost.

### D4. Hand-built error results become `Problem(...)`, endpoint by endpoint
**Choice:**
- Every row of "Endpoint inventory" marked "Problem(...)" is rewritten as `Problem(detail: <the same text>, statusCode: <the same status>)`, using the `ControllerBase` helper. It uses the registered `ProblemDetailsFactory`, so it gets the title and the `traceId`.
- `BaseResponse` envelopes give their `Message` as `detail`.
- `NotFound(null)` becomes `NotFound()`.
- Results with no body stay as they are.
- `CosmicLatteController` lines 58 and 192 are not touched (ERAS#715).

**Alternative:** A result filter that turns any error `ObjectResult` into Problem Details by guessing the `message` or `title` property → it is hidden magic, the review cannot see what each endpoint returns, and it would rewrite the two ERAS#715 lines too.
**ADR:** ADR-0018

### D5. Catch-all blocks are removed
**Choice:** The 12 `catch (Exception …)` blocks of the inventory are deleted, so the exception reaches `ErasExceptionHandler`:
- a known `Eras.Error` exception keeps its status and message;
- anything else becomes the generic 500.

Narrow catches (`KeyNotFoundException`, `OperationCanceledException`, `InvalidOperationException`, `ArgumentException`, `NotFoundException`, `FileNotFoundException`) stay. Their result becomes `Problem(...)` (D4) or stays a bodiless result.

Three endpoints relied on the catch-all for an expected input error, so they handle it explicitly:
- `GET api/v1/reports/polls/{Uuid}/risk-count`: `new Guid(Uuid)` threw `FormatException`. It becomes `Guid.TryParse`, which returns `Problem(detail: "The poll id is not a valid UUID.", statusCode: 400)`.
- `GET api/v1/reports/polls/{Uuid}/top`: the same poll id check, plus `VariableIds` that are not numbers, which returns `Problem(detail: "VariableIds must be a comma-separated list of numbers.", statusCode: 400)`. Both answered 404 before. This case was found while implementing (2026-12-09).
- `POST api/v1/auth/login`: see D6.

**Alternative:** Keep the catches and only change the shape → they would keep returning exception messages (clarification 2026-12-09).

### D6. A failed login is a business error
**Choice:** `src/Eras.Infrastructure/External/KeyCloakClient/KeycloakService.cs` `LoginAsync` changes in two ways:
- A non-success response from Keycloak throws `BussinessException("Authentication failed.", 401)` instead of `Exception($"Authentication failed {status}: {content}")`. The content is no longer sent to the client.
- The deserialization failure stays a plain exception, so it becomes the generic 500.

`AuthController` loses its catch-all.
**Alternative:** Keep the catch-all with a fixed 401 detail → it would hide real server errors as 401.

### D7. Tests run the real error pipeline in memory
**Choice:** `test/Eras.Api.Tests` gets `Microsoft.AspNetCore.TestHost` 8.0.x, a test-only package that the developer chose on 2026-12-09.

A new `test/Eras.Api.Tests/Errors/ErrorPipelineHost.cs` builds a minimal app with:
- the real controllers of `Eras.Api`;
- `AddErasProblemDetails` and `UseErasProblemDetails`;
- the real policies (`ErasPolicies.Configure`) and the real 403 handler;
- a test authentication scheme that issues the `resource_access` roles from a request header, and challenges with 401 when the header is missing;
- Moq doubles for every controller dependency (`IMediator` and the services), configurable per test.

There is no database and no `Program.cs` startup.
**Alternative:** `WebApplicationFactory<Program>` → it runs the startup migrations against PostgreSQL. A Kestrel loopback → slower and fragile.

### D8. ERAS-FE reads `detail` through one helper
**Choice:** `getHttpErrorMessage(error, fallback)` returns the response's `detail` when it is a non-empty string, else `fallback`. The string and `title` branches are removed. There is no transitional `message`.

Every reader of the list in "Changes by layer" calls the helper and keeps its own default text and its `statusText:` prefix. Two readers are only verified:
- `students-list` keeps reading `errors` (model validation was already Problem Details).
- `user-manuals.service` keeps reading `code`.

Each place gets an untagged spec that feeds a Problem Details error and checks the text shown.
**Alternative:** Fix each reader inline → 14 copies of the same parsing.

### D9. ERAS-FE-React `ApiError` reads Problem Details
**Choice:** `toApiError` takes:
- `status` from the response;
- `message` from `detail`, with the existing fallback "The request failed";
- `validationErrors` from the values of `errors`, flattened.

It stops reading `message` and `validationErrors`, and never keeps the body (ADR-0014). Screens are unchanged.
**Alternative:** Read both shapes → the old one no longer exists after this change.
**ADR:** ADR-0014

## Changes by layer

### Backend (`ERAS-BE/`)

| Layer | Change | Files | ACs |
|---|---|---|---|
| Api | Problem Details setup and exception handler (new) | `src/Eras.Api/Errors/ProblemDetailsSetup.cs`, `src/Eras.Api/Errors/ErasExceptionHandler.cs` | AC-1, AC-2, AC-6, AC-7, AC-8, AC-12 |
| Api | Register the setup; remove `ErrorFilter` and `ExceptionHandlerMiddleware` | `src/Eras.Api/Program.cs` | AC-1..AC-8 |
| Api | Delete the old error code | `src/Eras.Api/Filters/ErrorFilter.cs`, `src/Eras.Api/Filters/ErrorCodeResponse.cs`, `src/Eras.Api/Middleware/ExceptionHandlingMiddleware.cs` | AC-7 |
| Api | 403 as Problem Details | `src/Eras.Api/Middleware/ErasAuthorizationMiddlewareResultHandler.cs` | AC-4 |
| Api | Every hand-built error and catch-all, per "Endpoint inventory" | the 18 controllers with error results under `src/Eras.Api/Controllers/` | AC-2, AC-5, AC-12 |
| Infrastructure | Login failure as `BussinessException(401)` | `src/Eras.Infrastructure/External/KeyCloakClient/KeycloakService.cs` | AC-12 |
| Tests | TestHost package, `ErrorPipelineHost`, the AC tests; existing tests updated or deleted with the code they test | `test/Eras.Api.Tests/Eras.Api.Tests.csproj`, `test/Eras.Api.Tests/Errors/`, `test/Eras.Api.Tests/Controllers/*`, `Filters/ErrorFilterTests.cs`, `Middleware/*` | all BE ACs |

### Frontend (`ERAS-FE/`)

| # | Place | Today | Change | ACs |
|---|---|---|---|---|
| F1 | `src/app/core/utils/helpers/http-error-message.ts` | string body, then `title` | `detail`, then fallback | AC-9, AC-10 |
| F2 | `src/app/modules/settings/configuration-card/configuration-card.component.ts:192` | helper | verify only (uses F1) | AC-9 |
| F3 | `src/app/modules/settings/cosmic-latte.component.ts:93` | helper | verify only (uses F1) | AC-9 |
| F4 | `src/app/core/factories/forms/creatable-input/creatable-input.component.ts:143` | `err?.error?.message` | helper | AC-9 |
| F5 | `src/app/modules/assessments/components/assessment-detail/assessment-detail-dialog.component.ts:182` | `error.error.message` | helper | AC-9 |
| F6 | `src/app/modules/assessments/components/edit-assessment-modal/edit-assessment-modal.component.ts:276` | `error.error.message ?? default` | helper | AC-9 |
| F7 | `src/app/modules/assessments/components/interventions/edit-intervention-modal/edit-intervention-modal.component.ts:585` | `err.error?.title ?? 'Error.'` | helper | AC-9 |
| F8 | `src/app/modules/assessments/components/interventions/new-intervention-modal/new-intervention-modal.component.ts:407` | `err.error?.title ?? default` | helper | AC-9 |
| F9 | `src/app/modules/assessments/components/new-assessment-modal/new-assessment-modal.component.ts:205` | `error.error.title ?? default` | helper | AC-9 |
| F10 | `src/app/modules/imports/components/import-preview/import-preview.component.ts:90` | `err?.error?.message` | helper | AC-9 |
| F11 | `src/app/modules/imports/components/import-preview/import-preview.component.ts:111` (error emitted by `import-answers-preview.component.ts:161`) | `data.error.message` | helper | AC-9 |
| F12 | `src/app/modules/lists/components/evaluacion-process/evaluation-process-list.component.ts:283` | `err.error.message` | helper | AC-9 |
| F13 | `src/app/modules/students/students-list/new-student-modal/new-student-modal.component.ts:536` | string body, then `title` | helper | AC-9 |
| F14 | `src/app/modules/students/students-list/students-list.component.ts:439` | string body | helper | AC-9 |
| F15 | `src/app/modules/students/students-list/students-list.component.ts:702` | `error.error.errors` (throws when a 400 has no `errors`) | `errors ?? {}`; with no field errors, the helper's `detail` (the business 400s of E89) | AC-6, AC-9 |
| F16 | `src/app/core/services/api/user-manuals.service.ts:36` | `code` from the body or blob | verify only (`code` kept) | AC-8 |
| F17 | `src/app/modules/lists/components/evaluacion-process/evaluation-process-form/evaluation-process-form.component.ts:286,315` | raw body to `NotifyService.error` ("Unknown error" for an object body) | helper, fallbacks "Error creating the evaluation process" / "Error updating the evaluation process" (found by the end-to-end run, 2026-12-11) | AC-9, AC-10 |

### Frontend v3 (`ERAS-FE-React/`)

| Piece | Change | Files | ACs |
|---|---|---|---|
| Core / http | `toApiError` reads `detail` and `errors` (D9) | `src/core/http/api-error.ts`, `src/core/http/api-error.test.ts` | AC-11 |
| Tests | MSW handlers that answer an error use Problem Details bodies | `src/features/*/test-handlers.ts`, `src/core/http/http.test.ts` (only those that build error bodies) | AC-11 |

## API contract

Every error response, for every endpoint:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "Bad Request",
  "status": 400,
  "detail": "Evaluation with Name Main already exists",
  "traceId": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01",
  "code": "manuals_not_found",
  "errors": { "Name": ["JUService name is required."] }
}
```

- The content type is `application/problem+json`.
- `code` appears only for errors that have a stable code; `errors` only for validation errors.
- 500: `title` "An unexpected error occurred", `detail` "An internal error has occurred. Please contact your administrator.".
- Removed fields: `message`, `statusCode`, `detailed`, the plain-string bodies and the `{ status: "error", message }` bodies.
- **FE model:** no DTO. The helper reads `detail`. **FE-React:** `ApiError { status, message, validationErrors }`, unchanged in shape.
- No route, policy or success DTO changes.

## Data and migration

No schema change.

## Endpoint inventory

Every endpoint of ERAS-BE at `1c26b9b8`: the error results and catch-alls written in it today, and what each becomes. "—" means the endpoint builds no error itself. For every endpoint, a thrown exception goes to `ErasExceptionHandler` (D2), and the AC-12 test has one row per endpoint for that path.

| # | Controller | Endpoint | Error paths today → after |
|---|---|---|---|
| E1 | `AssessmentManagement/AssessmentsController.cs` | `GET api/v1/assessments/{id:int}` | L44 `? NotFound()` → unchanged: empty result becomes Problem Details |
| E2 | `AssessmentManagement/AssessmentsController.cs` | `GET api/v1/assessments/` | — |
| E3 | `AssessmentManagement/AssessmentsController.cs` | `GET api/v1/assessments/by-student/{studentId:int}` | L69 `: NotFound();` → unchanged: empty result becomes Problem Details |
| E4 | `AssessmentManagement/AssessmentsController.cs` | `GET api/v1/assessments/by-status/{status}` | L81 `return BadRequest($"Invalid remission status '{status}'.");` → Problem(...) with the same message |
| E5 | `AssessmentManagement/AssessmentsController.cs` | `POST api/v1/assessments/` | — |
| E6 | `AssessmentManagement/AssessmentsController.cs` | `PUT api/v1/assessments/{id:int}` | L110 `return BadRequest("Route id must match payload id.");` → Problem(...) with the same message<br>L119 `return Conflict(new` → Problem(...) with the same message |
| E7 | `AssessmentManagement/AssessmentsController.cs` | `DELETE api/v1/assessments/{id:int}` | L141 `return NotFound();` → unchanged: empty result becomes Problem Details |
| E8 | `AssessmentManagement/AssessmentsController.cs` | `GET api/v1/assessments/{id:int}/interventions` | — |
| E9 | `AssessmentManagement/AssessmentsController.cs` | `GET api/v1/assessments/{id:int}/history` | — |
| E10 | `AssessmentManagement/AssessmentsController.cs` | `GET api/v1/assessments/{id:int}/interventions/{interventionId:int}/history` | — |
| E11 | `AssessmentManagement/AssessmentsController.cs` | `GET api/v1/assessments/{id:int}/interventions/by-creator/{creatorSub}` | — |
| E12 | `AssessmentManagement/AssessmentsController.cs` | `GET api/v1/assessments/{id:int}/interventions/by-professional/{professionalSub}` | L220 `return Forbid();` → unchanged: empty result becomes Problem Details |
| E13 | `AssessmentManagement/AssessmentsController.cs` | `POST api/v1/assessments/interventions` | — |
| E14 | `AssessmentManagement/AssessmentsController.cs` | `PUT api/v1/assessments/{id:int}/interventions` | L259 `return Conflict(new` → Problem(...) with the same message |
| E15 | `AssessmentManagement/AssessmentsController.cs` | `DELETE api/v1/assessments/{id:int}/interventions/{interventionId:int}` | L282 `return NotFound();` → unchanged: empty result becomes Problem Details |
| E16 | `AssessmentManagement/AssessmentsController.cs` | `POST api/v1/assessments/interventions/{interventionId}/attachments` | L299 `return BadRequest("No files provided.");` → Problem(...) with the same message<br>L315 `return Conflict(new { title = ex.Message });` → Problem(...) with the same message |
| E17 | `AssessmentManagement/AssessmentsController.cs` | `GET api/v1/assessments/interventions/{interventionId}/attachments/{fileName}` | L340 `return NotFound();` → unchanged: empty result becomes Problem Details |
| E18 | `AssessmentManagement/AssessmentsController.cs` | `DELETE api/v1/assessments/interventions/{interventionId:int}/attachments/{fileName}` | L373 `return NotFound();` → unchanged: empty result becomes Problem Details |
| E19 | `AssessmentManagement/AssessmentsController.cs` | `PUT api/v1/assessments/{assessmentId:int}/interventions/{interventionId:int}` | L395 `return NotFound();` → unchanged: empty result becomes Problem Details<br>L399 `return Conflict(new` → Problem(...) with the same message |
| E20 | `AssessmentManagement/AssessmentsController.cs` | `PUT api/v1/assessments/{assessmentId:int}/interventions/{interventionId:int}/replace-type` | L430 `return NotFound();` → unchanged: empty result becomes Problem Details |
| E21 | `AssessmentManagement/AssessmentsController.cs` | `GET api/v1/assessments/by-creator/{creatorSub}` | — |
| E22 | `AssessmentManagement/AssessmentsController.cs` | `GET api/v1/assessments/by-professional/{professionalSub}` | — |
| E23 | `AttachmentsController.cs` | `POST api/v1/attachments/drafts` | — |
| E24 | `AttachmentsController.cs` | `POST api/v1/attachments/` | L53 `return BadRequest("No files provided.");` → Problem(...) with the same message |
| E25 | `AttachmentsController.cs` | `GET api/v1/attachments/` | — |
| E26 | `AttachmentsController.cs` | `GET api/v1/attachments/{Id:int}/download` | — |
| E27 | `AttachmentsController.cs` | `DELETE api/v1/attachments/{Id:int}` | — |
| E28 | `AuthControllers.cs` | `POST api/v1/auth/login` | L33 `catch (Exception ex)` → catch-all removed: exception goes to the global handler |
| E29 | `CohortsController.cs` | `GET api/v1/cohorts/` | — |
| E30 | `CohortsController.cs` | `GET api/v1/cohorts/summary` | — |
| E31 | `CohortsController.cs` | `GET api/v1/cohorts/details` | — |
| E32 | `ConfigurationsController.cs` | `GET api/v1/configurations/` | — |
| E33 | `ConfigurationsController.cs` | `GET api/v1/configurations/{UserId}` | — |
| E34 | `ConfigurationsController.cs` | `POST api/v1/configurations/` | L46 `return BadRequest("Configuration cannot be null");` → Problem(...) with the same message<br>L59 `return BadRequest(result.Message);` → Problem(...) with the same message |
| E35 | `ConfigurationsController.cs` | `PUT api/v1/configurations/` | L68 `return BadRequest("Configuration cannot be null");` → Problem(...) with the same message<br>L79 `return BadRequest(result.Message);` → Problem(...) with the same message |
| E36 | `ConfigurationsController.cs` | `DELETE api/v1/configurations/{ConfigurationId}` | L88 `return BadRequest("ConfigurationId must be greater than 0");` → Problem(...) with the same message<br>L99 `return BadRequest(result.Message);` → Problem(...) with the same message |
| E37 | `CosmicLatteController.cs` | `GET api/v1/cosmic-latte/polls` | L40 `return BadRequest(new { message = "There was an error during the im...` → Problem(...) with the same message<br>L52 `return BadRequest(new { message = "There was an error during the im...` → Problem(...) with the same message<br>L54 `return BadRequest(new { message = ex.Message });` → Problem(...) with the same message<br>L58 `return BadRequest(new { message = "Error deserializing response fro...` → out of scope (#715), unchanged<br>L60 `catch (Exception ex)` → catch-all removed: exception goes to the global handler |
| E38 | `CosmicLatteController.cs` | `GET api/v1/cosmic-latte/health` | L75 `catch (Exception ex)` → catch-all removed: exception goes to the global handler |
| E39 | `CosmicLatteController.cs` | `POST api/v1/cosmic-latte/polls/{EvaluationId}` | L100 `return BadRequest(new { message = ex.Message });` → Problem(...) with the same message<br>L102 `catch (Exception ex)` → catch-all removed: exception goes to the global handler |
| E40 | `CosmicLatteController.cs` | `POST api/v1/cosmic-latte/imports/extract` | L121 `return BadRequest(new { message = ex.Message });` → Problem(...) with the same message<br>L123 `catch (Exception ex)` → catch-all removed: exception goes to the global handler |
| E41 | `CosmicLatteController.cs` | `POST api/v1/cosmic-latte/imports/{ImportJobId}/confirm` | L134 `return BadRequest(new { message = "No items selected to import." });` → Problem(...) with the same message<br>L139 `return NotFound(new { message = $"Import job {ImportJobId} not foun...` → Problem(...) with the same message |
| E42 | `CosmicLatteController.cs` | `GET api/v1/cosmic-latte/imports/{ImportJobId}` | L150 `return NotFound(new { message = $"Import job {ImportJobId} not foun...` → Problem(...) with the same message |
| E43 | `CosmicLatteController.cs` | `GET api/v1/cosmic-latte/imports/{ImportJobId}/items` | L161 `return NotFound(new { message = $"Import job {ImportJobId} not foun...` → Problem(...) with the same message |
| E44 | `CosmicLatteController.cs` | `POST api/v1/cosmic-latte/imports/{ImportJobId}/retry` | L171 `return BadRequest(new { message = "No items provided to retry." });` → Problem(...) with the same message<br>L176 `return NotFound(new { message = $"Import job {ImportJobId} not foun...` → Problem(...) with the same message |
| E45 | `CosmicLatteController.cs` | `GET api/v1/cosmic-latte/polls/names` | L192 `return BadRequest(new { message = "Error deserializing response fro...` → out of scope (#715), unchanged<br>L194 `catch (Exception ex)` → catch-all removed: exception goes to the global handler |
| E46 | `DashboardController.cs` | `GET api/v1/[controller]/kpis` | L27 `return BadRequest(result);` → Problem(...) with the envelope's `Message` as detail |
| E47 | `EvaluationDetailsController.cs` | `GET api/v1/evaluations/StudentsByFilters` | L42 `return response == null ? NotFound(response) : Ok(response);` → replaced by `NotFound()`: empty result becomes Problem Details |
| E48 | `EvaluationDetailsController.cs` | `GET api/v1/evaluations/StudentsByEvaluationId` | L61 `return response == null ? NotFound(response) : Ok(response);` → replaced by `NotFound()`: empty result becomes Problem Details |
| E49 | `EvaluationDetailsController.cs` | `GET api/v1/evaluations/alerts` | — |
| E50 | `EvaluationsController.cs` | `DELETE api/v1/evaluations/{Id}` | — |
| E51 | `EvaluationsController.cs` | `PUT api/v1/evaluations/{Id}` | L46 `return BadRequest(new { status = "error", message = "ID mismatch be...` → Problem(...) with the same message |
| E52 | `EvaluationsController.cs` | `POST api/v1/evaluations/{ParentId}` | — |
| E53 | `EvaluationsController.cs` | `GET api/v1/evaluations/{Id}` | L78 `return res.Body == null ? NotFound(res) : Ok(res);` → Problem(...) with the envelope's `Message` as detail |
| E54 | `EvaluationsController.cs` | `GET api/v1/evaluations/` | — |
| E55 | `EvaluationsController.cs` | `GET api/v1/evaluations/ByDateRange` | — |
| E56 | `FeatureFlagController.cs` | `GET api/v1/feature-flags/{Name}` | L41 `return NotFound();` → unchanged: empty result becomes Problem Details |
| E57 | `FeatureFlagController.cs` | `GET api/v1/feature-flags/` | — |
| E58 | `FeatureFlagController.cs` | `POST api/v1/feature-flags/` | L68 `return Conflict(new { Status = 409, Ex.Message });` → Problem(...) with the same message |
| E59 | `FeatureFlagController.cs` | `PUT api/v1/feature-flags/{Id:int}` | — |
| E60 | `FeatureFlagController.cs` | `DELETE api/v1/feature-flags/{Id:int}` | L98 `return NotFound();` → unchanged: empty result becomes Problem Details |
| E61 | `HeatMapController.cs` | `GET api/v1/heat-map/polls/{Uuid}` | L36 `return response.Success ? Ok(response) : BadRequest(response);` → Problem(...) with the envelope's `Message` as detail |
| E62 | `HeatMapController.cs` | `GET api/v1/heat-map/polls/{Uuid}/summary` | L45 `return response.Success ? Ok(response) : BadRequest(response);` → Problem(...) with the envelope's `Message` as detail |
| E63 | `HeatMapController.cs` | `GET api/v1/heat-map/cohorts/{Id}/summary` | L74 `return BadRequest(response);` → Problem(...) with the envelope's `Message` as detail |
| E64 | `HeatMapController.cs` | `GET api/v1/heat-map/details` | — |
| E65 | `HeatMapController.cs` | `GET api/v1/heat-map/cohorts/{Id}/top` | — |
| E66 | `HeatMapController.cs` | `POST api/v1/heat-map/` | — |
| E67 | `JUProfessionalController.cs` | `GET api/v1/professionals/` | — |
| E68 | `JUProfessionalController.cs` | `POST api/v1/professionals/` | L39 `return BadRequest("Professional cannot be null");` → Problem(...) with the same message<br>L52 `return BadRequest(result.Message);` → Problem(...) with the same message |
| E69 | `JUServiceController.cs` | `GET api/v1/ju_services/` | — |
| E70 | `JUServiceController.cs` | `POST api/v1/ju_services/` | L39 `return BadRequest("Service cannot be null");` → Problem(...) with the same message<br>L52 `return BadRequest(result.Message);` → Problem(...) with the same message |
| E71 | `PollInstancesController.cs` | `GET api/v1/poll-instances/{PollUuid}` | — |
| E72 | `PollInstancesController.cs` | `GET api/v1/poll-instances/{Uuid}/cohorts/avg` | — |
| E73 | `PollInstancesController.cs` | `GET api/v1/poll-instances/{Id}/avg` | L68 `return NotFound(new { status = "error", message = "Student not foun...` → Problem(...) with the same message |
| E74 | `PollsController.cs` | `GET api/v1/polls/` | L31 `if (CohortId > 0 && StudentId > 0) return BadRequest("Only filter b...` → Problem(...) with the same message |
| E75 | `PollsController.cs` | `GET api/v1/polls/{Id}` | — |
| E76 | `PollsController.cs` | `GET api/v1/polls/{Uuid}/variables` | — |
| E77 | `ReportsController.cs` | `GET api/v1/reports/students/top` | L61 `: BadRequest(new { status = "error", message = avgRisk.Message });` → Problem(...) with the same message<br>L63 `catch (Exception ex)` → catch-all removed: exception goes to the global handler |
| E78 | `ReportsController.cs` | `GET api/v1/reports/polls/{Uuid}/top` | L97 `catch (Exception ex)` → catch-all removed: exception goes to the global handler |
| E79 | `ReportsController.cs` | `GET api/v1/reports/polls/{Uuid}/avg` | L113 `return BadRequest(new { status = "error", message = "Wrong format f...` → Problem(...) with the same message<br>L123 `: BadRequest(new { status = "error", message = avgRisk.Message });` → Problem(...) with the same message<br>L125 `catch (Exception ex)` → catch-all removed: exception goes to the global handler |
| E80 | `ReportsController.cs` | `GET api/v1/reports/polls/{Uuid}/count` | L150 `: BadRequest(new { status = "error", message = count.Message });` → Problem(...) with the same message<br>L152 `catch (Exception ex)` → catch-all removed: exception goes to the global handler |
| E81 | `ReportsController.cs` | `GET api/v1/reports/polls/{Uuid}/risk-count` | L170 `: NotFound(riskCountSummary);` → Problem(...) with the envelope's `Message` as detail<br>L172 `catch (Exception ex)` → catch-all removed: exception goes to the global handler |
| E82 | `ReportsController.cs` | `GET api/v1/reports/count` | — |
| E83 | `ServiceProvidersController.cs` | `GET api/v1/service-providers/` | — |
| E84 | `ServiceProvidersController.cs` | `POST api/v1/service-providers/` | L39 `return BadRequest("Service Provider cannot be null");` → Problem(...) with the same message<br>L52 `return BadRequest(result.Message);` → Problem(...) with the same message |
| E85 | `StudentInterventionsController.cs` | `GET api/v1/students/{studentId:int}/interventions/` | — |
| E86 | `StudentInterventionsController.cs` | `POST api/v1/students/{studentId:int}/interventions/` | — |
| E87 | `StudentInterventionsController.cs` | `PUT api/v1/students/{studentId:int}/interventions/{entryId:int}` | — |
| E88 | `StudentInterventionsController.cs` | `DELETE api/v1/students/{studentId:int}/interventions/{entryId:int}` | — |
| E89 | `StudentsController.cs` | `POST api/v1/students/` | L51 `return BadRequest("No Students body found");` → Problem(...) with the same message<br>L70 `return StatusCode(` → Problem(...) with the same message |
| E90 | `StudentsController.cs` | `GET api/v1/students/` | — |
| E91 | `StudentsController.cs` | `GET api/v1/students/{Id}` | L99 `return NotFound(new { status = "error", message = result.Message ??...` → Problem(...) with the same message |
| E92 | `StudentsController.cs` | `GET api/v1/students/poll/{Uuid}` | — |
| E93 | `StudentsController.cs` | `GET api/v1/students/average` | — |
| E94 | `StudentsController.cs` | `GET api/v1/students/polls/{Uuid}/sum` | — |
| E95 | `StudentsController.cs` | `GET api/v1/students/polls/{Uuid}/top` | — |
| E96 | `StudentsController.cs` | `GET api/v1/students/polls/{Uuid}/components/top` | — |
| E97 | `StudentsController.cs` | `GET api/v1/students/{Id}/polls/{InstanceId}/answers` | L208 `catch (Exception e)` → catch-all removed: exception goes to the global handler |
| E98 | `StudentsController.cs` | `GET api/v1/students/light` | — |
| E99 | `StudentsController.cs` | `POST api/v1/students/manual` | — |
| E100 | `StudentsController.cs` | `GET api/v1/students/{Id:int}/profile` | — |
| E101 | `StudentsController.cs` | `PUT api/v1/students/{Id:int}/profile` | — |
| E102 | `StudentsController.cs` | `DELETE api/v1/students/{Id:int}` | — |
| E103 | `UserManualsController.cs` | `GET api/v1/manuals/` | — |
| E104 | `UserManualsController.cs` | `GET api/v1/manuals/{Id}/download` | — |
| E105 | `UsersController.cs` | `POST api/v1/users/sync` | L39 `return Unauthorized();` → unchanged: empty result becomes Problem Details |
| E106 | `UsersController.cs` | `GET api/v1/users/me/role` | — |
| E107 | `UsersController.cs` | `GET api/v1/users/` | — |
| E108 | `UsersController.cs` | `GET api/v1/users/me/profile` | L87 `return Unauthorized();` → unchanged: empty result becomes Problem Details<br>L96 `return NotFound();` → unchanged: empty result becomes Problem Details |
| E109 | `UsersController.cs` | `PUT api/v1/users/me/profile` | L111 `return Unauthorized();` → unchanged: empty result becomes Problem Details<br>L130 `return NotFound();` → unchanged: empty result becomes Problem Details |
| E110 | `UsersController.cs` | `GET api/v1/users/me/professional-profile` | L143 `return Unauthorized();` → unchanged: empty result becomes Problem Details<br>L152 `return NotFound();` → unchanged: empty result becomes Problem Details |
| E111 | `UsersController.cs` | `PUT api/v1/users/me/professional-profile` | L165 `return Unauthorized();` → unchanged: empty result becomes Problem Details<br>L175 `return NotFound();` → unchanged: empty result becomes Problem Details |

Special cases (D5, D6):
- **E28** (`AuthControllers.cs`): the login failure becomes `BussinessException(401)` in `KeycloakService`.
- **E78**, **E79**, **E80** and **E81** (`ReportsController.cs`): an invalid poll UUID (E78, E79, E81) and non-numeric `VariableIds` (E78, E80) become an explicit 400.
- **E97** (`StudentsController.cs`): a non-positive student id or poll id becomes an explicit 400 "The student id and the poll id must be positive numbers.", checked before the handler (whose `ArgumentException` is a 500 under D2).
- **E37 and E45**: only lines 58 and 192 stay as they are (ERAS#715). Their other paths follow the table.

Totals:

| Item | Count |
|---|---|
| Endpoints | 111 |
| Hand-built error results | 84 (70 `Problem(...)` or unchanged bodiless results, 12 inside the 12 removed catch-alls, 2 left to ERAS#715) |
| `catch` blocks | 34 (12 catch-alls removed, 22 narrow ones kept) |

## Test strategy

| AC | Side | Layer / project | Planned test (file › name) |
|---|---|---|---|
| AC-1 | BE | Api, in-memory host | `test/Eras.Api.Tests/Errors/ProblemDetailsPipelineTests.cs` › `CreateEvaluation_DuplicateName_Returns400ProblemDetailsAsync` |
| AC-2 | BE | Api, in-memory host | `test/Eras.Api.Tests/Errors/ProblemDetailsPipelineTests.cs` › `GetStudent_UnknownId_Returns404ProblemDetailsAsync` |
| AC-3 | BE | Api, in-memory host | `test/Eras.Api.Tests/Errors/ProblemDetailsPipelineTests.cs` › `ProtectedEndpoint_NoToken_Returns401ProblemDetailsAsync` |
| AC-4 | BE | Api, in-memory host | `test/Eras.Api.Tests/Errors/ProblemDetailsPipelineTests.cs` › `GetAllAssessments_Professional_Returns403ProblemDetailsAsync` |
| AC-5 | BE | Api, in-memory host | `test/Eras.Api.Tests/Errors/ProblemDetailsPipelineTests.cs` › `CreateFeatureFlag_DuplicateName_Returns409ProblemDetailsAsync` |
| AC-6 | BE | Api, in-memory host | `test/Eras.Api.Tests/Errors/ProblemDetailsPipelineTests.cs` › `CreateService_MissingName_Returns400WithErrorsPerFieldAsync` |
| AC-7 | BE | Api, in-memory host | `test/Eras.Api.Tests/Errors/ProblemDetailsPipelineTests.cs` › `UnexpectedException_Returns500GenericAndLogsSameTraceIdAsync` |
| AC-8 | BE | Api, in-memory host | `test/Eras.Api.Tests/Errors/ProblemDetailsPipelineTests.cs` › `DownloadManual_UnknownId_Returns404WithCodeAsync` |
| AC-12 | BE | Api, in-memory host | `test/Eras.Api.Tests/Errors/EveryEndpointErrorTests.cs` › `ErrorPath_ReturnsProblemDetailsAsync` (one theory, one row per endpoint for a thrown exception, plus one row per hand-built path of the inventory) |
| AC-9 | FE | helper spec | `ERAS-FE/src/app/core/utils/helpers/http-error-message.spec.ts` › `[722-return-errors-as-problem-details/AC-9] returns the detail of a Problem Details error` |
| AC-10 | FE | helper spec | `ERAS-FE/src/app/core/utils/helpers/http-error-message.spec.ts` › `[722-return-errors-as-problem-details/AC-10] returns the fallback when the error has no detail` |
| AC-11 | FE-React | core/http | `ERAS-FE-React/src/core/http/api-error.test.ts` › `[722-return-errors-as-problem-details/AC-11] reads status, detail and errors from a Problem Details error` |

Extra tests carry no AC tag:
- one spec per ERAS-FE place F2..F16;
- the handler mapping of each exception family;
- the existing controller tests, updated to assert `ProblemDetails`.

Coverage gates: BE ≥ 25%, FE ≥ 15%, FE-React ≥ 15% (AGENTS.md §8.7).

## Risks / Trade-offs

- [An Angular screen still reads an old field and shows its default text] → one task and one spec per place (F1–F17), plus the manual check of every screen in `/sdd-validate-impl`.
- [Removing a catch-all changes a status. For example, an endpoint that answered 404 for any failure now answers 500 for an unexpected one] → intended (clarification 2026-12-09). Every removed catch-all has an AC-12 row with its new status, and the special cases (D5, D6) keep the expected 400 and 401.
- [`KeyNotFoundException` thrown inside an action was a 500 and becomes a 404 (D2)] → it matches the meaning of the exception and the old middleware's mapping. The AC-12 rows show it.
- [An `ArgumentException` thrown on purpose for bad input in a handler or repository (for example `ImportJobService` date checks) is a 500, not a 400 (D2)] → the same as before inside an action. E97 checks its ids in the controller first (D5), and the CosmicLatte endpoints keep their own `catch (ArgumentException)` 400. Turning the other throws into explicit 400s is a follow-up.
- [Status code pages also fill bodiless 4xx results of downloads] → a download answers its error as Problem Details, and `user-manuals.service` already reads the blob as text (F16).
- [Blast radius: every error of the API changes at once] → BE, ERAS-FE and ERAS-FE-React merge separately, but they deploy together from the parent pointers (Migration Plan).

## Migration Plan

1. Merge the three submodule PRs. The order does not matter, because nothing deploys from a submodule.
2. The parent ship PR bumps the three pointers together. `stage_deploy.yml` deploys BE and FE from those pointers in one run, so the new backend never serves the old Angular.
3. Rollback: revert the parent pointer bump, which brings back all three together. Do not roll back one side alone: the old Angular cannot read the new errors, and the new Angular cannot read the old ones.

## Follow-ups

- Model validation through FluentValidation (`src/Eras.Application/Validation/ValidationHelper.cs` throws `ValidationException`) still becomes a generic 500. Mapping it to 400 with `errors` is a behavior change of its own.
- Endpoints that answer status 200 with `BaseResponse { success: false }` (ADR-0018, Consequences).
- `CosmicLatteController` lines 58 and 192 and the findings of spike ERAS#714 (ERAS#715).
- The narrow catches of `InvalidOperationException` and `OperationCanceledException` return the exception message as `detail` (A2 keeps the text). Whether those messages are always safe for users belongs to ERAS#713.
- The `ArgumentException`s thrown on purpose for bad input (`ImportJobService`, `EvaluationDateRangeValidator`, `StudentRepository`, `HeatMapRepository`) answer the generic 500 (D2). Turning them into `BussinessException(..., 400)` is a behavior change of its own.
- The configuration handlers (`CreateConfigurationCommandHandler`, `DeleteConfigurationCommandHandler` and the update) catch every exception and return `"Error"` with `Success = false`, which the controller turns into a 400. With the database down the screen shows "Error" instead of the generic 500 message of AC-7 (found by the end-to-end run, 2026-12-11).
- A Professional can open Assessments in Angular, but `GET api/v1/students/light` answers 403 and the page stays empty with no message: the route rules and the endpoint policy disagree (found by the end-to-end run, 2026-12-11).
