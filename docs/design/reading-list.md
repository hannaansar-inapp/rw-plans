# Reading List — Technical Design

## Overview
Add a private "reading list" to Conduit. A signed-in reader saves and removes articles, views their list (newest saved first, paged, with total), and sees saved state wherever an article is shown. Storage is a new explicit Prisma model with a saved-at timestamp. Existing API responses only gain one field, `inReadingList`. Favourites are untouched. Requirement: `docs/requirement/reading-list.md`.

## Background / Context
No prior baseline in the governance sense: there are no ADRs, TDDs, C4 or openspec specs (architecture-analyst). The requirement's Current State and the findings below are the de facto baseline. ADR numbering starts at 001. Mandatory ADR triggers apply to the new persistence structure (ADR-001) and the migration approach (ADR-002). No new service boundary, integration, auth/identity boundary or deployment topology is introduced, so no STRIDE threat model is needed. Authorization still follows SEC-001/002 (see Proposed Design).

### Codebase Discovery Findings
Paths are relative to `backend/src/app/routes/article/` unless stated. Evidence comes from `codebase-discovery`.
- **Routes and auth:** `POST/DELETE /articles/:slug/favorite` use `auth.required` (`article.controller.ts:210-241`). Lists use `auth.optional` (`GET /articles`) and `auth.required` (`GET /articles/feed`). `auth.ts:4-19` is express-jwt (`Token` or `Bearer`); the user id is `req.auth?.user?.id`.
- **Favourite storage:** implicit many-to-many `_UserFavorites` (A=Article, B=User), with unique (A,B) and ON DELETE CASCADE on both FKs (`backend/src/prisma/schema.prisma:22,51`; `migrations/20210924225358_initial/migration.sql:57,78,81,105,108`). It has no timestamp.
- **Serialisation:** `article.mapper.ts:3-14` computes `favorited`/`favoritesCount` from `favoritedBy` rows. Get, list, feed, create and update all `include: favoritedBy: true` plus `_count` (`article.service.ts:98-103,147-152,229-234,260-265,373-378`). `favoriteArticle`/`unfavoriteArticle` (`article.service.ts:562-652`) bypass the mapper, building the response inline, and leak `id`, `authorId` and `favoritedBy`. They also do no existence check, so a missing slug gives a 500.
- **Visibility:** `getArticles` shows only authors with `demo=true` or the caller (`article.service.ts:13-25,35-42`). Favourite does not check this.
- **Lists:** order `createdAt desc`, `offset` 0 and `limit` 10 by default, separate count query, response `{articles, articlesCount}` (`article.service.ts:8-160`). `GET /articles/feed` exists, so a fixed path ahead of `/:slug` has precedent.
- **Errors:** the handler in `main.ts:26-47` maps `UnauthorizedError` to 401, an error with `errorCode` to that status with `res.status(errorCode).json(err.message)`, and anything else to 500. The only logging is `console.info` at `main.ts:56`.
- **User deletion:** no endpoint and no `user.delete` in src. Existing FKs cascade at DB level.
- **Seed:** `seed.ts` creates 12 demo users with articles and comments, and no favourites.
- **Frontend:** the only favourite UI is the heart in `frontend/src/components/ArticlePreview.js:10-55`. Its action goes through `promiseMiddleware` (`middleware.js:10-47`) into `reducers/articleList.js:17-31`. That reducer has no `action.error` guard. `reducers/article.js:10-31` ignores favourite actions. The article page has no favourite control (`ArticleActions.js` shows only Edit/Delete for the author). Header links are at `Header.js:33-70`, routes at `App.js:58-68`, and home tabs in `MainView.js`. `ListPagination.js:12-27` assumes page size 10, while `agent.js:50,58` uses 5 for profile lists. `API_ROOT` is hardcoded to `https://conduit.productionready.io/api` (`agent.js:6`).
- **Tests/CI:** backend Jest with deep-mocked Prisma (`tests/prisma-mock.ts`). The only e2e test is stale (`e2e/src/server/server.spec.ts:3-9`). There are no frontend tests and no CI configuration.

