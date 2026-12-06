## Why

The reading-list page (`/reading-list`) remains stuck on "Loading..." after the API returns 200 with the reader's saved articles. The `READING_LIST_PAGE_LOADED` reducer handler always sets `loading: true` regardless of whether the payload is a Promise (initial dispatch) or the resolved response (promiseMiddleware re-dispatch). A secondary issue: `READING_LIST_PAGE_UNLOADED` is missing from the view-change counter increment list in `common.js`, so stale responses are not discarded after navigation away.

## What Changes

- **Bug fix** in `frontend/src/reducers/reading-list.js`: The `READING_LIST_PAGE_LOADED` handler now distinguishes between the initial Promise dispatch (sets `loading: true`) and the resolved dispatch (populates `articles`, `articlesCount`, `currentPage` and clears `loading`), following the existing pattern in `articleList.js` for `HOME_PAGE_LOADED`.
- **Bug fix** in `frontend/src/reducers/common.js`: Adds `READING_LIST_PAGE_UNLOADED` to the switch case that increments `viewChangeCounter`, matching the treatment of all other page-unload actions.

## Capabilities

No new or modified capabilities. This change corrects implementation to match existing spec behavior. The `frontend-reading-list` spec already requires that the page shows articles after the list request resolves. No spec-level behavior changes.

## Impact

- **Affected files**: `frontend/src/reducers/reading-list.js`, `frontend/src/reducers/common.js`
- **Affected page**: `/reading-list` — initial load, empty-state load, error path, and stale-response-after-navigation
- **No API changes**, no new endpoints or response fields
- **Additive**: no existing fields renamed or removed
- **Member**: `frontend` only (no backend, devops, or qa changes)
