# Design

## Context

ERAS#722 (ADR-0018) made the global `ErasExceptionHandler` (`ERAS-BE/src/Eras.Api/Errors/ErasExceptionHandler.cs`) turn every exception into Problem Details: an `IErasException` gives its status and `FriendlyMessage`, a `KeyNotFoundException` gives 404 with no text, anything else gives the generic 500 and is logged with the `traceId`. What still leaks (code read at ERAS-BE `0ba36722`, the head of `bugfix/715/removestacktraces`) is everything that builds a message from an exception **before** it reaches that handler:

| Where | Today | ACs |
|---|---|---|
| `Controllers/CosmicLatteController.cs` L56-59 (`GET polls`) and L171-174 (`GET polls/names`) | `catch (InvalidCastException)` → `BadRequest(new { message, detailed = ex.StackTrace })`, not Problem Details | AC-1, AC-2 |
| `Features/Consolidator/Queries/Students/GetStudentsTopQueryHandler.cs` L61-64, `Polls/GetPollAvgQueryHandler.cs` L47-50, `Polls/GetPollCountQueryHandler.cs` L47-50, `Polls/GetRiskCountQueryHandler.cs` L49-54 | `catch (Exception)` → `Success = false` with `ex.Message`; `ReportsController` turns it into a 400/404 `Problem(detail: response.Message)` | AC-3 |
| `GetPollAvgQueryHandler.cs` L31, `GetPollCountQueryHandler.cs` L31 | a missing evaluation → `"Failed: Evaluation with ID 5 not found."` / `"Failed: Evaluation not found"` | AC-4 |
| `Features/Consolidator/Queries/GetCountSummaryQueryHandler.cs` L34-37 + `ReportsController.GetCountSummaryAsync` | `catch (Exception)` → `"Error: {e.Message}"`; the controller always returns `Ok(answer)` | AC-5 |
| `Infrastructure/BackgroundProcessing/ImportQueueBackgroundService.cs` L65-68 | `TryMarkJobFailedAsync(id, ex.Message)` → `ImportJob.ErrorMessage` | AC-6 |
| `Application/Services/PollOrchestratorServiceV2.cs` L174-177 (setup), L241-244 (student) | `"Error during import setup: {ex.Message}"`, `ImportStudentResult(false, ex.Message)` → `ImportJob(Item).ErrorMessage`, returned in 200 bodies by `GET cosmic-latte/imports/{id}` and `/items` | AC-6, AC-7, AC-8 |
| `AssessmentsController.cs` L307-309 ← `UploadInterventionAttachmentsCommandHandler.cs` L42, 52, 56, 79 | `catch (InvalidOperationException)` → 409 with `ex.Message`, so any framework `InvalidOperationException` leaks too | AC-9 |
| `FeatureFlagController.cs` L66-68 ← `CreateFeatureFlagCommandHandler.cs` L30 | the same pattern, 409 | AC-10 |
| `CosmicLatteController.cs` L47-53 (`GET polls`), L84-87 (`POST polls/{EvaluationId}`), L101-104 (`POST imports/extract`) ← `ImportJobService.cs` L41, 47, 52, 97, `EvaluationDateRangeValidator.cs` L12 (called at `ImportJobService.cs` L54), `CosmicLatteAPIService.cs` L95 | `catch (ArgumentException)` → 400 with `ex.Message`, so any framework `ArgumentException` leaks too | AC-11 |
| `RemissionManagement/Handlers/UpdateRemissionCommandHandler.cs` L131-134, `UpsertInterventionsCommandHandler.cs` L68-70, `ReplaceInterventionCommandHandler.cs` L205-207, `UpdateInterventionCommandHandler.cs` L180-182 | `catch (ValidationException)` → `OperationCanceledException($"Error updating assessment: Some status cannot be updated. ${ex.Message}")` → 409 with the FluentValidation text ("Validation failed: -- Status: … Severity: Error") and a literal `$` | AC-12 |
| `AssessmentsController.cs` L117-120 (`PUT {id}`), L254-257 (`PUT {id}/interventions`), L391-394 (`PUT {assessmentId}/interventions/{interventionId}`) ← `UpdateRemissionCommandHandler.cs` L92, L161 | `catch (OperationCanceledException)` → 409 with `ex.Message`, so a timeout or aborted request (`TaskCanceledException`, "A task was canceled.") leaks too | AC-13 |