## Goals
- FR-001…FR-010, BR-001…BR-006, SEC-001…SEC-003 and RS-001…RS-012 from the requirement.
- A strictly additive API: new endpoints, plus one new response field.
- Constraints enforced by the database, not only by code.

## Non-Goals
- Sharing, multiple lists, tags, notifications, "mark as read", any change to favourites.
- Fixing the profile page-size bug (`agent.js:50,58`), the JWT fallback secret (SEC-005), the hardcoded `API_ROOT`, or the existing `favoritedBy: true` over-fetch. These are noted only.
- Adding a user-deletion feature.

## Proposed Design
### Data (ADR-001, ADR-002)
New Prisma model `ReadingListEntry` with fields `userId`, `articleId` and `savedAt` (default now). It has a composite primary key `(userId, articleId)`, FKs to User and Article with ON DELETE CASCADE, and an index on `(userId, savedAt DESC)`. One additive migration creates the table. Relation fields are added to `User` and `Article`.

### API (ADR-003), all `auth.required`
| Endpoint | Behaviour |
| --- | --- |
| `POST /api/articles/:slug/reading-list` | Upsert (`createMany skipDuplicates` or upsert on the composite key), so repeat adds succeed with no change. Returns `{article}` with `inReadingList: true`. |
| `DELETE /api/articles/:slug/reading-list` | `deleteMany` for (user, article), so it succeeds if not saved. Returns `{article}` with `inReadingList: false`. |
| `GET /api/articles/reading-list?offset&limit` | Returns `{articles, articlesCount}`, ordered `savedAt desc, articleId` as tie-break. Defaults to offset 0 and limit 10, same article shape as the other lists. |

- The GET route is registered before `/:slug`, like `/feed`.
- The user always comes from `req.auth.user.id`. There is no user identifier in any path or body (SEC-002).
- **Visibility (BR-005):** add and the list use the existing visibility rule (demo author or the reader). Add on a missing or invisible slug returns 404 via `HttpException`, not the 500 favourite produces. Remove on a missing or invisible slug returns 404 too. Remove on a visible article not on the list returns 200.
- **Idempotency under concurrency:** the composite PK plus skip-duplicates means concurrent adds cannot create duplicates or raise a unique-violation 500.
- **Field:** `inReadingList: boolean` is added to the article object everywhere. A new mapper parameter takes the reader's saved ids. Where an article is loaded with Prisma `include`, add `readingListEntries: { where: { userId }, select: { articleId: true } }` for authenticated callers only. It is one filtered relation in the same query. Anonymous callers get `false` and run no extra query. Favourite and unfavourite are moved onto the mapper, and the same `include` is added there (RISK-002). Their existing extra fields (`id`, `authorId`, `favoritedBy`) stay for compatibility.
- **List query** uses `prisma.readingListEntry.findMany` with the article visibility filter, the same article `include` as other lists, plus a `count`.
- **Logging (ADR-004):** add and remove failures are logged by a small `logger.error` wrapper.

### Frontend
- `agent.js`: `Articles.addToReadingList(slug)`, `removeFromReadingList(slug)` and `readingList(page)` with limit 10.
- Redux: new actions `READING_LIST_ADDED` and `READING_LIST_REMOVED`, handled in `articleList.js` and `article.js`, both guarding `action.error` (FR-010: on error show the usual error and leave state unchanged). The reading-list view reducer removes an entry on `READING_LIST_REMOVED`.
- `ArticlePreview.js`: a save toggle beside the heart, rendered only if signed in (FR-005). The article page (`ArticleMeta`/`Article/index.js`) gets the same toggle, which is new UI. Both use a real `<button>` with `aria-pressed` and a live-region announcement "Saved" / "Save for later" (NFR-ACC-001).
- `Header.js`: a "Reading list" link for signed-in users. `App.js` gets a `/reading-list` route to a new view that reuses `ArticleList` with a page-size-10 pager and the empty message "Your reading list is empty." (FR-006, DEC-008).
- The visual design belongs to the UI design stage; this design fixes only behaviour and accessibility.

