# Design

## Context

See `proposal.md` (Why) and `specs/user-manuals/spec.md` (AC-1..AC-14, all side `FE-React`). The backend already serves the page: `GET api/v1/manuals` (a list of `{ id, title, language, version, fileName, fileFormat }`, sorted by title, `fileFormat` in capitals, language as a code such as `es`) and `GET api/v1/manuals/{id}/download`, both for any signed-in user, and their failures are Problem Details bodies with a `code` member (`manuals_manifest_missing`, `manuals_manifest_invalid`, `manuals_file_missing`, `manuals_not_found`; `UserManualsErrorCodes` in `ERAS-BE/Eras.Error/Bussiness/UserManualsException.cs`, ADR-0004, ADR-0018). Nothing changes in `ERAS-BE`.

What v3 has today and this change builds on (all in `ERAS-FE-React/`):

- `src/app/routing/routes.tsx`: the route table (`AppRoute` with `roles`, `titleKey`, `menu`, `userMenu`). A route with `roles: []` is open to every signed-in user.
- `src/app/shell/SideMenu.tsx`: lists a route with a `menu` entry only when `canAccess(roles, route.roles.length > 0 ? route.roles : ERAS_ROLES, roleNames)`; for an open route that means the three ERAS roles, so a Guest never sees it. Home relies on this (living spec `app-shell` AC-3), so the rule cannot simply change for every open route.
- `src/core/http/http.ts` and `api-error.ts`: the one axios client. Its response interceptor turns every failure into an `ApiError(status, message, validationErrors)` with `toApiError`, which reads `detail` and `errors` from the body. It does not read `code`, and it cannot read a body that arrives as a `Blob`.
- `src/features/account-information/` and `src/features/home/`: the feature pattern (`types.ts`, `schemas.ts` with Zod, `api.ts`, `use-*.ts` TanStack hooks, `test-handlers.ts` with MSW, page and test files next to each other).
- `src/core/i18n/{en,es,pt-BR}.ts`, `src/app/theme.ts` (tokens per page in `labels`, copied from v2), `src/test/render.tsx` (`renderWithProviders`, a client with the token `test-token`).

v2's page for reference (read only): `ERAS-FE/src/app/modules/user-manuals/user-manuals.component.{ts,html,scss}`, `core/constants/messages.ts` (`USER_MANUALS_MESSAGES`), `core/components/sidebar/sidebar v2/sidebar.model-v2.ts`.

## Goals / Non-Goals

**Goals:**
- Cover AC-1..AC-14 in `ERAS-FE-React` only, with one tagged test per AC.
- Reuse the existing patterns; add nothing to the shell except what a Guest entry needs.

**Non-Goals:**
- No download progress, preview, search or sorting on the page.
- No shared component: the list item stays inside the feature until a second feature needs it (AGENTS.md §4.2).

## Decisions

### D1. The menu entry of a route can be listed to every signed-in user
**Choice:** `AppRoute.menu` gets an optional `everyone: true`. `SideMenu` lists such an entry without calling `canAccess`; every other entry keeps its rule. The route is `{ path: '/user-manuals', roles: [], titleKey: 'shell.titles.userManuals', menu: { labelKey: 'shell.menu.userManuals', icon: MenuBookRounded, everyone: true } }`, placed after Home, so the order is Home then User Manuals (AC-1, AC-2, AC-3).
**Alternative:** make `roles: []` mean "listed to everyone" and give Home explicit ERAS roles → it would also block a Guest from opening Home by its address, which design D12 of change 0008 keeps open. Rejected.

### D2. `ApiError` carries the `code` of a Problem Details body
**Choice:** `ApiError` gets `readonly code: string | undefined`, a fourth constructor argument that defaults to `undefined`, set by `toApiError` from the `code` member when it is a non-empty string. Every existing call keeps working (AC-9..AC-14).
**Alternative:** read the `code` in the feature from the axios error → impossible, the interceptor has already replaced the axios error with an `ApiError` and the body is never kept (ADR-0014).
**ADR:** ADR-0014 (follows it: failures arrive as `ApiError`, the raw body is not kept) and ADR-0018 (the `code` member is part of the contract).

### D3. The error body of a blob download is read before it becomes an `ApiError`
**Choice:** the download asks for `responseType: 'blob'`, and on a failure the body is a `Blob`. The response interceptor in `http.ts` reads a `Blob` error body as text and parses it as JSON (when that fails the body stays unreadable and the error is generic), then hands it to `toApiError`. The change is generic, so any later file download gets the same behavior (AC-11, AC-12, AC-13).
**Alternative:** download as `arraybuffer` or with `fetch` in the feature → `fetch` is banned outside `src/core/http` by lint, and an `arraybuffer` has the same problem. A special client for downloads → a second client contradicts ADR-0015.

