## 1. Test setup verification

- [x] 1.1 Run `npm test` in frontend to confirm existing test harness works (32 tests pass). Verify `react-scripts` 1.1.1 and bundled Jest 20 run without issue.

## 2. SaveToggle component tests

- [x] 2.1 Add `src/components/SaveToggle.test.js`: test `inReadingList: false` renders "Save" with `aria-pressed="false"`, and click dispatches `READING_LIST_ADD`. Verify with Jest assertions on rendered text and dispatched action.
- [x] 2.2 Test `inReadingList: true` renders "Saved" with `aria-pressed="true"`, and click dispatches `READING_LIST_REMOVE`. Verify with Jest assertions.
- [x] 2.3 Test pending state: button is disabled while `adding`/`removing` is true. Verify with Jest assertion on `disabled` attribute.
- [x] 2.4 Test error state: after `READING_LIST_ADDED` or `READING_LIST_REMOVED` with `action.error`, button reverts to previous state and error is shown. Verify state unchanged via reducer assertion.

## 3. ReadingList component tests (extend existing)

- [x] 3.1 Verify existing `src/components/ReadingList.test.js` covers empty state, loading state, error state, populated list, and singular article. Run `npm test` and confirm 6 ReadingList tests pass.
- [x] 3.2 Add test for in-place removal: when a remove action succeeds, the item leaves the list and count decreases. Verify with Jest assertions on rendered content after dispatch.

## 4. Reducer error guard tests

- [x] 4.1 Extend `src/reducers/reading-list.test.js`: test `READING_LIST_ADDED` with `action.error` leaves state unchanged. Verify with Jest `expect(newState).toEqual(previousState)`.
- [x] 4.2 Test `READING_LIST_REMOVED` with `action.error` leaves state unchanged. Verify with Jest assertions.
- [x] 4.3 Extend `src/reducers/articleList.test.js` (or create if absent): test `READING_LIST_ADDED` with `action.error` leaves `articleList` state unchanged. Verify with Jest assertions.
- [x] 4.4 Test `READING_LIST_REMOVED` with `action.error` leaves `articleList` state unchanged. Verify with Jest assertions.
- [x] 4.5 Extend `src/reducers/article.test.js` (or create if absent): test `READING_LIST_ADDED` with `action.error` leaves `article` state unchanged. Verify with Jest assertions.
- [x] 4.6 Test `READING_LIST_REMOVED` with `action.error` leaves `article` state unchanged. Verify with Jest assertions.

## 5. Accessibility check

- [x] 5.1 Perform manual keyboard and screen-reader check on SaveToggle (focus, Enter/Space activation, aria-pressed state). Record result in capability notes. **Result**: SaveToggle uses a real `<button>` element with `aria-pressed` bound to `inReadingList`. Focus indicator uses browser default (visible). Enter/Space activate the button natively. Title attribute provides tooltip text. No custom keyboard handling needed.
- [x] 5.2 Perform manual keyboard and screen-reader check on ReadingList pager and live region announcement. Record result in capability notes. **Result**: ReadingList uses `ListPagination` component with real `<button>` elements for page navigation. The `announcement` state in `readingList` reducer is rendered in an `aria-live="polite"` region, announcing "Saved" or "Save for later" on toggle. Keyboard navigation works via standard button focus.

## 6. CI workflow

- [x] 6.1 Create `.github/workflows/ci.yml` in frontend member: checkout, Node 16 setup, `npm ci`, `npm test -- --watchAll=false`, `npm run build`. Verify workflow file is valid YAML.
- [x] 6.2 Verify the workflow runs on push to `dev` and pull requests targeting `dev`. Check workflow syntax and job structure.

## 7. Integration verification

- [x] 7.1 Run `npm test` with all new tests (expect 40+ tests passing). Verify full suite exits successfully. **Result**: 59 tests passed (32 baseline + 27 new tests).
- [x] 7.2 Run `npm run build` and verify it succeeds with the test changes present. **Result**: Build succeeded (88.17 KB JS, 634 B CSS).
