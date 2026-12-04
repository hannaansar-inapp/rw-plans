## Context

The frontend has a `readingList` reducer (`src/reducers/reading-list.js`) that manages articles, articlesCount, currentPage and an announcement field. The `ReadingListLink` component exists (CAP-4) and is already wired into `Header.js`'s `LoggedInView`. The `ArticleList` component renders article previews and a `ListPagination` pager, reading from the `articleList` reducer. The `/reading-list` route does not exist in `App.js`.

**ArticleList** reads from `state.articleList` (connected via existing `mapStateToProps` pattern). The reading-list view must load articles into the `readingList` reducer and pass them to ArticleList, so the list displays reading-list data rather than the global article list.

**ArticleList** hardcodes empty text as "No articles are here... yet." The reading-list view requires "Your reading list is empty." per the spec.

## Goals / Non-Goals

**Goals:**
- Route `/reading-list` to a `ReadingList` component showing the reader's saved articles
- Display count line ("N saved articles" / "1 saved article"), hidden when count is 0
- Cover loading, empty, error and populated states
- Support paging at page size 10 via existing `ListPagination`
- Remove articles in-place via SaveToggle (Redux dispatch updates list without reload)
- Guard against signed-out direct access (redirect to `/login`)

**Non-Goals:**
- Frontend tests and CI (CAP-7)
- Save toggle component and preview integration (CAP-4, CAP-5)
- Search, filters, sorting controls, folders or multiple lists
- Fixing the profile pager or the hardcoded `API_ROOT`

## Decisions

### Decision 1: ReadingList as a connected container component

The `ReadingList` component will be a class component (matching the App.js pattern) that connects to the `readingList` reducer. On `componentDidMount`, it dispatches `SET_PAGE` with page 0 and `agent.Articles.readingList(0)`, which the `readingList` reducer handles to populate `articles`, `articlesCount` and `currentPage`.

**Alternative considered:** Reading from `articleList` reducer. Rejected because it would mix the reading-list view with the global home-page article list state. The `readingList` reducer exists specifically for this purpose.

### Decision 2: Pass reading-list state to ArticleList via props

ArticleList is connected to `articleList` by default. The ReadingList component will render ArticleList with explicit `articles`, `articlesCount` and `currentPage` props from `readingList` state. However, ArticleList's internal `mapStateToProps` overrides these when connected.

**Solution:** Disconnect ArticleList for the reading-list view by importing its unconnected version, or pass props that override the connected state. The simplest approach is to render ArticleList without `connect` by using the default export's connected version but passing overriding props. Since the existing code uses `connect(() => ({}), mapDispatchToProps)(ListPagination)` for the pager, a similar pattern is needed.

**Refined approach:** Create a local `mapStateToProps` in ReadingList that maps `state.readingList` to ArticleList's expected props (`articles`, `articlesCount`, `currentPage`), then connect the composite. Alternatively, use ArticleList's unconnected form and pass props directly. The existing ArticleList has no exported unconnected version, so the cleanest approach is to have ReadingList manage the Redux connection and pass the reading-list state directly as props.

### Decision 3: Empty state override

ArticleList renders its own empty text. The reading-list view must show "Your reading list is empty." When `articlesCount === 0`, ReadingList renders its own empty message div directly, bypassing ArticleList entirely. This is simpler than modifying ArticleList to accept custom empty text.

### Decision 4: Pager for reading-list view

ListPagination uses `agent.Articles.all(page)` as its default pager when none is supplied. The reading-list view must pass `pager={page => agent.Articles.readingList(page)}` so page changes load reading-list data.

### Decision 5: In-place removal via READING_LIST_REMOVED

When SaveToggle dispatches `READING_LIST_REMOVED` for an article in the list, the `readingList` reducer removes it from the `articles` array and decrements `articlesCount`. The `articleList` reducer also handles `READING_LIST_REMOVED` (updating `inReadingList` in article previews on the home page). If the current page becomes empty after removal and `currentPage > 0`, the view loads the previous page; otherwise it shows the empty state.

### Decision 6: Signed-out route guard

When a signed-out visitor navigates to `/reading-list`, the view checks `currentUser`. If absent, it dispatches `push('/login')` (using the same `react-router-redux` push used elsewhere in App.js for redirects).

## Risks / Trade-offs

[Risk] ArticleList's connected form may not accept overriding props cleanly → **Mitigation:** ReadingList renders ArticleList with explicit props; if Redux connect overrides them, use a wrapper that passes reading-list state through.

[Risk] The `readingList` reducer resets to default state on `ARTICLE_PAGE_UNLOADED` and `HOME_PAGE_UNLOADED` → **Mitigation:** ReadingList re-loads data on mount; navigating away does not affect the reading-list route because neither unloaded action fires there.

[Risk] ListPagination's pager dispatches `SET_PAGE` with `agent.Articles.all(page)` by default → **Mitigation:** Always pass `pager={page => agent.Articles.readingList(page)}` so the reading-list view loads the correct data.

## Migration Plan

No migration needed. The reading-list route is additive; the `readingList` reducer and `ReadingListLink` already exist from CAP-4. This capability adds one route, one component and wires them together.

## Open Questions

None.