Two more spike findings carry no AC but feed the leaks above: `Eras.Error/ErasException.cs` never passes `FriendlyMessage` to `base(...)`, so `ex.Message` of a `NotFoundException` is "Exception of type 'Eras.Error.Bussiness.NotFoundException' was thrown."; and `PollVariableRepository.cs` L203 does `throw new Exception(ex.Message)`, which drops the original exception.

The test host `test/Eras.Api.Tests/Errors/ErrorPipelineHost.cs` (from 722) runs the real error pipeline, authorization and controllers with mocked dependencies; the Api ACs use it.

## Goals / Non-Goals

**Goals:**
- No response body or stored import message built from an exception's text: AC-1..AC-13.
- Known errors keep their status and their text, now thrown as `Eras.Error` exceptions (ADR-0018) instead of caught by type in a controller.

**Non-Goals:**
- No new error format, field or endpoint; ADR-0018 stays as it is.
- No rewrite of the legacy `GetQueryResponse` / `Success = false` report handlers beyond their catch blocks (AGENTS.md §1.1 principle 6).

## Decisions

### D1. The Cosmic Latte read error answers a fixed Problem Details 400 in the controller
**Choice:** In `GET polls` and `GET polls/names`, the `catch (InvalidCastException)` stays, and returns `Problem(detail: "Error deserializing response from Cosmic Latte API", statusCode: 400)` instead of the anonymous object with `detailed`. The text and status stay (A2). `GET polls` also catches `JsonException` with the same answer: `CosmicLatteAPIService.GetEvaluationsPageAsync` (L314) throws `InvalidCastException` only for a `null` body, and malformed JSON throws `JsonException`. This new controller catch is a deliberate exception to ERAS-BE/AGENTS.md §6.2 (no `try/catch` in controllers): it sits next to the existing `InvalidCastException` catch, keeps the fix to the two endpoints of the spec, and goes with the follow-up that moves the mapping to the service.
**Alternative:** Throw a `BussinessException` from `CosmicLatteAPIService` (L315, 492, 661, 677, 824) and drop the catch → five throw sites in a shared client, some reached by the import flow, which would change what imports store; much wider than the two endpoints of the spec.
**ADR:** ADR-0018

### D2. Errors meant for the user are thrown as `BussinessException`, and the narrow catches go
**Choice:** Each exception thrown on purpose with a user message becomes `BussinessException(<same text>, <same status>)`, and the controller catch that turned it into a `Problem(detail: ex.Message)` is removed. The global handler answers it with the same status and text; any other exception of that type is now a generic 500.
- `UploadInterventionAttachmentsCommandHandler` L42, 52, 56, 79: 409; remove `catch (InvalidOperationException)` in `AssessmentsController.UploadInterventionAttachmentsAsync` (AC-9).
- `CreateFeatureFlagCommandHandler` L30: 409; remove `catch (InvalidOperationException)` in `FeatureFlagController` (AC-10).
- `ImportJobService` L41, 47, 52, 97, `EvaluationDateRangeValidator.EnsureWithinRange` L12 (the date range check of `POST imports/extract`) and `CosmicLatteAPIService` L95: 400; remove the three `catch (ArgumentException)` in `CosmicLatteController` (AC-11). In `CosmicLatteAPIService.SavePreviewPolls`, the `catch (ArgumentException) { throw; }` (L106-109) becomes `catch (BussinessException) { throw; }`; otherwise the `catch (Exception)` below it (L110-113) wraps the new 400 in `new Exception("Error saving data: …")` and the poll name check answers 500. The `GET polls` special case (name of 100 characters + "Evaluation not found") goes with its catch: `GetAllPollsPreview` throws no `ArgumentException`, so it is dead code; the length check before the `try` stays.

**Alternative:** Keep the catches with an exception filter that tells framework exceptions apart (`when (ex is not ArgumentNullException …)`) → a deny list that misses the next framework type; the golden path (AGENTS.md §6.1, §6.2) is to throw `Eras.Error` and keep controllers free of `try/catch`.
**ADR:** ADR-0018

