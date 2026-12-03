## Why

Conduit readers need a private "read later" list that survives a reload and can be ordered by when each article was saved. Today the only reader-to-article relation is the public favourite, which stores no timestamp and therefore cannot order a reading list. This capability creates the persistence foundation the reading-list API (CAP-2) and its tests (CAP-3) build on.

Built in the **backend** member repository. Serves FR-001, FR-003, FR-008, FR-009, BR-002, BR-003, NFR-DATA-001 and NFR-DEPLOY-001 of `docs/requirement/reading-list.md`.

## What Changes

- Adds the Prisma model `ReadingListEntry` with `userId`, `articleId` and `savedAt` (default `now()`), a composite primary key `(userId, articleId)`, foreign keys to `User` and `Article` with `ON DELETE CASCADE`, and an index on `(userId, savedAt DESC)`.
- Adds the `readingListEntries` relation fields to the existing `User` and `Article` models.
- Adds **one database table** (`ReadingListEntry`) through a single additive migration. No existing table or column is altered, no API endpoint and no response field are added by this capability. The change is strictly additive.
- Adds a reviewed `down.sql` beside the migration that drops only the new table.
- Regenerates the Prisma client.

Governing ADRs: **ADR-001** (explicit `ReadingListEntry` model) and **ADR-002** (additive migration with a paired down script). No other ADR governs this capability.

## Capabilities

### New Capabilities

- `backend-reading-list`: persistence of a reader's saved articles — the `ReadingListEntry` table, its uniqueness, cascade and ordering constraints, and the reversible additive migration that creates it.

### Modified Capabilities

None. Existing backend specs (`backend-article`) describe favourites and article responses, which this capability does not change.

## Impact

- `backend/src/prisma/schema.prisma` — new model and two relation fields.
- `backend/src/prisma/migrations/<timestamp>_reading_list_entry/` — new `migration.sql` and `down.sql`.
- Generated Prisma client (not tracked; regenerated with `npx prisma generate`).
- No API surface, no runtime dependency, no change to favourites, profiles or any existing table.

## Out of Scope

- The add/remove/list endpoints and the `inReadingList` response field (CAP-2).
- DB-backed constraint, cascade and migration-drill tests (CAP-3).
- Reading-list seed data, performance seeding and the deployment runbook (CAP-8, CAP-9).
- Any change to favourites, the favourites count, profiles or the author's view.
- Adjacent fixes the requirement defers: the profile page-size bug (`agent.js` uses 5, `ListPagination.js` assumes 10), the JWT fallback secret, the hardcoded `API_ROOT`, and the existing `favoritedBy: true` over-fetch.
