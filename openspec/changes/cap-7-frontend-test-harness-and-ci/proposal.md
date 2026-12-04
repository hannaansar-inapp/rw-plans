## Why

The reading-list feature (CAP-4 through CAP-6) added new UI components and Redux reducers without corresponding automated tests. FR-004, FR-006 and FR-010 require that every functional requirement is covered by an automated test and that tests run before release. A working frontend test harness and CI workflow are needed to verify the new code and prevent regressions.

## What Changes

- Add component tests for `SaveToggle` (signed-in states, pending, error) and `ReadingList` (empty, populated, removal, signed-out).
- Add reducer tests for `readingList`, `articleList` and `article` covering `READING_LIST_ADDED` and `READING_LIST_REMOVED` error guards.
- Record an accessibility check (keyboard/screen-reader) for the new controls.
- Add a minimal GitHub Actions CI workflow for the `frontend` member: `npm test` and `npm run build` on pull requests.
- **No toolchain upgrade**: `react-scripts` 1.1.1 and React 16.3 are kept as-is.

## Capabilities

This change adds tooling (tests and CI). No spec-level behavior is introduced or modified.
The `.openspec.yaml` sets `skip_specs: true`.

## Impact

- **Affected code**: `frontend/src/components/SaveToggle.test.js`, `frontend/src/components/ReadingList.test.js`, `frontend/src/reducers/reading-list.test.js`, `frontend/.github/workflows/ci.yml`.
- **Dependencies**: `enzyme` and `enzyme-adapter-react-16` as devDependencies (already installed by CAP-6 for potential testing).
- **CI**: New `.github/workflows/ci.yml` in the `frontend` member.
- **Governed by**: ADR-004 (failure logging and pre-release test gate).
- **Out of scope**: Backend tests and CI (CAP-3), performance tests (CAP-9), toolchain upgrades, fixing unrelated untested code.