### D3. Assessment validation failures throw a 409 `BussinessException` with plain messages
**Choice:** In the four `catch (ValidationException)` blocks, throw `BussinessException(string.Join(" ", ex.Errors.Select(Error => Error.ErrorMessage)), 409)`. The global handler answers 409 with that detail: no "Validation failed", no property path, no "Severity", no `$`, no "Error updating assessment" prefix. The other `OperationCanceledException`s these handlers throw on purpose and the controller catches are handled by D7.
**Alternative:** Keep `OperationCanceledException` with a cleaned text → keeps a pattern the follow-ups of 722 want gone (a cancelled request becomes a 409) and is not the golden path.

### D4. Report handlers stop catching every exception
**Choice:**
- `GetStudentTopQueryHandler`, `PollAvgHandler`, `GetPollCountQueryHandler`, `GetRiskCountQueryHandler` and `GetCountSummaryQueryHandler` lose their `catch (Exception)`. An unexpected failure reaches the global handler: generic 500, logged with the `traceId` (AC-3, AC-5). `ReportsController` does not change.
- The expected "no result" cases keep their status, with clean text and without an exception:
  - avg and count, missing evaluation: `Success = false`, message `"Evaluation with ID {id} not found."` → 400 (AC-4).
  - students/top, the two `KeyNotFoundException` throws (L32, L39): replaced by early returns with `Success = false` and the texts "Poll not found" and "No students found for the cohort" → 400, as today but without the "Failed to retrieve… Error:" wrapper.
  - risk-count with no answers (today `Average()` throws "Sequence contains no elements", caught as 404): `Success = false`, message "No answers found for this poll." → 404 as today.
  - avg and count, `?? throw new NotFoundException($"Error in query for filters: … {Req.CohortIds}")`: the text prints `List`1[System.Int32]`, so it becomes the fixed "No report data found for the selected filters." The repository never returns null, so this is a guard only.
**Alternative:** Keep the catch and return a fixed message with `Success = false` → a database outage answers 400 "Failed" instead of 500 with a `traceId`, against the clarified AC-3 and AC-5.

### D5. Import failures store fixed messages
**Choice:** A new `src/Eras.Application/Services/ImportErrorMessages.cs` holds `JobFailed` = "The import failed. Please try again or contact your administrator." and `StudentFailed` = "Could not save this student's answers.".
- `ImportQueueBackgroundService` L68 stores `JobFailed` (the exception is already logged at L67) (AC-6).
- `PollOrchestratorServiceV2.SetupImportStructureAsync` L177 returns `JobFailed`, or the `FriendlyMessage` of an `IErasException` (AC-6).
- `PollOrchestratorServiceV2.ProcessStudentAsync` L244 returns `StudentFailed`, or the `FriendlyMessage` of an `IErasException` (AC-7, AC-8). Both already log the exception.
- The `InvalidOperationException`s that `PollOrchestratorServiceV2` throws on purpose with a user message (L155 in setup, L197, L213, L221 in the student import) become `BussinessException(<same text>)`, so the two catches above pass their text on as a `FriendlyMessage` instead of the fixed message.
**Alternative:** Map the text in `ImportJobService` when it is read → the raw text would still be stored in the database and could leak through any new reader.

### D6. Exceptions keep their own text and origin
**Choice:** `ErasException` passes `FriendlyMessage` to `base(...)` (and the inner exception to `base(message, inner)`), so `ex.Message` of an ERAS exception is its friendly text, never "Exception of type …". `PollVariableRepository` L203 becomes `throw;`. No AC: they remove the source of the type-name text that AC-4 and AC-8 forbid, and an untagged test covers `ErasException`.
**Alternative:** Leave them → the next `ex.Message` written anywhere brings the type name back.

### D7. Assessment conflicts are thrown as a 409 `BussinessException`, and the `OperationCanceledException` catches go
**Choice:** The two `OperationCanceledException`s `UpdateRemissionCommandHandler` throws on purpose (L92 "Some students cannot be removed…", L161 "{displayName} cannot be removed…") become `BussinessException(<same text>, 409)`; with D3, no handler throws `OperationCanceledException` on purpose any more. The three `catch (OperationCanceledException)` of `AssessmentsController` (`Update`, `UpsertInterventions`, `UpdateInterventionAsync`) are removed. The known conflicts keep 409 and their text through the global handler (A5); any other cancellation, such as a database or HTTP timeout (`TaskCanceledException`) or an aborted request, reaches the global handler as the generic 500, logged with the `traceId` (AC-13).
**Alternative:** Keep the catches with a filter `when (!cancellationToken.IsCancellationRequested)` → a timeout is not a cancelled request token, so its text still leaks; and it keeps `try/catch` in the controller against AGENTS.md §6.2.
**ADR:** ADR-0018

## Changes by layer

### Backend (`ERAS-BE/`)

| Layer | Change | Files | ACs |
|---|---|---|---|
| Errors | `FriendlyMessage` and inner exception passed to `base(...)` (D6) | `Eras.Error/ErasException.cs` | — |
| Application | Report handlers: catch-all removed, clean "no result" texts (D4) | `src/Eras.Application/Features/Consolidator/Queries/Students/GetStudentsTopQueryHandler.cs`, `.../Polls/GetPollAvgQueryHandler.cs`, `.../Polls/GetPollCountQueryHandler.cs`, `.../Polls/GetRiskCountQueryHandler.cs`, `.../GetCountSummaryQueryHandler.cs` | AC-3, AC-4, AC-5 |
| Application | Fixed import messages (D5); new file | `src/Eras.Application/Services/ImportErrorMessages.cs` (new), `src/Eras.Application/Services/PollOrchestratorServiceV2.cs` | AC-6, AC-7, AC-8 |
| Application | `ArgumentException` → `BussinessException(…, 400)` (D2) | `src/Eras.Application/Services/ImportJobService.cs`, `src/Eras.Application/Validation/EvaluationDateRangeValidator.cs` | AC-11 |
| Application | `InvalidOperationException` → `BussinessException(…, 409)` (D2) | `src/Eras.Application/Features/RemissionManagement/Handlers/UploadInterventionAttachmentsCommandHandler.cs`, `src/Eras.Application/Features/FeatureFlags/Handlers/CommandHandlers/CreateFeatureFlagCommandHandler.cs` | AC-9, AC-10 |
| Application | Validation failure → `BussinessException(plain messages, 409)` (D3) | `.../RemissionManagement/Handlers/UpdateRemissionCommandHandler.cs`, `UpsertInterventionsCommandHandler.cs`, `ReplaceInterventionCommandHandler.cs`, `UpdateInterventionCommandHandler.cs` | AC-12 |
| Application | `OperationCanceledException` thrown on purpose → `BussinessException(…, 409)` (D7) | `.../RemissionManagement/Handlers/UpdateRemissionCommandHandler.cs` (L92, L161) | AC-13 |
| Infrastructure | Job failure stores `ImportErrorMessages.JobFailed` (D5) | `src/Eras.Infrastructure/BackgroundProcessing/ImportQueueBackgroundService.cs` | AC-6 |
| Infrastructure | `ArgumentException` → `BussinessException(…, 400)` (D2); `throw;` (D6) | `src/Eras.Infrastructure/External/CosmicLatteClient/CosmicLatteAPIService.cs` (L95, and the rethrow catch at L106 of `SavePreviewPolls`), `src/Eras.Infrastructure/Persistence/PostgreSQL/Repositories/PollVariableRepository.cs` (L203) | AC-11 |
| Api | `InvalidCastException` → fixed `Problem(...)` 400 (D1); `catch (ArgumentException)` ×3 removed (D2) | `src/Eras.Api/Controllers/CosmicLatteController.cs` | AC-1, AC-2, AC-11 |
| Api | `catch (InvalidOperationException)` removed (D2) | `src/Eras.Api/Controllers/AssessmentManagement/AssessmentsController.cs` (upload attachments), `src/Eras.Api/Controllers/FeatureFlagController.cs` (create) | AC-9, AC-10 |
| Api | `catch (OperationCanceledException)` ×3 removed (D7) | `src/Eras.Api/Controllers/AssessmentManagement/AssessmentsController.cs` (`Update`, `UpsertInterventions`, `UpdateInterventionAsync`) | AC-13 |

## API contract

No new endpoint, field or policy. Changes in what existing endpoints answer (all Problem Details, ADR-0018):

| Endpoint | Before | After |
|---|---|---|
| `GET api/v1/cosmic-latte/polls`, `GET api/v1/cosmic-latte/polls/names` (unreadable response) | 400 `{ message, detailed }` | 400 Problem Details, same message, no `detailed` |
| `GET api/v1/reports/students/top`, `polls/{Uuid}/avg`, `polls/{Uuid}/count`, `polls/{Uuid}/risk-count` (unexpected failure) | 400 / 404 with exception text | 500 generic |
| `GET api/v1/reports/count` (unexpected failure) | 200 `success: false`, `"Error: …"` | 500 generic |
| `GET api/v1/cosmic-latte/imports/{id}`, `/items` | `errorMessage` = exception text | `errorMessage` = fixed text or business message |
| Attachments upload, feature flag create, Cosmic Latte imports (framework exception) | 409 / 400 with exception text | 500 generic |
| Assessment and intervention updates (validation failure) | 409 "Error updating assessment: … $Validation failed: …" | 409 plain validation messages |
| `PUT api/v1/assessments/{id}`, `PUT …/{id}/interventions`, `PUT …/{assessmentId}/interventions/{interventionId}` (timeout or other cancellation) | 409 with the exception text | 500 generic; the known conflicts keep 409 and their text |

ERAS-FE reads `detail` and the import `errorMessage` as text, and ERAS-FE-React shows its own texts (ADR-0014), so no client code changes (proposal Impact).

## Data and migration

No schema change. Import messages stored before this change stay as they are (proposal Out of scope).

## Test strategy

Api tests run the real pipeline through `ErrorPipelineHost` (722) with the controller dependencies mocked. An AC whose THEN is an HTTP answer (status, `application/problem+json`, `traceId`, text kept out of the body) is proven by an Api test, also when the decision is in a handler: for AC-3, AC-4, AC-5, AC-12 and AC-13 the strict `IMediator` double forwards `Send` to the **real** handler, built with mocked repositories (and the real validator for AC-12), so one test covers handler, controller and error pipeline. AC-6, AC-7 and AC-8 state what the import stores; `GET cosmic-latte/imports/{id}` and `/items` return the stored text unchanged (`ImportJobService.GetStatusAsync` / `GetItemsAsync`, no change here), so the background service and orchestrator tests prove them.

| AC | Side | Layer / project | Planned test (file › name) |
|---|---|---|---|
| AC-1 | BE | Api: `test/Eras.Api.Tests/Errors/` | `InternalDetailsTests.cs` (new) › `GetCosmicLattePolls_UnreadableResponse_Returns400WithoutStackTraceAsync` |
| AC-2 | BE | Api: `test/Eras.Api.Tests/Errors/` | `InternalDetailsTests.cs` › `GetCosmicLattePollNames_UnreadableResponse_Returns400WithoutStackTraceAsync` |
| AC-3 | BE | Api: `test/Eras.Api.Tests/Errors/` | `InternalDetailsTests.cs` › `GetReport_RepositoryFails_Returns500GenericAsync` (one `[Theory]` over the four report endpoints, real handlers behind the mediator) |
| AC-4 | BE | Api | `InternalDetailsTests.cs` › `GetPollAvg_MissingEvaluation_Returns400WithCleanDetailAsync` (real `GetPollAvgQueryHandler`) |
| AC-5 | BE | Api | `InternalDetailsTests.cs` › `GetCountSummary_RepositoryFails_Returns500GenericAsync` (real `GetCountSummaryQueryHandler`) |
| AC-6 | BE | Infrastructure: `test/Eras.Infrastructure.Tests/Persistence/BackgroundProcessing/` | `ImportQueueBackgroundServiceTests.cs` › `ProcessJob_UnhandledError_StoresFixedMessageAndLogsExceptionAsync` |
| AC-7 | BE | Application: `test/Eras.Application.Tests/Services/` | `PollOrchestratorServiceV2Tests.cs` (new) › `ProcessStudentAsync_SaveFails_ReturnsFixedStudentMessageAsync` |
| AC-8 | BE | Application | `PollOrchestratorServiceV2Tests.cs` › `ProcessStudentAsync_BusinessError_ReturnsItsFriendlyMessageAsync` |
| AC-9 | BE | Api | `InternalDetailsTests.cs` › `UploadAttachment_UnexpectedInvalidOperation_Returns500GenericAsync` |
| AC-10 | BE | Api | `InternalDetailsTests.cs` › `CreateFeatureFlag_UnexpectedInvalidOperation_Returns500GenericAsync` |
| AC-11 | BE | Api | `InternalDetailsTests.cs` › `StartExtraction_FrameworkArgumentError_Returns500GenericAsync` |
| AC-12 | BE | Api | `InternalDetailsTests.cs` › `UpdateAssessment_InvalidStatus_Returns409WithPlainValidationMessagesAsync` (real `UpdateRemissionCommandHandler` and validator) |
| AC-13 | BE | Api | `InternalDetailsTests.cs` › `UpdateAssessment_RepositoryTimesOut_Returns500GenericAsync` (real `UpdateRemissionCommandHandler`, whose repository throws `TaskCanceledException("A task was canceled.")`) |

Existing tests that encode the old behavior are updated in the task that changes it, without AC tags except where noted: the four tests that assert the type-name text D6 removes (`GetPollCountQueryHandlerTest` L230, `GetFeatureFlagByNameQueryHandlerTest` L63, `GetHeatMapSummaryHandlerTest` L41, `UpdateFeatureFlagCommandHandlerTest` L97), `ProblemDetailsPipelineTests` (`722…/AC-5`: the mock throws `BussinessException("Feature flag dark-mode already exists.", 409)`, same AC and assertion), the matching rows of `EveryEndpointErrorTests` (L234, L297-310, L355), `CosmicLatteControllerTest` (L97-137, L224-243, L393), `AssessmentsControllerTests` (L217, L278, L349, L484), the `OperationCanceledException` rows of `EveryEndpointErrorTests` (L215, L228, L246: now a 409 `BussinessException`, plus a row that an `OperationCanceledException` answers the generic 500), the `UpdateRemissionCommandHandlerTests` that expect `OperationCanceledException` for the L92 and L161 conflicts, `FeatureFlagControllerTests` (L152), `GetRiskCountQueryHandlerTest` (L134), and the handler tests of the report, attachment, feature flag, import and remission handlers that assert the old exception type or message.

Coverage gate: BE ≥ 25% (AGENTS.md §8.7).

## Risks / Trade-offs

- [The report endpoints answer 500 instead of 400/404 on a database failure] → agreed in Clarifications (AC-3, AC-5); ERAS-FE shows `detail`, which becomes the generic message.
- [A deny-by-type catch removed in D2 was also catching a business case I did not find] → every `throw new ArgumentException`/`InvalidOperationException` found to reach those endpoints, including the helpers they call such as `EvaluationDateRangeValidator`, is listed (Context table); task 1.23 greps the callees again before removing the catches; `EveryEndpointErrorTests` reruns every endpoint's error path.
- [`ErasException` changing `base(...)` alters `ex.Message` everywhere] → today it is the useless default text; the global handler reads `FriendlyMessage`, so responses do not change; logs gain the friendly text.
- [A client that aborts an assessment update is logged as a 500 instead of answered 409 (D7)] → the client is gone and never reads the answer; the log entry with the `traceId` is the only effect.
- [Validation messages joined with a space read less well than a list] → the texts are the validators' own sentences; a list format is a UI concern for a later change.

## Follow-ups

- `CosmicLatteController` `GET polls` and `GET polls/names` do not log the `InvalidCastException` they turn into a 400 (D1); add a logger to the controller or move the mapping to the service.
- `HeatMapRepository.cs` L178-180 writes the full exception to the console with `Console.WriteLine`, outside the logger.
- `AnswerService.cs` L41, `PollService.cs` L26 and `VariableService.cs` L25 wrap `e.Message` in a `NotImplementedException`; no longer stored after D5, but the pattern stays.
- The JwtBearer `error_description` in `WWW-Authenticate` (proposal Out of scope).
