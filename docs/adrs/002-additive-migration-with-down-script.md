# 002. Additive-only migration with a paired down script

## Status
Proposed

## Context
NFR-DEPLOY-001 requires the data change to apply on a clean database and roll back without losing existing data. Prisma Migrate has no down migrations, and the repo has no rollback tooling (`backend/README.md:33-46,73` runs `prisma migrate deploy` at start). DEC-005 is open for the Architect. Deployment is manual, so there is no pipeline to enforce a rollback.

## Decision
The change is one additive migration that creates the `ReadingListEntry` table and its indexes and alters no existing table or column. A paired, reviewed `down.sql` (drop the new table) is stored beside the migration folder. A scripted test runs forward, down, then forward on a clean database and on one with seeded data, and asserts that the existing tables are row-for-row unchanged. The rollback runbook is in the TDD's manual deployment section. Backward compatibility means the old app version can keep running against the new schema, so an app rollback needs no schema rollback.

## Alternatives Considered
| Option | Why not chosen |
| --- | --- |
| No down script, rely on `migrate resolve` | It leaves the table behind and does not satisfy "rolls back" |
| Replace Prisma Migrate with another tool | Out of proportion for one table and against the existing stack |
| Destructive or in-place alteration of the favourites tables | Risks existing data |

## Consequences
The rollback is simple and loses only reading-list data. The down script is manual and must be kept in step with the migration. The test, rather than the tool, proves rollback.

## Related
- Requirement(s): NFR-DEPLOY-001, DEC-005, RISK-004
- Supersedes / Superseded by: none. Depends on ADR-001
