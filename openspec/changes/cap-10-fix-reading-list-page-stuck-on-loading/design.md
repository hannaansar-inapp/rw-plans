## Context

The reading-list page reducer (`frontend/src/reducers/reading-list.js`) uses the existing `promiseMiddleware` pattern (from `middleware.js`) where an action with a Promise payload is intercepted, resolved, and re-dispatched with the same action type but the resolved data. The `HOME_PAGE_LOADED` handler in `articleList.js` demonstrates the correct pattern: on the resolved dispatch, it reads `action.payload` directly and populates state.

The `READING_LIST_PAGE_LOADED` handler in `reading-list.js` unconditionally sets `loading: true` on every invocation, including the resolved re-dispatch. This means the initial load never transitions from loading to showing articles. The existing comment on line 31 states the reducer expects a `SET_PAGE` action to populate data, but `SET_PAGE` is only dispatched during page-change navigation, never during the initial page load.

Additionally, `READING_LIST_PAGE_UNLOADED` is not in the list of page-unload actions in `common.js` (lines 58-66) that increment `viewChangeCounter`. The middleware uses this counter to discard stale responses (middleware.js:20-22); without it, a reading-list response that arrives after the user navigated away would still be applied.

## Goals / Non-Goals

**Goals:**
- Reading-list page shows articles (or empty state) after the initial API request resolves
- Stale reading-list responses are discarded after navigation away from the page

**Non-Goals:**
- Profile page-size bug, JWT fallback secret, hardcoded `API_ROOT`, or existing favourite reducer missing `action.error` guard (deferred)
- Adding frontend component/reducer tests (CAP-7 in the original decomposition)
- Any backend change
- Changing the `SET_PAGE` action mechanism for page-change navigation

## Decisions

- **Use Promise check pattern**: Distinguish Promise from resolved data by checking `action.payload && typeof action.payload.then === 'function'` (same check used in `middleware.js:63-65`). On resolved dispatch, `action.payload` is an object with `articles` and `articlesCount` properties.
- **Follow `HOME_PAGE_LOADED` pattern**: The `articleList.js` reducer handles `HOME_PAGE_LOADED` by directly reading `action.payload` on the resolved dispatch. Apply the same pattern to `READING_LIST_PAGE_LOADED` in `reading-list.js`.
- **Add to view-change counter**: Import `READING_LIST_PAGE_UNLOADED` from `actionTypes.js` and add it to the switch case in `common.js` alongside the other page-unload actions.

## Risks / Trade-offs

- **Existing error path unchanged**: The `action.error` guard in `READING_LIST_PAGE_LOADED` (lines 24-29) returns `loading: false, errors: action.payload` — this continues to work correctly as middleware sets `action.error` on failure.
- **SET_PAGE still needed**: The `SET_PAGE` handler continues to work for page-change navigation; only the initial load path changes.
