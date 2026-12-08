# Proposal

**Status:** Approved
**Plan:** Approved

## Why

The OpenAPI spec of the backend (`swagger.json`) only exists while someone runs the API with `EnableSwagger=true`,
so the web clients, and the React client in particular, have no current API contract they can download without
running the backend locally. Every backend pull request should produce it. Issue: ERAS#723 (B4 of ERAS#721).

## What Changes

- **ERAS-BE CI:** a new job `openapi` in `ERAS-BE/.github/workflows/pr_workflow.yaml` (pull requests into
  `develop`, plus `workflow_dispatch`). It restores the .NET tools, builds `src/Eras.Api` in Release, writes
  `artifacts/openapi/swagger.json` with the Swashbuckle CLI (`dotnet swagger tofile … v1`), checks that the
  document lists at least one path, and uploads it as the workflow artifact `swagger-json`. It uses no secrets,
  no configuration values and no service containers. A build error, a non-zero CLI exit, an empty `paths` or a
  missing file fail the job.
- **ERAS-BE tooling:** `swashbuckle.aspnetcore.cli` 6.6.2 added to `ERAS-BE/.config/dotnet-tools.json`. Its
  version must equal the `Swashbuckle.AspNetCore` package in `src/Eras.Api/Eras.Api.csproj` (6.6.2).
- **ERAS-BE startup guard:** the Swashbuckle CLI runs `Program.cs` up to `app.Run()`, so today it executes the two
  startup data migrations (`IDataBase.MigrateAsync` and `IInterventionAttachmentMigrationStartupTask.RunAsync`)
  and fails without a database. A new `src/Eras.Api/OpenApiGeneration.cs` exposes
  `IsRunningUnderOpenApiTool(Assembly? entryAssembly)`, true only when the entry assembly is the CLI
  (`dotnet-swagger`), and `Program.cs` skips those two blocks in that case. Under `dotnet run`, Docker and the
  tests the entry assembly is not the CLI, so startup is unchanged.
- **ERAS-BE tests:** `test/Eras.Api.Tests/OpenApiGenerationTests.cs` for the guard.

**Out of scope:** committing `swagger.json` and a contract drift check (the issue's optional follow-up);
generating client types (ADR-0014); the Problem Details error format itself (ERAS#722); a `SwaggerDoc` title;
an extra OpenAPI validator; upgrading Swashbuckle or the actions versions of the existing `test` and `build`
jobs; any change to `ERAS-FE` or `ERAS-FE-React`.

## Capabilities

### New Capabilities

### Modified Capabilities

## Impact

- **Sides (openspec/sides.conf):** BE only (`ERAS-BE`): CI, tooling and the composition root. FE and FE-React:
  none.
- **Files:** `ERAS-BE/.github/workflows/pr_workflow.yaml`, `ERAS-BE/.config/dotnet-tools.json`,
  `ERAS-BE/src/Eras.Api/Program.cs`, `ERAS-BE/src/Eras.Api/OpenApiGeneration.cs` (new),
  `ERAS-BE/test/Eras.Api.Tests/OpenApiGenerationTests.cs` (new). `artifacts/` is already in `ERAS-BE/.gitignore`.
- **Roles / who can do what:** no change.
- **API contract:** none changed; the change only publishes it.
- **Data / migration:** none. The startup migrations still run on every real start.
- **Risk:** low. Checked on 2026-12-04 in `mcr.microsoft.com/dotnet/sdk:8.0` with no environment variables or
  secrets (ERAS-BE `8bddb0c9`): today's code makes the CLI exit with 134 (`Host can't be null` from Npgsql via
  `AppDbContext.MigrateAsync`); with the two migration blocks skipped under the CLI it exits 0 and writes a
  188 KB OpenAPI 3.0.1 document with 89 paths, 111 operations and the `ProblemDetails` schema. Service
  registration (API, infrastructure, persistence, Keycloak) needs no configuration. The guard cannot skip the
  migrations in production: it reads the process entry assembly, which is only `dotnet-swagger` under the CLI.
- **Rollback:** `git revert` of the ERAS-BE commit removes the job, the tool entry and the guard.
- **Depends on:** nothing to start. The issue's AC "the spec includes the Problem Details error responses (B2)"
  is fully met only when ERAS#722 adds the global 401/403/500 declarations; today the schema is present and 35
  operations reference it for 400. No change to this job is needed then.

No behavior changes, so this change sets `skip_specs: true` (AGENTS.md section 8.1, tooling and CI).

## Decisions

Assumptions recorded at proposal time (2026-12-04), for the reviewer to confirm:

- **Skip the startup migrations by entry assembly** (`dotnet-swagger`) rather than a configuration flag such as
  `Database:MigrateOnStartup` (a new production setting that could be turned off by mistake) or a Postgres service
  container in the job (contradicts the issue's "does not need a running database").
- **Ship before ERAS#722**; the Problem Details part of the issue's AC completes when ERAS#722 merges (see Impact).
- **Pull requests into `develop` only**, like the existing `test` and `build` jobs of `pr_workflow.yaml`, plus
  `workflow_dispatch` to run it on any branch.
- **No custom document title** (today `Eras.Api, Version=1.0.0.0, …`) and **no extra validator** beyond the
  `paths` check: Swashbuckle output is valid OpenAPI by construction; QA opens the artifact once in Swagger Editor.
- **New job in parallel** with `test` (no `needs`), so a contract failure shows even when tests fail.

## Validation log

- Skipped: no BE controller or FE change (CI job, tool manifest and a startup guard in `Program.cs`).
- Verified 2026-12-07: no gaps, no drift, gates green. ERAS-BE `1c26b9b8` (JU-DEV-Bootcamps/ERAS-BE#591,
  squash-merged) changes only the five files of Impact; in `mcr.microsoft.com/dotnet/sdk:8.0`,
  `dotnet build Eras.sln -warnaserror` 0 warnings, `dotnet format --verify-no-changes` clean (LF checkout),
  `dotnet test` 2168 passed with 89.5 % line coverage; the `openapi` job is green on the PR and fails without
  the guard (runs 47465537689, 47465897955, 47466275947).
