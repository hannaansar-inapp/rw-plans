## Context

The frontend member uses `react-scripts` 1.1.1 (bundled Jest 20) with existing `react-dom/test-utils`-based component tests (CAP-6). CAP-4 through CAP-6 added `SaveToggle`, `ReadingList`, reading-list reducer, and page-lifecycle actions — all tested with the existing pattern: ReactDOM.render + mock store + MemoryRouter + Provider. `enzyme` was installed as a devDependency but is not used. The test harness works; CAP-7 extends it with additional test files and adds a CI workflow.

## Goals / Non-Goals

**Goals:**
- Add component tests for `SaveToggle` covering all states and error guards.
- Add reducer tests for `readingList`, `articleList` and `article` covering error-action guards.
- Record an accessibility check for the new reading-list controls.
- Add a minimal GitHub Actions CI workflow for the `frontend` member.

**Non-Goals:**
- Toolchain or framework upgrades (RISK-005).
- Backend tests or backend CI (CAP-3).
- Performance or acceptance tests (CAP-9).
- Fixing untested behaviour outside the reading-list feature.
- Cypress/Playwright E2E (the e2e journey is API-level in CAP-3).

## Decisions

1. **Test renderer**: Continue using `react-dom/test-utils` (ReactDOM.render). The CAP-6 component tests prove it works for our needs. No axe-core integration; accessibility is a manual keyboard/screen-reader check recorded in notes.
2. **File placement**: Tests alongside components (`*.test.js`) and reducers, matching the CAP-6 pattern (`ReadingList.test.js`, `reading-list.test.js`).
3. **CI workflow**: Single GitHub Actions workflow in `.github/workflows/ci.yml`: checkout, Node 16 setup, `npm ci`, `npm test -- --watchAll=false`, `npm run build`. Runs on push to `dev` and pull requests targeting `dev`.
4. **Error guard tests**: Dispatch the same action with `error: true` and assert state is unchanged, using the existing promise middleware pattern documented in `src/middleware.js`.

## Risks / Trade-offs

- [Jest 20 limitations] → The toolchain cannot be upgraded (RISK-005). If a test pattern fails, it is documented and escalated, not worked around with a new framework.
- [No automated accessibility] → `react-scripts` 1.1.1 cannot run axe-core on ReactDOM.render output. A manual check is recorded; automated a11y is a future concern.
