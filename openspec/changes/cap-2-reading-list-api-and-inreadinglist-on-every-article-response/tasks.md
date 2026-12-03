## 1. Mapper — `inReadingList` field

- [x] 1.1 Extend `articleMapper` to accept `readingListEntries` from Prisma include and emit `inReadingList: Boolean(article.readingListEntries?.length)`, defaulting to `false` when the include is absent; verify by checking the mapper output contains `inReadingList` for both populated and empty includes
- [x] 1.2 Add `inReadingList` to the exported `Article` interface in `article.model.ts`; verify TypeScript compiles without errors

## 2. Service — reading-list functions

- [x] 2.1 Implement `addToReadingList(slug, userId)` in `article.service.ts`: fetch article by slug with demo-author-or-self visibility, throw `HttpException(404, ...)` if not found, call `prisma.readingListEntry.createMany({ data: [{ userId, articleId }], skipDuplicates: true })`, re-fetch article with `readingListEntries` filtered include, return `articleMapper(article, userId)`; verify the function throws 404 for missing slug and returns `inReadingList: true` for a valid save
- [x] 2.2 Implement `removeFromReadingList(slug, userId)` in `article.service.ts`: fetch article by slug with visibility filter, throw 404 if not found, call `prisma.readingListEntry.deleteMany({ where: { userId, articleId } })`, re-fetch article with include, return `articleMapper(article, userId)`; verify it returns `inReadingList: false` and throws 404 for invisible article
- [x] 2.3 Implement `getReadingList(query, userId)` in `article.service.ts`: `prisma.readingListEntry.findMany` filtered by `userId` and article visibility, ordered by `[{ savedAt: 'desc' }, { articleId: 'asc' }]`, with `skip/take` from query defaults `0/10`, article include, and a matching `count` call; return `{ articles: articles.map(a => articleMapper(a, userId)), articlesCount }`; verify ordering and paging produce the correct slice and count

## 3. Controller — reading-list routes

- [x] 3.1 Register `GET /articles/reading-list` in `article.controller.ts` **before** `GET /articles/:slug`, with `auth.required` middleware, calling `getReadingList(req.query, req.auth.user.id)`; verify the route responds with `{articles, articlesCount}` for an authenticated request and 401 without token
- [x] 3.2 Register `POST /articles/:slug/reading-list` with `auth.required`, calling `addToReadingList(slug, req.auth.user.id)`; verify it returns 200 `{article}` with `inReadingList: true` for a valid save and 401 without token
- [x] 3.3 Register `DELETE /articles/:slug/reading-list` with `auth.required`, calling `removeFromReadingList(slug, req.auth.user.id)`; verify it returns 200 `{article}` with `inReadingList: false` for a valid remove and 401 without token

## 4. Service — add `inReadingList` include to existing endpoints

- [x] 4.1 Update `getArticle` to include `readingListEntries` filtered by `id` when `id` is defined, and pass it through `articleMapper(article, id)`; verify the response includes `inReadingList` reflecting the reader's list
- [x] 4.2 Update `getArticles` to include `readingListEntries` filtered by `id` when `id` is defined, and pass it through `articleMapper` for each article; verify the response array includes `inReadingList` per article
- [x] 4.3 Update `getFeed` to include `readingListEntries` filtered by `id` when `id` is defined; verify `inReadingList` is correct
- [x] 4.4 Update `createArticle` and `updateArticle` to include `readingListEntries` filtered by the author's id; verify `inReadingList` is correct (defaults to `false` for the author unless they saved their own article)

## 5. Service — favourite/unfavourite through mapper

- [x] 5.1 Refactor `favoriteArticle` to call `articleMapper(article, id)` and spread existing extra fields: `{ ...articleMapper(article, id), id: article.id, authorId: article.authorId, favoritedBy: article.favoritedBy }`; add the `readingListEntries` filtered include; verify the response contains all existing fields (`id`, `authorId`, `favoritedBy`, `favorited`, `favoritesCount`) plus `inReadingList`
- [x] 5.2 Refactor `unfavoriteArticle` the same way; verify all existing fields plus `inReadingList` are present

## 6. Logger module

- [x] 6.1 Create `src/app/logger.ts` exporting a function `logEvent(level, message, userId, slug, error)` that writes one JSON line `{ level, message, userId, slug, error: error?.message || String(error) }` to `process.stdout`; verify the function writes a parseable JSON line
- [x] 6.2 In `addToReadingList` and `removeFromReadingList`, wrap the Prisma call in try/catch: on unexpected error, call `logEvent('error', 'readingList.addFailed|removeFailed', userId, slug, error)` then `throw error`; verify the log line is written for a simulated failure

## 7. Tests

- [x] 7.1 Add Jest service tests for `addToReadingList`: happy path, idempotent add (second call leaves row count 1 and `savedAt` unchanged), 404 for missing slug, 404 for invisible article; verify all pass
- [x] 7.2 Add Jest service tests for `removeFromReadingList`: happy path, idempotent remove (second call succeeds with `inReadingList: false`), 404 for missing/invisible article; verify all pass
- [x] 7.3 Add Jest service tests for `getReadingList`: ordering (newest saved first), paging (offset/limit with correct count), tie-break by articleId ascending, empty list, defaults; verify all pass
- [x] 7.4 Add cross-reader isolation test: reader A saves an article, reader B's list is empty; verify reader B receives no entries from reader A
- [x] 7.5 Add `inReadingList` regression tests: verify every article-returning path (get, list, feed, create, update, favourite, unfavourite) includes `inReadingList` and it reflects the correct saved state for the authenticated reader
- [x] 7.6 Add favourite/unfavourite field regression tests: verify responses still contain `id`, `authorId`, `favoritedBy`, `favorited`, `favoritesCount` plus `inReadingList`; verify all pass
- [x] 7.7 Add logger test: simulate a Prisma error in add/remove and verify one JSON log line is written with correct `userId`, `slug` and error detail; verify the error is rethrown
- [x] 7.8 Run `npm test` in backend and verify all tests pass (existing auth.service.test failures are pre-existing known failures, waived at CAP-1)
