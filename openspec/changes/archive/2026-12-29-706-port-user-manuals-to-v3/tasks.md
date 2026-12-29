# Tasks

## 1. Frontend v3 (FE-React)

Work in `ERAS-FE-React/` on the branch `feature/706/usermanualsmodule`, created from its updated `develop`. Every test is tagged by its `it()` title starting `[706-port-user-manuals-to-v3/AC-n]`.

### Error contract and menu (core and shell)

- [x] 1.1 Write the helper test in `ERAS-FE-React/src/core/http/api-error.test.ts` that `toApiError` reads `code` from a Problem Details body and leaves it undefined when missing, and verify it fails
- [x] 1.2 Add `code` to `ApiError` and read it in `toApiError` in `ERAS-FE-React/src/core/http/api-error.ts`, and verify the test from 1.1 passes and the existing tests still pass
- [x] 1.3 Write the helper test in `ERAS-FE-React/src/core/http/http.test.ts` that a failure whose body is a Blob with a Problem Details JSON becomes an `ApiError` with its `code` and `detail`, and that a Blob that is not JSON becomes a generic `ApiError`, and verify it fails
- [x] 1.4 Read a Blob error body in the response interceptor of `ERAS-FE-React/src/core/http/http.ts` before `toApiError` (D3), and verify the test from 1.3 passes
- [x] 1.5 Write the AC test `[706-port-user-manuals-to-v3/AC-1]` in `ERAS-FE-React/src/app/shell/AppShell.test.tsx`: a Professional picks "User Manuals", the page and the header title "User Manuals" show and the entry is the active one (AC-1), and verify it fails
- [x] 1.6 Write the AC test `[706-port-user-manuals-to-v3/AC-2]` in the same file: a Guest sees the "User Manuals" entry and no "Home", and the entry opens the page (AC-2), and verify it fails
- [x] 1.7 Write the AC test `[706-port-user-manuals-to-v3/AC-3]` in the same file: an Officer sees "Home" then "User Manuals", and "Home" is not active on the manuals page (AC-3), and verify it fails
- [x] 1.8 Add the `everyone` flag to `AppRoute.menu` and make `SideMenu` list such an entry to every signed-in user in `ERAS-FE-React/src/app/routing/routes.tsx` and `src/app/shell/SideMenu.tsx`, add the route `/user-manuals` after Home with a placeholder page, and the keys `shell.menu.userManuals` and `shell.titles.userManuals` in the three language files (AC-1) (AC-2) (AC-3), and verify the tests from 1.5, 1.6 and 1.7 pass and the existing shell tests still pass

### The page

- [x] 1.9 Create `ERAS-FE-React/src/features/user-manuals/types.ts`, `schemas.ts` and `test-handlers.ts` (the `UserManual` interface, its Zod schema, and MSW handlers for the list and the download with overridable answers), and verify `npm run typecheck` passes
- [x] 1.10 Write the AC test `[706-port-user-manuals-to-v3/AC-4]` in `ERAS-FE-React/src/features/user-manuals/UserManualsPage.test.tsx`: two manuals ("Admin Guide" PDF `en` 1.0, "Student Guide" ODT `es` 2.1) in the order received with title, format, language code, version and a download button (AC-4), and verify it fails
- [x] 1.11 Write the AC test `[706-port-user-manuals-to-v3/AC-5]` in the same file: an empty list shows "No user manuals are available yet." and no item (AC-5), and verify it fails
- [x] 1.12 Write the AC test `[706-port-user-manuals-to-v3/AC-6]` in the same file: a 500 with no code on the list shows "Could not load the user manuals. Please try again later." and not the empty text (AC-6), and verify it fails
- [x] 1.13 Create `api.ts` and `use-user-manuals.ts`, `UserManualsPage.tsx` and `ManualItem.tsx` in `ERAS-FE-React/src/features/user-manuals/`, the `userManuals` texts in `en.ts`, `es.ts` and `pt-BR.ts` and the `userManuals` tokens in `src/app/theme.ts` read from v2's `user-manuals.component.scss`, and replace the placeholder route element (AC-4) (AC-5) (AC-6), and verify the tests from 1.10, 1.11 and 1.12 pass
- [x] 1.14 Write the AC tests `[706-port-user-manuals-to-v3/AC-7]` and `[706-port-user-manuals-to-v3/AC-8]`, one `it()` each, in the same file: downloading the PDF is requested with the bearer token and saved as "admin-guide.pdf", and the ODT is saved as "student-guide.odt" (AC-7) (AC-8), and verify they fail
- [x] 1.15 Create `save-file.ts` and `use-download-user-manual.ts` and wire the download button of `ManualItem.tsx` (AC-7) (AC-8), and verify the tests from 1.14 pass
- [x] 1.16 Write the helper test `ERAS-FE-React/src/features/user-manuals/error-message.test.ts` for `errorMessageKey` (each of the four codes, an unknown code, no code), and verify it fails
- [x] 1.17 Write the AC tests `[706-port-user-manuals-to-v3/AC-9]` and `[706-port-user-manuals-to-v3/AC-10]`, one `it()` each, in `UserManualsPage.test.tsx`: the list fails with `manuals_manifest_missing` and with `manuals_manifest_invalid` and shows its message (AC-9) (AC-10), and verify they fail
- [x] 1.18 Write the AC tests `[706-port-user-manuals-to-v3/AC-11]`, `[706-port-user-manuals-to-v3/AC-12]` and `[706-port-user-manuals-to-v3/AC-13]`, one `it()` each, in the same file: the download fails with `manuals_file_missing`, with `manuals_not_found` (the list stays) and with no code, shows its message and saves nothing (AC-11) (AC-12) (AC-13), and verify they fail
- [x] 1.19 Write the AC test `[706-port-user-manuals-to-v3/AC-14]` in the same file: a failed download then a successful one of another manual clears the message and saves the second file (AC-14), and verify it fails
- [x] 1.20 Create `error-message.ts` and show the message of each code on the list and on the download, with the three-language texts of the four codes and the generic one (AC-6) (AC-9) (AC-10) (AC-11) (AC-12) (AC-13) (AC-14), and verify the tests from 1.16, 1.17, 1.18 and 1.19 pass and the generic test of 1.12 still passes
- [x] 1.21 Compare the page with v2 side by side (wide and narrow screen) and fix every visual difference in the theme tokens, and verify the developer confirms parity in the validation step

