# Tasks

Branches:
- ERAS-BE `feature/BE-722/problemdetailserrors`
- ERAS-FE `feature/FE-722/problemdetailserrors`
- ERAS-FE-React `feature/722/problemdetailserrors`
- parent `feature/722/problemdetailserrors`

The "E" numbers refer to the Endpoint inventory of `design.md`; the "F" numbers to its ERAS-FE table.

## 1. Backend (BE)

- [x] 1.1 Add `Microsoft.AspNetCore.TestHost` 8.0.x to `ERAS-BE/test/Eras.Api.Tests/Eras.Api.Tests.csproj` and write `ERAS-BE/test/Eras.Api.Tests/Errors/ErrorPipelineHost.cs` (D7): the real controllers, the real policies and the 403 handler, a header-based test authentication scheme, and Moq doubles for every controller dependency. Verify with `dotnet build Eras.sln -warnaserror`.
- [x] 1.2 Write the AC tests for (AC-1) (AC-3) (AC-6) (AC-7) (AC-8) in `ERAS-BE/test/Eras.Api.Tests/Errors/ProblemDetailsPipelineTests.cs`, one test each (names in `design.md` Test strategy), tagged `[Trait("Change", "722-return-errors-as-problem-details")]` and `[Trait("AC", "722-return-errors-as-problem-details/AC-n")]`. Each checks the status, the content type `application/problem+json`, `title`, `detail`, `traceId`, and `code` or `errors` where its AC says so. The AC-7 test captures the log entry. Verify that they fail because the body is not Problem Details.
- [x] 1.3 Implement `ERAS-BE/src/Eras.Api/Errors/ProblemDetailsSetup.cs` and `ERAS-BE/src/Eras.Api/Errors/ErasExceptionHandler.cs` (D1, D2) and register them in `ERAS-BE/src/Eras.Api/Program.cs`. Remove `ErrorFilter` from `AddControllers` and `UseMiddleware<ExceptionHandlerMiddleware>`. Delete `src/Eras.Api/Filters/ErrorFilter.cs`, `src/Eras.Api/Filters/ErrorCodeResponse.cs` and `src/Eras.Api/Middleware/ExceptionHandlingMiddleware.cs`. Work for (AC-1) (AC-3) (AC-6) (AC-7) (AC-8). Verify that the tests from 1.2 pass.
- [x] 1.4 Replace `ERAS-BE/test/Eras.Api.Tests/Filters/ErrorFilterTests.cs` and `ERAS-BE/test/Eras.Api.Tests/Middleware/ExceptionHandlingMiddlewareTests.cs` with untagged `ERAS-BE/test/Eras.Api.Tests/Errors/ErasExceptionHandlerTests.cs`: one test per exception family of D2 (an `IErasException`, an `IErrorCodeException`, `KeyNotFoundException`, any other exception, and `ArgumentException`, its subclasses and `UnauthorizedAccessException` as the generic 500). Verify that `dotnet test --filter "FullyQualifiedName~Errors"` passes.
- [x] 1.5 Write the AC test for (AC-4) `GetAllAssessments_Professional_Returns403ProblemDetailsAsync` in `ProblemDetailsPipelineTests.cs` and verify that it fails.
- [x] 1.6 Change `ERAS-BE/src/Eras.Api/Middleware/ErasAuthorizationMiddlewareResultHandler.cs` to write the 403 through `IProblemDetailsService` (D3) for (AC-4). Update `ERAS-BE/test/Eras.Api.Tests/Middleware/ErasAuthorizationMiddlewareResultHandlerTests.cs` to assert Problem Details, and a 403 with a non-JSON `Accept` that still answers 403 without throwing (`TryWriteAsync`). Verify that the test from 1.5 and that file pass.
- [x] 1.7 Write the AC tests for (AC-2) `GetStudent_UnknownId_Returns404ProblemDetailsAsync` and (AC-5) `CreateFeatureFlag_DuplicateName_Returns409ProblemDetailsAsync` in `ProblemDetailsPipelineTests.cs`, and verify that they fail on the hand-built bodies.
- [x] 1.8 Write the AC test for (AC-12) `ErrorPath_ReturnsProblemDetailsAsync` in `ERAS-BE/test/Eras.Api.Tests/Errors/EveryEndpointErrorTests.cs`: one theory with a row per endpoint E1–E111 whose dependency throws an unexpected exception, plus a row per hand-built path of the Endpoint inventory (except the two ERAS#715 lines); each row asserts the expected status, `application/problem+json`, `title` and `traceId`, and no exception text when the status is 500. Verify that the rows of the hand-built paths fail and that there is one unexpected-exception row per endpoint (111; a catch-all is proven by its endpoint's row) plus one row per hand-built path (75, including the explicit bad-input rows of D5).
- [x] 1.9 Convert `ERAS-BE/src/Eras.Api/Controllers/AssessmentManagement/AssessmentsController.cs` (E4, E6, E16, E19) as the Endpoint inventory says, and update the error assertions of `ERAS-BE/test/Eras.Api.Tests/Controllers/AssessmentsControllerTests.cs`. Verify that the AC-12 rows of E1–E22 pass (AC-12).
- [x] 1.10 Convert `AttachmentsController.cs` (E24) and update `AttachmentsControllerTests.cs`. Verify that the AC-12 rows of E23–E27 pass (AC-12).
- [x] 1.11 Make the login failure a `BussinessException("Authentication failed.", 401)` in `ERAS-BE/src/Eras.Infrastructure/External/KeyCloakClient/KeycloakService.cs`, remove the catch-all of `AuthControllers.cs` (E28, D6), and update `AuthControllerTests.cs`. Verify that the AC-12 row of E28 (401, no Keycloak content) passes (AC-12).
- [x] 1.12 Convert `ConfigurationsController.cs` (E34–E36) and update `ConfigurationsControllerTests.cs`. Verify that the AC-12 rows of E32–E36 pass (AC-12).
- [x] 1.13 Convert the 16 in-scope paths of `CosmicLatteController.cs` (E37–E45) and leave lines 58 and 192 unchanged. Update `CosmicLatteControllerTest.cs`. Verify that the AC-12 rows of E37–E45 pass (AC-12).
- [x] 1.14 Convert `DashboardController.cs` (E46), `EvaluationDetailsController.cs` (E47, E48) and `EvaluationsController.cs` (E51, E53), and update their tests. Verify that the AC-12 rows of E46–E55 pass (AC-12).
- [x] 1.15 Convert `FeatureFlagController.cs` (E56–E60) and update `FeatureFlagControllerTests.cs`. Verify that the AC-12 rows of E56–E60 and the AC-5 test from 1.7 pass (AC-5) (AC-12).
- [x] 1.16 Convert `HeatMapController.cs` (E61–E63) and update `HeatMapControllerTests.cs`. Verify that the AC-12 rows of E61–E66 pass (AC-12).
- [x] 1.17 Convert `JUProfessionalController.cs` (E68), `JUServiceController.cs` (E70) and `ServiceProvidersController.cs` (E84), and update their tests. Verify that the AC-12 rows of E67–E70 and E83–E84 pass (AC-12).
- [x] 1.18 Convert `PollInstancesController.cs` (E73) and `PollsController.cs` (E74), and update their tests. Verify that the AC-12 rows of E71–E76 pass (AC-12).
- [x] 1.19 Convert `ReportsController.cs` (E77–E81): remove its 5 catch-alls, and add the explicit 400s of D5: an invalid poll UUID in E78, E79 and E81, and non-numeric `VariableIds` in E78 and E80. Update `ReportsControllerTests.cs`. Verify that the AC-12 rows of E77–E82 pass (AC-12).
- [x] 1.20 Convert `StudentsController.cs` (E89, E91, E97: catch-all removed, plus the explicit non-positive-id 400 of D5 in E97) and update `StudentsControllerTests.cs` and `StudentsControllerManualRegistrationTests.cs`. Verify that the AC-12 rows of E89–E102 and the AC-2 test from 1.7 pass (AC-2) (AC-12).
- [x] 1.21 Check `CohortsController.cs`, `StudentInterventionsController.cs`, `UserManualsController.cs` and `UsersController.cs` (only bodiless results or no hand-built errors), and update the error assertions of their tests to Problem Details. Verify that the AC-12 rows of E29–E31, E85–E88 and E103–E111 pass (AC-12).
- [x] 1.22 Search `ERAS-BE/src/Eras.Api/Controllers` again for any error result that is not `Problem(`, `ValidationProblem(` or a bodiless result. The only matches allowed are the two ERAS#715 lines. Verify that the whole AC-12 theory passes (AC-12).

## 2. Frontend (FE)

- [x] 2.1 Write the specs `[722-return-errors-as-problem-details/AC-9] returns the detail of a Problem Details error` for (AC-9) and `[722-return-errors-as-problem-details/AC-10] returns the fallback when the error has no detail` for (AC-10) in `ERAS-FE/src/app/core/utils/helpers/http-error-message.spec.ts`. Update the existing specs of that file to the new rule. Verify that the AC specs fail.
- [x] 2.2 Change `getHttpErrorMessage` in `ERAS-FE/src/app/core/utils/helpers/http-error-message.ts` (F1, D8) to return `detail` or the fallback, for (AC-9) (AC-10). Verify that the specs from 2.1 pass.
- [x] 2.3 F2 `configuration-card.component.ts`: add an untagged spec that feeds a Problem Details error and checks the toast text, and verify that it passes with F1.
- [x] 2.4 F3 `cosmic-latte.component.ts`: add an untagged spec that feeds a Problem Details error and checks the toast text, and verify that it passes with F1.
- [x] 2.5 F4 `creatable-input.component.ts:143`: write an untagged spec with a Problem Details error and see it fail, then use `getHttpErrorMessage`, and verify that it passes.
- [x] 2.6 F5 `assessment-detail-dialog.component.ts:182`: write an untagged spec with a Problem Details error and see it fail, then use `getHttpErrorMessage`, and verify that the spec passes.
- [x] 2.7 F6 `edit-assessment-modal.component.ts:276`: write an untagged spec with a Problem Details error and see it fail, then use `getHttpErrorMessage`, and verify that the spec passes.
- [x] 2.8 F7 `edit-intervention-modal.component.ts:585`: write an untagged spec with a Problem Details error and see it fail, then use `getHttpErrorMessage`, keeping the `statusText:` prefix and the default text, and verify that the spec passes.
- [x] 2.9 F8 `new-intervention-modal.component.ts:407`: write an untagged spec with a Problem Details error and see it fail, then use `getHttpErrorMessage`, keeping the `statusText:` prefix and the default text, and verify that the spec passes.
- [x] 2.10 F9 `new-assessment-modal.component.ts:205`: write an untagged spec with a Problem Details error and see it fail, then use `getHttpErrorMessage`, keeping the `statusText:` prefix and the default text, and verify that the spec passes.
- [x] 2.11 F10 `import-preview.component.ts:90`: write an untagged spec with a Problem Details error and see it fail, then use `getHttpErrorMessage`, and verify that the spec passes.
- [x] 2.12 F11 `import-preview.component.ts:111` (the error emitted by `import-answers-preview.component.ts:161`): write an untagged spec with a Problem Details error and see it fail, then use `getHttpErrorMessage`, and verify that the spec passes.
- [x] 2.13 F12 `evaluation-process-list.component.ts:283`: write an untagged spec with a Problem Details error and see it fail, then use `getHttpErrorMessage`, and verify that the spec passes.
- [x] 2.14 F13 `new-student-modal.component.ts:536`: write an untagged spec with a Problem Details error and see it fail, then use `getHttpErrorMessage`, keeping the `statusText:` prefix and the default text, and verify that the spec passes.
- [x] 2.15 F14 `students-list.component.ts:439`: write an untagged spec with a Problem Details error and see it fail, then use `getHttpErrorMessage`, and verify that the spec passes.
- [x] 2.16 F15 `students-list.component.ts:702`: add untagged specs with a `ValidationProblemDetails` body (`errors`), verifying that the dialog still lists the invalid fields, and with a business 400 that has only `detail`, verifying that the dialog shows the detail; read `errors ?? {}` and fall back to the helper's `detail`.
- [x] 2.17 F16 `user-manuals.service.ts:36`: add an untagged spec with a Problem Details body that carries `code` "manuals_not_found", as JSON and as a Blob, and verify that the error code is read, with no code change.
- [x] 2.18 Search `ERAS-FE/src/app` again for `.error.message`, `.error?.message`, `.error.title`, `.error?.title` and string-body checks. Verify that F1–F16 are the only readers and that none reads an old field.
- [x] 2.19 F17 `evaluation-process-form.component.ts:286,315`: change the untagged create and update error specs to Problem Details bodies, add one with no `detail` (default text), see them fail, then use `getHttpErrorMessage`, and verify that the specs pass. Found by the end-to-end run after the code PRs opened.

## 3. Frontend v3 (FE-React)

- [x] 3.1 Write the test `[722-return-errors-as-problem-details/AC-11] reads status, detail and errors from a Problem Details error` for (AC-11) in `ERAS-FE-React/src/core/http/api-error.test.ts`. Update that file's other tests to Problem Details bodies. Verify that the AC test fails.
- [x] 3.2 Change `toApiError` in `ERAS-FE-React/src/core/http/api-error.ts` (D9) for (AC-11), and verify that the tests from 3.1 pass.
- [x] 3.3 Update the error bodies of the MSW handlers and tests in `src/core/http/http.test.ts`, `src/features/home/test-handlers.ts`, `src/features/home/HomePage.test.tsx`, `src/features/home/ConnectedServicesSection.test.tsx` and `src/features/account-information/AccountInformationPage.test.tsx` to Problem Details. Do not change success bodies. Verify with `npm run test:ci`.

## 4. Verification

- [x] 4.1 BE gates pass in `ERAS-BE/`: `dotnet build Eras.sln -warnaserror`, `dotnet format Eras.sln --verify-no-changes`, `dotnet test Eras.sln`, coverage >= 25% (AGENTS.md §8.7)
- [x] 4.2 FE gates pass in `ERAS-FE/`: `npm run lint`, `npm test -- --watch=false --browsers=ChromeHeadless --code-coverage` (>= 15%), `npm run build`
- [x] 4.3 FE-React gates pass in `ERAS-FE-React/`: `npm run lint`, `npm run typecheck`, `npm run test:ci` (>= 15%), `npm run build`
- [x] 4.4 The AC traceability check (AGENTS.md §8.6) shows exactly 1 test per AC per affected side. `openspec validate 722-return-errors-as-problem-details --strict` passes, and `bash .claude/skills/sdd-adr/scripts/check-adr.sh --change 722-return-errors-as-problem-details` shows ADR-0018 Accepted.

## Traceability

| AC | Scenario | Side | Test |
|----|----------|------|------|
| AC-1 | A business rule error returns Problem Details | BE | test/Eras.Api.Tests/Errors/ProblemDetailsPipelineTests.cs › CreateEvaluation_DuplicateName_Returns400ProblemDetailsAsync |
| AC-2 | An unknown resource returns Problem Details | BE | test/Eras.Api.Tests/Errors/ProblemDetailsPipelineTests.cs › GetStudent_UnknownId_Returns404ProblemDetailsAsync |
| AC-3 | A request without a token returns Problem Details | BE | test/Eras.Api.Tests/Errors/ProblemDetailsPipelineTests.cs › ProtectedEndpoint_NoToken_Returns401ProblemDetailsAsync |
| AC-4 | A denied role returns Problem Details | BE | test/Eras.Api.Tests/Errors/ProblemDetailsPipelineTests.cs › GetAllAssessments_Professional_Returns403ProblemDetailsAsync |
| AC-5 | A conflict built by an endpoint returns Problem Details | BE | test/Eras.Api.Tests/Errors/ProblemDetailsPipelineTests.cs › CreateFeatureFlag_DuplicateName_Returns409ProblemDetailsAsync |
| AC-6 | An invalid request lists the errors per field | BE | test/Eras.Api.Tests/Errors/ProblemDetailsPipelineTests.cs › CreateService_MissingName_Returns400WithErrorsPerFieldAsync |
| AC-7 | An unexpected error returns a generic message | BE | test/Eras.Api.Tests/Errors/ProblemDetailsPipelineTests.cs › UnexpectedException_Returns500GenericAndLogsSameTraceIdAsync |
| AC-8 | A user manuals error keeps its code | BE | test/Eras.Api.Tests/Errors/ProblemDetailsPipelineTests.cs › DownloadManual_UnknownId_Returns404WithCodeAsync |
| AC-9 | ERAS-FE shows the error detail | FE | src/app/core/utils/helpers/http-error-message.spec.ts › [722-return-errors-as-problem-details/AC-9] returns the detail of a Problem Details error |
| AC-10 | ERAS-FE falls back to the default message | FE | src/app/core/utils/helpers/http-error-message.spec.ts › [722-return-errors-as-problem-details/AC-10] returns the fallback when the error has no detail |
| AC-11 | ERAS-FE-React reads a Problem Details error | FE-React | src/core/http/api-error.test.ts › [722-return-errors-as-problem-details/AC-11] reads status, detail and errors from a Problem Details error |
| AC-12 | Every error of every endpoint returns Problem Details | BE | test/Eras.Api.Tests/Errors/EveryEndpointErrorTests.cs › ErrorPath_ReturnsProblemDetailsAsync |