### D4. The page reads and downloads through TanStack Query, and saves the file with a temporary link
**Choice:** `useUserManuals()` is a `useQuery` on key `['user-manuals', 'list']`; `useDownloadUserManual()` is a `useMutation` whose function fetches the blob and saves it with `saveFile(blob, fileName)` (an object URL on a temporary `<a download>`, revoked right after, as v2 does). One mutation instance serves the whole list: starting a download clears the previous error, so a later success removes the message (AC-14), and a failed download keeps the list on screen (AC-12, A4). The file name comes from the manual's `fileName` of the list, never from the response (AC-7, AC-8).
**Alternative:** `useState` for the list and the error → forbidden by ADR-0015 (server data only in Query hooks).
**ADR:** ADR-0015.

### D5. One message per error code, chosen by a small pure function
**Choice:** `errorMessageKey(error, 'list' | 'download')` in `src/features/user-manuals/error-message.ts` maps `manuals_manifest_missing` and `manuals_manifest_invalid` (list), `manuals_file_missing` and `manuals_not_found` (download), and any other failure, to an i18n key under `userManuals.errors`; the generic key is the fallback (AC-6, AC-9..AC-13). The four codes are string constants of the feature, not shared with another module.
**Alternative:** one message per HTTP status → the same status (500) carries three different codes. Rejected.

### D6. Texts and tokens
**Choice:** every text is a key in `en.ts`, `es.ts` and `pt-BR.ts` under `userManuals` (title, empty, loading, the generic error, the four code messages, the download button name "Download {{title}}"), plus `shell.menu.userManuals` and `shell.titles.userManuals`; the English values are v2's. The visual values of the page (padding 1.5rem, list gap 0.75rem, item padding 0.75rem 1rem, 1px neutral-300 border, 0.5rem radius, title weight 600, neutral-600 meta text in v2's small font size) go in a `userManuals` group of the theme's `labels`, read from v2's `user-manuals.component.scss` and `src/styles/utils/` when implemented (ADR-0016; exact parity with v2, fix any difference at once).
**Alternative:** values written in the component → forbidden by ADR-0016.
**ADR:** ADR-0012 (texts in three languages), ADR-0016.

