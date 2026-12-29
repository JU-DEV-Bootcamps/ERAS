## 1. Frontend v3 (FE-React)

- [x] 1.1 Extract `ERAS-FE-React/src/app/query-client.ts` exporting `createQueryClient()` that returns `new QueryClient()` with no options, and make `AppProviders` use it; no behavior changes, and verify `npm run test:ci` still passes
- [x] 1.2 Add an optional `queryClient` option to `renderWithProviders` in `ERAS-FE-React/src/test/render.tsx`, keeping the no-repeat client as the default, and verify the tests of `src/features/home` still pass
- [x] 1.3 Write the AC test `[733-stop-retrying-4xx-answers/AC-1]` in `ERAS-FE-React/src/app/query-client.test.tsx`: a request answered 403 is sent once and the query reports its error within a second (AC-1), and verify it fails because the request is repeated
- [x] 1.4 Write the AC test `[733-stop-retrying-4xx-answers/AC-4]` in `ERAS-FE-React/src/features/home/HomePage.test.tsx`: a Guest on Home, rendered with `createQueryClient()`, sees the two sections with no loading indicator within a second of the 403 answers (AC-4), and verify it fails because they are still loading
- [x] 1.5 Write the AC test `[733-stop-retrying-4xx-answers/AC-2]` in `ERAS-FE-React/src/app/query-client.test.tsx` with `retryDelay: 0`: a 500 then the data shows the data and no error (AC-2), and verify it passes and fails when the repeats are temporarily turned off
- [x] 1.6 Write the AC test `[733-stop-retrying-4xx-answers/AC-3]` in the same file with `retryDelay: 0`: a failure with no answer then the data shows the data and no error (AC-3), and verify it passes and fails when the repeats are temporarily turned off
- [x] 1.7 Implement the retry policy in `createQueryClient()`: no repeat for an `ApiError` with status 400 to 499, `failureCount < 3` for anything else (AC-1) (AC-2) (AC-3) (AC-4), and verify the tests from 1.3, 1.4, 1.5 and 1.6 pass
- [x] 1.8 Add the edge-case tests with no AC tag in the same file (a 404 and a 499 are sent once) and verify they pass
- [x] 1.9 Remove the `test.fail` line and the longer wait `RETRIED_403_TIMEOUT` of the Guest in `ERAS-FE-React/e2e/home.spec.ts` (no AC), and verify `npm run e2e` passes with no expected failure left, with no dev server on port 5173

## 2. Verification

- [x] 2.1 The AGENTS.md section 8.7 gates pass in `ERAS-FE-React/`: `npm run lint`, `npm run typecheck`, `npm run test:ci` (coverage >= 15%), `npm run build`, `npm audit --audit-level=high`
- [x] 2.2 The AC traceability check (AGENTS.md section 8.6, `bash .claude/skills/sdd-implement/scripts/check-impl.sh 733-stop-retrying-4xx-answers --final`) shows exactly 1 test per AC on `FE-React`, and `openspec validate 733-stop-retrying-4xx-answers --strict` passes

## Traceability
| AC | Scenario | Side | Test |
|----|----------|------|------|
| AC-1 | A refused request is sent once | FE-React | src/app/query-client.test.tsx › [733-stop-retrying-4xx-answers/AC-1] sends a request the backend refused with 403 only once |
| AC-2 | A server error is repeated | FE-React | src/app/query-client.test.tsx › [733-stop-retrying-4xx-answers/AC-2] sends a request again after a 500 and shows the data |
| AC-3 | A request with no answer is repeated | FE-React | src/app/query-client.test.tsx › [733-stop-retrying-4xx-answers/AC-3] sends a request again after a failure with no answer and shows the data |
| AC-4 | A Guest on Home does not wait | FE-React | src/features/home/HomePage.test.tsx › [733-stop-retrying-4xx-answers/AC-4] shows a Guest the empty sections within a second of the refusals |
