## Context

The `getReadingList` function in `article.service.ts` already computes `articlesCount` via `prisma.readingListEntry.count()` at line 697, returning both `articles` and `articlesCount` at line 706. The frontend badge needs the same count independently.

## Goals / Non-Goals

**Goals:**
- Add `readingListCount` to the reading-list API response, carrying the same value as `articlesCount`.

**Non-Goals:**
- Adding `readingListCount` to any other endpoint.
- Changing the mapper or schema.
- Frontend changes (CAP-12).

## Decisions

Return the count value from the service as both `articlesCount` and `readingListCount` in the response object. No mapper change is needed because the reading-list endpoint returns the service result directly (the mapper is used for the article objects inside the array, not for the envelope fields). This avoids touching the mapper and keeps the change to one file.

## Risks / Trade-offs

[Both fields carry the same value] → Future divergence is possible if only one is updated. Mitigation: the decomposition notes they are intended to be independent for frontend consumers.
