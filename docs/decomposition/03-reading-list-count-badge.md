# Feature Decomposition: Reading list count badge

**Format version:** 2

## Summary

Add a `readingListCount` number to the reading-list API response in the backend and display it as a badge next to the "Reading list" link in the frontend header. The backend adds the field alongside the existing `articlesCount` (additive only — no renaming). The frontend fetches the count when the header mounts and updates it in-place on add/remove, keeping the badge always visible for signed-in readers.

## Source

- Requested via: `/change`
- Run: reading-list-count-badge-20261207
- Grounding: `docs/design/reading-list.md` (TDD — API table at line 37–47), `C:/rw/Realworld/rw-plans/openspec/specs/backend-reading-list-api/spec.md` (backend reading-list API baseline), `C:/rw/Realworld/rw-plans/openspec/specs/frontend-reading-list/spec.md` (frontend reading-list baseline), `C:/rw/Realworld/rw-plans/openspec/specs/frontend-components/spec.md` (component baseline)
- Existing decompositions: `docs/decomposition/01-reading-list.md` (CAP-1 through CAP-9), `docs/decomposition/02-reading-list-loading-fix.md` (CAP-10)
- Workspace: `.iris/workspace.json` (members: backend, frontend, devops, qa)

## Files Affected

- `backend/src/app/routes/article/article.service.ts` — add `readingListCount` to `getReadingList` return value
- `backend/src/app/routes/article/article.controller.ts` — update JSDoc for reading-list endpoint to document `readingListCount`
- `backend/src/tests/services/article.service.test.ts` — update existing `getReadingList` tests to assert `readingListCount`
- `frontend/src/constants/actionTypes.js` — add `READING_LIST_COUNT_LOADED` constant
- `frontend/src/reducers/reading-list.js` — add `readingListCount` to default state; handle `READING_LIST_COUNT_LOADED`, `READING_LIST_ADDED`, `READING_LIST_REMOVED`, `READING_LIST_PAGE_UNLOADED` and `SET_PAGE` for the count
- `frontend/src/agent.js` — add `Articles.readingListCount()` helper
- `frontend/src/components/ReadingListLink.js` — fetch count on mount, dispatch on add/remove, render badge, connect to readingList state
- `frontend/src/components/ReadingListLink.test.js` — new test for badge display and count behavior

## CAP-11 — Add readingListCount to reading-list API response

**Governed by:** none

### Summary

The `GET /api/articles/reading-list` endpoint gains a `readingListCount` field in its response body, alongside the existing `articlesCount`. Both carry the same total count of the reader's visible saved articles, enabling the frontend badge to use either. The change is purely additive — no existing field is renamed or removed.

### Requirements (ADDED)

- The system SHALL include `readingListCount` (number) in the response of `GET /api/articles/reading-list`, alongside the existing `articlesCount`.

#### Scenario: Count in reading-list response

- **GIVEN** a signed-in reader has 5 visible articles saved to their reading list
- **WHEN** the reader requests `GET /api/articles/reading-list`
- **THEN** the response includes `articlesCount: 5` AND `readingListCount: 5`

#### Scenario: Count is zero when list is empty

- **GIVEN** a signed-in reader has no saved articles
- **WHEN** the reader requests `GET /api/articles/reading-list`
- **THEN** the response includes `articlesCount: 0` AND `readingListCount: 0`

#### Scenario: Existing fields are unchanged

- **GIVEN** the reading-list endpoint is called
- **THEN** the response still contains `articles` (array) and `articlesCount` (number) with identical values to before this change

### Evidence

- Run `npm test` in the backend and confirm all `getReadingList` tests pass, including the new `readingListCount` assertions.
- Verify the endpoint response with `curl` or a test client: `{ "articles": [...], "articlesCount": N, "readingListCount": N }`.

### Implementation Notes

- The `getReadingList` function in `article.service.ts` already computes `articlesCount` via `prisma.readingListEntry.count()` (line 697). Return it as both `articlesCount` and `readingListCount` in the response object at line 706.
- Update the JSDoc block in `article.controller.ts` (line 91) to list `readingListCount` in `@returns`.
- Extend the existing `getReadingList` tests in `article.service.test.ts` (line 362) — add `expect(result.readingListCount).toBe(...)` to each of the four test cases.
- No schema, migration or mapper change is needed. The count is a service-layer addition.

### Out of scope for this capability

- Adding `readingListCount` to any other endpoint (feed, general articles list, user profile).
- Any change to `inReadingList`, `addToReadingList`, `removeFromReadingList` or the article mapper.
- Frontend UI changes (covered by CAP-12).
- devops or qa member changes.

## CAP-12 — Display reading list count badge in header

