# Technical Design: Reading list count badge in header

## Context

CAP-11 added `readingListCount` to the backend `GET /api/articles/reading-list` response. The frontend `ReadingListLink` component currently renders without a count badge. The existing reading-list reducer tracks `articlesCount` but not `readingListCount` separately. The badge must fetch the count on mount, update on add/remove through Redux, and hide when count is 0 or signed out.

The promise middleware (`middleware.js`) discards resolved actions whose `viewChangeCounter` differs from the one at dispatch time, unless `action.skipTracking` is true. A mount-time fetch must use `skipTracking: true` so the result is not discarded if the user navigates before it resolves.

## Approach

### Reducer: new `readingListCount` state field

Add `readingListCount: 0` to the reading-list reducer's `defaultState`. Handle `READING_LIST_COUNT_LOADED` (from a dedicated action type). The existing `READING_LIST_ADDED` handler increments it when the article is not already in the list. The `READING_LIST_REMOVED` handler decrements it when an article is removed. Reset to `0` on `READING_LIST_PAGE_UNLOADED` and `ARTICLE_PAGE_UNLOADED`. On `SET_PAGE`, set it from `action.payload.articlesCount` (the paginated response's count field).

All promise-backed action handlers follow the existing pattern: on `action.error`, leave `readingListCount` unchanged.

### Agent: `Articles.readingListCount()` helper

Add `Articles.readingListCount()` calling `GET /articles/reading-list?limit=0&offset=0`. The backend returns the full response including `readingListCount`; the helper returns `res.body.readingListCount`.

### ReadingListLink: mount-time fetch + badge render

Convert from function component to class component to use `componentDidMount` for the mount-time fetch. On mount, when `currentUser` is present, dispatch `{ type: READING_LIST_COUNT_LOADED, payload: agent.Articles.readingListCount(), skipTracking: true }`.

Connect to `state.common.currentUser` and `state.readingList.readingListCount` via `mapStateToProps`.

Render the badge as a `<span className="reading-list-badge">` with `aria-hidden="true"`, placed after the link text so the link text reads "Reading list 3" for screen readers. The badge only renders when `readingListCount > 0`.

### Badge styling

All values from `conduit-tokens.css`:
- `background: var(--accent)`
- `color: var(--accent-on)`
- `border-radius: var(--radius-pill)`
- `font-size: var(--text-xs)`
- `box-shadow: var(--elev-ring)`
- `padding: var(--space-1) var(--space-2)`
- `margin-left: var(--space-1)`

No colour literals in component code. The `.reading-list-badge` class is defined in `conduit-tokens.css` or in an inline `style` object referencing tokens.

### Architecture decisions

- **Inline style object** for the badge. The existing header uses Bootstrap-style class names (`nav-link`, `nav-item`) from the external `//demo.productionready.io/main.css` stylesheet. Adding a new CSS file just for one badge class is disproportionate. An inline style object referencing `var(--token)` satisfies the "no colour literals" rule and keeps the change minimal.
- **Class component** for `ReadingListLink`. The mount-time fetch requires `componentDidMount`. A `useEffect` hook is not available in React 16's existing codebase pattern (the project uses function + `connect`, not hooks).
- **`skipTracking: true`** on the count fetch action so the middleware does not discard it when the user navigates before the response arrives.

## Dependencies

- CAP-11 (backend `readingListCount` field) — completed
- `conduit-tokens.css` — exists and wired
- `middleware.js` promise middleware — existing behavior leveraged
- `agent.js` — existing request helpers extended

## Testing

New `ReadingListLink.test.js` using the project's Jest + enzyme setup (CRA react-scripts 1.1.1). Tests cover:
1. Badge renders with correct count for signed-in user with `readingListCount > 0`
2. Badge hidden when `readingListCount` is 0 (signed-in, empty list)
3. Component returns `null` when no `currentUser` (signed-out)
4. Count increments when `READING_LIST_ADDED` dispatched via reducer
5. Count decrements when `READING_LIST_REMOVED` dispatched via reducer
6. `readingListCount` resets to 0 on `READING_LIST_PAGE_UNLOADED`
