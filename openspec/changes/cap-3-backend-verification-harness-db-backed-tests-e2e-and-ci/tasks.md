## Tasks

## 1. Fix stale e2e test

- [x] 1.1 Fix `e2e/src/server/server.spec.ts` to expect `{ status: 'API is running on /api' }` and verify `npx nx e2e e2e` passes for the root endpoint

## 2. E2E reader journey

- [x] 2.1 Add `e2e/src/reading-list/reading-list.spec.ts` with seed in global-setup (two readers, two articles), sign-in via JWT, save two articles, verify list order (newest first), remove one, verify count, remove other, verify empty list — run `npx nx e2e e2e` and verify the journey passes

- [x] 2.2 Update `e2e/src/support/global-setup.ts` to run `npx prisma migrate deploy` and seed two readers and two demo articles before tests; verify the global-setup runs and the seeded data is visible to the API

- [x] 2.3 Update `e2e/src/support/global-teardown.ts` to clean up seeded readers and articles after tests; verify the teardown runs without error

## 3. DB-backed integration tests

- [x] 3.1 Create `src/tests/integration/reading-list.integration.test.ts` guarded by `DATABASE_URL` (skip with message when absent); verify the test skips cleanly when no `DATABASE_URL` is set

- [x] 3.2 Implement the test: create a clean schema, run migrations, seed two readers and three articles, test duplicate-save constraint (second insert fails), test concurrent adds (both succeed, one row), test article-delete cascade, test user-delete cascade, clean up; run with `DATABASE_URL` pointing to a real PostgreSQL and verify all assertions pass

- [x] 3.3 Verify test cleanup: after the integration test completes, confirm no leftover rows or schemas in the database

## 4. Migration drill

- [x] 4.1 Create `src/tests/integration/migration-drill.test.ts` that creates a clean schema, seeds existing tables with known row counts, runs `npx prisma migrate deploy`, runs `down.sql` via `psql`, runs `npx prisma migrate deploy` again, and verifies all pre-existing table row counts unchanged; run and verify the drill passes

- [x] 4.2 Verify the migration drill also passes on a populated database (seed existing tables with realistic data before running the cycle)

## 5. Response regression tests

- [x] 5.1 Create `src/tests/services/response-regression.test.ts` that captures responses from get, list, feed, create, update, favourite and unfavourite paths, strips `inReadingList`, and compares with baseline snapshots; verify all existing fields match the pre-reading-list shape and favourite/unfavourite still contain `id`, `authorId` and `favoritedBy`

## 6. Auth and logging tests

- [x] 6.1 Add 401 scenarios for each reading-list endpoint (POST, DELETE, GET) without a token to `src/tests/services/reading-list-auth.test.ts`; verify all three return 401

- [x] 6.2 Add a logging test in `src/tests/services/reading-list-logging.test.ts` that spies on `process.stdout.write` and verifies a forced add/remove failure produces one JSON line with `level`, `message`, `userId`, `slug` and `error`; verify the assertion passes

## 7. Backend CI workflow

- [x] 7.1 Create `.github/workflows/ci.yml` with Node.js 16 setup, `npm ci`, PostgreSQL service container, `npx prisma generate`, `npx prisma migrate deploy`, `npm test`, and `npx nx e2e e2e` — push the workflow file and verify it appears in GitHub's Actions tab (no execution needed for the initial push)

## 8. Verification

- [x] 8.1 Run `npm test` and verify all unit tests pass (known auth.service.test.ts failures are waived); verify the new integration, regression, auth and logging tests are included in the count

- [x] 8.2 Run `npx nx e2e e2e` against a running API with migrated PostgreSQL and verify both the root endpoint and the reading-list journey pass

- [x] 8.3 Run the migration drill with `DATABASE_URL` set and verify forward/down/forward succeeds on both clean and populated databases

- [x] 8.4 Verify `openspec validate cap-3-backend-verification-harness-db-backed-tests-e2e-and-ci --strict` passes