**Governed by:** none

### Summary

A numeric badge appears immediately after "Reading list" in the header navigation for signed-in readers, showing the total number of articles in their reading list. The count is fetched from the reading-list API when the header mounts and kept in sync through Redux on add/remove actions. The badge uses the design-token contract for color, radius and spacing.

### Requirements (ADDED)

- The header SHALL display the reading list count as a badge next to the "Reading list" link for signed-in readers.

#### Scenario: Badge shows count for signed-in reader

- **GIVEN** a signed-in reader has 3 articles in their reading list
- **WHEN** the header renders
- **THEN** a badge displaying "3" appears immediately after the "Reading list" link text

#### Scenario: Badge hides when list is empty

- **GIVEN** a signed-in reader has 0 articles in their reading list
- **WHEN** the header renders
- **THEN** no badge is visible next to "Reading list"

#### Scenario: Badge hides for signed-out visitor

- **GIVEN** a visitor is not signed in
- **WHEN** the header renders
- **THEN** no "Reading list" link and no badge appear in the navigation

#### Scenario: Badge updates on save

- **GIVEN** the badge shows "2"
- **WHEN** the reader saves an article from any page (via SaveToggle)
- **THEN** the badge updates to "3" without a full page reload

#### Scenario: Badge updates on remove

- **GIVEN** the badge shows "2"
- **WHEN** the reader removes an article from their reading list (via SaveToggle on the reading-list page)
- **THEN** the badge updates to "1" without a full page reload

### Evidence

- Run `npm test` in the frontend and confirm the new `ReadingListLink.test.js` tests pass.
- Visually verify: sign in, navigate to any page, confirm the badge next to "Reading list" shows the correct count. Save and remove articles and confirm the badge updates in real time.
- Confirm the badge is hidden when the reader has 0 saved articles and when signed out.

### Implementation Notes

- **Action types:** Add `READING_LIST_COUNT_LOADED` to `constants/actionTypes.js`. No `READING_LIST_COUNT_UNLOADED` action is needed — the component guards `currentUser` and the count is always valid for a signed-in reader.
- **Reducer:** In `reading-list.js`, add `readingListCount: 0` to `defaultState`. Handle `READING_LIST_COUNT_LOADED` to set `readingListCount` from `action.payload`. Update the existing `READING_LIST_ADDED` handler (line 50) to increment `readingListCount` when an article is added (not a duplicate). Update `READING_LIST_REMOVED` (line 72) to decrement it. Reset on `READING_LIST_PAGE_UNLOADED` and `SET_PAGE` (set from `action.payload.articlesCount`).
- **Agent:** Add `Articles.readingListCount()` calling `GET /articles/reading-list?limit=0&offset=0`. The backend returns the full response; the agent returns `res.body.readingListCount`.
- **ReadingListLink:** On `componentDidMount`, if `currentUser` is set, dispatch `READING_LIST_COUNT_LOADED` with the promise from `agent.Articles.readingListCount()`, plus `skipTracking: true` so it is not discarded by the middleware's view-change guard when the user navigates. Connect to `state.readingList.readingListCount` via `mapStateToProps`. Render the badge as a `<span>` with class `reading-list-badge` inside the `<li>`, adjacent to the link text. Use `aria-hidden="true"` on the badge (the number is read as part of the link text). Style with `var(--accent)` background, `var(--accent-on)` text, `var(--radius-pill)`, `var(--text-xs)`, `var(--elev-ring)` — all from `conduit-tokens.css`.
- **Visibility:** The badge element should only render when `readingListCount > 0`. When 0, the link appears without a badge.
- **Accessibility:** The badge number is part of the visible link text so screen readers announce "Reading list 3". The badge `<span>` carries `aria-hidden="true"` to avoid duplicating the number in the accessibility tree.

### Out of scope for this capability

- Changing the reading-list page's "N saved articles" count display (it uses `articlesCount`; this capability adds `readingListCount` for the badge only).
- Adding `readingListCount` to the profile, settings or article page.
- Any backend change (covered by CAP-11).
- devops or qa member changes.
- Changing the existing `articlesCount` or the reading-list page reducer's behavior.

## Dependency Order (Suggested Implementation Sequence)

1. CAP-11 (backend — must ship first so the frontend has a field to read)
2. CAP-12 (frontend — depends on CAP-11; can be developed in parallel)

## Summary Table

| ID | Capability | Depends on | Member | Service | FRs |
| --- | --- | --- | --- | --- | --- |
| CAP-11 | Add readingListCount to reading-list API response | — | backend | — | — |
| CAP-12 | Display reading list count badge in header | CAP-11 | frontend | — | — |
