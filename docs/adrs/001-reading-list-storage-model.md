# 001. Store reading-list saves in an explicit ReadingListEntry model

## Status
Accepted

## Context
Saves need a saved-at value, order by it, be unique per (reader, article), and vanish when the article is deleted (FR-003, FR-008, FR-009, NFR-DATA-001). Existing favourites use Prisma's implicit many-to-many `_UserFavorites`, which has no timestamp (`schema.prisma:22,51`; initial migration lines 57-108). Users cannot be deleted through the app today (DEC-002). No prior ADRs exist.

## Decision
Add an explicit model `ReadingListEntry(userId, articleId, savedAt)` in PostgreSQL via Prisma. It has a composite primary key `(userId, articleId)`, FKs with ON DELETE CASCADE to both User and Article, and an index on `(userId, savedAt DESC)`. Favourites are not changed. Cascade on user delete is also set, so a database-level user removal leaves no orphans (DEC-001, DEC-002).

## Alternatives Considered
| Option | Why not chosen |
| --- | --- |
| Implicit many-to-many like favourites | No timestamp, so no save-time ordering |
| Reuse the favourites table with a flag | It mixes a private list with the public favourite and risks BR-004 |
| Surrogate `id` plus a separate unique index | Extra column and index for no gain. The composite key is the natural uniqueness rule |
| Application-level uniqueness checks only | Fails under concurrent adds (NFR-DATA-001) |

## Consequences
The database itself enforces uniqueness and existence. The list query is index-backed. A new table and relation fields appear on User and Article. Existing code that includes whole User or Article rows is unaffected unless it includes the new relation.

## Related
- Requirement(s): FR-001, FR-003, FR-008, FR-009, NFR-DATA-001, NFR-PERF-001, DEC-001, DEC-002
- Supersedes / Superseded by: none. Related: ADR-002
