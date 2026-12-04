# Proposal: Backend Verification Harness — DB-backed Tests, E2E and CI

## Why

The reading-list feature (CAP-1, CAP-2) adds three new authenticated endpoints, a new database table, and the `inReadingList` field on every article response. There is no automated verification beyond the existing mock-based unit tests: the e2e test is stale (expects `{ message: 'Hello API' }` but the API returns `{ status: 'API is running on /api' }`), database constraints and cascades are not tested against real PostgreSQL, and there is no CI workflow. This change adds the missing verification layer so the feature can be released with confidence.

## What Changes

All changes are in the `backend` member. No application behavior is modified.

- **Fix the stale e2e test** — update the root endpoint expectation to match the running API.
- **Add one e2e reader journey** — sign in, save two articles, list, verify order, remove, verify empty.
- **Add DB-backed integration tests** — duplicate-save constraint, concurrent adds, article-delete cascade, user-delete cascade against a real PostgreSQL instance.
- **Automate the migration drill** — forward, `down.sql`, forward on both clean and populated databases, verifying pre-existing table row counts unchanged.
- **Add response-regression tests** — capture every article-returning path, strip `inReadingList`, verify the previous shape (including favourite extra fields `id`, `authorId`, `favoritedBy`).
- **Add auth and logging tests** — 401 on each reading-list endpoint without a token; forced failure produces a structured JSON log line with `userId` and `slug`.
- **Add backend CI workflow** — `.github/workflows/ci.yml`: checkout, Node setup, `npm ci`, PostgreSQL service, `npx prisma migrate deploy`, `npm test`, `npx nx e2e e2e`.

## Capabilities

### Modified Capabilities

Existing specs whose test scenarios are being added (no requirement text changes):

- `backend-reading-list-api`: e2e reader-journey scenarios for add/remove/list endpoints, 401 auth scenarios
- `backend-reading-list`: DB-backed constraint/cascade/concurrency scenarios, migration-drill scenarios
- `backend-article`: response-regression scenarios for every article-returning path (get, list, feed, create, update, favourite, unfavourite)
- `backend-auth`: 401 scenarios for reading-list endpoints
- `backend-test-harness`: (new) CI workflow, e2e infrastructure, integration test guard — no spec-level behavioral requirement, test infrastructure only

### New Capabilities

- `backend-test-harness`: CI workflow definition, e2e setup/seed, integration test DATABASE_URL guard, migration-drill script. This is test infrastructure; it adds no new application behavior.

## Impact

| Area | Change |
| --- | --- |
| `e2e/src/server/server.spec.ts` | Fix expected response body |
| `e2e/src/reading-list/` | New e2e reader-journey spec |
| `e2e/src/support/global-setup.ts` | Add database wait/seed logic |
| `e2e/src/support/test-setup.ts` | No change (already configures axios) |
| `src/tests/integration/` | New DB-backed integration test suite |
| `src/tests/services/auth.service.test.ts` | New 401 scenarios for reading-list endpoints |
| `scripts/` | Migration-drill script |
| `.github/workflows/ci.yml` | New backend CI workflow |

**Additive only.** No application code, API endpoint, database schema, or response field is modified.

## Out of Scope

- Frontend tests and frontend CI (CAP-7).
- Performance measurement and the 1,000-save dataset (CAP-9).
- The deployment runbook and cross-member pre-release gate (CAP-8).
- Fixing existing defects (favourite missing-slug 500, JWT fallback secret, hardcoded `API_ROOT`, profile page-size bug).
- Changing application behavior to make a test pass; a defect goes back to CAP-2.
