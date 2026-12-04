# Design: Backend Verification Harness

## Overview

CAP-3 adds automated verification for the reading-list feature: fixing the stale e2e test, adding one reader-journey e2e, adding DB-backed integration tests against real PostgreSQL, automating the migration drill, adding response-regression and logging tests, and a minimal backend CI workflow. This is test infrastructure only — no application code is modified.

## Design Decisions

### E2E Test Fix

The existing `e2e/src/server/server.spec.ts` expects `{ message: 'Hello API' }` but the running API returns `{ status: 'API is running on /api' }`. The fix is a one-line change to the expected response body. This is not a behavioral change; it corrects the test to match the running system.

### E2E Reader Journey

The e2e reader-journey test lives in `e2e/src/reading-list/reading-list.spec.ts`. It:
1. Seeds two readers and two demo articles via Prisma (in global-setup, after migration).
2. Signs in as reader A by creating a JWT (reusing the existing auth token format).
3. Saves article 1 and article 2 via `POST /api/articles/:slug/reading-list`.
4. Calls `GET /api/articles/reading-list?limit=10&offset=0` and verifies article 2 appears before article 1 (newest-saved-first).
5. Removes article 2 via `DELETE /api/articles/:slug/reading-list`.
6. Calls the list again and verifies only article 1 remains with `articlesCount: 1`.
7. Removes article 1 and verifies the list is empty with `articlesCount: 0`.

**Global setup changes:**
- `global-setup.ts` runs `npx prisma migrate deploy` and seeds two readers and two articles.
- `global-teardown.ts` drops the seeded data.
- `test-setup.ts` already configures axios with the correct base URL.

**JWT creation:** The existing auth module uses `jwt.sign(payload, secret)`. I'll reuse the same `JWT_SECRET` environment variable (the existing fallback) for the test. The e2e tests run against a local PostgreSQL, so the secret is not a real credential.

### DB-backed Integration Tests

Located in `src/tests/integration/reading-list.integration.test.ts`. The test:
- Checks for `DATABASE_URL` at module load; skips with a clear message when absent.
- Creates a clean schema via `prisma.$executeRaw` (dropping existing test tables).
- Runs `prisma migrate deploy` programmatically.
- Seeds two readers and three articles via Prisma.
- Tests the duplicate-save constraint: attempts two `createMany` for the same `(userId, articleId)` and verifies the second fails with a unique violation.
- Tests concurrent adds: two `createMany` calls in parallel and verifies both succeed with one row.
- Tests article-delete cascade: deletes an article with saves and verifies its `ReadingListEntry` rows are gone.
- Tests user-delete cascade: deletes a user directly and verifies their `ReadingListEntry` rows are gone.
- Cleans up by dropping the test schema.

**Key detail:** The test uses a real PostgreSQL connection. It does not use the Prisma mock. The integration test is in a separate Jest config or guarded by a flag so it does not run during `npm test` unless `DATABASE_URL` is set.

### Migration Drill

Located in `src/tests/integration/migration-drill.test.ts` (or `scripts/migration-drill.ts`). The drill:
- Creates a clean PostgreSQL schema.
- Seeds existing tables (`Article`, `User`, `Comment`, `Tag`, `_UserFavorites`) with known row counts.
- Runs `npx prisma migrate deploy` (forward).
- Runs `psql` with the contents of `down.sql` (down).
- Runs `npx prisma migrate deploy` again (forward).
- Verifies row counts for all pre-existing tables are unchanged after the full cycle.
- Drops the schema.

This verifies the migration and its down script are truly additive and reversible.

### Response Regression Tests

Located in `src/tests/services/response-regression.test.ts`. For each article-returning path:
1. Call the service function with known data.
2. Capture the response.
3. Strip `inReadingList`.
4. Compare the remaining fields with a baseline snapshot.

The baseline is generated on first run and committed. A change in any existing field causes the test to fail. Special check for favourite/unfavourite responses: verify `id`, `authorId`, and `favoritedBy` are still present.

### Auth and Logging Tests

**Auth tests:** In `src/tests/services/reading-list-auth.test.ts` (or integrated into existing service tests), verify each reading-list endpoint returns 401 when called without authentication. This tests the `auth.required` middleware.

**Logging test:** In `src/tests/services/reading-list-logging.test.ts`, spy on `process.stdout.write` and verify a forced add/remove failure produces one JSON line containing `level`, `message`, `userId`, `slug` and `error`. The existing `logEvent` function writes to stdout, so the spy catches it.

### CI Workflow

The `.github/workflows/ci.yml` workflow:
- Triggers on `push` and `pull_request` to `dev` branch.
- Sets up Node.js 16 (matching the existing `engines` field).
- Runs `npm ci`.
- Starts a PostgreSQL service container (postgres:15).
- Sets `DATABASE_URL` from the service.
- Runs `npx prisma generate` and `npx prisma migrate deploy`.
- Runs `npm test`.
- Runs `npx nx e2e e2e` (with `HOST=localhost` and `PORT=3000`).
- Fails the check on any test failure.

This is the backend-only CI; frontend tests and the cross-member gate are separate (CAP-7, CAP-8).

## File Layout

```
e2e/src/server/server.spec.ts          (modified: fix expected response)
e2e/src/reading-list/reading-list.spec.ts  (new: reader journey)
e2e/src/support/global-setup.ts         (modified: add migration + seed)
e2e/src/support/global-teardown.ts      (modified: cleanup seed)
src/tests/integration/reading-list.integration.test.ts  (new: DB-backed tests)
src/tests/integration/migration-drill.test.ts  (new: migration drill)
src/tests/services/response-regression.test.ts  (new: regression tests)
src/tests/services/reading-list-auth.test.ts  (new: auth tests)
src/tests/services/reading-list-logging.test.ts  (new: logging test)
.github/workflows/ci.yml                (new: backend CI)
```

## Dependencies

- The existing `prisma` client and `jwt` package are already dependencies.
- The e2e project already has `axios`.
- The CI workflow uses GitHub Actions built-in services (no new dependency).
- `psql` is available in the postgres:15 Docker image for the migration drill.
