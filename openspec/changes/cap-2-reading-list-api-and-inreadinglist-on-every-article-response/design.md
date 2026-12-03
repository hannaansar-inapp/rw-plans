## Context

See proposal.md for motivation. The backend article routes live in `article.controller.ts` under `src/app/routes/article/`. The service (`article.service.ts`) currently builds inline article responses for favourite (line 562) and unfavourite (line 630), bypassing `articleMapper`. Every other article-returning endpoint routes through the mapper. Prisma 4 on PostgreSQL provides the `ReadingListEntry` model (CAP-1, ADR-001). The existing demo-author-or-self visibility rule is encoded in `buildFindAllQuery` and `getArticle`. The fixed-path-before-slug convention is established by `/articles/feed` being registered before `/articles/:slug`. No external logging library is permitted (ADR-004).

## Goals / Non-Goals

**Goals:**
- Three authenticated reading-list endpoints (add, remove, list) with idempotency, visibility filtering, paging and ordering
- `inReadingList: boolean` on every article response across all eight article-returning endpoints
- Move favourite/unfavourite onto `articleMapper` while preserving their existing extra fields
- Structured JSON failure logging for add/remove without a new dependency

**Non-Goals:**
- DB-backed constraint, cascade or concurrency tests (CAP-3)
- e2e test repair and CI (CAP-3)
- Reading-list UI (CAP-4–CAP-7)
- Fixing pre-existing favourite 500 on missing slug, JWT fallback secret, `API_ROOT` or `favoritedBy` over-fetch

## Decisions

### 1. Route registration order

`GET /articles/reading-list` is registered **before** `GET /articles/:slug` in `article.controller.ts`, following the `/articles/feed` precedent. Express matches the first registered route, so the literal path `/articles/reading-list` is handled by the reading-list handler, not by `/:slug` with slug `"reading-list"`.

**Alternatives considered:**
- Reordering `/:slug` after all fixed paths at the end — more invasive, risks unrelated breakage.
- A slug prefix check inside `/:slug` — adds per-request overhead and logic branching.

### 2. `inReadingList` via filtered relation include

Every Prisma query that fetches articles for a response adds a filtered `readingListEntries` include:
```
readingListEntries: { where: { userId: id }, select: { articleId: true } }
```

`articleMapper` emits `inReadingList: Boolean(article.readingListEntries?.length)`. For anonymous callers the include is omitted and the mapper yields `false` by default.

**Alternatives considered:**
- Separate `readingListEntry.findUnique` per article — O(n) additional queries.
- A `readingListEntry.findMany` for the whole batch — still requires a merge step per article.
- Adding a computed column to the Article model — requires a database trigger, not additive.

### 3. Idempotent add via `createMany(skipDuplicates: true)`

A repeat add uses `prisma.readingListEntry.createMany({ data: [{ userId, articleId }], skipDuplicates: true })`. The unique constraint `(userId, articleId)` (CAP-1) prevents the duplicate row, and `skipDuplicates` avoids an error. The original `savedAt` is preserved.

**Alternatives considered:**
- Upsert — overwrites `savedAt` on repeat, violating "original savedAt unchanged".
- Check-then-insert — TOCTTOA race under concurrent adds.

### 4. Idempotent remove via `deleteMany`

Remove uses `prisma.readingListEntry.deleteMany({ where: { userId, articleId } })`. If no row exists it returns `{ count: 0 }` without error, returning the mapped article with `inReadingList: false`.

### 5. Favourite/unfavourite route through `articleMapper`

Both endpoints now call `articleMapper(article, id)` and spread the existing extra fields:
```ts
{ ...articleMapper(article, id), id: article.id, authorId: article.authorId, favoritedBy: article.favoritedBy }
```

This gives `inReadingList` without losing `id`, `authorId`, or `favoritedBy`. A regression test covers both paths.

**Alternatives considered:**
- Adding `inReadingList` inline alongside each existing field — duplicates the computation, risks divergence.
- A second mapper for favourite responses — more code to maintain, no benefit.

### 6. Logger module without library

A small `src/app/logger.ts` module writes one JSON line to `process.stdout` per event: `{ level, message, userId, slug, error }`. The reading-list service calls it in the add/remove catch block before `throw`. No external dependency (ADR-004).

### 7. List visibility filter

`getReadingList` queries `readingListEntry.findMany` with the same demo-author-or-self visibility filter used by `getArticles` and `getArticle`. A saved article whose author became non-visible is excluded from the list.

## Risks / Trade-offs

| Risk | Mitigation |
| --- | --- |
| Authenticated list queries add one filtered relation per article | Measured under NFR-PERF-002; the include only selects `articleId` (minimal overhead). |
| Favourite/unfavourite mapper change breaks existing fields | Regression test in this capability preserves `id`, `authorId`, `favoritedBy`, `favorited`, `favoritesCount`. |
| `createMany(skipDuplicates)` silent failure hides other errors | The uniqueness constraint on `(userId, articleId)` is the only constraint; other errors still propagate. |
| Anonymous callers skip the include, returning `false` | Correct: the reader is unknown, so "in list" defaults to `false` with no extra query. |
| Logger `process.stdout` write is synchronous | ADR-004 chose simplicity over async logging; the cost is one JSON line per failure. |
| `favoritedBy: true` over-fetch remains in favourite/unfavourite responses | Out of scope; left as-is per decomposition. |

## Migration Plan

No database migration (CAP-1 already created the table). The change is code-only: controller, service, mapper, logger module, and tests. Deployment order: backend restart (the migration is already applied). Rollback: revert to the previous backend deployment; the `ReadingListEntry` table remains but is inert without routes.
