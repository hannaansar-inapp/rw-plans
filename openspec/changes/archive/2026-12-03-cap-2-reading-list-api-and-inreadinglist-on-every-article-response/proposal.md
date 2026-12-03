## Why

Conduit currently has no "read later" functionality. A signed-in reader needs a private list of articles saved for later reading, with add/remove endpoints and saved state visible wherever an article is shown. CAP-1 established the persistence model; this capability delivers the API layer and the `inReadingList` field on every article response.

## What Changes

- **New endpoint**: `POST /api/articles/:slug/reading-list` — add an article to the reader's list (authenticated, idempotent)
- **New endpoint**: `DELETE /api/articles/:slug/reading-list` — remove an article from the reader's list (authenticated, idempotent)
- **New endpoint**: `GET /api/articles/reading-list?offset&limit` — list the reader's saved articles, newest-saved-first with paging
- **New response field**: `inReadingList: boolean` on every article object returned by get, list, feed, create, update, favourite and unfavourite
- **Modified response shape**: Favourite/unfavourite endpoints move onto `articleMapper` (keeping their existing extra fields) so `inReadingList` is included
- **New logger module**: Writes one JSON line per failed add/remove to stdout
- All changes are **additive**; no field is renamed or removed

## Capabilities

### New Capabilities
- `backend-reading-list-api`: Three authenticated reading-list endpoints (add, remove, list) with idempotency, visibility filtering, paging and structured failure logging. The `inReadingList` boolean on every article response, including moving favourite/unfavourite through `articleMapper`.

### Modified Capabilities
(No existing requirement-level behavior is changed. Favourite/unfavourite gain `inReadingList` additively; their existing fields `id`, `authorId`, `favoritedBy`, `favorited` and `favoritesCount` are preserved.)

## Impact

- **Backend member**: `src/app/routes/article/article.controller.ts` (new routes), `article.service.ts` (new service functions, refactored favourite/unfavourite), `article.mapper.ts` (new field), new `src/app/logger.ts` module
- **Backend tests**: Jest service tests for add/remove/list, idempotency, visibility, ordering, 401, cross-reader isolation, `inReadingList` on every path, favourite-field regression, logger call
- **API**: Additive — three new endpoints under `/api/articles/`, one new field on existing article responses
- **Dependencies**: None new (ADR-004 prohibits a logging library)
- **Governed by**: ADR-003 (API shape), ADR-004 (failure logging)

Out of scope: DB-backed constraint/cascade/concurrency tests and e2e/CI (CAP-3), reading-list UI (CAP-4–CAP-6), fixing existing favourite 500 on missing slug, JWT fallback secret, hardcoded API root, `favoritedBy` over-fetch, profile page-size bug.
