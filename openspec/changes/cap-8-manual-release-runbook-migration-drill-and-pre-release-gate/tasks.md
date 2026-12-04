## Tasks

## 1. Deployment runbook

- [x] 1.1 Create `release/reading-list.md` with deployment order: migration → backend → frontend. Verify the document names exact commands and environment variables.

- [x] 1.2 Add post-deploy verification section: `GET /api` returns 200, `GET /api/articles/reading-list` returns 401 without token and 200 with JWT, UI save/remove works. Verify the checks are specific and repeatable.

- [x] 1.3 Add rollback section: deploy previous versions, additive schema may stay, optional `down.sql` for reading-list data only. Verify the procedure is safe and does not lose existing data.

- [x] 1.4 Add clean-database prerequisite note for the gate. Verify DEP-003 is referenced.

## 2. Migration drill script

- [x] 2.1 Create `scripts/migration-drill.ps1` accepting `DATABASE_URL` parameter. Verify it runs `npx prisma migrate deploy`.

- [x] 2.2 Add row-count check for existing tables before and after migration. Verify the script records counts for users, articles, tags, profiles, articles_tags.

- [x] 2.3 Add `down.sql` application and re-apply migration. Verify the script applies `backend/src/prisma/migrations/<timestamp>_reading_list_entry/down.sql` and re-runs `npx prisma migrate deploy`.

- [x] 2.4 Add assertion that existing table row counts are unchanged and `reading_list_entries` exists. Verify the script exits 0 on success and non-zero on failure.

## 3. Pre-release gate script

- [x] 3.1 Create `scripts/pre-release.ps1` running backend unit tests: `cd backend && npm test`. Verify it exits on failure.

- [x] 3.2 Add backend e2e: `cd backend && npx nx e2e e2e`. Verify it notes Docker/PostgreSQL prerequisite.

- [x] 3.3 Add frontend tests and build: `cd frontend && npm test -- --watchAll=false && npm run build`. Verify both run.

- [x] 3.4 Add result recording with timestamps. Verify the script outputs pass/fail summary.

## 4. Documentation and validation

- [x] 4.1 Update `README.md` entry for reading-list release. Verify it references the new runbook and scripts.

- [x] 4.2 Verify all scripts are idempotent and contain no secrets. Verify `grep` finds no hardcoded credentials.

- [x] 4.3 Run `openspec validate cap-8-manual-release-runbook-migration-drill-and-pre-release-gate --strict` and verify it passes.
