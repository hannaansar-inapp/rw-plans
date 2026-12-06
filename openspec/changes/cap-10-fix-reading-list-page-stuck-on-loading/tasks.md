## 1. Fix reading-list reducer

- [x] 1.1 Update `READING_LIST_PAGE_LOADED` handler in `frontend/src/reducers/reading-list.js` to distinguish Promise from resolved data: when `action.payload.then` is truthy (initial dispatch), set `loading: true`; when resolved (has `articles`), populate `articles`, `articlesCount`, `currentPage: 0` and set `loading: false`. Follow the pattern from `HOME_PAGE_LOADED` in `articleList.js`. Verify by running `npm test` from the frontend member directory.

## 2. Fix view-change counter

- [x] 2.1 Import `READING_LIST_PAGE_UNLOADED` from `actionTypes.js` in `frontend/src/reducers/common.js` and add it to the switch case (lines 58-66) that increments `viewChangeCounter`, alongside the other page-unload actions. Verify by running `npm test` from the frontend member directory.

## 3. Verify

- [x] 3.1 Run `npm test` from the frontend member directory and confirm all 62 tests pass.
