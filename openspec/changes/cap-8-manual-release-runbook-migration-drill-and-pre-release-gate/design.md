# Design: Manual Release Runbook, Migration Drill and Pre-release Gate

## Overview

This change documents and scripts the manual release process for the reading-list feature. It provides operators with a repeatable runbook, a migration drill procedure, and a pre-release test gate script. All artifacts are in the `devops` member.

## Artifacts

### 1. Deployment Runbook (`release/reading-list.md`)

**Deployment order** (strict):
1. Apply database migration: `cd backend && npx prisma migrate deploy`
2. Deploy backend: `cd backend && npx nx build api` (then restart service)
3. Deploy frontend: `cd frontend && npm run build` (then serve static assets)

**Environment variables** (operator-supplied):
- `DATABASE_URL` — PostgreSQL connection string
- `JWT_SECRET` — authentication secret
- `API_ROOT` — backend URL for frontend (confirm unchanged)

**Post-deploy verification**:
- Backend: `GET /api` returns 200 with status message
- Reading list: `GET /api/articles/reading-list` returns 401 without token, 200 with valid JWT
- UI: signed-in reader saves and removes an article, state changes without error

**Rollback procedure**:
- Deploy previous backend and frontend versions
- Additive schema may stay (no data loss)
- Optional: `backend/src/prisma/migrations/<timestamp>_reading_list_entry/down.sql` removes only reading-list data

### 2. Migration Drill Script (`scripts/migration-drill.ps1`)

PowerShell script accepting `DATABASE_URL` parameter:
1. Apply migration: `npx prisma migrate deploy`
2. Record row counts for existing tables (users, articles, tags, profiles, articles_tags)
3. Apply `down.sql`: `psql "$env:DATABASE_URL" -f backend/src/prisma/migrations/<timestamp>_reading_list_entry/down.sql`
4. Re-apply migration: `npx prisma migrate deploy`
5. Verify row counts unchanged for existing tables
6. Assert `reading_list_entries` table exists and is empty

### 3. Pre-release Gate Script (`scripts/pre-release.ps1`)

PowerShell script running cross-member tests:
1. Backend unit tests: `cd backend && npm test`
2. Backend e2e: `cd backend && npx nx e2e e2e` (requires Docker/PostgreSQL)
3. Frontend tests: `cd frontend && npm test -- --watchAll=false`
4. Frontend build: `cd frontend && npm run build`
5. Record result (pass/fail with timestamps)
6. Exit non-zero on first failure

## Constraints

- Manual deployment; no CI orchestration
- Scripts are idempotent and safe to re-run
- No secrets in the repository
- No application code changes
- PowerShell for Windows compatibility (with notes for bash equivalent)
