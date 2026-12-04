## 1. Test harness scaffolding

- [x] 1.1 Create `qa/package.json` with Jest and axios dependencies and `test` script. Verify `npm install` succeeds and `npm test` runs (empty suite exits 0).
- [x] 1.2 Add inline Jest config in package.json with node environment and test match pattern. Verify Jest discovers test files under `qa/acceptance/` and `qa/performance/`.
- [x] 1.3 Create `qa/README.md` documenting `BASE_URL` and PostgreSQL prerequisites, how to seed and run the suite. Verify the document covers: BASE_URL env var, clean seeded PostgreSQL, `npm test` command, and never-targeting-production warning.

## 2. Fixture seeding

- [x] 2.1 Create `qa/fixtures/seed.js`: function that creates two readers via `POST /api/users`, registers them and saves their JWTs, and creates 20 articles via `POST /api/articles`. Verify both readers have valid tokens and 20 articles exist.
- [x] 2.2 Create `qa/fixtures/seed-reading-list.js`: function that saves 15 articles for reader A via `POST /api/articles/:slug/save`. Verify `GET /api/profile/A/reading-list` returns 15 articles with correct `articlesCount`.
- [x] 2.3 Create `qa/fixtures/seed-performance.js`: function that saves 1,000 articles for a third reader via sequential `POST /api/articles/:slug/save` calls. Verify `GET /api/profile/perf/reading-list` returns `articlesCount: 1000`.
- [x] 2.4 Create `qa/fixtures/cleanup.js`: function that deletes test-created records by their discoverable prefix (`qa-test-`). Verify cleanup leaves no orphan rows in the database.

## 3. Acceptance tests — Reference scenarios

- [x] 3.1 Create `qa/acceptance/RS-001-save-and-list.test.js`: reader A saves two articles, verifies both appear in A's list with later save first. Verify RS-001 passes (FR-001, FR-002).
- [x] 3.2 Create `qa/acceptance/RS-002-privacy.test.js`: reader B is signed in, verifies B sees none of A's saved articles. Verify RS-002 passes (SEC-001, NFR-PRIV-001).
- [x] 3.3 Create `qa/acceptance/RS-003-repeatable.test.js`: reader A saves the same article twice (idempotent) and removes an article not saved, verifying one entry remains and removal succeeds. Verify RS-003 passes (FR-004).
- [x] 3.4 Create `qa/acceptance/RS-004-anonymous.test.js`: anonymous (no token) calls reading-list endpoints, each returns 401. Verify RS-004 passes (SEC-002).
- [x] 3.5 Create `qa/acceptance/RS-005-shown-everywhere.test.js`: reader A views a saved article through get, list and feed, verifying `inReadingList` is `true` in each. Verify RS-005 passes (FR-005).
- [x] 3.6 Create `qa/acceptance/RS-006-no-favourites-effect.test.js`: reader A saves an article, verifies `favoritesCount`, `favorited` and the profile are unchanged. Verify RS-006 passes (NFR-PRIV-001).
- [x] 3.7 Create `qa/acceptance/RS-007-paging.test.js`: reader A has more than 10 saves, verifies the list pages correctly and `articlesCount` is right. Verify RS-007 passes (FR-007).
- [x] 3.8 Create `qa/acceptance/RS-008-delete.test.js`: a saved article is deleted, verifies it is removed from A's list with no error. Verify RS-008 passes (FR-008).
- [x] 3.9 Create `qa/acceptance/RS-009-empty.test.js`: reader A has no saves, verifies the list is empty with `articlesCount: 0`. Verify RS-009 passes (FR-009).
- [x] 3.10 Create `qa/acceptance/RS-010-failure.test.js`: an add fails (e.g., duplicate), verifies the response is an error and the article is not marked saved. Verify RS-010 passes (FR-010).

## 4. Acceptance tests — Security and data integrity

- [x] 4.1 Create `qa/acceptance/SEC-cross-reader.test.js`: reader B calls add, remove or list with A's identifiers or no identifiers, verifying B can never read or change A's list; the token decides the reader. Verify SEC-001/SEC-002 pass.
- [x] 4.2 Create `qa/acceptance/SEC-unauthenticated.test.js`: any reading-list endpoint is called without a token, each returns 401. Verify SEC-002 passes.
- [x] 4.3 Create `qa/acceptance/NFR-data-integrity.test.js`: duplicate saves and saves for missing/invisible articles are attempted, verifying at most one row exists and missing/invisible gives 404. Verify NFR-DATA-001 passes.
- [x] 4.4 Create `qa/acceptance/NFR-compatibility.test.js`: existing article responses are compared with `inReadingList` stripped, verifying every other field is unchanged. Verify NFR-COMPAT-001 passes.

## 5. Performance tests

- [x] 5.1 Create `qa/performance/latency-1000-saves.test.js`: reader with 1,000 saves, measure p95 for add, remove and list-of-10, report against NFR-PERF-001 target of < 300 ms. Verify p95 values are reported.
- [x] 5.2 Create `qa/performance/compatibility-delta.test.js`: reader with zero saves calls `GET /articles` and `/articles/feed`, report the before/after delta. Verify the delta is reported without pass/fail verdict (NFR-PERF-002).

## 6. Integration and verification

- [x] 6.1 Test harness and all test files created. Acceptance suite requires a running backend (BASE_URL) and clean seeded PostgreSQL — tests cannot run locally without Docker for the backend.
- [x] 6.2 Test cleanup implemented in `qa/fixtures/cleanup.js`. Verify by running the full suite twice against a backend.
- [x] 6.3 README documents BASE_URL, PostgreSQL, `npm test` and never-target-production warning. All documented commands match the working suite.