### Decisions on the requirement's open items
| ID | Decision |
| --- | --- |
| DEC-001 | Explicit model with `savedAt` (ADR-001) |
| DEC-002 | Cascade on user delete, via FK (ADR-001) |
| DEC-003 | Target WCAG 2.1 AA for the new controls. This is proposed, not approved; see Open Questions |
| DEC-004 | Perf test on local PostgreSQL with seeded data, single client, plus a 5 client sanity run |
| DEC-005 | Additive-only migration with a paired down script (ADR-002) |
| DEC-006 | Add a `test` script gate, fix the stale e2e, and add a minimal CI workflow (ADR-004) |
| DEC-007 | Console-based structured logger wrapper (ADR-004) |
| DEC-008 | Reading list uses page size 10 and its own pager wiring; the profile bug stays |

## Alternatives Considered
- **Extend the implicit `_UserFavorites` pattern with an implicit many-to-many:** no timestamp, so it cannot order by save time (ADR-001).
- **A boolean or flag on the favourites relation:** it would mix a private list with a public favourite and risk BR-004.
- **A `GET /user/reading-list` path:** it works, but `/articles/reading-list` follows the `/feed` precedent and the shared list code.
- **A separate "saved ids" endpoint for the frontend:** an extra round trip and a possible stale state. The in-response field is simpler.

## Data Model / API Changes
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
The exact column types must follow the existing id types in `schema.prisma`; the developer confirms them. Existing article responses gain `inReadingList` (boolean). Nothing is renamed or removed (NFR-COMPAT-001). Three endpoints are added, as above. Error responses: 401 (no or invalid token, existing handler), 404 (article missing or not visible), 500 (unexpected, logged).

## Non-Functional Requirements
| Category | Target | Measured how | Source |
| --- | --- | --- | --- |
| Latency (NFR-PERF-001) | p95 < 300 ms for add, remove and list-of-10 at 1,000 saved articles for one reader | Automated perf test on local PostgreSQL with seeded data, single client plus a 5 client sanity run (DEC-004) | stated (target); clarified (environment) |
| No regression (NFR-PERF-002) | `GET /articles` and `/articles/feed` for a reader with zero saves: p95 not higher than baseline +10%. For anonymous callers, no extra query | Before/after run on identical seed data | stated (intent); 10% is recommended and **not approved**, see Open Questions |
| Security (NFR-SEC-001, SEC-001/002) | 0 successful cross-reader accesses. 401 on every reading-list endpoint without a token | Automated tests with reader A and B | stated |
| Privacy (NFR-PRIV-001) | 0 change in `favoritesCount`, `favorited` or profile after any save or remove | Automated test | stated |
| Data integrity (NFR-DATA-001) | 0 duplicate or orphan entries storable, including under concurrent adds | Test against a real PostgreSQL, not the mock | stated |
| Compatibility (NFR-COMPAT-001) | 0 existing response fields renamed or removed | Snapshot/regression test of existing responses with `inReadingList` stripped | stated |
| Deploy (NFR-DEPLOY-001) | Migration runs on a clean database, and runs forward, down, forward on a clean and a populated database, with existing data intact | Scripted migration test (ADR-002) | stated |
| Test (NFR-TEST-001) | 100% of FR-001…010 covered by an automated test. 1 end-to-end reader journey. Tests pass before release | Test run in CI or the documented release gate (ADR-004) | stated |
| Accessibility (NFR-ACC-001) | Controls keyboard operable. State announced. WCAG 2.1 AA for the new controls | axe-core plus a manual keyboard and screen reader check | stated (behaviour); AA inferred, see DEC-003 |
| Observability (NFR-OBS-001) | 100% of failed add and remove calls log one entry with user id and article slug | Test that a forced failure produces a log entry | stated |
| Availability, scale beyond 1,000 saves, i18n, browsers | Follow the existing app. No new target | n/a | Open, see Open Questions |

