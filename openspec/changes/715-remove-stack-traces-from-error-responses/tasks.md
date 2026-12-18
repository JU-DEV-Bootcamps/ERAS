# Tasks

## 1. Backend (BE)

Every AC test is tagged `[Trait("Change", "715-remove-stack-traces-from-error-responses")]` and `[Trait("AC", "715-remove-stack-traces-from-error-responses/AC-n")]`. Run one with `dotnet test Eras.sln --filter "AC=715-remove-stack-traces-from-error-responses/AC-n"` from `ERAS-BE/`.

- [ ] 1.1 Write an untagged test in `ERAS-BE/test/Eras.Application.Tests/` that a `NotFoundException("Student not found")` has `Message` "Student not found" and keeps its inner exception, and verify it fails
- [ ] 1.2 Pass `FriendlyMessage` and the inner exception to `base(...)` in `ERAS-BE/Eras.Error/ErasException.cs`, and change `PollVariableRepository.cs` L203 to `throw;` (D6); verify the test from 1.1 and the existing `Eras.Error` and repository tests pass
- [ ] 1.3 Write the Api test `InternalDetailsTests.GetCosmicLattePolls_UnreadableResponse_Returns400WithoutStackTraceAsync` for (AC-1) in `ERAS-BE/test/Eras.Api.Tests/Errors/InternalDetailsTests.cs` (new, on `ErrorPipelineHost`) and verify it fails
- [ ] 1.4 Write the Api test `InternalDetailsTests.GetCosmicLattePollNames_UnreadableResponse_Returns400WithoutStackTraceAsync` for (AC-2) and verify it fails
- [ ] 1.5 Return `Problem(detail: "Error deserializing response from Cosmic Latte API", statusCode: 400)` in both `catch (InvalidCastException)` of `ERAS-BE/src/Eras.Api/Controllers/CosmicLatteController.cs` for (AC-1) and (AC-2) (D1); update the two `InvalidCastException` tests of `CosmicLatteControllerTest.cs`; verify the tests from 1.3 and 1.4 pass
- [ ] 1.6 Write the Api test `InternalDetailsTests.GetReport_RepositoryFails_Returns500GenericAsync` (one `[Theory]` over the top students, poll average, poll count and risk count endpoints; the mediator double forwards to the real handler, whose repository throws "23505: …") for (AC-3) in `ERAS-BE/test/Eras.Api.Tests/Errors/InternalDetailsTests.cs` and verify it fails
- [ ] 1.7 Remove the `catch (Exception)` of the four report handlers and add the clean "no result" returns of D4 for (AC-3); update `GetRiskCountQueryHandlerTest.cs` L134 and the other report handler tests that assert the old messages; verify the test from 1.6 passes
- [ ] 1.8 Write the Api test `InternalDetailsTests.GetPollAvg_MissingEvaluation_Returns400WithCleanDetailAsync` (real `GetPollAvgQueryHandler` behind the mediator double, no evaluation 5) for (AC-4) and verify it fails
- [ ] 1.9 Return "Evaluation with ID {id} not found." for a missing evaluation in `GetPollAvgQueryHandler.cs` and `GetPollCountQueryHandler.cs`, and the fixed `NotFoundException` text of D4, for (AC-4); verify the test from 1.8 passes
- [ ] 1.10 Write the Api test `InternalDetailsTests.GetCountSummary_RepositoryFails_Returns500GenericAsync` (real `GetCountSummaryQueryHandler` behind the mediator double) for (AC-5) and verify it fails
- [ ] 1.11 Remove the `catch (Exception)` of `GetCountSummaryQueryHandler.cs` for (AC-5); update the existing failure test of that file; verify the test from 1.10 passes
- [ ] 1.12 Write the test `ImportQueueBackgroundServiceTests.ProcessJob_UnhandledError_StoresFixedMessageAndLogsExceptionAsync` for (AC-6) in `ERAS-BE/test/Eras.Infrastructure.Tests/Persistence/BackgroundProcessing/ImportQueueBackgroundServiceTests.cs` and verify it fails
- [ ] 1.13 Add `ERAS-BE/src/Eras.Application/Services/ImportErrorMessages.cs` (new) and store `ImportErrorMessages.JobFailed` in `ImportQueueBackgroundService.cs` L68 and in the setup failure of `PollOrchestratorServiceV2.cs` L177 (the `FriendlyMessage` for an `IErasException`) for (AC-6) (D5); verify the test from 1.12 passes
- [ ] 1.14 Write the test `PollOrchestratorServiceV2Tests.ProcessStudentAsync_SaveFails_ReturnsFixedStudentMessageAsync` for (AC-7) in `ERAS-BE/test/Eras.Application.Tests/Services/PollOrchestratorServiceV2Tests.cs` (new) and verify it fails
- [ ] 1.15 Return `ImportErrorMessages.StudentFailed` from the catch of `PollOrchestratorServiceV2.ProcessStudentAsync` (L244) for (AC-7); verify the test from 1.14 passes
- [ ] 1.16 Write the test `PollOrchestratorServiceV2Tests.ProcessStudentAsync_BusinessError_ReturnsItsFriendlyMessageAsync` for (AC-8) and verify it fails
- [ ] 1.17 Return the `FriendlyMessage` of an `IErasException` from the same catch, and throw `BussinessException(<same text>)` instead of the `InvalidOperationException`s of `PollOrchestratorServiceV2.cs` L155, L197, L213, L221, for (AC-8) (D5); verify the tests from 1.14 and 1.16 pass
- [ ] 1.18 Write the Api test `InternalDetailsTests.UploadAttachment_UnexpectedInvalidOperation_Returns500GenericAsync` for (AC-9) and verify it fails
- [ ] 1.19 Throw `BussinessException(<same text>, 409)` in `UploadInterventionAttachmentsCommandHandler.cs` L42, 52, 56, 79 and remove the `catch (InvalidOperationException)` of the upload action in `AssessmentsController.cs` for (AC-9) (D2); update `AssessmentsControllerTests.cs` L349, `UploadInterventionAttachmentsCommandHandlerTests.cs` and the `EveryEndpointErrorTests.cs` row at L234 to the `BussinessException`; verify the test from 1.18 passes
- [ ] 1.20 Write the Api test `InternalDetailsTests.CreateFeatureFlag_UnexpectedInvalidOperation_Returns500GenericAsync` for (AC-10) and verify it fails
- [ ] 1.21 Throw `BussinessException("Feature flag {name} already exists.", 409)` in `CreateFeatureFlagCommandHandler.cs` L30 and remove the `catch (InvalidOperationException)` of `FeatureFlagController.cs` for (AC-10) (D2); update `ProblemDetailsPipelineTests.cs` (`722-return-errors-as-problem-details/AC-5`, same tags and assertion), `EveryEndpointErrorTests.cs` L355, `FeatureFlagControllerTests.cs` L152 and `CreateFeatureFlagCommandHandlerTest.cs`; verify the test from 1.20 passes
- [ ] 1.22 Write the Api test `InternalDetailsTests.StartExtraction_FrameworkArgumentError_Returns500GenericAsync` for (AC-11) and verify it fails
- [ ] 1.23 Throw `BussinessException(<same text>, 400)` in `ImportJobService.cs` L41, 47, 52, 97, `EvaluationDateRangeValidator.cs` L12 and `CosmicLatteAPIService.cs` L95, change the `catch (ArgumentException) { throw; }` of `CosmicLatteAPIService.SavePreviewPolls` (L106) to `catch (BussinessException) { throw; }` so the 400 is not wrapped by its `catch (Exception)`, and remove the three `catch (ArgumentException)` of `CosmicLatteController.cs` for (AC-11) (D2); update `CosmicLatteControllerTest.cs` (L97-122, L224-243), `EveryEndpointErrorTests.cs` L297-310, `ImportJobServiceTests.cs` (including the out-of-range dates case, now `BussinessException` with status 400), `EvaluationDateRangeValidator` tests if any, and `CosmicLatteAPIServiceTest.cs` (including an untagged test that a poll name over 100 characters makes `SavePreviewPolls` throw `BussinessException` with status 400); verify the test from 1.22 passes
- [ ] 1.24 Write the Api test `InternalDetailsTests.UpdateAssessment_InvalidStatus_Returns409WithPlainValidationMessagesAsync` (real `UpdateRemissionCommandHandler` and validator behind the mediator double) for (AC-12) and verify it fails
- [ ] 1.25 Throw `BussinessException(<validation messages joined>, 409)` in the `catch (ValidationException)` of `UpdateRemissionCommandHandler.cs`, `UpsertInterventionsCommandHandler.cs`, `ReplaceInterventionCommandHandler.cs` and `UpdateInterventionCommandHandler.cs` for (AC-12) (D3); update the handler tests that expect `OperationCanceledException` for a validation failure; verify the test from 1.24 passes

