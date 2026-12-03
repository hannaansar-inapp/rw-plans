# Feature Decomposition: Reading List (Conduit)

**Format version:** 2
**Requirement:** docs/requirement/reading-list.md

## Summary

Add a private "read later" list to the existing Conduit application. A signed-in reader can add and remove an article, view their list newest-saved-first with paging and a total, and see saved state wherever an article is shown. The change is additive: one new table, three new endpoints and one new article field (`inReadingList`). It spans the `backend`, `frontend`, `devops` and `qa` members, one capability per member, and reuses the existing JWT sign-in, article list shape and visibility rule.

## Source Documents

- Requirement: `docs/requirement/reading-list.md` (FR-001…FR-010, BR-001…BR-006, RS-001…RS-012, SEC-001…SEC-005, NFR table, DEC-001…DEC-008, ASM-001…ASM-005)
- Technical design: `docs/design/reading-list.md`
- ADR-001: `docs/adrs/001-reading-list-storage-model.md`
- ADR-002: `docs/adrs/002-additive-migration-with-down-script.md`
- ADR-003: `docs/adrs/003-reading-list-api-and-saved-field.md`
- ADR-004: `docs/adrs/004-failure-logging-and-pre-release-test-gate.md`
- UI inventory: `docs/design/ui-inventory.md` (SCR-001…SCR-003, CMP-001…CMP-006)
- UI contract: `docs/design/ui-contract.md` (tokens, wiring status, build rules)
- Mockups: `docs/design/mockup/01-article-list.html`, `02-article-page.html`, `03-reading-list.html`
- Codebase discovery: `backend/src/app/routes/article/*`, `backend/src/prisma/schema.prisma`, `frontend/src/*`, `backend/e2e/*` (evidence cited per capability)

No `docs/design/contracts/` file exists for this feature. The API contract between `backend` and `frontend` is the `## API` table in `docs/design/reading-list.md`; capabilities cite it directly.

## Brainstorm Notes

### What we understand so far

**Core goal**: a signed-in reader keeps a private list of articles for later, distinct from public favourites.

**Key constraints**
- Existing stack is fixed: Node/Express/TypeScript + Prisma/PostgreSQL on the backend; React 16/Redux/react-router 4/superagent on the frontend.
- API changes are additive only: three new endpoints plus `inReadingList`; nothing renamed or removed (NFR-COMPAT-001).
- The reader always comes from `req.auth.user.id`; no user id in a path, query or body (SEC-002).
- Uniqueness and existence are enforced by PostgreSQL, not only by application code (NFR-DATA-001).
- One additive migration with a paired `down.sql`; deployment is manual, database before backend before frontend (ADR-002, TDD Deployment).
- One capability is built in exactly one member repository; a cross-member sequence is expressed as a dependency.

**Confirmed out of scope**
- Sharing, public lists, multiple lists, folders, tags, notifications, reminders, "mark as read".
- Any change to favourites, the favourites count, profiles or the author's view.
- Fixing the profile page-size bug (`agent.js` uses 5, `ListPagination.js` assumes 10), the JWT fallback secret, the hardcoded `API_ROOT`, or the existing `favoritedBy: true` over-fetch. DEC-008 keeps the reading list at page size 10 and leaves the profile bug alone.

**Open questions resolved from the approved documents**
- DEC-001 → explicit `ReadingListEntry` model with `savedAt` (ADR-001).
- DEC-002 → cascade on user delete, by FK (ADR-001).
- DEC-003 → WCAG 2.1 AA is *proposed*, not approved; the decomposition requires the behaviour (keyboard, `aria-pressed`, live announcement) and records AA as an assumption, not a pass/fail criterion.
- DEC-004 → local seeded PostgreSQL, single client plus a 5-client sanity run.
- DEC-005 → additive migration plus a reviewed `down.sql` (ADR-002).
- DEC-006 → fix the stale e2e, add a reader journey, add frontend tests, add a pre-release gate and a minimal CI workflow (ADR-004).
- DEC-007 → a small console/JSON-line logger wrapper, no logging library (ADR-004).
- DEC-008 → reading list page size 10, its own pager wiring, profile bug untouched.

**Remaining uncertainty (non-blocking)**
- Whether the Product Owner accepts CI in this change (TDD Open Questions); ADR-004 is Accepted, so the capabilities build it and flag the assumption.
- The NFR-PERF-002 ≤10% tolerance is recommended and **not approved**. QA reports the delta with no verdict.
- A production-like performance environment and concurrency level are undefined; DEC-004's local seeded DB is used.

### Existing system, as found

```
                 ┌──────────────────────────────┐
  React 16 SPA   │ Header / App routes          │
  (frontend)     │ ArticlePreview (heart only)  │
                 │ Article page (no save UI)    │
                 └──────────────┬───────────────┘
                                │ superagent, JWT "Token"
                 ┌──────────────▼───────────────┐
  Express API    │ article.controller.ts        │
  (backend)      │  /articles, /articles/feed   │
                 │  /articles/:slug/favorite    │
                 │ article.service.ts           │
                 │ article.mapper.ts            │
                 └──────────────┬───────────────┘
                                │ Prisma 4
                 ┌──────────────▼───────────────┐
                 │ PostgreSQL                   │
                 │ _UserFavorites (no timestamp)│
                 └──────────────────────────────┘

  New: ReadingListEntry table, three /reading-list endpoints,
       inReadingList on every article response, SaveToggle UI.
```

### Cross-checks performed

- **Overlapping baseline specs** (`rw-plans/openspec/specs/backend-article`, `frontend-components`, `frontend-reducers`, `frontend-core`): they describe the current favourite endpoint, the `ArticlePreview` heart, the reducer shape and the hardcoded `API_ROOT`. The new feature adds alongside them; no existing scenario is contradicted. The one intentional divergence is that `inReadingList` is a new field on the same article objects, which the baseline specs do not forbid.
- **Existing edge cases found in code**: favourite and unfavourite build responses inline and bypass `articleMapper` (`article.service.ts:562-652`), so they would silently miss `inReadingList` — a scenario is written for them. Favouriting a missing slug yields a 500; the new endpoints must return 404, and the old favourite 500 is explicitly left alone. `promiseMiddleware` dispatches an error action with `action.error = true`; existing reducers such as `articleList.js` have no guard, so the new reducers must guard it. `ArticlePreview` has no state connection today, so it must gain `currentUser`. `ListPagination` hardcodes page size 10, which matches the reading-list decision.
- **UI inventory coverage**: SCR-001 (article lists), SCR-002 (article page) and SCR-003 (reading list) are all covered by CAP-4…CAP-6. CMP-001…CMP-006 are assigned below; none is left unowned.
- **Design-system wiring**: `frontend/src/design-system/conduit-tokens.css` exists, but `import './design-system/conduit-tokens.css';` is **not** in `frontend/src/index.js` because the design stage's edit permission was denied. CAP-4 carries an explicit build task to add it as the first import.

### Interpretation choices recorded

- Add and remove return `200` with `{article}`; the requirement fixes idempotency, not the status code. The TDD's "returns `{article}`" is followed.
- The list excludes an entry whose article is no longer visible under the demo-author-or-self rule, matching the visibility rule the add endpoint enforces.
- A signed-out visitor who opens `/reading-list` directly is shown the sign-in flow and no saved data; the API independently returns 401. This is the only UI behaviour not spelled out in the inventory, and it follows FR-005 plus SEC-001.

---

## CAP-1 — Reading-list persistence model and additive migration

**Depends on:** none (foundation capability)
**Owning service:** Conduit API
**Satisfies:** FR-001, FR-003, FR-008, FR-009; BR-002, BR-003; NFR-DATA-001, NFR-DEPLOY-001
**Governed by:** ADR-001, ADR-002
**Domain:** `backend-reading-list`

### Summary

Adds the `ReadingListEntry` Prisma model, the relation fields on `User` and `Article`, one additive migration, and the paired `down.sql`. It stops at the database and generated client; the endpoints and the response field are CAP-2.

### Requirements (ADDED)

- **Requirement: Persist a save with reader, article and saved time**
  - The backend SHALL store each save as a `ReadingListEntry` with `userId`, `articleId` and `savedAt` (default `now()`).
  - Scenario: Migration creates the table
    - **WHEN** `npx prisma migrate deploy` runs on a clean PostgreSQL database
    - **THEN** the `ReadingListEntry` table exists with columns `userId`, `articleId` and `savedAt`, and `savedAt` defaults to the current timestamp
  - Scenario: Saved time is stored
    - **WHEN** a save is inserted
    - **THEN** the row has a non-null `savedAt` value that can be ordered

- **Requirement: One save per reader and article, enforced by the database**
  - The table SHALL have a composite primary key `(userId, articleId)`.
  - Scenario: Duplicate insert is rejected
    - **WHEN** a second row with the same `userId` and `articleId` is inserted directly
    - **THEN** PostgreSQL raises a unique/primary-key violation and the row count for that pair stays 1

- **Requirement: Deleting an article removes its saves**
  - Both foreign keys SHALL use `ON DELETE CASCADE`.
  - Scenario: Article delete cascades
    - **WHEN** an article with saved entries is deleted
    - **THEN** all `ReadingListEntry` rows for that article are removed and no orphan remains

- **Requirement: Deleting a user removes their saves**
  - Scenario: User delete cascades
    - **WHEN** a user with saved entries is deleted directly in the database
    - **THEN** all `ReadingListEntry` rows for that user are removed

- **Requirement: List ordering is index-backed**
  - The table SHALL have an index on `(userId, savedAt DESC)`.
  - Scenario: Index supports newest-first lookup
    - **WHEN** the list query filters by `userId` and orders by `savedAt` descending
    - **THEN** the query plan can use the `(userId, savedAt DESC)` index

