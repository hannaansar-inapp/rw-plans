## 1. Service layer

- [x] 1.1 Add `readingListCount: articlesCount` to the return object of `getReadingList` in `article.service.ts` (line 706–709), returning the same count as `articlesCount`. Verify the response object shape includes both fields.

## 2. Controller documentation

- [x] 2.1 Update the `@returns` JSDoc in `article.controller.ts` (line 91) to list `readingListCount total count` alongside `articlesCount`. Verify the JSDoc block documents both fields.

## 3. Tests

- [x] 3.1 Add `expect(result.readingListCount).toBe(2)` to the "ordered by savedAt desc" test case in `article.service.test.ts` (after line 398). Verify the test passes.
- [x] 3.2 Add `expect(result.readingListCount).toBe(5)` to the "paging with offset and limit" test case (after line 420). Verify the test passes.
- [x] 3.3 Add `expect(result.readingListCount).toBe(0)` to the "empty list when no entries" test case (after line 434). Verify the test passes.
- [x] 3.4 Add `expect(result.readingListCount).toBe(0)` to the "reader B sees no entries from reader A" test case (after line 447). Verify the test passes.
- [x] 3.5 Run `npm test` and confirm all 56 tests pass with `readingListCount` assertions included.
