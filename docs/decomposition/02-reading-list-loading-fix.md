# Feature Decomposition: Reading list page stuck on loading

**Format version:** 2

## Summary

Fix a defect in the frontend reading-list page where `/reading-list` stays on "Loading..." forever after the API returns 200 with articles. The `READING_LIST_PAGE_LOADED` handler in `frontend/src/reducers/reading-list.js` sets `loading: true` but never populates `articles`, `articlesCount` or clears `loading` when the promise resolves. A secondary fix adds `READING_LIST_PAGE_UNLOADED` to the view-change counter in `common.js` so stale data from a navigated-away reading-list request is properly discarded.

## Source

- Requested via: `/bug`
- Run: (assigned by orchestrator)
- Grounding: `docs/design/reading-list.md` (TDD), `C:/rw/Realworld/rw-plans/openspec/specs/frontend-reading-list/spec.md` (baseline spec), `docs/design/ui-inventory.md` (UI inventory), `docs/design/ui-contract.md` (UI contract)
- Existing decompositions: `docs/decomposition/01-reading-list.md` (CAP-1 through CAP-9)

## Root Cause

File `frontend/src/reducers/reading-list.js`, line 34. The `READING_LIST_PAGE_LOADED` case handler sets `loading: true` on every invocation (both when `action.payload` is the Promise and after promiseMiddleware re-dispatches with resolved data). A comment on line 31 states the reducer expects a separate `SET_PAGE` action to populate data and clear loading — but `SET_PAGE` is only dispatched during page-change navigation, never during the initial page load. The initial load dispatches `READING_LIST_PAGE_LOADED` in `ReadingList.js:22-28`; after the API resolves, promiseMiddleware re-dispatches the same action type, which again hits the same handler that sets `loading: true` without reading the resolved payload.

Secondary: `READING_LIST_PAGE_UNLOADED` is missing from the list of page-unload actions in `frontend/src/reducers/common.js:58-66` that increment `viewChangeCounter`. This means the promiseMiddleware view-change guard (line 20-22) does not discard stale reading-list responses after the user navigates away.

## Files Affected

- `frontend/src/reducers/reading-list.js` — populate `articles`, `articlesCount`, `currentPage` and clear `loading` in the `READING_LIST_PAGE_LOADED` handler when `action.payload` is the resolved response
- `frontend/src/reducers/common.js` — add `READING_LIST_PAGE_UNLOADED` to the list of actions that increment `viewChangeCounter`

## CAP-10 — Fix reading-list page stuck on loading

**Governed by:** none

### Summary

Fixes the reading-list reducer so the initial page load populates articles and clears the loading flag, and adds the missing view-change counter increment for reading-list unload.

### Requirements (ADDED)

- The system SHALL show the reader's saved articles on `/reading-list` after the list request resolves, without remaining on "Loading...".

#### Scenario: Initial load shows articles

- **GIVEN** a signed-in reader has saved articles and the API returns 200 with `{articles: [...], articlesCount: N}`
- **WHEN** the reader navigates to `/reading-list`
- **THEN** the page transitions from loading to showing the articles list, ordered newest saved first

#### Scenario: Initial load shows empty state

- **GIVEN** a signed-in reader has no saved articles and the API returns 200 with `{articles: [], articlesCount: 0}`
- **WHEN** the reader navigates to `/reading-list`
- **THEN** the page shows "Your reading list is empty." (not "Loading...")

#### Scenario: Error path still works

- **GIVEN** the API returns an error response
- **WHEN** the reader navigates to `/reading-list`
- **THEN** the page shows the error message and `loading` is `false`

#### Scenario: Stale response after navigation is discarded

- **GIVEN** a reader navigates to `/reading-list` and then away before the API responds
- **WHEN** the API response arrives
- **THEN** the data is not applied to the new page's state

### Evidence

- Open the app signed in with saved articles, navigate to `/reading-list`, and confirm articles are displayed (not "Loading...") within the API response time.
- Open the app signed in with zero saved articles, navigate to `/reading-list`, and confirm "Your reading list is empty." is displayed.
- Console log or test the `READING_LIST_PAGE_LOADED` reducer with resolved payload: `articles` is populated, `articlesCount` is set, `loading` is `false`.

### Implementation Notes

**Primary fix (`reading-list.js`):**

The `READING_LIST_PAGE_LOADED` handler (lines 22-36) must be changed to follow the pattern of `HOME_PAGE_LOADED` in `articleList.js` (lines 87-96): directly read `action.payload` on the resolved dispatch rather than deferring to a separate `SET_PAGE` action.

When promiseMiddleware resolves the promise, it re-dispatches the action with `action.payload` replaced by the resolved response (`middleware.js:24-26`). The reading-list reducer's `READING_LIST_PAGE_LOADED` case should check whether `action.payload` is the resolved data (it will be an object with `articles` and `articlesCount` properties) and, if so, populate the state and clear loading. On the initial dispatch, `action.payload` is a Promise — in that case, set `loading: true` as before.

A reliable check: `action.payload` is a Promise when `action.payload.then` is truthy. After resolution, `action.payload.articles` is the array.

The handler should:
1. On error (`action.error`): return `loading: false, errors: action.payload` (unchanged, lines 24-29)
2. On initial dispatch (`action.payload` is a Promise): return `loading: true, errors: null` (unchanged, lines 32-36)
3. On resolved dispatch (`action.payload` has `articles`): return `loading: false, articles: action.payload.articles, articlesCount: action.payload.articlesCount, currentPage: 0, errors: null`

Preserve the `pager` field if it needs to survive (it is carried on the action object by promiseMiddleware since it mutates the same action reference). The pager may be needed for `ArticleList` in `ReadingList.js:146`. If `SET_PAGE` no longer fires for initial load, the `currentPage: 0` is set here instead.

Do not touch `SET_PAGE` handling — it is still needed for page-change navigation and should continue to work.

**Secondary fix (`common.js`):**

Add `READING_LIST_PAGE_UNLOADED` to the switch case at lines 58-66. Import it from `actionTypes.js` at the top. This increments `viewChangeCounter` when the reader navigates away from the reading-list page, so promiseMiddleware's guard at `middleware.js:20-22` discards any in-flight response.

### Out of scope for this capability

- Fixing the profile page-size bug, JWT fallback secret, hardcoded `API_ROOT`, or existing favourite reducer missing `action.error` guard
- Adding frontend component/reducer tests (those are CAP-7 in the original decomposition)
- Any backend change
- The `SET_PAGE` action mechanism for page-change navigation (it continues unchanged)

## Dependency Order (Suggested Implementation Sequence)

1. CAP-10

## Summary Table

| ID | Capability | Depends on | Member | Service | FRs |
| --- | --- | --- | --- | --- | --- |
| CAP-10 | Fix reading-list page stuck on loading | — | frontend | Conduit Web | — |
