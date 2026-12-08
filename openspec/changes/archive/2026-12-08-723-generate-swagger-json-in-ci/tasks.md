# Tasks

All tasks run inside the `ERAS-BE` submodule, on the branch `ci/BE-723/generate-swagger-json-in-ci` created from `origin/develop`.
This change has no ACs (`skip_specs: true`), so there is no Traceability table and no AC tags.

## 1. Startup guard (BE)

- [x] 1.1 Write `test/Eras.Api.Tests/OpenApiGenerationTests.cs` (xUnit `Theory`) for `OpenApiGeneration.IsRunningUnderOpenApiTool`: an assembly named `dotnet-swagger` (built with `AssemblyBuilder.DefineDynamicAssembly`) returns true; `Eras.Api`, `Dotnet-Swagger` (ordinal comparison) and `null` return false; verify it fails to compile or fails before 1.2
- [x] 1.2 Add `src/Eras.Api/OpenApiGeneration.cs` (file-scoped namespace `Eras.Api`, `public const string SwaggerCliAssemblyName = "dotnet-swagger"`, `IsRunningUnderOpenApiTool(Assembly? entryAssembly)` with an ordinal comparison), and verify the tests of 1.1 pass with `dotnet test test/Eras.Api.Tests --filter "FullyQualifiedName~OpenApiGenerationTests"`
- [x] 1.3 In `src/Eras.Api/Program.cs`, wrap the two blocks "Apply schema migrations…" and "Legacy Intervention attachment data migration" in `if (!OpenApiGeneration.IsRunningUnderOpenApiTool(Assembly.GetEntryAssembly()))` with a one-line comment saying why, add `using System.Reflection;`, change nothing else, and verify `git diff src/Eras.Api/Program.cs` shows only that wrapper

## 2. Tooling and CI (BE)

- [x] 2.1 Add `swashbuckle.aspnetcore.cli` version `6.6.2` (`commands: ["swagger"]`, `rollForward: false`) to `.config/dotnet-tools.json` next to `husky`, and verify the version equals `Swashbuckle.AspNetCore` in `src/Eras.Api/Eras.Api.csproj` and `dotnet tool restore` succeeds
- [x] 2.2 Add the job `openapi` to `.github/workflows/pr_workflow.yaml`, parallel to `test` (no `needs`): `actions/checkout@v4`, `actions/setup-dotnet@v4` with `8.0`, `dotnet tool restore`, `dotnet build src/Eras.Api/Eras.Api.csproj -c Release`, `mkdir -p artifacts/openapi` (the CLI does not create the folder), `dotnet swagger tofile --output artifacts/openapi/swagger.json src/Eras.Api/bin/Release/net8.0/Eras.Api.dll v1`, `test "$(jq '.paths | length' artifacts/openapi/swagger.json)" -gt 0`, and `actions/upload-artifact@v4` with name `swagger-json` and `if-no-files-found: error`; no `secrets.*`, no `env` configuration; verify the file is valid YAML and the existing `test` and `build` jobs are unchanged (`git diff`)
- [x] 2.3 Run the job's commands locally in `mcr.microsoft.com/dotnet/sdk:8.0` with no environment variables and a read-only copy of the repo, and verify the CLI exits 0, `swagger.json` is written and `.paths` has more than 0 entries

## 3. Verification

- [x] 3.1 Run the AGENTS.md section 8.7 BE gates in `ERAS-BE`: `dotnet build Eras.sln -warnaserror`, `dotnet format Eras.sln --verify-no-changes` and `dotnet test Eras.sln --collect:"XPlat Code Coverage" --results-directory ./TestResults --settings coverlet.runsettings`, and verify all are green with line coverage at or above 25 %
- [x] 3.2 Push the branch and run the workflow on it (`gh workflow run pr_workflow.yaml -R JU-DEV-Bootcamps/ERAS-BE --ref ci/BE-723/generate-swagger-json-in-ci`, or a draft pull request into `develop`), and verify the `openapi` job is green and the `swagger-json` artifact downloads and opens without errors in Swagger Editor, listing the API endpoints
- [x] 3.3 On the same branch, push a temporary commit that removes the guard of 1.3, verify the `openapi` job fails (the CLI cannot reach a database), then revert that commit and verify the job is green again; record both run links in the pull request
- [x] 3.4 Run `git -C ERAS-BE status --short` and verify only the five files of the proposal's Impact changed, then run `openspec validate 723-generate-swagger-json-in-ci --strict` in the parent repo and verify it passes

## Workflow follow-up

- Open the ERAS-BE pull request into `develop` linking `openspec/changes/723-generate-swagger-json-in-ci`; merge after review.
- In the parent repo pull request that carries this change, bump the `ERAS-BE` pointer to the merged commit (never to an unpushed commit).
- Run `/sdd-verify 723-generate-swagger-json-in-ci`, then `/sdd-archive 723-generate-swagger-json-in-ci` (`--skip-specs`) as the last commit of that pull request, after its approval.
- Comment on ERAS#723 that the Problem Details part of its AC completes when ERAS#722 merges, and close it.
