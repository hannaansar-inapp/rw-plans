## Why

The frontend header needs a reading list count badge, but the reading-list API response currently only provides `articlesCount` (which the frontend reading-list page already uses for its "N saved articles" label). The badge requires a separate `readingListCount` field so both consumers can read independently.

## What Changes

- Add `readingListCount` (number) to the response of `GET /api/articles/reading-list`, alongside the existing `articlesCount`.
- Both fields carry the same total count of the reader's visible saved articles.
- Purely additive — no existing field is renamed or removed.

## Capabilities

### New Capabilities

### Modified Capabilities

- `backend-reading-list-api`: The `GET /api/articles/reading-list` response gains a `readingListCount` field. The existing `articlesCount` remains unchanged.

## Impact

- **Member:** `backend`
- **API:** Additive field `readingListCount` on `GET /api/articles/reading-list` response body.
- **Code:** `src/app/routes/article/article.service.ts` (return value), `src/app/routes/article/article.controller.ts` (JSDoc), `src/tests/services/article.service.test.ts` (test assertions).
- **Governing ADRs:** ADR-001 (ReadingListEntry model), ADR-002 (additive migration), ADR-003 (API shape), ADR-004 (failure logging).
- **Out of scope:** Adding `readingListCount` to any other endpoint (feed, general list, profile). Frontend UI changes (CAP-12). No schema or migration change. No mapper change.