**Added in validation round 1:** the side menu spacing and the Home key figure card width are also tokens of the theme (D6's rule). The `KpiCard` change touches the Home feature, outside this change's capability; it is a small parity fix the developer asked for during validation and is listed in the table below so the change does not drift silently. Any further Home parity work gets its own change.

## Changes by layer

### Frontend (`ERAS-FE-React/`)

| Piece | Change | Files | ACs |
|---|---|---|---|
| Route and menu | New route `/user-manuals`, new `everyone` flag on `AppRoute.menu`, `SideMenu` honors it | `src/app/routing/routes.tsx`, `src/app/shell/SideMenu.tsx` | AC-1, AC-2, AC-3 |
| Error contract | `ApiError.code`; `toApiError` reads it; the interceptor reads a Blob error body | `src/core/http/api-error.ts`, `src/core/http/http.ts` | AC-9..AC-13 |
| Types and schema | `UserManual` interface mirroring the list item (`id`, `title`, `language`, `version`, `fileName`, `fileFormat`), Zod schema | `src/features/user-manuals/types.ts`, `schemas.ts` (new) | AC-4 |
| API | `getUserManuals(client, signal)` and `downloadUserManual(client, id)` (`responseType: 'blob'`) | `src/features/user-manuals/api.ts` (new) | AC-4, AC-7, AC-8 |
| Hooks | `useUserManuals`, `useDownloadUserManual` | `src/features/user-manuals/use-user-manuals.ts`, `use-download-user-manual.ts` (new) | AC-4..AC-8, AC-14 |
| Helpers | `saveFile`, `errorMessageKey` | `src/features/user-manuals/save-file.ts`, `error-message.ts` (new) | AC-7, AC-8, AC-9..AC-13 |
| Page | `UserManualsPage` (list, empty, loading, error) and `ManualItem` (book icon, title, "PDF · es · v1.0", download button) | `src/features/user-manuals/UserManualsPage.tsx`, `ManualItem.tsx` (new) | AC-4, AC-5, AC-6 |
| Texts | `userManuals` group, menu label and title in the three languages | `src/core/i18n/en.ts`, `es.ts`, `pt-BR.ts` | AC-1..AC-14 |
| Theme | `userManuals` tokens in `labels` | `src/app/theme.ts` | AC-4 |
| Test data | MSW handlers for both endpoints | `src/features/user-manuals/test-handlers.ts` (new) | AC-4..AC-14 |
| Visual parity fixes (validation round 1, F-1 to F-3) | Menu entries get 16px side padding and a 16px icon gap; the key figure cards of Home keep the width of their longest title word and get a minimum width. Found while validating the page, fixed here at the developer's request; no AC, no new test (jsdom does not lay out) | `src/app/shell/SideMenu.tsx`, `src/app/theme.ts` (`menu.itemPaddingX`, `menu.iconGap`, `kpiCardMinWidth`), `src/features/home/KpiCard.tsx` | none |
| E2E | One smoke test per role: the entry shows and the page opens (no AC key, `e2e/README.md`) | `e2e/user-manuals.spec.ts` (new) | none |

## API contract

No change. v3 calls `GET /api/v1/manuals` and `GET /api/v1/manuals/{id}/download` as they are, and reads the `code` member of their Problem Details errors. The new `UserManual` interface mirrors the backend's `UserManualDto` read only (the fields the page uses).

## Test strategy

All tests are Vitest + React Testing Library + MSW (`renderWithProviders`), each `it()` title starts with its key `[706-port-user-manuals-to-v3/AC-n]`.

| AC | Side | Test |
|---|---|---|
| AC-1 | FE-React | `src/app/shell/AppShell.test.tsx`: a Professional picks "User Manuals", sees the page, the header title and the active entry |
| AC-2 | FE-React | same file: a Guest sees "User Manuals" and no "Home", and the entry opens the page |
| AC-3 | FE-React | same file: an Officer sees "Home" then "User Manuals", and Home is not active on the manuals page |
| AC-4 | FE-React | `src/features/user-manuals/UserManualsPage.test.tsx`: two manuals in the order received, each with title, format, language code, version and a download button |
| AC-5 | FE-React | same file: empty list shows the empty text and no item |
| AC-6 | FE-React | same file: a 500 with no code shows the generic message and no empty text |
| AC-7 | FE-React | same file: clicking download of a PDF requests it with the bearer token and saves it as "admin-guide.pdf" (the temporary link's `download`) |
| AC-8 | FE-React | same file: the same for the ODT manual, saved as "student-guide.odt" |
| AC-9 | FE-React | same file: `manuals_manifest_missing` on the list shows its message |
| AC-10 | FE-React | same file: `manuals_manifest_invalid` on the list shows its message |
| AC-11 | FE-React | same file: `manuals_file_missing` on the download shows its message and saves nothing |
| AC-12 | FE-React | same file: `manuals_not_found` on the download shows its message, saves nothing and keeps the list |
| AC-13 | FE-React | same file: a 500 with no code on the download shows the generic message and saves nothing |
| AC-14 | FE-React | same file: a failed download then a successful one clears the message and saves the second file |

Helper tests with no AC tag: `src/core/http/api-error.test.ts` (reads `code`, none when missing), `src/core/http/http.test.ts` (a Blob error body is read as Problem Details), `src/features/user-manuals/error-message.test.ts`. The calls of `api.ts` are proved by the AC-4, AC-7 and AC-8 tests. The i18n tests already fail a missing key in a language.

## Risks / Trade-offs

- [jsdom may not implement `Blob.text()`, `URL.createObjectURL` or a real file save] → the first test (AC-4/AC-7) runs early; the interceptor reads the Blob with `FileReader` if `text()` is missing, and the tests stub `URL.createObjectURL` and spy on the temporary link's click.
- [The Guest entry changes who sees a menu item in a shared component] → covered by AC-2 and the existing `app-shell` ACs (Guest still sees no Home).
- [A Blob error body that is not JSON] → the download shows the generic message (AC-13 shape).
- [Visual parity with v2] → tokens are read from v2's styles when implemented and checked by the developer in the validation step.

## Migration Plan

No data or deployment step. Rollback is reverting the FE-React PR; v2 and the backend are untouched.

## Follow-ups

- If a second feature needs a file download, move `saveFile` to `src/shared/`.
- The living `app-shell` spec still says a screen v3 does not have yet has no entry; when v3 gets more screens, review that wording.
