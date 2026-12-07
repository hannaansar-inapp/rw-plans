# Tasks

## 1. Add READING_LIST_COUNT_LOADED action type

- [x] 1.1 Export `READING_LIST_COUNT_LOADED` in `src/constants/actionTypes.js`

## 2. Add readingListCount to reading-list reducer state

- [x] 2.1 Add `readingListCount: 0` to `defaultState` in `src/reducers/reading-list.js`
- [x] 2.2 Handle `READING_LIST_COUNT_LOADED`: set `readingListCount` from `action.payload` on success; leave unchanged on `action.error`; no loading-state handling needed (the mount fetch is background)
- [x] 2.3 Update `READING_LIST_ADDED` handler: increment `readingListCount` when article is not a duplicate (follow existing `alreadyInList` logic)
- [x] 2.4 Update `READING_LIST_REMOVED` handler: decrement `readingListCount` when article is found and removed
- [x] 2.5 Reset `readingListCount` to `0` on `READING_LIST_PAGE_UNLOADED`
- [x] 2.6 Set `readingListCount` from `action.payload.articlesCount` on `SET_PAGE`

## 3. Add readingListCount helper to agent

- [x] 3.1 Add `Articles.readingListCount()` in `src/agent.js` calling `GET /articles/reading-list?limit=0&offset=0` and returning `res.body.readingListCount`

## 4. Update ReadingListLink component

- [x] 4.1 Convert `src/components/ReadingListLink.js` from function component to class component for `componentDidMount` support
- [x] 4.2 On mount, dispatch `READING_LIST_COUNT_LOADED` with `agent.Articles.readingListCount()` and `skipTracking: true` (only when `currentUser` is present)
- [x] 4.3 Connect to `state.readingList.readingListCount` via `mapStateToProps`
- [x] 4.4 Render badge `<span>` with `aria-hidden="true"` after link text when `readingListCount > 0`, styled with design tokens (inline style object using `var(--accent)`, `var(--accent-on)`, `var(--radius-pill)`, `var(--text-xs)`, `var(--elev-ring)`)

## 5. Add ReadingListLink tests

- [x] 5.1 Create `src/components/ReadingListLink.test.js` with tests for badge visibility, count update, and signed-out behavior
- [x] 5.2 Test: badge displays count when `readingListCount > 0` and `currentUser` present
- [x] 5.3 Test: badge hidden when `readingListCount` is 0
- [x] 5.4 Test: component returns null when no `currentUser`
- [x] 5.5 Test: reducer increments count on `READING_LIST_ADDED`
- [x] 5.6 Test: reducer decrements count on `READING_LIST_REMOVED`
- [x] 5.7 Test: reducer resets count on `READING_LIST_PAGE_UNLOADED`