## 2. Verification

- [ ] 2.1 BE gates pass in `ERAS-BE/` (AGENTS.md §8.7): `dotnet build Eras.sln -warnaserror`, `dotnet format Eras.sln --verify-no-changes`, `dotnet test Eras.sln --collect:"XPlat Code Coverage" --results-directory ./TestResults --settings coverlet.runsettings`, coverage >= 25%
- [ ] 2.2 The AC traceability check (AGENTS.md §8.6) `bash .claude/skills/sdd-implement/scripts/check-impl.sh 715-remove-stack-traces-from-error-responses --final` shows exactly 1 test per AC on BE, and `openspec validate 715-remove-stack-traces-from-error-responses --strict` passes
- [ ] 2.3 A search of `ERAS-BE/src` for `StackTrace`, `ex.Message`, `e.Message` and `Ex.Message` finds no use that reaches a response body or a stored import message (only logs and conditions); verify by listing each remaining hit and its use in the task notes

## Traceability

| AC | Scenario | Side | Test |
|----|----------|------|------|
| AC-1 | Listing polls with an unreadable Cosmic Latte response | BE | test/Eras.Api.Tests/Errors/InternalDetailsTests.cs › GetCosmicLattePolls_UnreadableResponse_Returns400WithoutStackTraceAsync |
| AC-2 | Listing poll names with an unreadable Cosmic Latte response | BE | test/Eras.Api.Tests/Errors/InternalDetailsTests.cs › GetCosmicLattePollNames_UnreadableResponse_Returns400WithoutStackTraceAsync |
| AC-3 | A report that fails unexpectedly returns the generic error | BE | test/Eras.Api.Tests/Errors/InternalDetailsTests.cs › GetReport_RepositoryFails_Returns500GenericAsync |
| AC-4 | A poll average for a missing evaluation returns a friendly 400 | BE | test/Eras.Api.Tests/Errors/InternalDetailsTests.cs › GetPollAvg_MissingEvaluation_Returns400WithCleanDetailAsync |
| AC-5 | The report count summary hides a failure | BE | test/Eras.Api.Tests/Errors/InternalDetailsTests.cs › GetCountSummary_RepositoryFails_Returns500GenericAsync |
| AC-6 | A failed import job shows a fixed message | BE | test/Eras.Infrastructure.Tests/Persistence/BackgroundProcessing/ImportQueueBackgroundServiceTests.cs › ProcessJob_UnhandledError_StoresFixedMessageAndLogsExceptionAsync |
| AC-7 | A failed student of an import shows a fixed message | BE | test/Eras.Application.Tests/Services/PollOrchestratorServiceV2Tests.cs › ProcessStudentAsync_SaveFails_ReturnsFixedStudentMessageAsync |
| AC-8 | A business error of an import keeps its friendly message | BE | test/Eras.Application.Tests/Services/PollOrchestratorServiceV2Tests.cs › ProcessStudentAsync_BusinessError_ReturnsItsFriendlyMessageAsync |
| AC-9 | An unexpected error during an attachment upload returns the generic error | BE | test/Eras.Api.Tests/Errors/InternalDetailsTests.cs › UploadAttachment_UnexpectedInvalidOperation_Returns500GenericAsync |
| AC-10 | An unexpected error while creating a feature flag returns the generic error | BE | test/Eras.Api.Tests/Errors/InternalDetailsTests.cs › CreateFeatureFlag_UnexpectedInvalidOperation_Returns500GenericAsync |
| AC-11 | An unexpected argument error during a Cosmic Latte import returns the generic error | BE | test/Eras.Api.Tests/Errors/InternalDetailsTests.cs › StartExtraction_FrameworkArgumentError_Returns500GenericAsync |
| AC-12 | An invalid assessment status update lists plain messages | BE | test/Eras.Api.Tests/Errors/InternalDetailsTests.cs › UpdateAssessment_InvalidStatus_Returns409WithPlainValidationMessagesAsync |