- **Requirement: The down script reverses only the additive change**
  - A reviewed `down.sql` SHALL sit beside the migration and drop only the new table.
  - Scenario: Down script leaves existing data intact
    - **WHEN** `down.sql` runs after the migration
    - **THEN** the `ReadingListEntry` table and its indexes are gone, and `Article`, `User`, `Comment`, `Tag` and `_UserFavorites` keep their rows unchanged

- **Requirement: The migration is repeatable forward, down, forward**
  - Scenario: Forward, down, forward on a populated database
    - **WHEN** the migration runs, `down.sql` runs, then the migration runs again on a database that already holds articles, users and favourites
    - **THEN** each step succeeds and the pre-existing tables are row-for-row unchanged

### Requirement Coverage

Requirement Data Requirements: "**Reading-list entry** — records reader, article and time saved; unique per (reader, article); cannot reference a missing article (FRD FR-9, NFR-4)" and "**Cascade on article delete** — must remove saves (FRD FR-8)". Also FR-009 ("Who saved which article and when is kept; a reader can save a given article only once") and FR-008 ("Deleting an article removes it from every reading list"), lines 82-83 and 115-117. TDD `### Data (ADR-001, ADR-002)`, lines 33-34.

### Evidence

- `\d "ReadingListEntry"` shows the composite primary key, both `ON DELETE CASCADE` foreign keys and the `(userId, savedAt DESC)` index.
- A direct duplicate insert fails; a direct article delete and user delete leave zero rows for the removed parent.
- Running `down.sql` drops only the new table; row counts for every existing table match the pre-migration snapshot.
- The migration applies to both a clean database and one seeded with the existing data.

### Demonstrates Reference Scenarios

RS-003 (repeatable save/remove at the data layer) and RS-008 (article delete removes the save). The API-observable proof is completed by CAP-2 and CAP-3; this capability makes the underlying constraints true.

### NFRs

- NFR-DATA-001: uniqueness and existence are database-enforced.
- NFR-DEPLOY-001: additive migration plus a working down script.
- NFR-PERF-001: the `(userId, savedAt DESC)` index supports the list target.

### Constraints

- PostgreSQL via Prisma 4.16; column types follow the existing `Int` ids.
- Additive only: no existing table or column is altered.
- Do not touch `_UserFavorites` or the favourites relations.
- The down script is manual and must stay in step with the migration.

### Assumptions

- `npx prisma migrate deploy` runs before the new backend starts (existing practice, `backend/README.md`).
- There is no existing reading-list data to backfill.
- Users are not deleted through the application today, but the cascade is still set (DEC-002).
- Prisma 4.16 supports the composite primary key and `savedAt(sort: Desc)` index used by ADR-001.

### Contracts / Interfaces

- Provides the table shape consumed by CAP-2. No HTTP contract in this capability.
- TDD data model: `docs/design/reading-list.md` `## Data Model / API Changes`, lines 77-88.

### API Surface (indicative)

None.

### Data owned

`ReadingListEntry` (`userId`, `articleId`, `savedAt`), plus the `readingListEntries` relation fields on `User` and `Article`.

### Events published

None.

### Events consumed

None.

### Implementation Notes

- Add to `backend/src/prisma/schema.prisma`:

  ```prisma
  model ReadingListEntry {
    userId    Int
    articleId Int
    savedAt   DateTime @default(now())
    user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
    article   Article  @relation(fields: [articleId], references: [id], onDelete: Cascade)
    @@id([userId, articleId])
    @@index([userId, savedAt(sort: Desc)])
  }
  ```

  Add `readingListEntries ReadingListEntry[]` to `User` and `Article`.
- Create the migration with `npx prisma migrate dev --name reading_list_entry`; inspect the generated SQL for `ON DELETE CASCADE` on both FKs, the composite `PRIMARY KEY ("userId", "articleId")` and the descending index. If Prisma emits a different index name, keep the descending order.
- Write `down.sql` beside the migration folder containing `DROP TABLE "ReadingListEntry";` (dropping the table drops its indexes). Keep it reviewed and committed with the migration.
- Run `npx prisma generate` and commit the generated client changes if the repository tracks them.
- Do not add a surrogate `id`, a timestamp on `_UserFavorites`, or any application-level uniqueness check as the primary guarantee.
- The migration must be safe while the old backend is still running (additive table only).

### Out of scope for this capability

- Add/remove/list endpoints and the `inReadingList` field (CAP-2).
- DB-backed constraint, cascade and migration-drill tests (CAP-3).
- Seed data for reading lists, performance seeding, deployment runbook (CAP-8, CAP-9).
- Any change to favourites.

---

## CAP-2 — Reading-list API and `inReadingList` on every article response

**Depends on:** CAP-1
**Owning service:** Conduit API
**Satisfies:** FR-001, FR-002, FR-003, FR-004, FR-005, FR-007, FR-009, FR-010; BR-001, BR-002, BR-003, BR-004, BR-005; SEC-001, SEC-002, SEC-003; NFR-COMPAT-001, NFR-OBS-001, NFR-PERF-002, NFR-PRIV-001
**Governed by:** ADR-003, ADR-004
**Domain:** `backend-reading-list`

### Summary

Adds the three authenticated reading-list endpoints, the service functions behind them, the visibility and 404 rules, and the `inReadingList` boolean on every article response. It also moves favourite/unfavourite onto `articleMapper` without losing their existing extra fields, and logs failed adds and removes. It stops before the DB-backed/e2e/CI suite (CAP-3), the UI (CAP-4…CAP-6) and the independent acceptance suite (CAP-9).

### Requirements (ADDED)

- **Requirement: Add an article to the reader's list**
  - `POST /api/articles/:slug/reading-list` SHALL require authentication and SHALL add the article for `req.auth.user.id`.
  - Scenario: Add a visible article
    - **WHEN** a signed-in reader posts to `/api/articles/:slug/reading-list` for a visible article
    - **THEN** the response is 200 with `{article}` and `article.inReadingList` is `true`
    - **AND** exactly one `ReadingListEntry` row exists for that reader and article
  - Scenario: Add is idempotent
    - **WHEN** the same reader posts again for the same article
    - **THEN** the response is 200 with `inReadingList: true`, the row count stays 1, and the original `savedAt` is unchanged
  - Scenario: Missing or invisible article
    - **WHEN** the slug does not exist, or belongs to a non-demo author other than the reader
    - **THEN** the response is 404 and no row is created
  - Scenario: Unauthenticated add
    - **WHEN** the request has no token or an invalid token
    - **THEN** the response is 401 and no row is created

- **Requirement: Remove an article from the reader's list**
  - `DELETE /api/articles/:slug/reading-list` SHALL require authentication and SHALL remove the article for `req.auth.user.id`.
  - Scenario: Remove a saved article
    - **WHEN** a signed-in reader deletes a saved article
    - **THEN** the response is 200 with `{article}` and `inReadingList: false`
    - **AND** no row remains for that reader and article
  - Scenario: Remove is idempotent
    - **WHEN** the reader removes an article that is not on their list
    - **THEN** the response is 200 with `inReadingList: false` and no error
  - Scenario: Missing or invisible article
    - **WHEN** the slug does not exist, or is not visible to the reader
    - **THEN** the response is 404
  - Scenario: Unauthenticated remove
    - **WHEN** the request has no token or an invalid token
    - **THEN** the response is 401

- **Requirement: List the reader's saved articles**
  - `GET /api/articles/reading-list?offset&limit` SHALL require authentication and SHALL return `{articles, articlesCount}`.
  - Scenario: Newest saved first
    - **WHEN** the reader saved article A then article B
    - **THEN** B appears before A in the response
  - Scenario: Paging and total
    - **WHEN** the reader has more than 10 saves and requests `offset=0&limit=10`
    - **THEN** at most 10 articles are returned and `articlesCount` is the full number of visible saved articles
  - Scenario: Defaults
    - **WHEN** no `offset` or `limit` is supplied
    - **THEN** `offset` defaults to 0 and `limit` to 10
  - Scenario: Same article shape as other lists
    - **WHEN** the list is returned
    - **THEN** each article has the same fields as `GET /articles`, including `inReadingList: true`
  - Scenario: Tie-break is stable
    - **WHEN** two saves have the same `savedAt`
    - **THEN** `articleId` ascending breaks the tie

- **Requirement: A list is private to its reader**
  - The reader SHALL be taken from the token; no request input SHALL select a user.
  - Scenario: Reader B cannot see reader A's list
    - **WHEN** reader B requests `GET /api/articles/reading-list`
    - **THEN** B receives only B's entries (none of A's)
  - Scenario: No user id is accepted
    - **WHEN** a caller adds `?userId=`, a body user id, or another reader's id to a reading-list request
    - **THEN** the value is ignored and the token's reader is used

- **Requirement: `inReadingList` is present on every article response**
  - Every article object returned by get, list, feed, create, update, favourite and unfavourite SHALL include `inReadingList: boolean`.
  - Scenario: Saved state on get and lists
    - **WHEN** a signed-in reader fetches a saved article by slug, or any list containing it
    - **THEN** `inReadingList` is `true` for that article and `false` for articles the reader has not saved
  - Scenario: Saved state on favourite and unfavourite
    - **WHEN** a signed-in reader favourites or unfavourites an article
    - **THEN** the response includes `inReadingList` reflecting the reader's list
  - Scenario: Anonymous caller
    - **WHEN** a request has no token
    - **THEN** `inReadingList` is `false` and no reading-list query is added

- **Requirement: Favourite responses keep their existing shape**
  - Favourite and unfavourite SHALL keep their existing `id`, `authorId` and `favoritedBy` fields while gaining `inReadingList`.
  - Scenario: Existing favourite fields survive
    - **WHEN** a reader favourites an article
    - **THEN** the response still contains `id`, `authorId`, `favoritedBy`, `favorited` and `favoritesCount`, plus `inReadingList`