## Testing Strategy
- **Backend unit/API (Jest):** every FR with service tests (existing mock pattern, `article.service.test.ts:24-141`), plus controller auth tests for 401 and a reader A vs reader B test (RS-002).
- **DB-backed tests:** a small integration suite against a real PostgreSQL covering the PK and FK constraints, concurrent adds, the cascade on article delete (FR-008) and on user delete, and the migration forward/down/forward. The deep mock cannot prove these.
- **Regression:** existing response snapshots plus `inReadingList`. This includes favourite and unfavourite, which now use the mapper.
- **Perf:** seed one reader with 1,000 saves. Run NFR-PERF-001, and take the NFR-PERF-002 baseline *before* the change is merged.
- **Frontend:** introduce Jest and React Testing Library tests for the toggle, the list view, the empty state and the error path. Existing tooling is `react-scripts` 1.1.1, which bundles Jest, so first confirm what runs without a toolchain upgrade (RISK-005).
- **E2E:** fix the stale test in `e2e/` and add one journey: sign in, save two articles, open the reading list, check order, remove one, check the empty state.

## Rollout Plan
One release, as one change. See the manual deployment section below. Backward compatible: older clients ignore the new field, and the new endpoints are unused until the new frontend ships. The feature starts empty, so no backfill.

## Deployment (manual)
**How this is deployed today:** not documented in the repository. `devops/README.md` is a heading only, and there is no `docs/deploy*` and no CI/CD workflow. The one documented practice is that `npx prisma migrate deploy` runs at backend start (`backend/README.md:33-46,73`).

**What this change asks of whoever deploys it:**
1. **Migration:** one new additive migration, `create reading_list_entry` (name per Prisma), applied by `prisma migrate deploy`. It must run before the new backend starts serving. It needs no data backfill and no downtime. Old backend code keeps working against the new table, so the database goes first.
2. **Order:** database migration, then backend, then frontend. The new frontend calls endpoints that exist only in the new backend.
3. **Configuration and secrets:** no new names. `DATABASE_URL` and `JWT_SECRET` are unchanged. Note that `JWT_SECRET` falls back to `'superSecret'` if unset (SEC-005); the deployer should confirm it is set.
4. **Frontend:** `API_ROOT` is hardcoded to `https://conduit.productionready.io/api` (`agent.js:6`), so the deployer must confirm which API the built frontend calls.
5. **Rollback:** deploy the previous app versions, and optionally run the paired down script `drop table reading_list_entry` (ADR-002). The script removes only reading-list data. Old versions ignore the table, so leaving it in place is also safe.
6. **Verify:** `GET /api/articles/reading-list` returns 401 without a token and 200 with one. Save and remove one article in the UI.

## Risks & Mitigations
| Risk | Mitigation |
| --- | --- |
| Added include slows lists (RISK-001) | A relation filtered by `userId`, only for authenticated callers, backed by the PK index. The NFR-PERF-002 baseline is taken before the change |
| Field missing in favourite/unfavourite (RISK-002) | Both move onto the mapper. A regression test lists every place an article is returned |
| No CI (RISK-003) | ADR-004 |
| No down migration (RISK-004) | ADR-002 |
| Old frontend toolchain, no tests (RISK-005) | Test setup is scoped in the first frontend task. If the bundled Jest cannot run, record the limit and escalate before upgrading |
| Reducer crashes on an error payload | New actions guard `action.error` (RISK-006). Controls are hidden when signed out |
| Route `/articles/reading-list` captured by `/:slug` | Register it first. Cover it with a test |

## Open Questions
- **DEC-003:** the WCAG level is a proposal (AA) and needs UX/Product Owner approval. It blocks the accessibility pass or fail verdict.
- **NFR-PERF-002:** the ≤10% tolerance is recommended and not approved. Until it is, QA reports the delta with no verdict.
- **NFR-PERF-001:** concurrency and a production-like environment are undefined. The 5 client sanity run is a proposal. A shared test environment is not defined (DEC-004).
- Availability, scale beyond 1,000 saves per reader, browsers and i18n: no stated target. Nothing is measurable here.
- ASM-002 and ASM-003 stay assumptions. A save limit, if wanted later, adds an error state.
- Whether the Product Owner accepts adding CI in this change (ADR-004), since the repo has none.