### E2E

- [x] 1.22 Add `ERAS-FE-React/e2e/user-manuals.spec.ts`, a smoke test with no AC key, tagged as the other specs: each role (Guest included) sees "User Manuals" in the side menu and opens the page, and verify `npm run e2e` passes in mocked mode
- [x] 1.23 Fix the visual differences found in validation round 1 (F-1 to F-3 of the Validation log): menu entry padding and icon gap, and the width of the Home key figure cards, all as theme tokens, and verify `npm run lint`, `npm run typecheck` and the tests of `src/app` and `src/features/home` still pass (no AC: a visual parity fix, which jsdom cannot test)

## 2. Verification

- [x] 2.1 The AGENTS.md section 8.7 gates pass in `ERAS-FE-React/`: `npm run lint`, `npm run typecheck`, `npm run test:ci` (coverage >= 15%), `npm run build`, `npm audit --audit-level=high`
- [x] 2.2 The AC traceability check (AGENTS.md section 8.6, `bash .claude/skills/sdd-implement/scripts/check-impl.sh 706-port-user-manuals-to-v3 --final`) shows exactly 1 test per AC on `FE-React`, and `openspec validate 706-port-user-manuals-to-v3 --strict` passes

## Traceability

| AC | Scenario | Side | Test |
|----|----------|------|------|
| AC-1 | A professional opens the page from the side menu | FE-React | src/app/shell/AppShell.test.tsx › [706-port-user-manuals-to-v3/AC-1] opens the User Manuals page from the side menu for a professional |
| AC-2 | A Guest sees only the User Manuals entry | FE-React | src/app/shell/AppShell.test.tsx › [706-port-user-manuals-to-v3/AC-2] shows a Guest the User Manuals entry and no Home entry |
| AC-3 | The other entries keep their order | FE-React | src/app/shell/AppShell.test.tsx › [706-port-user-manuals-to-v3/AC-3] lists Home before User Manuals and marks only the open page |
| AC-4 | Manuals are listed with their details | FE-React | src/features/user-manuals/UserManualsPage.test.tsx › [706-port-user-manuals-to-v3/AC-4] lists the manuals with their details, in the order received |
| AC-5 | Empty state when there are no manuals | FE-React | src/features/user-manuals/UserManualsPage.test.tsx › [706-port-user-manuals-to-v3/AC-5] shows the empty state when there are no manuals |
| AC-6 | A failed list shows an error message | FE-React | src/features/user-manuals/UserManualsPage.test.tsx › [706-port-user-manuals-to-v3/AC-6] shows the generic error, not the empty state, when the list fails |
| AC-7 | Download the PDF manual | FE-React | src/features/user-manuals/UserManualsPage.test.tsx › [706-port-user-manuals-to-v3/AC-7] downloads the PDF manual with its declared file name and the user token |
| AC-8 | Download the ODT manual | FE-React | src/features/user-manuals/UserManualsPage.test.tsx › [706-port-user-manuals-to-v3/AC-8] downloads the ODT manual with its declared file name |
| AC-9 | A missing manifest shows its message on the list | FE-React | src/features/user-manuals/UserManualsPage.test.tsx › [706-port-user-manuals-to-v3/AC-9] shows the missing manifest message when the list fails with its code |
| AC-10 | An invalid manifest shows its message on the list | FE-React | src/features/user-manuals/UserManualsPage.test.tsx › [706-port-user-manuals-to-v3/AC-10] shows the invalid manifest message when the list fails with its code |
| AC-11 | A missing file shows its message on the download | FE-React | src/features/user-manuals/UserManualsPage.test.tsx › [706-port-user-manuals-to-v3/AC-11] shows the missing file message when the download fails with its code |
| AC-12 | A manual that no longer exists shows its message on the download | FE-React | src/features/user-manuals/UserManualsPage.test.tsx › [706-port-user-manuals-to-v3/AC-12] shows the manual not found message and keeps the list when the download fails with its code |
| AC-13 | A failed download without a known code shows the generic message | FE-React | src/features/user-manuals/UserManualsPage.test.tsx › [706-port-user-manuals-to-v3/AC-13] shows the generic message when the download fails with no code |
| AC-14 | A later successful download clears the error message | FE-React | src/features/user-manuals/UserManualsPage.test.tsx › [706-port-user-manuals-to-v3/AC-14] clears the error message after a successful download of another manual |