- **Requirement: Saving does not change favourites or profiles**
  - Scenario: No favourites effect
    - **WHEN** a reader saves or removes an article
    - **THEN** `favoritesCount`, `favorited`, the author's profile and the favourites list are unchanged

- **Requirement: Failed adds and removes are logged**
  - A failed add or remove SHALL write one structured log line before the error is rethrown.
  - Scenario: Failure log entry
    - **WHEN** an add or remove fails unexpectedly for a known reader and slug
    - **THEN** one JSON line is written with level, message, `userId`, `slug` and error detail

- **Requirement: Concurrent adds do not duplicate or fail**
  - Scenario: Concurrent add
    - **WHEN** two adds for the same reader and article run concurrently
    - **THEN** both succeed and exactly one row exists

- **Requirement: Existing responses are otherwise unchanged**
  - Scenario: Additive compatibility
    - **WHEN** existing article responses are compared with the previous version with `inReadingList` removed
    - **THEN** every other field is identical

- **Requirement: The fixed list route is not captured by the slug route**
  - Scenario: Reading-list path wins
    - **WHEN** a signed-in reader requests `GET /api/articles/reading-list`
    - **THEN** the reading-list handler responds, not `GET /articles/:slug` with slug `reading-list`

### Requirement Coverage

Functional Requirements FR-001…FR-005, FR-007, FR-009 and FR-010 (lines 75-84): add/remove idempotent, list newest-saved-first with paging and total, saved state everywhere, signed-in only, private, one save per reader/article, failure leaves state unchanged. Architecture drivers (lines 169-171): the list query differs from existing lists while keeping the same response form; `inReadingList` must be computed in every place articles are returned, including favourite/unfavourite; no extra cost for readers with no list. TDD `### API (ADR-003)` lines 36-49 and `## Data Model / API Changes` line 88.

### Evidence

- API tests exercise each endpoint and scenario, including 401, 404, idempotency, paging, ordering, cross-reader isolation and every article-returning path.
- A manual `curl` sequence shows `inReadingList` flipping on get, list, feed, favourite and unfavourite.
- A failure test produces one JSON log line containing the reader id and slug.
- A response snapshot with `inReadingList` stripped matches the previous shape.

### Demonstrates Reference Scenarios

