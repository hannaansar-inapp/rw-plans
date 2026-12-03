# Reading List — End-to-End Discovery and Requirements Baseline

## Document Control
- **Title:** Reading List (private "read later" list) for the Realworld "Conduit" app
- **Version:** 1.0
- **Status:** Draft for Analysis gate
- **Date:** 2026-12-03
- **Prepared from:** `.iris/runs/reading-list-20261203/inputs/reading-list-frd.docx` (FRD "Reading list", 3 Dec 2026); human answers to question batch 1; codebase-discovery of the existing Realworld app (file:line evidence below).
- **Owners and approvers:** Requested by the Product Owner, who signs off delivery (Confirmed, batch 1). The Analysis gate is answered by the person who answers the Analysis gate.

## Run Configuration Answers
No run-configuration answers found in source. (The run's Target, `decomposition`, was given in the dispatch, not the source.)

## Executive Summary
- **Problem:** The only way to keep an article for later is to favourite it, which is public (raises the favourites count, shows on the profile).
- **Proposed outcome:** A signed-in reader gets a private reading list: save, remove, view (newest saved first, paged), and see saved state everywhere articles appear.
- **Scope:** One change, one developer, in the existing Realworld app (Node/Express/Prisma/PostgreSQL backend, React/Redux frontend). Existing sign-in is reused; no other systems are involved.
- **Major constraints:** The existing app decides the stack (Confirmed). Existing API responses may only gain fields. Ordinary user data, no special regulation (Confirmed).
- **Readiness:** Ready for Architecture; a few non-blocking decisions are owned (see Open Questions), mainly around how NFR-6/7/9 are met in a repo with no CI, no logger and no rollback tooling.

## Business Context and Success Measures
- **Business problem** — Favouriting is the only save mechanism and is public. Status: Confirmed.
- **Success measure** — The section 6 acceptance list is the complete test of delivery (Confirmed, batch 1). No other success metrics were given.
- **Sponsor/approver** — Product Owner signs off. Status: Confirmed.
- **Deadline and budget** — None stated. Status: Confirmed (none).
- **Regulatory** — Ordinary user data, no special regulation. Status: Confirmed.

## Stakeholders, Users, Roles and Personas
- **Signed-in reader** — the only user of the feature. Uses the existing sign-in; no new role or account type (source §3, §7). Status: Confirmed.
- **Anonymous visitor** — sees no reading list controls. Status: Confirmed.
- **Article author** — not affected, not notified. Status: Assumed (ASM-002).
- **Product Owner** — requester and acceptor.

## Scope
### In Scope
- Add and remove an article on my reading list.
- View my reading list, newest saved first, paged, with total count.
- Show saved state on an article and in any article list, with add/remove in place.
- Navigation entry for signed-in readers; empty-state message.
- Cleanup of saves when an article is deleted; stored who/when.
### Out of Scope
- Sharing, public lists, several lists, folders, tags.
- Notifications, reminders, "mark as read".
- Any change to favourites.
### Future Scope
None stated.

## Current State
Evidence from codebase-discovery (documented vs implemented noted where they differ).
- **Stack:** Backend Node/Express ~4.18 + TypeScript in an Nx workspace, Prisma ^4.16 on PostgreSQL (`backend/package.json:22,56`, `schema.prisma:1-4`). Frontend Create React App (`react-scripts` 1.1.1), React 16, Redux 3, react-router 4, superagent (`frontend/package.json:5-24`).
- **Auth:** JWT in `Authorization: Token|Bearer` (`auth.ts:4-12`); `auth.required` and `auth.optional` (`auth.ts:15-25`); user id from `req.auth?.user?.id`.
- **Favourites (closest analogue):** `POST/DELETE /articles/:slug/favorite` (`article.controller.ts:210-241`, `auth.required`), services `article.service.ts:562-652`. Storage is a Prisma implicit many-to-many `"_UserFavorites"` with unique (A,B) and ON DELETE CASCADE on both FKs (`migrations/20210924225358_initial/migration.sql:57,78,81,105,108`). Favouriting twice is a no-op.
- **Article serialisation:** `article.mapper.ts:3-14` computes `favorited`/`favoritesCount`, used by get, list, feed, create, update. Favorite/unfavorite build the result inline (`article.service.ts:597-603`) and bypass the mapper. Anonymous callers get `favorited=false`.
- **Lists:** `GET /articles` (`auth.optional`; `offset`, `limit`, `tag`, `author`, `favorited`) and `GET /articles/feed` (`auth.required`); order `createdAt desc`; defaults offset 0, limit 10; separate count query returns `{articles, articlesCount}` (`article.service.ts:8-160`). Non-demo authors' articles are visible only to the author (`article.service.ts:13-25`).
- **Every list/get `include` loads `favoritedBy: true`** (full user rows) in copied blocks (`article.service.ts`). Relevant to NFR-3 ("must not become slower for readers who use no reading list").
- **Frontend:** the only favourite UI is the heart in `ArticlePreview.js:27-55`; state updates via `reducers/articleList.js:17-31`. **There is no favourite button on the article page** (`ArticleActions.js:12-41` shows only Edit/Delete for the author), so FR-4's "on its own page" is new UI, not an extension. Header links in `Header.js:33-70`; routes in `App.js:58-68`; home tabs in `MainView.js`; pager `ListPagination.js:12-27` assumes page size 10, while `agent.js:50,58` uses 5 for byAuthor/favoritedBy (profile paging inconsistency).
- **Migrations:** Prisma Migrate, `npx prisma migrate deploy` at start (`backend/README.md:33-46,73`). No down migrations or rollback tooling found.
- **Tests/CI:** backend Jest with deep-mocked Prisma (`tests/prisma-mock.ts:6-15`, favourite tests `article.service.test.ts:24-141`). The only e2e test is stale: expects `{message:'Hello API'}` but handler returns `{status:'API is running on /api'}` (`e2e/src/server/server.spec.ts:3-9`, `main.ts:22`). No frontend test files. No CI configuration found.
- **Logging/errors:** only `console.info` on start (`main.ts:56`); errors via `HttpException`, handler in `main.ts:26-47`. Favouriting a missing slug yields a 500 (uncaught Prisma error).
- **Docs:** no OpenAPI file; controller JSDoc only (with some wrong paths, `article.controller.ts:83,126`). Frontend API root is hardcoded to `https://conduit.productionready.io/api` (`agent.js:6`).
- **Not inspected:** `middleware.js`, `seed.ts`, `reducers/article.js`, `Article/index.js`, openspec configs.

## User Journeys and Business Workflows
- **J1 Save from a list/article** — signed-in reader sees an article, activates the save control, state flips to saved without page reload.
- **J2 Review list** — reader opens "Reading list" from navigation, sees saved articles newest-saved first, pages through them.
- **J3 Remove** — reader removes an article from the list or from any place it is shown.
- **J4 Anonymous** — visitor sees no controls or nav entry; direct API use is refused.
- **J5 Article deleted** — a saved article is deleted; it disappears from all lists.

## Functional Requirements
Source IDs FR-1…FR-10 from the FRD are mapped to FR-001…FR-010 in order. Acceptance criteria refer to FRD §6 items.

| ID | Requirement | Source | Stakeholder | Journey | Acceptance Criterion | Status |
| --- | --- | --- | --- | --- | --- | --- |
| FR-001 | Signed-in reader can add an article to their reading list; adding one already on it changes nothing and succeeds | FRD FR-1 | Reader | J1 | "Save and list"; "Repeatable" | Confirmed |
| FR-002 | Signed-in reader can remove an article; removing one not on the list changes nothing and succeeds | FRD FR-2 | Reader | J3 | "Repeatable" | Confirmed |
| FR-003 | Reader sees their list: saved articles newest saved first, same form as other article lists, paging and total count | FRD FR-3 | Reader | J2 | "Save and list"; "Paging" | Confirmed |
| FR-004 | Wherever an article is shown (own page, home feed, profile page, tag search) reader can tell if it is saved and add/remove without reload | FRD FR-4 | Reader | J1, J3 | "Shown everywhere" | Confirmed |
| FR-005 | Signed-in reader reaches the list from main navigation; signed-out visitor sees no nav entry or add/remove control | FRD FR-5 | Reader, visitor | J2, J4 | "Anonymous" | Confirmed |
| FR-006 | Empty list shows "Your reading list is empty." | FRD FR-6 | Reader | J2 | "Empty" | Confirmed |
| FR-007 | A reading list belongs to one reader and is never visible to anyone else | FRD FR-7 | Reader | J2 | "Private" | Confirmed |
| FR-008 | Deleting an article removes it from every reading list | FRD FR-8 | Reader | J5 | "Delete" | Confirmed |
| FR-009 | Who saved which article and when is kept; a reader can save a given article only once | FRD FR-9 | Product Owner | J1 | "Repeatable" | Confirmed |
| FR-010 | A failed add/remove shows the usual error message and leaves the article's state as it was | FRD FR-10 | Reader | J1, J3 | "Failure" | Confirmed |

## Reference Scenarios
The source gives its examples as acceptance statements with named readers; each is a row.

| ID | Actors | Trigger / Input | Expected Observable Outcome | Source |
| --- | --- | --- | --- | --- |
| RS-001 | Reader A | Signed in, saves two articles | Both appear in A's reading list, the later-saved one first | FRD §6 Save and list |
| RS-002 | Reader A, Reader B | B signed in on the same site | B sees none of A's saved articles | FRD §6 Private |
| RS-003 | A reader | Saves the same article twice; removes an article not saved | One entry remains; the removal succeeds | FRD §6 Repeatable |
| RS-004 | Anonymous visitor | Signed out; views pages; sends direct requests to use a list | No add/remove control, no nav entry; direct requests refused | FRD §6 Anonymous |
| RS-005 | A reader | Views a saved article on its page, home feed, profile page | Marked as saved in each | FRD §6 Shown everywhere |
| RS-006 | A reader | Saves an article | Favourites count and anyone's profile unchanged | FRD §6 No effect on favourites |
| RS-007 | A reader | More than 10 saved articles | List pages correctly; total count right | FRD §6 Paging |
| RS-008 | A reader | A saved article is deleted | Removed from the reader's list, no error | FRD §6 Delete |
| RS-009 | A reader | No saved articles | Empty message shown | FRD §6 Empty |
| RS-010 | A reader | An add fails | Error shown; article not marked saved | FRD §6 Failure |
| RS-011 | A reader | 1,000 saved articles | List loads within NFR-PERF-001 limit | FRD §6 Performance |
| RS-012 | Release | Data change on a clean database; rollback; tests | Change runs and rolls back; automated tests pass before release | FRD §6 Release |

## Business Rules
| ID | Rule | Source | Status |
| --- | --- | --- | --- |
| BR-001 | Add and remove are idempotent and always succeed for a valid request | FRD FR-1, FR-2 | Confirmed |
| BR-002 | A reader can save a given article at most once | FRD FR-9, NFR-4 | Confirmed |
| BR-003 | List order is by time saved, newest first (not article creation date) | FRD FR-3 | Confirmed |
| BR-004 | Saving has no effect on favourites count, profile, or author's view | FRD NFR-2, §6 | Confirmed |
| BR-005 | A reader can save only articles they can already see (e.g. non-demo authors' articles are hidden today, `article.service.ts:13-25`) | FRD §7 assumption | Assumed (ASM-001) |
| BR-006 | No limit on number of saved articles; saving needs no approval | FRD §7 | Assumed (ASM-003) |

## Data Requirements
- **Reading-list entry** — records reader, article and time saved; unique per (reader, article); cannot reference a missing article (FRD FR-9, NFR-4). Status: Confirmed.
- **Storage mechanism** — the existing store is PostgreSQL via Prisma and the existing favourites use an implicit join table with no timestamp. Because "when" must be kept and ordering is by save time, a table carrying a saved-at value is needed; its shape is the Architect's. Status: Open – Non-blocking (DEC-001).
- **Cascade on article delete** — must remove saves (FRD FR-8); the existing favourites FKs already cascade (`migration.sql:105,108`). Status: Confirmed.
- **Cascade on user delete** — not stated. No user-deletion endpoint was noted in the discovery. Status: Open – Non-blocking (DEC-002).
- **Volume** — about 1,000 saves per reader (FRD §7). Status: Assumed (ASM-004).
- **Retention/classification** — ordinary user data, no regulation. Status: Confirmed.
- **Backfill/migration of existing data** — none; the feature starts empty. Status: Confirmed (no existing data to migrate).

## Integration Requirements
- **Existing sign-in** — reused as is (JWT, `auth.ts`). Status: Mandated (FRD constraint).
- **Other systems** — none (Confirmed, batch 1).

## UI/UX and Accessibility Requirements
- **Channel** — existing React web app. Status: Existing constraint.
- **Controls** — add/remove control on article lists (existing `ArticlePreview.js`) and on the article page, where no favourite control exists today. Status: Confirmed (FR-004); visual design is open for UX.
- **Navigation entry and list page** — "Reading list" link for signed-in users only (`Header.js:33-70`), list view in the same form as other article lists. Status: Confirmed.
- **Empty state** — "Your reading list is empty." Status: Confirmed.
- **Error state** — the usual error message. Status: Confirmed.
- **Anonymous** — no controls, no nav entry. Status: Confirmed.
- **Accessibility** — keyboard operable; announce "Saved" / "Save for later" to a screen reader (NFR-ACC-001). No WCAG level was stated. Status: Open – Non-blocking (DEC-003).
- **Browsers/devices/localisation** — not stated. Status: Open – Non-blocking, UX/Architect to default to existing app behaviour.
- **UI design** — not designed here; `UI Design` is to be asked by the Orchestrator.

## Security, Privacy and Compliance Requirements
| ID | Requirement | Driver | Evidence Needed | Status |
| --- | --- | --- | --- | --- |
| SEC-001 | Only a signed-in reader can read or change a reading list, via existing sign-in; unauthenticated direct requests are refused | FRD NFR-1, §6 Anonymous | Automated test of 401 on each reading-list endpoint | Confirmed |
| SEC-002 | A reader can never read or change another reader's list, even by guessing identifiers; the reader is taken from the token, not from request input | FRD NFR-1, FR-7 | Automated test with reader A and B (RS-002) | Confirmed |
| SEC-003 | Saving must not change what other readers or the author see (favourites count, profile, author's view) | FRD NFR-2 | Test of RS-006 | Confirmed |
| SEC-004 | Reading-list data is ordinary user data; no special regulation | Human answer, batch 1 | None beyond the above | Confirmed |
| SEC-005 | Existing JWT secret falls back to `'superSecret'` (`auth.ts:16`). Pre-existing issue, outside this change; noted for Security | Discovery finding | Security review | Open – Non-blocking |

## Non-Functional Requirements
The FRD states each NFR but several lack the full seven attributes; missing fields are marked Recommended or Open.

| ID | Metric | Target | Measurement Point | Workload / Condition | Validation Method | Environment | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| NFR-PERF-001 | p95 response time of add, remove, and list-of-10 | < 300 ms | API response time | 1,000 saved articles per reader | Automated performance test with seeded data | Local/test with seeded PostgreSQL (production-like not defined) | Product Owner | Confirmed (target); environment and concurrency Open – Non-blocking (DEC-004) |
| NFR-PERF-002 | Existing article list latency for a reader with no saves | No measurable regression versus today's baseline (FRD: "must not become slower") | API response time of `GET /articles`, `/articles/feed` | Reader with zero saves | Before/after comparison on the same data | Test | Product Owner | Confirmed (intent); numeric tolerance Recommended: ≤ 10% p95 increase (not approved) |
| NFR-SEC-001 | Cross-reader access attempts that succeed | 0 | API | Tests as reader B against A's data | Automated test | Test | Product Owner | Confirmed (see SEC-001/002) |
| NFR-PRIV-001 | Changes in favourites count/profile/author view after a save | 0 | API responses and UI | Any save/remove | Automated test | Test | Product Owner | Confirmed |
| NFR-DATA-001 | Duplicate saves, or saves for a non-existent article, storable | 0 (enforced by the stored data itself) | Database | Concurrent and repeated saves | Automated test against real DB constraints | Test | Product Owner | Confirmed |
| NFR-COMPAT-001 | Existing response fields renamed or removed | 0; only the new "on my list" information is added | API responses | Existing clients | Contract/regression test of existing responses | Test | Product Owner | Confirmed |
| NFR-DEPLOY-001 | Data change applies as part of release, repeatable on a clean database, rolls back without losing existing data | Pass/fail | Migration run | Clean database and database with data | Run forward, back, forward on both | Test | Product Owner | Confirmed; rollback mechanism Open (DEC-005, Prisma has no down migrations) |
| NFR-TEST-001 | Every FR covered by an automated test; main reader journey covered end to end; tests run before release | 100% of FRs; 1 e2e journey | Test suite | Release | Test run in the release process | Test | Product Owner | Confirmed; how "run before release" is enforced Open (no CI found, DEC-006) |
| NFR-ACC-001 | Controls keyboard operable and announce state | Both pass | Frontend | Screen reader and keyboard | Manual plus automated checks | Test | Product Owner | Confirmed; WCAG level Open (DEC-003) |
| NFR-OBS-001 | Failed adds/removes logged with reader and article identifying detail | 100% of failures logged | Server log | Any failure | Test that a failure yields a log entry | Test | Product Owner | Confirmed; no logger exists today (`main.ts:56`), mechanism Open (DEC-007) |

Floor items the source is silent on: availability/uptime, scale beyond 1,000 saves per reader, internationalisation, platforms. Status: Open – Non-blocking; assumed to follow the existing app (no new targets). Budget and timeline: none stated (Confirmed).

## Architecture-Driving Requirements and Constraints
- Extend the existing backend and frontend; do not replace existing lists or pages (FRD §7). Status: Mandated.
- Existing article response gains an "on my list" field only (NFR-COMPAT-001). Status: Mandated.
- Constraint on data: uniqueness and existence enforced by the stored data (NFR-DATA-001). Status: Confirmed.
- List ordering is by save time, so the list query differs from existing lists, which order by `createdAt` (`article.service.ts:79-83`), while keeping the same response form and paging.
- The new "on my list" value must be computed in every place articles are returned (get, list, feed, create, update, favourite/unfavourite); the favourite and unfavourite services bypass the mapper today (`article.service.ts:597-603`).
- No extra cost for readers who use no list (NFR-PERF-002), noting the existing `favoritedBy: true` over-fetching.
- One change, released together (FRD §7). Status: Mandated.

## Technology Constraints, Preferences and Open Selections
| Area | Item | Tech Status | Driver / Rationale | Decision Owner |
| --- | --- | --- | --- | --- |
| Frontend | React 16 / Redux / react-router 4 / superagent (CRA) | Existing constraint | "Existing app decides the stack" (human, batch 1) | Product Owner |
| Backend | Node/Express + TypeScript, Nx | Existing constraint | Same | Product Owner |
| Data stores | PostgreSQL via Prisma | Existing constraint | Same | Product Owner |
| Integration | Existing JWT sign-in | Mandated | FRD §7 | Product Owner |
| Data stores | Table shape for saves (join model with timestamp) | Open for architecture decision | See DEC-001 | Architect |
| Infrastructure | Rollback approach given Prisma has no down migrations | Open for architecture decision | See DEC-005 | Architect / DevOps |
| Third-party products | None | Open for architecture decision | None needed; no new product is required by the requirement | Architect |

## Environment and Infrastructure Requirements
- **Environments** — not stated; the repo has `devops/` with a README only. Status: Open – Non-blocking (DevOps).
- **Cloud/hosting** — not stated. Status: Open – Non-blocking.
- **Test environment** — needs a clean PostgreSQL to prove the clean-database migration (NFR-DEPLOY-001). Status: Confirmed.

## Engineering and Quality Requirements
- **Tests** — every FR covered by an automated test; main journey end to end (NFR-TEST-001). Status: Confirmed.
- **Existing test baseline** — backend Jest with mocked Prisma; one stale e2e test that would fail; no frontend tests (see Current State). The e2e requirement means working e2e and frontend test setup may need to be created. Status: Open – Non-blocking (DEC-006).
- **Code conventions** — follow the existing controller/service/mapper layout. Status: Recommended.
- **Delivery** — one developer, one change. Status: Confirmed.

## Testing and Acceptance Strategy
- **Acceptance authority** — Product Owner. Status: Confirmed.
- **Acceptance test** — the twelve criteria in FRD §6 (RS-001 to RS-012) are the complete test. Status: Confirmed.
- **Levels** — unit/API tests for every FR; one end-to-end reader journey; a performance test for NFR-PERF-001; a migration forward/back test. Status: Confirmed.
- **Test data** — two readers, more than 10 saved articles, one reader with 1,000 saves. Status: Recommended.
- **Defect severity model** — not stated. Status: Open – Non-blocking.

## Delivery, Release and Deployment Requirements
- **Release** — one release containing all parts; data change applied as part of release; rollback without data loss (FRD NFR-6). Status: Confirmed.
- **Existing process** — `npx prisma migrate deploy` runs at start (`README.md:73`); no CI found. Status: Existing constraint.
- **Deployment strategy, environments, approvals** — not stated; not chosen here. Status: Open – Non-blocking (to be taken at deployment intake).

## Migration and Rollout Requirements
- No data migration or user migration. The change adds data and responses only. Existing clients must keep working (NFR-COMPAT-001). Status: Confirmed.
- Rollback must not lose existing data (NFR-DEPLOY-001). Status: Confirmed.

## Operations and Support Requirements
- **Logging** — failed adds and removes logged with reader and article (NFR-OBS-001). Status: Confirmed.
- **Service owner, support model, SLOs** — not stated. Status: Open – Non-blocking.

## Traceability Matrix
| Requirement ID | Source | Stakeholder / Owner | Acceptance Criterion | Validation Method | Status |
| --- | --- | --- | --- | --- | --- |
| FR-001 | FRD FR-1 | Product Owner | Save and list; Repeatable | API test | Confirmed |
| FR-002 | FRD FR-2 | Product Owner | Repeatable | API test | Confirmed |
| FR-003 | FRD FR-3 | Product Owner | Save and list; Paging | API test; e2e | Confirmed |
| FR-004 | FRD FR-4 | Product Owner | Shown everywhere | Component/e2e test | Confirmed |
| FR-005 | FRD FR-5 | Product Owner | Anonymous | Component test; API test | Confirmed |
| FR-006 | FRD FR-6 | Product Owner | Empty | Component test | Confirmed |
| FR-007 | FRD FR-7 | Product Owner | Private | API test | Confirmed |
| FR-008 | FRD FR-8 | Product Owner | Delete | API/DB test | Confirmed |
| FR-009 | FRD FR-9 | Product Owner | Repeatable | DB constraint test | Confirmed |
| FR-010 | FRD FR-10 | Product Owner | Failure | Component test | Confirmed |
| SEC-001, SEC-002, SEC-003 | FRD NFR-1, NFR-2 | Product Owner | Private; Anonymous; No effect on favourites | API tests | Confirmed |
| NFR-PERF-001 | FRD NFR-3 | Product Owner | Performance | Performance test | Confirmed |
| NFR-DEPLOY-001 | FRD NFR-6 | Product Owner | Release | Migration test | Confirmed |
| NFR-TEST-001 | FRD NFR-7 | Product Owner | Release | Test run | Confirmed |
| NFR-ACC-001, NFR-OBS-001, NFR-DATA-001, NFR-COMPAT-001, NFR-PRIV-001 | FRD NFR-2, 4, 5, 8, 9 | Product Owner | Corresponding §6 items | As per NFR table | Confirmed |

## Decision Register
| ID | Decision Required | Context and Constraints | Options | Recommendation | Owner | Decision Deadline | Status | Downstream Impact |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DEC-001 | Shape of the stored saves | Needs saved-at, uniqueness, FK cascade; existing favourites use an implicit table without a timestamp | (a) New explicit model with saved-at and composite unique key; (b) other | Option (a), pending Architect | Architect | Design stage | Open – Non-blocking | Data, Development |
| DEC-002 | Behaviour on user deletion | Not stated | Cascade saves; or none because users are not deleted | Cascade | Architect | Design stage | Open – Non-blocking | Data |
| DEC-003 | Accessibility standard level | NFR-8 states behaviour only | WCAG 2.1 A; AA | AA, not approved | UX / Product Owner | Design stage | Open – Non-blocking | UX, QA |
| DEC-004 | Test environment and concurrency for NFR-PERF-001 | No production-like environment defined | Local seeded DB; shared test environment | Local seeded DB, single user | QA / Architect | Design stage | Open – Non-blocking | QA |
| DEC-005 | Rollback mechanism for the data change | Prisma Migrate has no down migrations; NFR-6 requires rollback without data loss | Paired manual down script; additive-only change that is dropped | Additive-only change with a documented down script | Architect / DevOps | Design stage | Open – Non-blocking | DevOps, Data |
| DEC-006 | How "tests run before release" is enforced and how e2e is delivered | No CI found; the one e2e test is stale; no frontend tests | Add CI job; documented manual gate; fix e2e | Architect to propose; Product Owner to approve scope | Architect | Design stage | Open – Non-blocking | Development, QA, DevOps |
| DEC-007 | Logging mechanism for NFR-9 | No logger exists, only `console.info` | Console-based structured entry; add a logging library | Smallest option that identifies reader and article | Architect | Design stage | Open – Non-blocking | Development, Operations |
| DEC-008 | Whether the existing page-size inconsistency (profile lists use 5, pager assumes 10; `agent.js:50,58`, `ListPagination.js:12-27`) affects "paged like the other lists" | Reading list must page correctly (RS-007) | Reading list uses 10 and own pager; fix shared pager | Reading list uses page size 10; fixing the profile bug is out of scope | Architect / Product Owner | Design stage | Open – Non-blocking | Development |

## Assumption Register
| ID | Assumption | Reason | Validation Owner | Validation Deadline | Impact if Incorrect |
| --- | --- | --- | --- | --- | --- |
| ASM-001 | A reader can save only articles they can already see | FRD §7 | Product Owner | Before design | Visibility check on save is needed |
| ASM-002 | The author is not notified when an article is saved | FRD §7; confirmed to stay an assumption (batch 1) | Product Owner | Before release | Notification scope would be added (currently out of scope) |
| ASM-003 | No limit on saved articles; no approval needed | FRD §7; confirmed to stay an assumption (batch 1) | Product Owner | Before release | A limit rule and an error state would be added |
| ASM-004 | A reader has at most about 1,000 saves | FRD §7 | Product Owner | Before release | Performance target no longer valid |
| ASM-005 | No new account type or role is needed | FRD §7 | Product Owner | Before design | Authorisation model changes |

## Dependency Register
| ID | Dependency | Type | Owner | Needed By | Status | Impact if Unavailable |
| --- | --- | --- | --- | --- | --- | --- |
| DEP-001 | Existing sign-in (JWT, `auth.ts`) | System | Existing app | Build | Available | Cannot identify the reader |
| DEP-002 | PostgreSQL via Prisma Migrate | Platform | Existing app | Build and release | Available | Cannot store saves |
| DEP-003 | A test database that can be created clean | Environment | DevOps / QA | Test | Open – Non-blocking | NFR-DEPLOY-001 cannot be proven |

## Risk Register
| ID | Risk | Likelihood | Impact | Mitigation | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- |
| RISK-001 | Existing list queries load full `favoritedBy` user rows, so adding more data to every list may slow lists | Medium | Medium | NFR-PERF-002 baseline before/after | Architect | Open |
| RISK-002 | Favourite/unfavourite responses bypass the mapper, so the "on my list" field could be missing there, breaking FR-004 | Medium | Medium | Cover every place articles are returned | Developer | Open |
| RISK-003 | No CI and a stale e2e test make "tests run before release" unenforced | High | Medium | DEC-006 | Architect | Open |
| RISK-004 | No rollback tooling | Medium | High | DEC-005 | DevOps | Open |
| RISK-005 | Frontend has no tests and an old toolchain (react-scripts 1.1.1) | Medium | Medium | Scope test setup in design | Architect | Open |
| RISK-006 | Anonymous click on favourite already yields 401 with no handling; the same pattern must not leak to reading list controls | Low | Low | FR-005: hide controls | Developer | Open |

## Open Questions
### Blocking
None.
### Non-blocking
- DEC-001 to DEC-008 above: owners and target stage are named in the Decision Register (Architect, UX, QA, DevOps).
- Cadence/environments/deployment strategy: to be taken at deployment intake by the Orchestrator.
- Run-level answers `UI Design` and `Deep Review`: the source does not state them; the Orchestrator asks them. Note the feature changes screens, so `UI Design: no` would not be accurate.

## Readiness Assessment
**Overall rating: Ready for Architecture.** Every "must be elicited" item is answered or recorded (stack, integrations, regulation, approver, deadline/budget, acceptance, brownfield preservation via NFR-COMPAT-001).

| Workstream | Ready / Conditional / Blocked | Evidence | Remaining gap | Owner |
| --- | --- | --- | --- | --- |
| Product and business | Ready | Approver and acceptance confirmed | ASM-002, ASM-003 stay assumptions | Product Owner |
| UX | Ready | Behaviour stated; article page lacks a control today | DEC-003 | UX |
| Architecture | Ready | Current state traced | DEC-001, 002, 005, 007, 008 | Architect |
| Data | Ready | Model and constraints stated | DEC-001, DEC-002 | Architect |
| Security | Ready | SEC-001 to SEC-004 | SEC-005 pre-existing | Security |
| Development | Ready | Stack existing, patterns known | RISK-002 | Developer |
| QA | Conditional | Measurable criteria exist | DEC-004, DEC-006 | QA |
| Infrastructure and DevOps | Conditional | README only | DEC-005, environments | DevOps |
| Migration | Ready | No data migration | None | Architect |
| Operations | Conditional | Logging stated | DEC-007, support model | Operations |

## Delivery Workstreams and Todo List
- **Business analysis** — Product Owner confirms ASM-001 to ASM-005 before release.
- **UX** — Design the control, the article-page placement, the navigation entry, the empty state; decide DEC-003.
- **Architecture** — Close DEC-001, 002, 005, 007, 008; design the response field and list endpoint.
- **Security** — Review SEC-001 to SEC-003 evidence; note SEC-005.
- **Data** — Saves storage with uniqueness, cascade and saved-at.
- **Development** — Backend, frontend, tests.
- **Testing** — Cover RS-001 to RS-012; performance data set of 1,000.
- **DevOps** — Migration run and rollback; the pre-release test run (DEC-006).
- **Migration** — None required.
- **Operations** — Logging of failures.

## Handoff Contract
- **Product / BA** — FR-001 to FR-010, BR-001 to BR-006, RS-001 to RS-012, assumptions.
- **UX** — Reader persona, web channel, journeys J1 to J5, accessibility behaviour, DEC-003.
- **Architect** — Current state with evidence, architecture drivers, DEC-001 to DEC-008, risks.
- **Security** — SEC-001 to SEC-005 and the evidence each needs.
- **Developer** — Confirmed behaviour, existing stack and patterns, RISK-002, Definition of Done = FRD §6.
- **QA** — Traceability matrix, RS IDs, NFR table, test data suggestions.
- **DevOps** — NFR-DEPLOY-001, DEC-005, DEC-006, DEP-003.
- **Operations** — NFR-OBS-001, DEC-007.
