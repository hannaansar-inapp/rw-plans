# Proposal: Manual Release Runbook, Migration Drill and Pre-release Gate

## Why

The reading-list feature spans four member repositories and adds a new database table, three authenticated endpoints, and frontend UI. Without documented deployment procedure, rollback steps and a pre-release verification gate, the release is risky: operators lack a repeatable runbook, migration drift is undetected, and the pre-release test gate is ad-hoc.

## What Changes

All changes are in the `devops` member. No application code is modified.

- **Deployment runbook**: `release/reading-list.md` — order (migration → backend → frontend), exact commands, environment variables (`DATABASE_URL`, `JWT_SECRET`, `API_ROOT`), post-deploy verification, and rollback procedure.
- **Migration drill script**: `scripts/migration-drill.ps1` — takes `DATABASE_URL`, applies the additive migration, runs `down.sql`, re-applies, and asserts existing tables are unchanged on both clean and populated databases.
- **Pre-release gate script**: `scripts/pre-release.ps1` — runs backend unit tests (`cd backend && npm test`), backend e2e (`cd backend && npx nx e2e e2e`), and frontend tests + build (`cd frontend && npm test -- --watchAll=false && npm run build`), records result, fails on first error.

## Capabilities

### New Capabilities

- `devops-release-gate`: Manual deployment runbook, migration drill procedure and cross-member pre-release test gate for the reading-list feature.

### Modified Capabilities

(none — this is new documentation and scripts only)

## Impact

- **Affected**: `devops` member only (runbooks and scripts).
- **Consumes**: CAP-1's migration and `down.sql`, CAP-2's endpoints for verification, CAP-3's CI workflow reference, CAP-7's frontend test command.
- **Additive**: documentation and scripts only; no application code, no schema change.
- **Governing ADRs**: ADR-002 (additive migration with down script), ADR-004 (failure logging and pre-release test gate).
- **Out of scope**: provisioning environments, inventing a production host or credential, application code changes, member CI workflow files (CAP-3, CAP-7), performance measurement (CAP-9).