RS-001 (two saves appear newest first), RS-002 (reader B sees none of A's saves), RS-003 (repeat save/remove), RS-004 (anonymous refused), RS-005 (saved state on article/list responses), RS-006 (favourites unchanged), RS-007 (paging), RS-008 (deleted article disappears), RS-010 (failed add leaves state unchanged). The UI rendering of RS-004/005 is CAP-5 and CAP-6; this capability makes the API values observable.

### NFRs

- NFR-COMPAT-001: only `inReadingList` is added.
- NFR-PRIV-001 / SEC-003: no favourites, profile or author-view change.
- NFR-OBS-001: one structured log line per failed add/remove.
- NFR-PERF-002: anonymous callers get `false` with no extra query; authenticated callers get one filtered relation.
- NFR-PERF-001: the list query uses the `(userId, savedAt DESC)` index and a count query.
- NFR-DATA-001: relies on the CAP-1 constraints under concurrency.

### Constraints

- Additive API only; no field renamed or removed.
- No new dependency and no logging library (ADR-004).
- Reader id always from `req.auth.user.id`.
- 404 via `HttpException`, not a 500.
- List order `savedAt desc`, `articleId` ascending tie-break; default limit 10.
- Favourite/unfavourite keep their existing extra fields.
- Do not fix the existing favourite missing-slug 500, the JWT fallback, `API_ROOT`, or the `favoritedBy` over-fetch.

### Assumptions

- Add and remove return 200 (the requirement fixes idempotency, not the status).
- "Visible" means the existing demo-author-or-self rule (BR-005).
- The list excludes entries whose article is no longer visible.
- `inReadingList` is computed from a filtered `readingListEntries` include for authenticated callers; anonymous callers skip it.
- A save for an article the reader can no longer see is not returned by the list.

### Contracts / Interfaces

- `Contract: docs/design/reading-list.md §API (provides)` — the three endpoints and `inReadingList`, consumed by CAP-4…CAP-7 and CAP-9.
- Consumes the `ReadingListEntry` model from CAP-1.

### API Surface (indicative)

| Method | Path | Auth | Success | Errors |
| --- | --- | --- | --- | --- |
| POST | `/api/articles/:slug/reading-list` | required | 200 `{article}` with `inReadingList: true` | 401, 404 |
| DELETE | `/api/articles/:slug/reading-list` | required | 200 `{article}` with `inReadingList: false` | 401, 404 |
| GET | `/api/articles/reading-list?offset&limit` | required | 200 `{articles, articlesCount}` | 401 |

`inReadingList: boolean` is added to every article object on get, list, feed, create, update, favourite and unfavourite.

### Data owned

Reads and writes `ReadingListEntry` through Prisma; no other table is written.

### Events published

None.

### Events consumed

None.

### Implementation Notes

- Register `GET /articles/reading-list` before `GET /articles/:slug` in `article.controller.ts`; follow the `/articles/feed` precedent. Add the POST and DELETE routes with `auth.required`.
- Add `addToReadingList`, `removeFromReadingList` and `getReadingList` to `article.service.ts`; keep the controller thin.
- **Add**: look up the article by slug with the demo-author-or-self visibility filter; throw `HttpException(404, {})` if none. Insert with `prisma.readingListEntry.createMany({ data: [{ userId, articleId }], skipDuplicates: true })` so a repeat add leaves `savedAt` unchanged. Re-read the article with the article include and return the mapped response.
- **Remove**: look up the article with the same visibility filter; 404 if none. `deleteMany` for `(userId, articleId)`; return the mapped article with `inReadingList: false`.
- **List**: `prisma.readingListEntry.findMany` where `userId` and the article is visible, `orderBy: [{ savedAt: 'desc' }, { articleId: 'asc' }]`, `skip`/`take`, with the same article include as other lists; run a `count` with the same where and return `{ articles, articlesCount }`.
- **Field**: add `readingListEntries: { where: { userId: id }, select: { articleId: true } }` to every article include for authenticated callers. Extend `articleMapper` to emit `inReadingList: Boolean(article.readingListEntries?.length)`. For anonymous callers leave the include out; the mapper yields `false`.
- **Favourite/unfavourite**: replace the inline response with `articleMapper`, add the filtered include, then preserve the existing extra fields, e.g. `{ ...articleMapper(article, id), id: article.id, authorId: article.authorId, favoritedBy: article.favoritedBy }`. A regression test must cover both.
- **Logging**: add a small `logger` module (e.g. `src/app/logger.ts`) that writes one JSON line to stdout with `level`, `message`, `userId`, `slug` and `error`. Call it in the add/remove catch block before rethrowing. Do not add pino/winston.
- **Tests in this capability**: Jest service tests with the deep mock for add/remove/list, idempotency, visibility, ordering, 401 controller tests, reader A vs B, `inReadingList` on every path, the favourite-field regression, and the logger call. DB-backed concurrency/cascade tests are CAP-3.
- Do not add a user id parameter anywhere. Do not change the visibility rule or add an author notification.

### Out of scope for this capability

- DB-backed constraint/cascade/concurrency tests, the e2e journey and CI (CAP-3).
- The reading-list UI and the save toggle (CAP-4…CAP-6).
- Performance measurement (CAP-9) and the release runbook (CAP-8).
- Fixing the favourite missing-slug 500, adding a user-deletion endpoint, or changing `favoritedBy` over-fetching.

---

## CAP-3 — Backend verification harness: DB-backed tests, e2e and CI

**Depends on:** CAP-1, CAP-2
**Owning service:** Conduit API
**Satisfies:** FR-008, FR-009; SEC-001, SEC-002; NFR-DATA-001, NFR-DEPLOY-001, NFR-TEST-001, NFR-COMPAT-001, NFR-OBS-001
**Governed by:** ADR-002, ADR-004
**Domain:** `backend-test-harness`

### Summary

Fixes the stale e2e test, adds one API-level reader-journey e2e, adds a DB-backed integration suite against a real PostgreSQL for the constraints, cascades, concurrency and migration drill, adds response-regression and logging tests, and adds a minimal backend CI workflow. It stops at the backend member; the cross-member release gate is CAP-8.

### Requirements (ADDED)

- **Requirement: The existing e2e test reflects the running API**
  - Scenario: Root endpoint test passes
    - **WHEN** the e2e suite calls `GET /`
    - **THEN** it expects `{ status: 'API is running on /api' }` and passes

- **Requirement: One end-to-end reader journey**
  - Scenario: Save, list, order, remove, empty
    - **WHEN** the e2e journey signs in, saves two articles, opens the reading list, checks newest-first order, removes one and removes the other
    - **THEN** each step returns the expected status and body, and the final list is empty with `articlesCount: 0`

- **Requirement: Database constraints are tested against real PostgreSQL**
  - Scenario: Duplicate save
    - **WHEN** the integration test inserts the same `(userId, articleId)` twice
    - **THEN** the second insert fails and one row remains
  - Scenario: Concurrent adds
    - **WHEN** two add requests run concurrently
    - **THEN** both succeed and one row exists
  - Scenario: Article delete cascade
    - **WHEN** an article with saves is deleted
    - **THEN** its saves are gone
  - Scenario: User delete cascade
    - **WHEN** a user with saves is deleted directly
    - **THEN** their saves are gone

- **Requirement: The migration drill is automated**
  - Scenario: Forward, down, forward
    - **WHEN** the drill runs the migration, `down.sql`, then the migration again on a clean database and on a populated database
    - **THEN** every step succeeds and the pre-existing tables are row-for-row unchanged

- **Requirement: Existing article responses are regression-tested**
  - Scenario: Snapshot with the new field stripped
    - **WHEN** get, list, feed, create, update, favourite and unfavourite responses are captured
    - **THEN** removing `inReadingList` yields the previous shape, and favourite/unfavourite still contain `id`, `authorId` and `favoritedBy`

- **Requirement: Auth and logging are covered**
  - Scenario: 401 on each reading-list endpoint
    - **WHEN** each of the three endpoints is called without a token
    - **THEN** it returns 401
  - Scenario: Failure produces a log line
    - **WHEN** a forced add/remove failure occurs
    - **THEN** one JSON log line contains `userId` and `slug`

- **Requirement: Backend CI runs the suite**
  - Scenario: Pull request check
    - **WHEN** a pull request changes the backend
    - **THEN** a CI workflow starts PostgreSQL, applies migrations, runs the unit tests and the e2e suite, and fails the check on any failure

### Requirement Coverage

Testing and Acceptance Strategy (lines 196-201): unit/API tests for every FR, one end-to-end reader journey, a performance test, a migration forward/back test, and test data of two readers plus more than 10 saves. NFR-TEST-001 (line 159), NFR-DATA-001 (line 156), NFR-DEPLOY-001 (line 158). ADR-004's test-gate decision.

### Evidence

- A green CI run on a pull request, showing the Postgres service, migrations, unit tests and e2e.
- The migration drill log showing forward/down/forward on clean and populated databases with unchanged row counts.
- The regression snapshot and the forced-failure log assertion.

### Demonstrates Reference Scenarios

RS-003 (repeatable), RS-008 (delete cascade), RS-012 (data change runs and rolls back, automated tests pass before release).

### NFRs

- NFR-TEST-001: automated coverage and a pre-release run.
- NFR-DATA-001: constraints proven against real PostgreSQL.
- NFR-DEPLOY-001: migration drill proven.
- NFR-COMPAT-001: regression snapshot.
- NFR-OBS-001: logging test.

### Constraints

- Use the existing Jest/Nx tooling; do not add Cypress, Playwright or a second test framework.
- The DB-backed suite needs a real `DATABASE_URL`; skip cleanly with a clear message when it is absent rather than failing unrelated local runs.
- The e2e project needs the API running and a migrated database.
- CI is minimal (one workflow); do not restructure the repository.

### Assumptions

- GitHub Actions is the CI provider (the members are GitHub repositories).
- A PostgreSQL service container is available to CI.
- The Product Owner accepts CI in this change (TDD Open Question); ADR-004 is Accepted.
- The e2e journey is API-level; browser e2e is not introduced.

### Contracts / Interfaces

- Consumes the endpoints and `inReadingList` from CAP-2.
- Consumes the migration and `down.sql` from CAP-1.
- `Contract: docs/design/reading-list.md §API (consumes)`.

### API Surface (indicative)

None (tests call the CAP-2 endpoints).

### Data owned

Test fixtures and a disposable test schema; no production data.

### Events published

None.

### Events consumed

None.

### Implementation Notes

- Fix `backend/e2e/src/server/server.spec.ts` to expect `{ status: 'API is running on /api' }`.
- Add `backend/e2e/src/reading-list/reading-list.spec.ts` for the journey; add database wait/seed to `e2e/src/support/global-setup.ts` if needed.
- Add `backend/src/tests/integration/reading-list.integration.test.ts` guarded by `DATABASE_URL`; create a clean schema, run migrations, seed two readers and articles, exercise the constraints/cascades/concurrency, then clean up.
- Add a migration-drill script under `backend/scripts/` (or a Jest test that shells out) that runs `prisma migrate deploy`, `down.sql`, then `migrate deploy` again; snapshot row counts for existing tables before and after.
- Add response snapshots for every article-returning path with `inReadingList` stripped.
- Add a logger assertion using a spy on stdout/console; do not require a log file.
- Add `.github/workflows/ci.yml` in the backend repository: checkout, Node setup, `npm ci`, PostgreSQL service, `npx prisma migrate deploy`, `npm test`, `npx nx e2e e2e`.
- Keep the frontend workflow in CAP-7; the cross-member gate script is CAP-8.

### Out of scope for this capability

- Frontend tests and frontend CI (CAP-7).
- Performance measurement and the 1,000-save dataset (CAP-9).
- The deployment runbook and cross-member gate (CAP-8).
- Changing application behaviour to make a test pass; a defect goes back to CAP-2.

---

## CAP-4 — Frontend reading-list foundation: tokens, toggle, nav link, agent and Redux

**Depends on:** CAP-2
**Owning service:** Conduit Web
**Satisfies:** FR-001, FR-002, FR-004, FR-005, FR-010; NFR-ACC-001
**Governed by:** ADR-003
**Domain:** `frontend-reading-list`

### Summary

Wires the design-system token stylesheet into the app, builds the reusable `SaveToggle` (CMP-001), `ReadingListLink` (CMP-002) and live-region announcer (CMP-005), adds the agent methods, action types and reducers that add/remove reading-list state, with `action.error` guards. It stops before placing the toggle on screens (CAP-5) and building the reading-list view (CAP-6).

### Requirements (ADDED)

- **Requirement: The design-system tokens are loaded first**
  - `frontend/src/index.js` SHALL import `./design-system/conduit-tokens.css` as its first import.
  - Scenario: Tokens are available to new controls
    - **WHEN** the app builds and renders a new reading-list control
    - **THEN** the control's styles resolve `var(--accent)`, `var(--focus-ring)` and the other tokens from `conduit-tokens.css`
  - Scenario: Existing stylesheet is retained
    - **WHEN** the token import is added
    - **THEN** the existing external `//demo.productionready.io/main.css` link remains

- **Requirement: A reusable save toggle**
  - The frontend SHALL provide a `SaveToggle` component (CMP-001) that renders a real `<button>` with `aria-pressed` and a bookmark icon.
  - Scenario: Unsaved state
    - **WHEN** the article's `inReadingList` is `false` and the reader is signed in
    - **THEN** the button shows "Save", `aria-pressed="false"`, and the outlined token style
  - Scenario: Saved state
    - **WHEN** `inReadingList` is `true`
    - **THEN** the button shows "Saved", `aria-pressed="true"`, and the solid accent style
  - Scenario: Pending state
    - **WHEN** an add or remove request is in flight
    - **THEN** the button is disabled and shows the pending style
  - Scenario: Click toggles without navigation
    - **WHEN** the reader activates the button
    - **THEN** it dispatches the add or remove action and the page does not navigate

- **Requirement: Signed-out visitors see no toggle**
  - Scenario: Anonymous render
    - **WHEN** there is no `currentUser`
    - **THEN** `SaveToggle` renders nothing

- **Requirement: A navigation link component**
  - The frontend SHALL provide a `ReadingListLink` (CMP-002) with the bookmark icon and the text "Reading list".
  - Scenario: Signed-in render
    - **WHEN** a signed-in reader renders the header
    - **THEN** the link is available and marks the current page
  - Scenario: Signed-out render
    - **WHEN** there is no `currentUser`
    - **THEN** the link renders nothing

- **Requirement: A live-region announcer**
  - The frontend SHALL provide a visually hidden polite live region (CMP-005).
  - Scenario: Announcement after success
    - **WHEN** an add succeeds
    - **THEN** the live region announces "Saved"
  - Scenario: Announcement after removal
    - **WHEN** a remove succeeds
    - **THEN** the live region announces "Save for later"

- **Requirement: Agent methods for the three endpoints**
  - `agent.js` SHALL expose `Articles.addToReadingList(slug)`, `Articles.removeFromReadingList(slug)` and `Articles.readingList(page)`.
  - Scenario: List request uses page size 10
    - **WHEN** `Articles.readingList(0)` is called
    - **THEN** it requests `/articles/reading-list?limit=10&offset=0`

- **Requirement: Redux actions and reducers handle saved state**
  - New action types `READING_LIST_ADDED` and `READING_LIST_REMOVED` SHALL update `articleList`, `article` and a reading-list reducer.
  - Scenario: Add updates matching articles in place
    - **WHEN** `READING_LIST_ADDED` succeeds for a slug
    - **THEN** every matching article in `articleList.articles` and `article.article` gets `inReadingList: true` without a reload
  - Scenario: Remove updates matching articles and the list
    - **WHEN** `READING_LIST_REMOVED` succeeds for a slug
    - **THEN** matching articles get `inReadingList: false`, and the reading-list reducer removes the entry
  - Scenario: Error leaves state unchanged
    - **WHEN** the action arrives with `action.error`
    - **THEN** the reducers keep the previous `inReadingList` values, set the usual error state, and do not remove an entry

### Requirement Coverage

FR-004 ("Wherever an article is shown … reader can tell if it is saved and add/remove without reload"), FR-005 ("Signed-in reader reaches the list from main navigation; signed-out visitor sees no nav entry or add/remove control"), FR-010 ("A failed add/remove shows the usual error message and leaves the article's state as it was"), lines 78-84. UI inventory CMP-001, CMP-002, CMP-005 (lines 15-19) and the navigation model (line 23). UI contract `## Design System` and `Wiring status` (lines 10-16).

### Evidence

- The app renders a `SaveToggle` with the correct label, `aria-pressed` and token-driven style in both states.
- A signed-out render contains no toggle and no nav link.
- `Articles.readingList(0)` requests limit 10 offset 0.
- A failed action leaves the reducer's `inReadingList` unchanged and records the error.

### Demonstrates Reference Scenarios

RS-004 (anonymous sees no control), RS-005 (saved state is representable), RS-010 (failure leaves state unchanged). Cites CMP-001, CMP-002, CMP-005; these components are used on SCR-001, SCR-002 and SCR-003.

### NFRs

- NFR-ACC-001: real button, `aria-pressed`, keyboard operable, live announcement, visible focus.
- NFR-COMPAT-001: consumes `inReadingList` without changing existing fields.

### Constraints

- React 16, Redux 3, `react-scripts` 1.1.1; no new UI library and no toolchain upgrade.
- New styles use `var(--token)` only; no colour literals outside the token file.
- Keep the existing external stylesheet and hardcoded `API_ROOT`.
- Follow the existing action-type/reducer/promise-middleware pattern.

### Assumptions

- `state.common.currentUser` identifies a signed-in reader.
- Ionicons 2.0.1 `ion-bookmark` is available (already loaded).
- The token file is correct and complete; this capability only imports it.
- CRA 1.1.1 supports a CSS import from `index.js`.

### Contracts / Interfaces

- `Contract: docs/design/reading-list.md §API (consumes)` — the three endpoints and `inReadingList`.
- UI contract: `docs/design/ui-contract.md` (tokens, build rules).
- UI inventory: CMP-001, CMP-002, CMP-005.

### API Surface (indicative)

Client methods only:

| Method | Request |
| --- | --- |
| `Articles.addToReadingList(slug)` | `POST /articles/:slug/reading-list` |
| `Articles.removeFromReadingList(slug)` | `DELETE /articles/:slug/reading-list` |
| `Articles.readingList(page)` | `GET /articles/reading-list?limit=10&offset=page*10` |

### Data owned

New Redux state: the reading-list reducer and the add/remove handling in `articleList` and `article`.

### Events published

None.

### Events consumed

None.

### Implementation Notes

- **Required build task:** add `import './design-system/conduit-tokens.css';` as the **first import** of `frontend/src/index.js`, before the React imports. This could not be done at design time because the edit was denied; it is not optional.
- Create `frontend/src/components/SaveToggle.js` and `frontend/src/components/ReadingListLink.js` (or a small `reading-list/` folder); keep them presentational and connected where they need dispatch.
- Use the existing `promiseMiddleware`; for pending state either read an `ASYNC_START` subtype in the reducer or track it locally around the dispatched promise. The observable requirement is a disabled button while in flight.
- Add action types to `constants/actionTypes.js`: `READING_LIST_ADDED`, `READING_LIST_REMOVED`, and the list-load actions (`READING_LIST_PAGE_LOADED`, `READING_LIST_PAGE_UNLOADED`, `SET_READING_LIST_PAGE`). The exact list action names are an implementation detail; keep them constants.
- Add `frontend/src/reducers/readingList.js` and register it in `reducer.js`. Handle add/remove in `articleList.js` and `article.js`; guard `action.error` in all three. Do not copy the unguarded favourite pattern.
- Error display: store the error in the relevant reducer and render the existing `ListErrors` (CMP-006) near the control or view. Do not throw or crash on an error payload.
- The live region should be a single polite `role="status"` element; announce on success only.
- Use `aria-label` to include the article title where the visible text is only "Save"/"Saved" (mockup shows "Saved for later: <title>").
- Do not place the toggle on screens yet; CAP-5 does that.

### Out of scope for this capability

- Placing the toggle on article lists and the article page (CAP-5).
- The reading-list route, view, pager and empty state (CAP-6).
- Test setup and CI (CAP-7).
- Any backend change; any change to the favourite heart.

---

## CAP-5 — Save toggle on article lists and the article page

**Depends on:** CAP-4
**Owning service:** Conduit Web
**Satisfies:** FR-004, FR-005, FR-010; NFR-ACC-001
**Governed by:** ADR-003
**Domain:** `frontend-reading-list`

### Summary

Places the `SaveToggle` in every article preview (home Global/Your Feed, profile, tag search, reading list) and on the article page's meta bar and below the body. It wires `currentUser` and `inReadingList`, keeps the favourite heart independent, and shows the usual error on failure. It stops before the reading-list view (CAP-6).

### Requirements (ADDED)

- **Requirement: Every article preview shows saved state to a signed-in reader**
  - `ArticlePreview` SHALL render `SaveToggle` beside the favourite heart when signed in.
  - Scenario: Unsaved preview
    - **WHEN** a signed-in reader views a list with an unsaved article
    - **THEN** the preview shows "Save" with `aria-pressed="false"`
  - Scenario: Saved preview
    - **WHEN** the article has `inReadingList: true`
    - **THEN** the preview shows "Saved" with `aria-pressed="true"`
  - Scenario: Toggle in place
    - **WHEN** the reader activates the toggle in a preview
    - **THEN** the label and pressed state flip without a page reload and the article stays in the list

- **Requirement: The article page shows the toggle in both places**
  - The article page SHALL show `SaveToggle` in the header meta bar and below the body.
  - Scenario: Article page saved state
    - **WHEN** a signed-in reader opens a saved article
    - **THEN** both toggle placements show "Saved" and `aria-pressed="true"`
  - Scenario: Article page toggle
    - **WHEN** the reader toggles from either placement
    - **THEN** both placements update without a reload

- **Requirement: Anonymous visitors see no save control**
  - Scenario: Signed-out article list and page
    - **WHEN** a signed-out visitor views a list or an article page
    - **THEN** no `SaveToggle` is rendered in any placement

- **Requirement: A failed toggle shows the usual error and keeps the old state**
  - Scenario: Failed add
    - **WHEN** an add fails
    - **THEN** the usual error message is shown and the button remains "Save" with `aria-pressed="false"`
  - Scenario: Failed remove
    - **WHEN** a remove fails
    - **THEN** the usual error message is shown and the button remains "Saved" with `aria-pressed="true"`

- **Requirement: The favourite control is unchanged**
  - Scenario: Favourite still works
    - **WHEN** the reader uses the heart
    - **THEN** the favourite count and `favorited` state change exactly as before, independently of the save toggle

- **Requirement: The control is accessible**
  - Scenario: Keyboard and screen reader
    - **WHEN** the reader tabs to the toggle and presses Enter or Space
    - **THEN** the state toggles, focus remains visible, and the live region announces "Saved" or "Save for later"

### Requirement Coverage

FR-004 ("Wherever an article is shown (own page, home feed, profile page, tag search) reader can tell if it is saved and add/remove without reload"), FR-005 (no control for signed-out visitors), FR-010 (failure leaves state as it was), lines 78-84. UI inventory SCR-001 (line 8), SCR-002 (line 9), CMP-001 (line 15), CMP-005 (line 19), CMP-006 (line 20). UI contract build rules (lines 31-34).

### Evidence

- A signed-in reader sees the toggle on the home feed, profile page, tag search, reading list previews and both article-page placements.
- Toggling in one place flips the state in the other placements for the same article after the shared reducer update.
- A signed-out render contains no toggle.
- A forced failure leaves the label and `aria-pressed` unchanged and shows `ListErrors`.
- The heart's count and state still change independently.

### Demonstrates Reference Scenarios

RS-004 (anonymous sees no control), RS-005 (saved state on the article page, home feed and profile page), RS-006 (favourites unchanged), RS-010 (failed add leaves the article not marked saved). Cites SCR-001, SCR-002, CMP-001, CMP-005, CMP-006.

### NFRs

- NFR-ACC-001: keyboard operable, `aria-pressed`, live announcement, visible focus.
- NFR-PRIV-001: saving has no favourites/profile effect.

### Constraints

- Reuse `ArticlePreview` and the existing article-page components; do not fork a new preview.
- Do not change the favourite heart's behaviour or markup beyond placing the new control beside it.
- No page reload; the Redux update is the mechanism.
- Use tokens for the new control only.

### Assumptions

- The article objects returned by every list and the article page carry `inReadingList` (CAP-2).
- `ArticlePreview` can read `currentUser` from `state.common` after gaining a `mapStateToProps`.
- `ArticleMeta` can accept the reader and the toggle props without changing its author/date layout.

### Contracts / Interfaces

- `Contract: docs/design/reading-list.md §API (consumes)` — `inReadingList` and the add/remove endpoints.
- Uses CMP-001, CMP-005, CMP-006 from `docs/design/ui-inventory.md`.

### API Surface (indicative)

None beyond the CAP-4 client methods.

### Data owned

No new state; reads and writes the CAP-4 reading-list/`article`/`articleList` state.

### Events published

None.

### Events consumed

None.

### Implementation Notes

- `ArticlePreview.js`: add `mapStateToProps` for `currentUser`; render `SaveToggle` inside `.pull-xs-right` beside the heart. Keep the heart's `onClick` and classes unchanged.
- `ArticleMeta.js` / `Article/index.js`: add the toggle to the meta bar and in the `.article-actions` area below the body. Pass `article.inReadingList` and `currentUser`.
- Render `ListErrors` for a failed toggle; the reducer already holds the error state from CAP-4.
- Do not wrap the toggle in a `<Link>`; use a `<button>` so Enter/Space work and navigation does not occur.
- The reading-list preview (SCR-003) uses the same `ArticlePreview`, so it gets the toggle automatically; CAP-6 only supplies the view and data.
- Keep the existing `article-actions` empty div if the design requires it; place the toggle without disturbing the author-only Edit/Delete actions.

### Out of scope for this capability

- The reading-list route, view, count, pager and empty state (CAP-6).
- Frontend tests and CI (CAP-7).
- Fixing the profile page-size bug or the favourite 401-on-anonymous behaviour.
- Any backend change.

---

## CAP-6 — Reading list view, navigation and states

**Depends on:** CAP-4, CAP-5
**Owning service:** Conduit Web
**Satisfies:** FR-003, FR-005, FR-006, FR-008, FR-010; NFR-ACC-001
**Governed by:** ADR-003
**Domain:** `frontend-reading-list`

### Summary

Adds the `/reading-list` route, the signed-in header link in its specified position, and the reading-list view (SCR-003): total count, newest-saved-first list at page size 10, pager, loading, empty and error states, and in-place removal. It stops before the frontend test harness (CAP-7).

### Requirements (ADDED)

- **Requirement: A signed-in navigation entry**
  - The header SHALL show `ReadingListLink` between "New Post" and "Settings" for signed-in readers only.
  - Scenario: Signed-in header
    - **WHEN** a signed-in reader views any screen
    - **THEN** "Reading list" appears between New Post and Settings and links to `/reading-list`
  - Scenario: Signed-out header
    - **WHEN** a signed-out visitor views any screen
    - **THEN** no "Reading list" link appears

- **Requirement: The reading-list route**
  - `App.js` SHALL route `/reading-list` to the reading-list view.
  - Scenario: Navigate from the header
    - **WHEN** the reader activates the header link
    - **THEN** the reading-list view renders at `/reading-list`

- **Requirement: The list shows the reader's saves newest first**
  - The view SHALL load page 0 with limit 10 and render the returned articles in the API order.
  - Scenario: Newest saved first
    - **WHEN** the reader saved A then B
    - **THEN** B is rendered above A
  - Scenario: Paging
    - **WHEN** there are more than 10 saves
    - **THEN** the pager renders page numbers using page size 10 and loads the selected page

- **Requirement: The total count is shown**
  - The view SHALL show "N saved articles", with a singular form for 1, and hide the line when the list is empty.
  - Scenario: Count line
    - **WHEN** the reader has 12 saves
    - **THEN** the view shows "12 saved articles"
  - Scenario: Singular
    - **WHEN** the reader has exactly 1 save
    - **THEN** the view shows "1 saved article"
  - Scenario: Empty
    - **WHEN** the reader has 0 saves
    - **THEN** the count line is hidden and the empty message is shown

- **Requirement: The empty state uses the required copy**
  - Scenario: Empty list
    - **WHEN** the list loads with `articlesCount: 0`
    - **THEN** the view shows "Your reading list is empty."

- **Requirement: Loading and error states are covered**
  - Scenario: Loading
    - **WHEN** the list request is in flight
    - **THEN** the view shows a loading state, not the empty message
  - Scenario: Error
    - **WHEN** the list request fails
    - **THEN** the view shows the usual error message and does not show a false empty state

- **Requirement: Removing from the list updates it in place**
  - Scenario: Remove one
    - **WHEN** the reader removes an article in the list
    - **THEN** it disappears without a reload, the count decreases, and the toggle state is consistent
  - Scenario: Last item removed
    - **WHEN** the removal empties the current page
    - **THEN** the view shows the empty state (or loads the previous page if one exists)

- **Requirement: Signed-out direct access shows no saved data**
  - Scenario: Direct URL while signed out
    - **WHEN** a signed-out visitor opens `/reading-list`
    - **THEN** no saved articles are shown and the sign-in flow is presented

### Requirement Coverage

FR-003 ("Reader sees their list: saved articles newest saved first, same form as other article lists, paging and total count"), FR-005 (navigation entry for signed-in readers; none for visitors), FR-006 ("Empty list shows 'Your reading list is empty.'"), FR-008 (a deleted article disappears), FR-010 (failure), lines 77-84. UI inventory SCR-003 (line 10), CMP-002/CMP-003/CMP-004/CMP-006 (lines 16-20), navigation model (line 23). UI contract build rules (lines 31-34).

### Evidence

- The header shows the link only when signed in, in the specified order.
- With 12 saves, the view shows "12 saved articles", two pages, newest first.
- With 0 saves, the view shows exactly "Your reading list is empty." and hides the count.
- Removing an item updates the list and count without a reload; removing the last item shows the empty state.
- A failed load shows `ListErrors`, not the empty state.

### Demonstrates Reference Scenarios

RS-001 (two saves appear newest first), RS-002 (reader B sees none of A's saves), RS-003 (repeat save/remove), RS-004 (anonymous sees no nav entry), RS-007 (paging and total), RS-008 (deleted article gone), RS-009 (empty message), RS-010 (failed action). Cites SCR-003, CMP-002, CMP-003, CMP-004, CMP-006.

### NFRs

- NFR-ACC-001: keyboard-operable pager and controls, visible focus, announced state.
- NFR-PERF-001: the view requests page size 10, matching the measured target.

### Constraints

- Page size 10; reuse `ArticleList` and `ListPagination`; do not fix the profile page-size bug (DEC-008).
- No search on the reading list (UI inventory).
- Use tokens; no colour literals.
- Keep the existing list article shape and preview.

### Assumptions

- The CAP-4 reading-list reducer and CAP-5 preview toggle are available.
- The API returns `articlesCount` for the full visible list.
- The signed-out direct-URL behaviour (sign-in flow) is the chosen interpretation of FR-005 plus SEC-001.

### Contracts / Interfaces

- `Contract: docs/design/reading-list.md §API (consumes)` — the list endpoint, count and `inReadingList`.
- Uses SCR-003, CMP-002, CMP-003, CMP-004 and CMP-006 from `docs/design/ui-inventory.md`; reuses CMP-001 and CMP-005 from CAP-4/CAP-5 on the list previews.

### API Surface (indicative)

None beyond `Articles.readingList(page)` from CAP-4.

### Data owned

The reading-list reducer state: `articles`, `articlesCount`, `currentPage`, `loading`, `errors`.

### Events published

None.

### Events consumed

None.

### Implementation Notes

- Add `<Route path="/reading-list" component={ReadingList} />` to `App.js`; the path does not collide with `/@:username`.
- Add the `ReadingListLink` to `LoggedInView` in `Header.js` between New Post and Settings.
- Create `frontend/src/components/ReadingList.js`: on mount dispatch a page-load action with `agent.Articles.readingList(0)`; on unmount dispatch the unload action. Pass `pager={page => agent.Articles.readingList(page)}` and `articlesCount` to `ArticleList`/`ListPagination`.
- Render the count line above the list; use the exact copy "Your reading list is empty." for the empty state. `ArticleList` currently has its own empty text, so pass an override or render the reading-list empty state before delegating to `ArticleList`.
- On `READING_LIST_REMOVED`, remove the entry and decrement `articlesCount`; if the current page becomes empty and `currentPage > 0`, load the previous page; otherwise show the empty state.
- Signed-out direct access: guard the route or the view; redirect to `/login` rather than calling the API with no token. Do not render saved data.
- Keep the existing `ListPagination` page-size assumption (10) — it matches this view.

### Out of scope for this capability

- Frontend tests and CI (CAP-7).
- The save toggle component and preview integration (CAP-4, CAP-5).
- Search, filters, sorting controls, folders or multiple lists.
- Fixing the profile pager or the hardcoded `API_ROOT`.

---

## CAP-7 — Frontend test harness and CI

**Depends on:** CAP-4, CAP-5, CAP-6
**Owning service:** Conduit Web
**Satisfies:** FR-004, FR-006, FR-010; NFR-TEST-001, NFR-ACC-001
**Governed by:** ADR-004
**Domain:** `frontend-test-harness`

### Summary

Establishes a working frontend test setup on the existing `react-scripts` 1.1.1 toolchain, adds component and reducer tests for the new UI, records the accessibility check, and adds a minimal frontend CI workflow. It does not upgrade the toolchain; if the bundled Jest cannot run, it records the limit and escalates before any upgrade.

### Requirements (ADDED)

- **Requirement: A working test setup on the existing toolchain**
  - Scenario: Existing test command runs
    - **WHEN** `npm test` runs in `frontend`
    - **THEN** at least one test executes and the command exits successfully
  - Scenario: Toolchain limit is recorded
    - **WHEN** the bundled Jest cannot run the chosen component-test approach
    - **THEN** the limitation is documented and escalated before any `react-scripts` upgrade

- **Requirement: The save toggle is tested**
  - Scenario: Signed-in states
    - **WHEN** `SaveToggle` renders with `inReadingList` false and true
    - **THEN** it shows "Save"/"Saved", sets `aria-pressed` correctly, and dispatches the matching action on click
  - Scenario: Pending and error
    - **WHEN** the request is pending, then fails
    - **THEN** the button is disabled while pending and, on error, the state is unchanged and the error is shown

- **Requirement: The reading-list view is tested**
  - Scenario: Empty state
    - **WHEN** the view renders with `articlesCount: 0`
    - **THEN** it shows "Your reading list is empty." and hides the count
  - Scenario: Populated and paged
    - **WHEN** the view renders with more than 10 articles
    - **THEN** it renders the first 10 in order and the pager
  - Scenario: Removal
    - **WHEN** a remove action succeeds
    - **THEN** the item leaves the list and the count decreases

- **Requirement: Reducer error guards are tested**
  - Scenario: Error action
    - **WHEN** `READING_LIST_ADDED` or `READING_LIST_REMOVED` arrives with `action.error`
    - **THEN** `articleList`, `article` and `readingList` keep their previous values

- **Requirement: Accessibility is checked**
  - Scenario: Automated and manual check
    - **WHEN** the new components are rendered
    - **THEN** an automated accessibility check reports no serious violation (if the tooling can run) and a manual keyboard/screen-reader check is recorded

- **Requirement: Frontend CI runs the tests and build**
  - Scenario: Pull request check
    - **WHEN** a pull request changes the frontend
    - **THEN** a CI workflow runs `npm test` and `npm run build` and fails on any failure

### Requirement Coverage

NFR-TEST-001 ("Every FR covered by an automated test; main reader journey covered end to end; tests run before release"), NFR-ACC-001 ("Controls keyboard operable and announce state"), lines 159-160. ADR-004's frontend-test and pre-release-gate decision. TDD Testing Strategy (lines 105-111).

### Evidence

- `npm test` output showing the new component and reducer tests.
- A CI run on a frontend pull request.
- A recorded keyboard/screen-reader check for the toggle, pager and live region.

### Demonstrates Reference Scenarios

RS-004 (signed-out render), RS-005 (saved state), RS-009 (empty message), RS-010 (failure leaves state unchanged). Tests cover CMP-001, CMP-002, CMP-003, CMP-004, CMP-005 and CMP-006 as they appear on SCR-001, SCR-002 and SCR-003.

### NFRs

- NFR-TEST-001: automated coverage and a pre-release run.
- NFR-ACC-001: automated plus manual accessibility evidence.

### Constraints

- Do not upgrade `react-scripts` or React in this change (RISK-005).
- Use the tooling that ships with the app where possible; any added test dependency must be compatible with React 16.3 and Jest 20.
- CI is a minimal single workflow; do not restructure the app.
- Tests assert observable behaviour, not implementation details.

### Assumptions

- The bundled Jest can run at least a basic test; if not, the limitation is recorded (RISK-005).
- GitHub Actions is available.
- axe-core or an equivalent can run on the chosen test renderer; if not, the manual check stands and the limitation is recorded.

### Contracts / Interfaces

- Consumes the components from CAP-4, CAP-5 and CAP-6.
- `Contract: docs/design/reading-list.md §API (consumes)`.

### API Surface (indicative)

None (tests mock the agent/HTTP layer).

### Data owned

Test fixtures and mocks in the frontend repository.

### Events published

None.

### Events consumed

None.

### Implementation Notes

- First run the existing `npm test` to see what `react-scripts` 1.1.1 provides. Prefer `react-dom/test-utils` + `react-test-renderer` if React Testing Library cannot install cleanly; record the choice.
- Add tests next to components or under `src/__tests__/`; cover `SaveToggle`, `ArticlePreview` integration, the article page placements, `ReadingList`, and the three reducers.
- For the error path, dispatch the same action with `error: true` and assert the state is unchanged.
- Add an accessibility assertion if axe-core is compatible; otherwise record the manual result in the capability's notes.
- Add `.github/workflows/ci.yml` in the frontend repository: checkout, Node setup, `npm ci`, `npm test -- --watchAll=false`, `npm run build`.
- Do not add Cypress/Playwright; the e2e journey is backend/API-level in CAP-3.

### Out of scope for this capability

- Backend tests, e2e and backend CI (CAP-3).
- Performance and independent acceptance tests (CAP-9).
- Toolchain upgrades or a new test framework.
- Fixing existing untested behaviour outside the reading-list feature.

---

## CAP-8 — Manual release runbook, migration drill and pre-release gate

**Depends on:** CAP-1, CAP-2, CAP-3, CAP-7
**Owning service:** Release Engineering
**Satisfies:** FR-008; NFR-DEPLOY-001, NFR-TEST-001
**Governed by:** ADR-002, ADR-004
**Domain:** `devops-release-gate`

### Summary

Documents and scripts the manual release: migration first, then backend, then frontend; verification; rollback; the clean/populated migration drill; and the pre-release gate that runs the backend, e2e and frontend tests. It stops at runbooks and scripts; no application code.

### Requirements (ADDED)

- **Requirement: A deployment runbook for this change**
  - The runbook SHALL state the order: apply the database migration, deploy the backend, deploy the frontend.
  - Scenario: Runbook order
    - **WHEN** an operator follows the runbook
    - **THEN** `npx prisma migrate deploy` runs before the new backend starts, and the backend is live before the new frontend
  - Scenario: Configuration
    - **WHEN** the operator prepares the environment
    - **THEN** the runbook names `DATABASE_URL`, `JWT_SECRET` and the frontend's `API_ROOT` confirmation, without inventing values

- **Requirement: Post-deploy verification**
  - Scenario: Endpoint check
    - **WHEN** the new backend is running
    - **THEN** `GET /api/articles/reading-list` returns 401 without a token and 200 with one
  - Scenario: UI check
    - **WHEN** a signed-in reader saves and removes an article
    - **THEN** the state changes without an error

- **Requirement: Rollback is documented and safe**
  - Scenario: Application rollback
    - **WHEN** the release must be rolled back
    - **THEN** the previous backend and frontend versions are deployed, the additive table may stay, and existing data is not lost
  - Scenario: Schema rollback
    - **WHEN** the operator chooses to drop the new table
    - **THEN** the paired `down.sql` removes only reading-list data

- **Requirement: The migration drill is scripted**
  - Scenario: Clean and populated databases
    - **WHEN** the drill script runs
    - **THEN** it applies the migration, runs `down.sql`, applies it again, and asserts the existing tables are unchanged on both a clean and a populated database

- **Requirement: The pre-release gate runs all member tests**
  - Scenario: Gate
    - **WHEN** a release candidate is prepared
    - **THEN** the gate runs the backend unit tests, the backend e2e, and the frontend tests, records the result, and the release is not cut unless it passes

- **Requirement: The clean test database requirement is documented**
  - Scenario: Environment prerequisite
    - **WHEN** the operator prepares the gate
    - **THEN** the runbook states that a clean PostgreSQL database is needed to prove NFR-DEPLOY-001 (DEP-003)

### Requirement Coverage

Delivery, Release and Deployment Requirements (lines 203-210), Migration and Rollout Requirements (lines 208-210), NFR-DEPLOY-001 (line 158), NFR-TEST-001 (line 159), DEC-005 and DEC-006. TDD `## Deployment (manual)` lines 116-125. ADR-002 and ADR-004.

### Evidence

- The runbook executed end to end on a test database and a running backend/frontend.
- The drill script output showing forward/down/forward on clean and populated databases with unchanged existing tables.
- The gate output showing backend, e2e and frontend tests passing.

### Demonstrates Reference Scenarios

RS-012 (data change on a clean database, rollback, tests pass before release).

### NFRs

- NFR-DEPLOY-001: clean-database apply, rollback without data loss.
- NFR-TEST-001: tests run before release.

### Constraints

- Manual deployment; do not invent a host, environment or credential.
- The migration is additive and runs before the backend; the frontend follows the backend.
- Scripts are idempotent and safe to re-run; no secrets in the repository.
- Do not edit application code.

### Assumptions

- The operator has database access and the member repositories checked out.
- `npx prisma migrate deploy` is the deployment mechanism (existing practice).
- A clean PostgreSQL database is available for the drill (DEP-003).
- CI workflows live in the member repositories (CAP-3, CAP-7); this capability documents the gate and provides the cross-member script.

### Contracts / Interfaces

- Consumes the migration and `down.sql` from CAP-1.
- Consumes the endpoints from CAP-2 for verification.
- Consumes the test commands from CAP-3 and CAP-7.
- `Contract: docs/design/reading-list.md §API (consumes)`.

### API Surface (indicative)

None.

### Data owned

Runbooks and scripts only.

### Events published

None.

### Events consumed

None.

### Implementation Notes

- Write `devops/release/reading-list.md` with the order, commands, environment variables, verification, rollback and the clean-database prerequisite.
- Write `devops/scripts/migration-drill.sh` (or `.ps1` for the local platform) that takes `DATABASE_URL`, runs `npx prisma migrate deploy`, applies `backend/src/prisma/migrations/<timestamp>_reading_list_entry/down.sql`, re-applies, and compares row counts for existing tables.
- Write `devops/scripts/pre-release.sh` that runs `(cd backend && npm test && npx nx e2e e2e)` and `(cd frontend && npm test -- --watchAll=false && npm run build)`, failing on the first error.
- Keep the runbook explicit that the schema may stay on rollback; the down script is optional and removes only reading-list data.
- Record the exact `GET /api/articles/reading-list` 401/200 check and the UI save/remove check.
- Do not add a CI workflow here; CAP-3 and CAP-7 own the member workflows.

### Out of scope for this capability

- Provisioning environments or inventing a production host.
- Application code changes.
- Member CI workflow files (CAP-3, CAP-7).
- Performance measurement and the independent acceptance suite (CAP-9).

---

## CAP-9 — Independent acceptance and performance suite

**Depends on:** CAP-1, CAP-2
**Owning service:** Quality Engineering
**Satisfies:** FR-001, FR-002, FR-003, FR-004, FR-005, FR-007, FR-008, FR-009, FR-010; SEC-001, SEC-002, SEC-003; NFR-PERF-001, NFR-PERF-002, NFR-PRIV-001, NFR-DATA-001, NFR-COMPAT-001, NFR-TEST-001
**Governed by:** none
**Domain:** `qa-reading-list-acceptance`

### Summary

Builds a black-box acceptance and performance suite in the `qa` member: seeded two-reader data, tests mapped to RS-001…RS-012 and the security/privacy NFRs, paging at more than 10 saves, and a 1,000-save latency benchmark. It reports measured values and exact failures; it does not change application code.

### Requirements (ADDED)

- **Requirement: Acceptance tests cover every reference scenario**
  - Scenario: Save and list (RS-001)
    - **WHEN** reader A saves two articles
    - **THEN** both appear in A's list with the later save first
  - Scenario: Privacy (RS-002)
    - **WHEN** reader B is signed in on the same site
    - **THEN** B sees none of A's saved articles
  - Scenario: Repeatable (RS-003)
    - **WHEN** A saves the same article twice and removes an article not saved
    - **THEN** one entry remains and the removal succeeds
  - Scenario: Anonymous (RS-004)
    - **WHEN** an anonymous visitor calls the reading-list endpoints
    - **THEN** each returns 401
  - Scenario: Shown everywhere (RS-005)
    - **WHEN** A views a saved article through get, list and feed
    - **THEN** `inReadingList` is `true` in each
  - Scenario: No favourites effect (RS-006)
    - **WHEN** A saves an article
    - **THEN** `favoritesCount`, `favorited` and the profile are unchanged
  - Scenario: Paging (RS-007)
    - **WHEN** A has more than 10 saves
    - **THEN** the list pages correctly and `articlesCount` is right
  - Scenario: Delete (RS-008)
    - **WHEN** a saved article is deleted
    - **THEN** it is removed from A's list with no error
  - Scenario: Empty (RS-009)
    - **WHEN** A has no saves
    - **THEN** the list is empty with `articlesCount: 0`
  - Scenario: Failure (RS-010)
    - **WHEN** an add fails
    - **THEN** the response is an error and the article is not marked saved
  - Scenario: Performance (RS-011)
    - **WHEN** A has 1,000 saves
    - **THEN** the list-of-10 latency is measured against NFR-PERF-001
  - Scenario: Release (RS-012)
    - **WHEN** the release candidate is checked
    - **THEN** the migration drill and the automated tests pass

- **Requirement: Security and privacy checks**
  - Scenario: Cross-reader access
    - **WHEN** B calls add, remove or list with A's identifiers or no identifiers
    - **THEN** B can never read or change A's list; the token decides the reader
  - Scenario: Unauthenticated access
    - **WHEN** any reading-list endpoint is called without a token
    - **THEN** it returns 401

- **Requirement: Data and compatibility checks**
  - Scenario: Duplicate and orphan
    - **WHEN** duplicate saves or saves for a missing/invisible article are attempted
    - **THEN** at most one row exists and a missing/invisible article gives 404
  - Scenario: Compatibility
    - **WHEN** existing article responses are compared with `inReadingList` stripped
    - **THEN** every other field is unchanged

- **Requirement: Performance is measured, not guessed**
  - Scenario: NFR-PERF-001
    - **WHEN** one reader has 1,000 saves
    - **THEN** p95 for add, remove and list-of-10 is measured and compared with < 300 ms
  - Scenario: NFR-PERF-002
    - **WHEN** a reader with zero saves calls `GET /articles` and `/articles/feed`
    - **THEN** the before/after delta is reported; no pass/fail verdict is given for the unapproved ≤10% tolerance

- **Requirement: Test data is reproducible**
  - Scenario: Seed
    - **WHEN** the suite starts against a clean database
    - **THEN** it creates two readers, more than 10 saved articles for paging, and a 1,000-save reader for performance

- **Requirement: Runs against a safe target**
  - Scenario: Target
    - **WHEN** the suite runs
    - **THEN** it uses `BASE_URL` and a clean seeded PostgreSQL and refuses a production target

### Requirement Coverage

Testing and Acceptance Strategy (lines 196-201): the twelve FRD §6 criteria are the complete test, with unit/API tests, one e2e journey, a performance test and a migration forward/back test, using two readers, more than 10 saves and 1,000 saves. Reference Scenarios RS-001…RS-012 (lines 89-102) and the NFR table (lines 150-161). DEC-004 (local seeded DB, single client plus 5-client sanity).

### Evidence

- An acceptance report with one result per RS/FR/NFR check, naming the request and response on failure.
- A performance report with p95 values and the measured dataset size.
- A seeded fixture log showing the two readers and the save counts.

### Demonstrates Reference Scenarios

RS-001, RS-002, RS-003, RS-004, RS-005, RS-006, RS-007, RS-008, RS-009, RS-010, RS-011, RS-012. No SCR identifiers: this suite is API-level black-box, not a screen implementation.

### NFRs

- NFR-PERF-001: p95 < 300 ms at 1,000 saves.
- NFR-PERF-002: report the delta; the tolerance is unapproved.
- NFR-SEC-001 / SEC-001/002: zero cross-reader success, 401 without a token.
- NFR-PRIV-001: zero favourites/profile change.
- NFR-DATA-001: zero duplicate or orphan rows.
- NFR-COMPAT-001: no existing field changed.
- NFR-TEST-001: acceptance evidence for every FR.

### Constraints

- Black-box only: do not import backend or frontend source.
- Use `BASE_URL` and a clean seeded PostgreSQL; never production.
- Do not invent a pass/fail verdict for the unapproved ≤10% tolerance.
- Keep the suite independent of internal file layout.
- The performance environment is local (DEC-004); report that limitation.

### Assumptions

- A running backend and a clean seeded database are available.
- Readers and articles can be created through the public API for seeding.
- 1,000 saves can be created through the API within the test run.
- The pre-change NFR-PERF-002 baseline is captured before the change is merged; if not, only the post-change value and the method are reported.

### Contracts / Interfaces

- `Contract: docs/design/reading-list.md §API (consumes)` — the three endpoints and `inReadingList`.
- Consumes the seeded data it creates; no application source.

### API Surface (indicative)

None (tests call the CAP-2 endpoints).

### Data owned

Fixtures and test data only; no production data.

### Events published

None.

### Events consumed

None.

### Implementation Notes

- Add `qa/package.json` with a test runner compatible with the environment (Jest + axios is sufficient for black-box HTTP); add `qa/README.md` with `BASE_URL` and database prerequisites.
- Put acceptance tests in `qa/acceptance/`, named per RS/FR; put the performance harness in `qa/performance/`; put the seeding in `qa/fixtures/`.
- Seed two readers and articles through the API; save more than 10 articles for paging and 1,000 for performance. Use a fresh database or a unique prefix per run.
- Measure p95 over a warmed run; record the client count (single plus the 5-client sanity run) and the dataset size.
- For RS-012, run the migration forward/down/forward using the migration folder and `down.sql` from CAP-1 (the same procedure CAP-8 documents) and include the result in the report; do not duplicate the deployment runbook.
- Report exact request, status and body on failure so a defect can be routed to CAP-1/CAP-2/CAP-4…CAP-6.
- Do not fix defects here; route them back to the owning capability.

### Out of scope for this capability

- Backend unit/integration tests and e2e (CAP-3).
- Frontend component tests (CAP-7).
- Deployment and rollback runbook (CAP-8).
- Application code changes or defect fixes.
- Browser-driven UI automation; the UI is verified by the frontend tests and the manual UI check.

---

## Cross-Cutting Concerns

- **Authentication**: every reading-list endpoint uses `auth.required`; the reader is `req.auth.user.id`. Missing or invalid tokens return 401 through the existing error handler. No user id is accepted from input.
- **Visibility**: the existing demo-author-or-self rule (`article.service.ts:13-25`) is reused for add, remove and list. A missing or invisible article gives 404 through `HttpException`.
- **Additive compatibility**: existing article fields are unchanged; `inReadingList` is the only addition. Favourite and unfavourite keep their extra fields. Response snapshots strip the new field to prove the old shape.
- **Error handling and logging**: expected errors use `HttpException`; unexpected add/remove failures write one JSON line with reader and slug before rethrowing. The logger is a small local module, not a library.
- **Design system and accessibility**: new styles use `var(--token)` from `frontend/src/design-system/conduit-tokens.css`; no colour literals. Controls are real buttons, keyboard operable, `aria-pressed` where applicable, with a polite live region and visible focus. WCAG 2.1 AA is the proposed target (DEC-003), not an approved pass/fail criterion.
- **Test data**: two readers, more than 10 saves for paging, 1,000 saves for performance. Backend unit tests use the deep Prisma mock; DB constraints/cascades/concurrency and the migration drill use a real PostgreSQL; frontend tests mock the HTTP layer; QA seeds through the API.
- **Manual deployment**: one additive migration, database before backend before frontend; the paired `down.sql` is optional on rollback; existing data is never dropped. CI is per member, and the cross-member gate is a documented script.
- **Out-of-scope fixes**: the profile page-size bug, JWT fallback secret, hardcoded `API_ROOT`, `favoritedBy` over-fetch and favourite missing-slug 500 are noted, not fixed.

## Dependency Order (Suggested Implementation Sequence)

Wave 1 (no prerequisites): CAP-1
Wave 2 (depends on Wave 1): CAP-2
Wave 3 (depends on Wave 2): CAP-3, CAP-4, CAP-9
Wave 4 (depends on Wave 3): CAP-5
Wave 5 (depends on Wave 4): CAP-6
Wave 6 (depends on Wave 5): CAP-7
Wave 7 (depends on Wave 6): CAP-8

## Summary Table

| ID | Capability | Depends on | Member | Service | FRs |
| --- | --- | --- | --- | --- | --- |
| CAP-1 | Reading-list persistence model and additive migration | — | backend | Conduit API | FR-001, FR-003, FR-008, FR-009 |
| CAP-2 | Reading-list API and `inReadingList` on every article response | CAP-1 | backend | Conduit API | FR-001, FR-002, FR-003, FR-004, FR-005, FR-007, FR-009, FR-010 |
| CAP-3 | Backend verification harness: DB-backed tests, e2e and CI | CAP-1, CAP-2 | backend | Conduit API | FR-008, FR-009 |
| CAP-4 | Frontend reading-list foundation: tokens, toggle, nav link, agent and Redux | CAP-2 | frontend | Conduit Web | FR-001, FR-002, FR-004, FR-005, FR-010 |
| CAP-5 | Save toggle on article lists and the article page | CAP-4 | frontend | Conduit Web | FR-004, FR-005, FR-010 |
| CAP-6 | Reading list view, navigation and states | CAP-4, CAP-5 | frontend | Conduit Web | FR-003, FR-005, FR-006, FR-008, FR-010 |
| CAP-7 | Frontend test harness and CI | CAP-4, CAP-5, CAP-6 | frontend | Conduit Web | FR-004, FR-006, FR-010 |
| CAP-8 | Manual release runbook, migration drill and pre-release gate | CAP-1, CAP-2, CAP-3, CAP-7 | devops | Release Engineering | FR-008 |
| CAP-9 | Independent acceptance and performance suite | CAP-1, CAP-2 | qa | Quality Engineering | FR-001, FR-002, FR-003, FR-004, FR-005, FR-007, FR-008, FR-009, FR-010 |
