## Context

The qa member is greenfield — no `package.json`, no test harness, no tests. The reading-list feature's backend API (CAP-2) and frontend (CAP-4 through CAP-7) are built and tested independently. A black-box acceptance suite is needed that exercises the running application through HTTP, validates every reference scenario RS-001 through RS-012, security and privacy NFRs, and performance at 1,000 saves.

The backend runs on port 4100 (default) with a clean seeded PostgreSQL. Tests use `BASE_URL` to target the running application.

## Goals / Non-Goals

**Goals:**
- Acceptance tests cover every reference scenario (RS-001 through RS-010) and NFR checks (SEC-001/002/003, NFR-PRIV-001, NFR-DATA-001, NFR-COMPAT-001)
- Performance benchmark measures p95 latency at 1,000 saves (NFR-PERF-001) and reports before/after delta (NFR-PERF-002)
- Test data is seeded through the API (two readers, 10+ saves for paging, 1,000 saves for performance)
- Each test names the requirement (`FR-`, `SEC-`, `NFR-`) or reference scenario (`RS-`) it verifies
- Test data created by the suite is cleaned up (not leaked into shared datasets)

**Non-Goals:**
- Backend unit/integration tests and e2e (CAP-3)
- Frontend component tests (CAP-7)
- Deployment and rollback runbook (CAP-8)
- Application code changes or defect fixes
- Browser-driven UI automation

## Decisions

- **Test runner:** Jest + axios (sufficient for black-box HTTP; no UI automation needed). Decision: `skip_specs: true` in `.openspec.yaml` — this is tooling only, no spec-level behavior change.
- **Directory structure:** `qa/acceptance/` for black-box API tests (one file per reference scenario or NFR group), `qa/fixtures/` for seed data definitions, `qa/performance/` for latency benchmark. Each test file named by RS/FR/NFR ID for traceability.
- **Seeding through API:** Two readers created via `POST /api/users`, articles via `POST /api/articles`, saves via `POST /api/articles/:slug/save`. The suite seeds its own data before every run — no pre-existing data dependency.
- **Performance seeding:** 1,000 saves created through the API within the test run (sequential, not parallel). This takes ~20-30 seconds but keeps the suite self-contained.
- **Isolation:** Each run uses a clean database or unique prefix per run. Test-created records use discoverable naming convention (`qa-test-<run-id>-<n>`) for cleanup.
- **No pass/fail for NFR-PERF-002:** The tolerance is unapproved. The report measures the delta but does not assert pass/fail.

## Risks / Trade-offs

- **Docker dependency:** The suite needs a running backend against PostgreSQL. If Docker is unavailable, the qa tests cannot run locally. → Mitigation: Document the prerequisite; qa tests are typically run against a deployed environment.
- **Sequential seeding:** 1,000 saves sequentially adds ~20-30 seconds to test time. → Trade-off: Acceptable for a suite that runs infrequently (pre-release gate). Performance measurement is the goal, not CI speed.
- **Black-box coupling:** Tests depend on the API contract. If an endpoint changes (path, params, response shape), tests must update. → Trade-off: This is by design — the qa suite is the contract consumer.

## Migration Plan

Not applicable — this is test infrastructure, not production application code.

## Open Questions

None. The decomposition specifies the reference scenarios, NFR targets and constraints. The API contract is defined by CAP-2's endpoints.
