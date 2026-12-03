# 003. Reading-list API shape and the `inReadingList` field

## Status
Accepted

## Context
The app needs add, remove and list endpoints, and saved state on every article response (FR-001…FR-005). Existing responses may only gain fields (NFR-COMPAT-001). Article responses come from `article.mapper.ts` for get, list, feed, create and update, but favourite and unfavourite build their own (`article.service.ts:562-652`). Lists include full `favoritedBy` rows (RISK-001). `/articles/feed` shows that fixed paths ahead of `/:slug` are the convention. No new external boundary or identity integration is introduced.

## Decision
- Three endpoints, all `auth.required`: `POST` and `DELETE /api/articles/:slug/reading-list`, and `GET /api/articles/reading-list`, registered before `/:slug`. The reader always comes from the token, with no user id in any path or body.
- Add and remove are idempotent. A missing or non-visible article gives 404 through `HttpException`. Visibility reuses the existing demo-author-or-self rule (BR-005).
- The list orders by `savedAt desc` with `articleId` as tie-break. It uses the same article shape and `{articles, articlesCount}` envelope, with default limit 10.
- Every article response gets `inReadingList: boolean`. It is computed from a Prisma relation include filtered to the current reader, only for authenticated callers. Anonymous callers get `false` with no extra query. Favourite and unfavourite move onto the mapper.

## Alternatives Considered
| Option | Why not chosen |
| --- | --- |
| `GET /user/reading-list` | Does not reuse the list code and precedent as well as `/articles/...` |
| Separate "my saved ids" endpoint | Extra round trip and stale state in the UI |
| Return the full saved-id list at login | Unbounded payload, needs invalidation |
| Reader id in the path | Invites cross-reader access (SEC-002) |

## Consequences
The change is additive and compatible. Favourite and unfavourite responses are re-pointed at the mapper, so a regression test must cover them. Authenticated list queries carry one more filtered relation (measured under NFR-PERF-002). The existing `favoritedBy: true` over-fetch is left alone.

## Related
- Requirement(s): FR-001…FR-005, FR-007, BR-001, BR-003, BR-005, SEC-001, SEC-002, NFR-COMPAT-001, NFR-PERF-002, DEC-008
- Supersedes / Superseded by: none. Depends on ADR-001
