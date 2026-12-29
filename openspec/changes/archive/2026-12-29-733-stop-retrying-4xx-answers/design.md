## Context

The spec (`specs/api-request-retries/spec.md`) asks v3 to stop repeating a request the backend refused with a 4xx answer, and to keep repeating the failures that may pass later. Today `src/app/AppProviders.tsx` builds the app's client with `new QueryClient()` and no options, so TanStack Query's default applies: 3 repeats with a growing wait (about 1, 2 and 4 seconds), whatever the failure. Every backend failure already reaches a query as an `ApiError` (`src/core/http/api-error.ts`) whose `status` is the HTTP status, or 0 when no answer arrived. The unit tests never see the bug: `src/test/render.tsx` always passes its own client with `retry: false`. One query already opts out for its own reasons (`src/features/home/use-connected-services.ts`, `retry: false`) and keeps doing so.

## Goals / Non-Goals

**Goals:**
- One retry policy for every query of the app: no repeat for an `ApiError` with a 4xx status, the current 3 repeats for anything else (AC-1, AC-2, AC-3).
- A way to test the app's real policy, since the helpers of the tests replace the client (AC-1, AC-4).
- The Guest on Home stops loading right after the refusal (AC-4), and the E2E test no longer expects a failure.

**Non-Goals:**
- Changing the number of repeats or the wait between them.
- A policy per feature: only the default of the client changes; a query that sets its own `retry` keeps it.
- Touching how a 401 is handled (`src/core/http/http.ts` sends the user to the login).

## Decisions

### D1. The app's query client is built by a function, with the retry policy as its default
**Choice:** a new `src/app/query-client.ts` exports `createQueryClient()`. It returns a `QueryClient` whose default `retry` is a function: `false` when the failure is an `ApiError` with a status from 400 to 499, and `failureCount < 3` otherwise (the library's own default count). `AppProviders` calls it instead of `new QueryClient()`. The decision lives in `src/app/` (bootstrap layer), next to the providers, and uses `ApiError` from `core`, which the layers allow.
**Alternative:** write the options inline in `AppProviders` → the policy could not be tested without rendering the whole provider tree, and `src/test/render.tsx` could not reuse it.
**ADR:** ADR-0015 (server state lives in TanStack Query; this only sets its default).

### D2. The 4xx rule looks at `ApiError.status`, not at the axios error
**Choice:** the interceptor of the HTTP client already turns every failure into an `ApiError` before a query sees it (`toApiError`), so the function tests `error instanceof ApiError && error.status >= 400 && error.status < 500`. A failure with no answer is an `ApiError` with status 0 and a 5xx has status 500 or more: both fall to the default count.
**Alternative:** read `error.response.status` of axios → it would couple the app layer to axios, which ADR-0014 keeps inside `core/http`.

### D3. The test helper can take a client, so a screen test can use the real policy
**Choice:** `renderWithProviders` (`src/test/render.tsx`) gets an optional `queryClient` option; when absent it keeps creating the client with `retry: false`, so no existing test changes. AC-4 passes `createQueryClient()`. A feature's test cannot import it from `src/app` (the layers of ADR-0015, enforced by lint), so `src/test/render.tsx` re-exports it and the test imports it from there.
**Alternative:** make every test use the real client → the other 170 tests would wait for repeats and become slow and flaky.

### D4. The tests of the repeats set the wait to zero, the test of the refusal does not
**Choice:** the tests of AC-2 and AC-3 set `retryDelay: 0` on the client they use, so a repeat is immediate. The tests of AC-1 and AC-4 keep the real wait on purpose: they pass only because no repeat is waited for (the first repeat would come after about 1 second, and both read the result within that time).
**Alternative:** fake timers → more machinery for the same proof.

## Changes by layer

### Frontend (`ERAS-FE-React/`)

| Piece | Change | Files | ACs |
|---|---|---|---|
| Query client | `createQueryClient()` with the retry policy as default `retry` (new) | `src/app/query-client.ts` | AC-1, AC-2, AC-3 |
| Providers | `AppProviders` builds its client with `createQueryClient()` | `src/app/AppProviders.tsx` | AC-1, AC-4 |
| Test helper | `renderWithProviders` takes an optional `queryClient` | `src/test/render.tsx` | AC-4 |
| E2E clean-up | Remove the expected failure and the longer wait of the Guest on Home (no AC) | `e2e/home.spec.ts` | none |

## Test strategy

AC tests are Vitest tests next to the unit, tagged in the title. The tests of AC-1 to AC-3 render a small component with `useQuery` through the real HTTP client against MSW (a handler that counts its requests); no UI text is involved.

| AC | Side | Layer / project | Planned test (file › name) |
|---|---|---|---|
| AC-1 | FE-React | `src/app/` | `query-client.test.tsx` › `[733-stop-retrying-4xx-answers/AC-1] sends a request the backend refused with 403 only once` |
| AC-2 | FE-React | `src/app/` | `query-client.test.tsx` › `[733-stop-retrying-4xx-answers/AC-2] sends a request again after a 500 and shows the data` |
| AC-3 | FE-React | `src/app/` | `query-client.test.tsx` › `[733-stop-retrying-4xx-answers/AC-3] sends a request again after a failure with no answer and shows the data` |
| AC-4 | FE-React | `src/features/home/` | `HomePage.test.tsx` › `[733-stop-retrying-4xx-answers/AC-4] shows a Guest the empty sections within a second of the refusals` |

The tests of AC-2 and AC-3 protect behavior that already works, so they pass before the change; each is proved able to fail by temporarily turning the repeats off. Extra edge-case tests carry no AC tag: a 404 and a 499 are not repeated, and a 401 is not covered. The E2E clean-up has no AC key. Coverage gate: FE-React >= 15% (AGENTS.md §8.7).

## Risks / Trade-offs

- [A 4xx that would pass on a repeat is now final] → the spec fixes this on purpose (assumption settled in the clarification session); no ERAS endpoint answers 408 or 429.
- [The change applies to every query of the app] → the queries ported so far (Home, Account & Information, User Manuals) either need no repeat of a 4xx or already opt out; their tests use their own client, so they are unaffected.
- [The AC-1 and AC-4 tests read their result within the first repeat's wait] → if a machine is very slow they could fail for the wrong reason; they assert the request count too, so a failure names what happened.

## Follow-ups

- The Connected Services checks set `retry: false` on their own; once this policy lands, that line may be redundant for 4xx but not for 5xx, so it stays.
