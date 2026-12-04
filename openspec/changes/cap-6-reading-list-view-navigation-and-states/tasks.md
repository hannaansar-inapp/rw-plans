## 1. Route and component skeleton

- [x] 1.1 Add `import ReadingList` and `<Route path="/reading-list" component={ReadingList} />` to `App.js` before the `/@:username` route, verifying the route is registered by checking the Switch children order
- [x] 1.2 Create `src/components/ReadingList.js` as a class component that connects to `readingList` reducer state (`articles`, `articlesCount`, `currentPage`) and `common.currentUser`, verifying it renders without error
- [x] 1.3 Add `READING_LIST_PAGE_LOADED` and `READING_LIST_PAGE_UNLOADED` action types to `src/constants/actionTypes.js`, verifying both export correctly

## 2. Page load and data fetching

- [x] 2.1 Wire `componentDidMount` in ReadingList to dispatch `READING_LIST_PAGE_LOADED` with `pager={page => agent.Articles.readingList(page)}` and `agent.Articles.readingList(0)`, verifying the action carries the pager and promise
- [x] 2.2 Wire `componentWillUnmount` to dispatch `READING_LIST_PAGE_UNLOADED`, verifying the reading-list reducer resets to default state
- [x] 2.3 Add `READING_LIST_PAGE_LOADED` handler to `src/reducers/reading-list.js`: on success, set `articles`, `articlesCount`, `currentPage` from action payload; on `action.error`, surface error in `errors` field, verifying both paths with reducer unit tests
- [x] 2.4 Add `READING_LIST_PAGE_UNLOADED` handler to `src/reducers/reading-list.js`: reset to default state, verifying with a reducer unit test

## 3. List rendering and pager

- [x] 3.1 Render `ArticleList` in ReadingList with `articles={state.readingList.articles}`, `articlesCount={state.readingList.articlesCount}`, `currentPage={state.readingList.currentPage}` and `pager={page => agent.Articles.readingList(page)}`, verifying articles render from reading-list state
- [x] 3.2 Ensure ListPagination receives `pager` from ReadingList so page changes load reading-list data, verifying by checking the pager prop chain

## 4. Count line

- [x] 4.1 Render the count line above the list: "N saved articles" for N > 1, "1 saved article" for N === 1, hidden for N === 0, using token-referenced styles, verifying all three cases render correctly
- [x] 4.2 Verify the count line uses `var(--token)` for any colour, verifying no hex literals exist in the rendered markup

## 5. Empty state

- [x] 5.1 When `articlesCount === 0` and not loading, render "Your reading list is empty." directly in ReadingList (bypassing ArticleList), verifying the exact copy appears and ArticleList's default empty text does not

## 6. Loading state

- [x] 6.1 Track a `loading` flag in the reading-list reducer (true during `READING_LIST_PAGE_LOADED` promise, false on resolution), verifying the flag transitions
- [x] 6.2 When `loading` is true, show "Loading..." in ReadingList instead of the empty message, verifying both loading and empty states are distinct

## 7. Error state

- [x] 7.1 On failed list load (action.error), show the existing `ListErrors` component or equivalent error message in ReadingList, verifying the error message appears and the empty state is not shown

## 8. In-place removal

- [x] 8.1 Verify `READING_LIST_REMOVED` handler in reading-list reducer removes the article from `articles` array and decrements `articlesCount`, ensuring `inReadingList` consistency through the existing `articleList` reducer handler
- [x] 8.2 When removal empties the current page and `currentPage > 0`, dispatch `SET_PAGE` with page `currentPage - 1` to load the previous page; when `currentPage === 0`, transition to empty state, verifying both paths

## 9. Signed-out route guard

- [x] 9.1 In ReadingList, check `currentUser` before rendering; when absent, dispatch `push('/login')` via react-router-redux, verifying redirect occurs without calling the API
- [x] 9.2 Verify a signed-out visitor at `/reading-list` sees the login page and no reading-list data

## 10. Accessibility

- [x] 10.1 Ensure the count line and empty message are screen-reader accessible (semantic elements, not decorative divs), verifying with keyboard navigation and focus order
- [x] 10.2 Verify pager links are keyboard-operable (existing ListPagination uses `<a>` elements with `onClick`; confirm they are focusable and respond to Enter)
- [x] 10.3 Verify SaveToggle in the list is keyboard-operable with `aria-pressed` (inherited from CAP-5, verify it renders correctly in the reading-list context)

## 11. Tests

- [x] 11.1 Add reducer tests for `READING_LIST_PAGE_LOADED` (success and error paths) and `READING_LIST_PAGE_UNLOADED` to `src/reducers/reading-list.test.js`, verifying all handlers pass
- [x] 11.2 Add component tests for ReadingList: signed-out redirect, loading state, empty state, populated list, and count line, verifying each scenario renders correctly
