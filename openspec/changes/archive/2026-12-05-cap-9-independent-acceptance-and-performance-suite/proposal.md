## Why

The reading-list feature needs independent, black-box acceptance and performance verification that exercises the running application without importing backend or frontend source. This suite validates the full end-to-end contract: reference scenarios RS-001 through RS-012, security and privacy checks, data integrity, compatibility and performance NFRs. It is the definitive evidence that the feature works as specified before release.

## What Changes

- Create `qa/package.json` with Jest + axios test runner (greenfield: first capability in qa member)
- Create `qa/README.md` documenting `BASE_URL` and PostgreSQL prerequisites
- Create `qa/fixtures/` — seed scripts for two readers, 10+ saved articles and 1,000-save performance dataset
- Create `qa/acceptance/` — black-box API tests mapped to RS-001 through RS-012, SEC-001/002/003, NFR-PRIV-001, NFR-DATA-001, NFR-COMPAT-001
- Create `qa/performance/` — p95 latency benchmark for 1,000-save reader (NFR-PERF-001/NFR-PERF-002)
- Each test names the requirement (`FR-`, `SEC-`, `NFR-`) or reference scenario (`RS-`) it verifies
- Performance reports measured values; does not invent pass/fail verdict for unapproved tolerance

## Capabilities

### New Capabilities

- `qa-reading-list-acceptance`: Black-box acceptance test suite for reading-list reference scenarios, security checks, data integrity and compatibility — no application source imports

### Modified Capabilities

None. This is a test harness and suite, not an application behavior change.

## Impact

- **Member:** qa (separate git repository)
- **Runtime dependency:** Jest + axios (test-only; no application code change)
- **API:** Consumes three reading-list endpoints and article endpoints from CAP-2; no new endpoints
- **Database:** Uses clean seeded PostgreSQL (not production); test data is disposable
- **Requirement IDs:** FR-001 through FR-010; SEC-001/002/003; NFR-PERF-001/002, NFR-PRIV-001, NFR-DATA-001, NFR-COMPAT-001, NFR-TEST-001
- **Governing ADRs:** none
- **Out of scope:** Backend unit/e2e tests (CAP-3), frontend component tests (CAP-7), deployment runbook (CAP-8), application code changes, defect fixes
