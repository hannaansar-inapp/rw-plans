# 004. Failure logging and a pre-release test gate

## Status
Proposed

## Context
NFR-OBS-001 requires failed adds and removes to be logged with the reader and article. The only logging today is `console.info` at `main.ts:56`. NFR-TEST-001 requires tests to run before release, but the repo has no CI, the one e2e test is stale (`e2e/src/server/server.spec.ts:3-9`) and the frontend has no tests (DEC-006, DEC-007). Deployment is manual.

## Decision
- **Logging:** a small `logger` module in the backend that writes one JSON line per event (level, message, userId, slug, error) to stdout. The reading-list service calls it on every failed add or remove before rethrowing. No new library.
- **Tests:** fix the stale e2e test, add one reader-journey e2e, and add frontend tests for the new components. Add a single root `test` script that runs backend, frontend and e2e tests. Add a minimal CI workflow that runs that script on pull requests and on the release branch, plus a documented rule that the release is not cut until it passes. Whether CI is wanted in this change is an open question for the Product Owner. If it is declined, the documented manual gate and script remain.

## Alternatives Considered
| Option | Why not chosen |
| --- | --- |
| Add a logging library (pino, winston) | A new dependency for one use. Can follow later |
| Log in the global error handler only | It cannot identify the reader and article reliably |
| Manual testing only | Does not meet NFR-TEST-001 |

## Consequences
Failures are searchable by user and slug. Introducing CI is new project infrastructure that a human must approve. The frontend tests depend on the old `react-scripts` 1.1.1 toolchain, which is a risk (RISK-005).

## Related
- Requirement(s): NFR-OBS-001, NFR-TEST-001, DEC-006, DEC-007, RISK-003, RISK-005
- Supersedes / Superseded by: none
