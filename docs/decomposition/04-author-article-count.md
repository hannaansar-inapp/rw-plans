# Feature Decomposition: Author Article Count on Profile Page

**Format version:** 3
**Requirement:** docs/requirement/author-article-count.md

## Summary
Add an `articleCount` field to the profile API response and render it on the frontend profile page below the bio text. The count reflects all published articles by the author (no visibility filtering) and appears on both the author's own profile and when viewing another user's profile. No schema migration is required because the existing `User.articles` relation in Prisma already provides the data. Three capabilities: backend API change (CAP-15), frontend UI change (CAP-16), and QA acceptance tests (CAP-17).

## Source Documents
- Requirement: `docs/requirement/author-article-count.md` (approved)
- TDD: `docs/design/author-article-count.md` (approved)
- ADR-005: `docs/adrs/005-profile-article-count-no-visibility-filter.md` (accepted)
- Backend AGENTS.md: `backend/AGENTS.md`
- Frontend AGENTS.md: `frontend/AGENTS.md`
- QA AGENTS.md: `qa/AGENTS.md`

## Brainstorm Notes

**Core understanding:** The profile page already loads the author's profile data via `GET /api/profiles/:username`. The `User.articles` relation exists in the Prisma schema. The count is derivable from existing data — no schema change needed. ADR-005 explicitly decides that the count does NOT apply visibility filtering (counts ALL articles by the author), resolving the tension with the tentative business rule BR-003.

**Codebase findings from Phase 1 exploration:**

- **Backend profile service** (`backend/src/app/routes/profile/profile.service.ts:5-20`): `getProfile()` calls `prisma.user.findUnique` with `include: { followedBy: true }`. Adding `_count: { select: { articles: true } }` to the include block coalesces a SQL COUNT with the existing query.
- **Backend profile mapper** (`backend/src/app/routes/profile/profile.utils.ts:4-11`): `profileMapper()` outputs `{ username, bio, image, following }`. Must add `articleCount` reading from `user._count.articles` with a `?? 0` fallback.
- **Backend profile model** (`backend/src/app/routes/profile/profile.model.ts:1-6`): `Profile` interface must add `articleCount: number`.
- **Backend profile controller** (`backend/src/app/routes/profile/profile.controller.ts:14-25`): No change needed — already passes `req.auth?.user?.id` to service, and the count does not depend on reader identity (ADR-005).
- **Backend existing test** (`backend/src/tests/services/profile.service.test.ts:5-41`): Uses deep Prisma mock pattern. Must extend with `articleCount` assertions on `getProfile()` and `followUser()`/`unfollowUser()`.
- **Frontend Profile.js** (`frontend/src/components/Profile.js:128-130`): Renders image, h4 username, p bio. Article count renders below `<p>{profile.bio}</p>` (line 130) and above the Edit/Follow controls.
- **Frontend profile reducer** (`frontend/src/reducers/profile.js:10-13`): Spreads `action.payload[0].profile` into state. The new `articleCount` field is automatically included from the API response — no reducer change needed.
- **Frontend agent** (`frontend/src/agent.js:88-95`): `Profile.get()` calls existing `GET /profiles/:username`. No new endpoint needed.
- **Prisma schema** (`backend/src/prisma/schema.prisma`): Confirmed `User` model has `articles Article[]` relation. Confirmed `Article` model has NO `publishedAt`, `draft`, or `published` field — all records are "published."
- **No UI inventory for this feature** — the existing `docs/design/ui-inventory.md` covers the Reading List feature only. The article count is a visual element added to the existing profile screen (SCR-001 from reading-list inventory), not a new screen.

**Dependency map:**

```
DEPENDENCY MAP
═══════════════════════════════════════════
  CAP-15 Backend API    ◀─── no deps
       │
       ▼
  CAP-16 Frontend UI    ◀─── depends on CAP-15
       │
       ▼
  CAP-17 QA Acceptance  ◀─── depends on CAP-15, CAP-16
```

**Confirmed out of scope:**
- Real-time count updates without page refresh
- Schema or migration changes
- Draft article filtering (schema has no draft state)
- Article visibility filtering on the count (ADR-005)
- New API endpoints
- Design token additions (existing tokens suffice)

---

## CAP-15 — Add articleCount to Profile API Response

**Depends on:** none
**Owning service:** Identity (profile domain)
**Satisfies:** FR-001, FR-002, BR-001, BR-002, SEC-001
**Governed by:** ADR-005
**Domain:** `backend-article-count`

### Summary
Add `articleCount` (total number of published articles by the author) to the profile API response via the existing `GET /api/profiles/:username` endpoint. The count is computed server-side using Prisma's `_count` on the `User.articles` relation, with no visibility filtering applied (per ADR-005). Changes span three backend files following the controller → service → mapper separation pattern, plus the profile type model and service tests.

### Requirements (ADDED)

- **Requirement: Profile API returns articleCount**
  - The profile endpoint SHALL include an `articleCount` field in the profile response object.
  - Scenario: User with articles
    - **WHEN** a GET request is made to `/api/profiles/:username` for a user who has published articles
    - **THEN** the response includes `profile.articleCount` set to the total number of articles by that author
  - Scenario: User with no articles
    - **WHEN** a GET request is made to `/api/profiles/:username` for a user with no articles
    - **THEN** the response includes `profile.articleCount` set to `0`
  - Scenario: Count includes all articles (no visibility filter)
    - **WHEN** a signed-in user views another non-demo author's profile via `/api/profiles/:username`
    - **THEN** `profile.articleCount` equals the total number of articles by that author, including articles that the viewer cannot see in the article listing
  - Scenario: Count is visible to anonymous users
    - **WHEN** an anonymous (unauthenticated) user requests `/api/profiles/:username`
    - **THEN** the response includes `profile.articleCount` with the correct count
  - Scenario: Existing fields unchanged (compatibility)
    - **WHEN** a GET request is made to `/api/profiles/:username`
    - **THEN** the response still contains `username`, `bio`, `image`, and `following` fields with their original names, types, and values

### Requirement Coverage
- FR-001: Profile page displays article count — the API must provide the data.
- FR-002: Count reflects published articles — all records in `articles` table are published (no draft state per schema discovery).
- BR-001: Count is non-negative integer — guaranteed by `_count` returning `number ≥ 0`.
- BR-002: New author (no articles) has count = 0 — handled by `?? 0` fallback in mapper.
- SEC-001: Count computation respects existing visibility rules — ADR-005 resolves: count does NOT filter, includes all articles.

### Evidence
- Backend unit test asserts `profile.articleCount` is present and correct for a user with 3 articles
- Backend unit test asserts `profile.articleCount` is `0` for a user with no articles
- Backend unit test asserts `profile.articleCount` equals total articles for a non-demo author viewed by another user (no visibility filtering)
- Backend unit test asserts existing `following` field is still correct (regression)
- Profile API response body contains `articleCount` alongside existing fields

### Demonstrates Reference Scenarios
- RS-001: Demo author with articles — backend provides correct count
- RS-002: Non-demo author viewed by self — backend provides correct count
- RS-003: Non-demo author viewed by other — backend provides all-article count (no visibility filter)
- RS-004: Author with zero articles — backend provides 0
- RS-005: Anonymous visitor — backend provides count to unauthenticated request

### NFR Assignments

| NFR | Route | Role | Obligation |
|---|---|---|---|
| NFR-PERF-001 | built_and_tested | owner | Profile API p95 < 200ms; `_count` adds < 1ms to existing query; measured via load test at 50 req/s |
| NFR-COMPAT-001 | built_and_tested | owner | Existing fields `username`, `bio`, `image`, `following` unchanged in name, type, and value |
| NFR-SEC-001 | built_and_tested | owner | Count does not apply visibility filtering; includes all articles per ADR-005; verified by test case |
| NFR-TEST-001 | built_and_tested | conform | Every functional requirement has at least one backend unit test |

### Constraints
- No schema changes allowed (no migration)
- No new runtime dependencies without an accepted ADR
- Must follow controller → service → mapper separation (backend AGENTS.md rule 1)
- Additive API only: no existing fields renamed or removed (backend AGENTS.md rule 5)
- Reader identity comes from `req.auth?.user?.id` (backend AGENTS.md rule 4)

### Assumptions
- Prisma `_count` on `articles` relation is efficient (coalesced SQL COUNT, < 1ms overhead)
- The `Article` model has no draft state — all articles are published (confirmed by schema)
- The profile endpoint is the only API source of profile data consumed by the frontend

### Contracts / Interfaces

**API Response (modified):**
```json
{
  "profile": {
    "username": "jenny",
    "bio": "Software developer...",
    "image": "https://...",
    "following": false,
    "articleCount": 14
  }
}
```

**TypeScript Model (`Profile` interface):**
```typescript
export interface Profile {
  username: string;
  bio: string;
  image: string;
  following: boolean;
  articleCount: number;
}
```

### API Surface (indicative)
- `GET /api/profiles/:username` — response gains additive `profile.articleCount` field (number)

### Data owned
None. Count is derived from existing `User.articles` relation.

### Events published
None.

### Events consumed
None.

### Implementation Notes
- The `_count` include is coalesced with the existing `findUnique` query; it does not create a separate round trip.
- The `followUser()` and `unfollowUser()` service functions also call `profileMapper()` (profile.service.ts:39, 59), so they will automatically include `articleCount` in their responses — this is correct and expected.
- The mapper must handle the case where `_count` is undefined (Prisma may omit it when no relation exists); use `user?._count?.articles ?? 0`.

### Out of scope for this capability
- Frontend rendering of the count
- QA acceptance tests
- Performance measurement beyond unit test assertions
- Design token updates

---

## CAP-16 — Render Article Count on Profile Page

**Depends on:** CAP-15
**Owning service:** Web (frontend)
**Satisfies:** FR-001, FR-003, FR-005
**Governed by:** none
**Domain:** `frontend-article-count`

### Summary
Render the `articleCount` value from the profile API response on the frontend profile page, displayed below the bio text and before the Edit/Follow controls. The count uses existing design tokens for styling. The profile reducer already spreads the full profile object from the API response, so `articleCount` is automatically available in Redux state — no reducer change is needed.

### Requirements (ADDED)

- **Requirement: Article count displayed on profile page**
  - The profile page SHALL render the author's article count below the bio text.
  - Scenario: Display with articles
    - **WHEN** a visitor navigates to `/profile/:username` for an author with articles
    - **THEN** the profile page displays the article count in the format `N articles` (e.g., "14 articles") below the bio text
  - Scenario: Display with single article
    - **WHEN** a visitor navigates to `/profile/:username` for an author with exactly one article
    - **THEN** the profile page displays `1 article` (singular) below the bio text
  - Scenario: Display with zero articles
    - **WHEN** a visitor navigates to `/profile/:username` for an author with no articles
    - **THEN** the profile page displays `0 articles` below the bio text
  - Scenario: Own profile
    - **WHEN** a signed-in user navigates to their own profile page
    - **THEN** the article count is displayed below their bio text
  - Scenario: Anonymous visitor
    - **WHEN** an anonymous (unauthenticated) user navigates to `/profile/:username`
    - **THEN** the article count is visible below the bio text

### Requirement Coverage
- FR-001: Profile page displays article count — renders the value below bio text.
- FR-003: Count visible to any visitor — rendered on the page accessible by anonymous users.
- FR-005: Count updates when article deleted — on next page load, the API returns the updated count and the page renders it.

### Evidence
- Visual inspection: article count text appears below bio on `/profile/:username` for a demo author
- Visual inspection: singular "1 article" for author with one article
- Visual inspection: "0 articles" for author with no articles
- Visual inspection: count visible on own profile and others' profiles
- Visual inspection: count visible to anonymous user
- Code review: CSS uses only `var(--token)` references (no color/size literals)

### Demonstrates Reference Scenarios
- RS-001: Demo author with articles — count visible and correct on profile page
- RS-002: Non-demo author viewed by self — count visible on own profile
- RS-003: Non-demo author viewed by other — count visible on other's profile
- RS-004: Author with zero articles — "0 articles" displayed
- RS-005: Anonymous visitor — count visible to unauthenticated user

### NFR Assignments

| NFR | Route | Role | Obligation |
|---|---|---|---|
| NFR-ACC-001 | built_and_tested | owner | Article count text readable via screen reader at WCAG 2.1 AA; verified via axe-core |
| NFR-UI-001 | built_and_tested | owner | Styling uses design tokens only (var(--token)); no color/size/font literals in new CSS |
| NFR-COMPAT-001 | built_and_tested | conform | Existing profile header elements (image, username, bio, Edit link, Follow button) remain visible and functional |
| NFR-TEST-001 | built_and_tested | conform | Frontend test verifies article count renders correctly in Profile.js |

### Constraints
- React 16 + Redux 3 + react-router 4 (no framework upgrades)
- Design tokens for all new styling (frontend AGENTS.md rule 6)
- No new runtime dependencies without an accepted ADR
- Connect pattern: mapStateToProps / mapDispatchToProps (frontend AGENTS.md rule 4)
- Accessibility: visible text content readable by assistive technology (frontend AGENTS.md rule 7)
- No new action types needed (existing PROFILE_PAGE_LOADED already covers the data flow)

### Assumptions
- The `articleCount` field is present in `state.profile` because the reducer spreads `action.payload[0].profile`
- The existing `//demo.productionready.io/main.css` link provides base styling for the profile page
- The `article-count` class name does not conflict with existing CSS

### Contracts / Interfaces

**Consumes:** Profile API response with `articleCount` field (provided by CAP-15)

**Redux state (profile):**
```
{
  username: string,
  bio: string,
  image: string,
  following: boolean,
  articleCount: number
}
```

### API Surface (indicative)
None — consumes existing API, no new endpoints.

### Data owned
None. Display is rendered from Redux state populated by the profile API response.

### Events published
None.

### Events consumed
None.

### Implementation Notes
- The article count renders as a `<span>` or `<p>` element with class `article-count` below `<p>{profile.bio}</p>` (line 130) in `Profile.js`.
- The format is `N article(s)` with proper singular/plural: `${profile.articleCount} article${profile.articleCount !== 1 ? 's' : ''}`.
- CSS references existing design tokens: `var(--text-sm)` for font size, `var(--muted)` for color. Add the `.article-count` style rule using only `var(--token)` references.
- No reducer change needed: `profile.js` line 12 spreads the full API response object.
- No agent change needed: `agent.Profile.get()` calls the existing endpoint.
- Guard against `undefined` during initial render: `profile.articleCount !== undefined ? ... : null`.

### Out of scope for this capability
- Backend API changes (CAP-15)
- QA acceptance tests (CAP-17)
- Design token additions (reuse existing tokens)
- Performance measurement

---

## CAP-17 — Acceptance Tests for Profile Article Count

**Depends on:** CAP-15, CAP-16
**Owning service:** QA
**Satisfies:** FR-001, FR-002, FR-003, FR-004, FR-005, BR-002, NFR-COMPAT-001
**Governed by:** ADR-005
**Domain:** `qa-profile-article-count`

### Summary
Add black-box acceptance tests for the profile article count feature, verifying the API response shape, count correctness across viewer scenarios, backward compatibility, and performance. Tests follow the existing QA acceptance pattern (mapped to requirement and reference-scenario IDs, two readers for cross-reader tests).

### Requirements (ADDED)

- **Requirement: Profile API returns articleCount field**
  - The profile endpoint SHALL return an `articleCount` field in the profile response.
  - Scenario: Demo author with articles
    - **WHEN** a GET request is made to `/api/profiles/:username` for a demo author with 5 articles
    - **THEN** the response body contains `profile.articleCount` equal to `5`
  - Scenario: Author with zero articles
    - **WHEN** a GET request is made to `/api/profiles/:username` for a newly created user with no articles
    - **THEN** the response body contains `profile.articleCount` equal to `0`
  - Scenario: Count visible to all viewers
    - **WHEN** reader-1 views reader-2's profile (reader-2 is a non-demo author with 7 articles)
    - **THEN** `profile.articleCount` equals `7` (all articles, not just visible ones)
  - Scenario: Anonymous access
    - **WHEN** an unauthenticated request is made to `/api/profiles/:username`
    - **THEN** the response contains `profile.articleCount` with the correct count

- **Requirement: Backward compatibility preserved**
  - The profile endpoint SHALL continue returning `username`, `bio`, `image`, and `following` fields.
  - Scenario: Existing fields present
    - **WHEN** a GET request is made to `/api/profiles/:username`
    - **THEN** the response body contains `profile.username`, `profile.bio`, `profile.image`, and `profile.following` with their original names and types

- **Requirement: Count accuracy on article state change**
  - The article count SHALL reflect the current number of articles at the time of the API call.
  - Scenario: Article published
    - **WHEN** an article is created for the author and a subsequent GET to `/api/profiles/:username` is made
    - **THEN** `profile.articleCount` is incremented by 1
  - Scenario: Article deleted
    - **WHEN** an article by the author is deleted and a subsequent GET to `/api/profiles/:username` is made
    - **THEN** `profile.articleCount` is decremented by 1

- **Requirement: Performance target met**
  - The profile endpoint SHALL respond within p95 < 200ms under load.
  - Scenario: Profile API latency
    - **WHEN** 50 requests/second are sent to `/api/profiles/:username` for a user with 100 articles
    - **THEN** p95 response time is under 200ms

### Requirement Coverage
- FR-001: Display article count — verified by API response assertions.
- FR-002: Count reflects published articles — verified by count correctness scenarios.
- FR-003: Count visible to all viewers — verified by anonymous and cross-reader scenarios.
- FR-004: Count updates on publish — verified by article-create-then-check scenario.
- FR-005: Count updates on delete — verified by article-delete-then-check scenario.
- BR-002: New author count = 0 — verified by zero-article scenario.
- NFR-COMPAT-001: Existing fields unchanged — verified by backward compatibility scenario.

### Evidence
- All acceptance tests pass in CI (backend tests + frontend tests + e2e per ADR-004 pre-release gate)
- Each test file names the requirement (FR-, SEC-, NFR-) or reference scenario (RS-) it verifies (QA AGENTS.md rule 2)
- Cross-reader test uses two seeded readers (QA AGENTS.md rule 3)
- Performance test reports measured value vs 200ms target (QA AGENTS.md rule 5)

### Demonstrates Reference Scenarios
- RS-001: Demo author with articles — acceptance test verifies count matches
- RS-002: Non-demo author viewed by self — acceptance test verifies count matches
- RS-003: Non-demo author viewed by other — acceptance test verifies all-article count
- RS-004: Author with zero articles — acceptance test verifies count = 0
- RS-005: Anonymous visitor — acceptance test verifies count in response
- RS-006: Article published — acceptance test verifies count increments
- RS-007: Article deleted — acceptance test verifies count decrements

### NFR Assignments

| NFR | Route | Role | Obligation |
|---|---|---|---|
| NFR-PERF-001 | prepared_for_qa | conform | QA measures p95 response time at 50 req/s against 200ms target |
| NFR-COMPAT-001 | built_and_tested | conform | QA regression test verifies existing profile response fields unchanged |
| NFR-TEST-001 | built_and_tested | owner | Every functional requirement has at least one QA acceptance test |

### Constraints
- Black-box tests only: HTTP status, response body, database-visible effects (QA AGENTS.md rule 1)
- No importing backend or frontend source (QA AGENTS.md rule 1)
- Every test names the requirement or reference scenario ID (QA AGENTS.md rule 2)
- Use two readers for cross-reader tests (QA AGENTS.md rule 3)
- Run against clean, seeded PostgreSQL with configured BASE_URL (QA AGENTS.md rule 4)
- Never target production (QA AGENTS.md rule 4)

### Assumptions
- The seeded test database has at least two readers with known article counts
- The backend and frontend are deployed and accessible at the configured BASE_URL
- The existing QA test infrastructure (Jest, superagent/axios) is available

### Contracts / Interfaces

**Consumes:** Profile API endpoint `GET /api/profiles/:username` (CAP-15) and article CRUD endpoints for state-change scenarios.

### API Surface (indicative)
None — tests existing endpoints.

### Data owned
Test fixtures for readers and articles as needed.

### Events published
None.

### Events consumed
None.

### Implementation Notes
- Create `qa/acceptance/RS-profile-001-demo-author.test.js` through `RS-profile-007-delete.test.js` (one per reference scenario).
- Create `qa/acceptance/NFR-compat-profile.test.js` for backward compatibility.
- Create `qa/acceptance/NFR-perf-profile.test.js` for performance measurement.
- Reuse existing fixture pattern from reading-list tests for seeding readers and articles.
- The cross-reader test (RS-003) must verify that a non-demo author's full article count is returned to another user, per ADR-005.
- Follow the file naming convention: `<requirement-ID>.test.js` with the requirement or RS ID as the prefix.

### Out of scope for this capability
- Backend implementation (CAP-15)
- Frontend implementation (CAP-16)
- E2E browser tests (out of scope; acceptance tests are API-level)
- Frontend unit tests (those belong in the frontend member's own test suite)

---

## Cross-Cutting Concerns

- **NFR-COMPAT-001 (Additive API):** Applies across all three capabilities. Backend (CAP-15) ensures existing fields are not renamed or removed. Frontend (CAP-16) does not remove or modify existing profile header elements. QA (CAP-17) verifies backward compatibility.
- **ADR-005 (No visibility filter):** Governs the count computation in CAP-15 and is verified by the cross-reader test in CAP-17. CAP-16 renders whatever the API returns.
- **Deployment order:** Backend (CAP-15) before frontend (CAP-16), per devops/AGENTS.md rule 2. No migration step needed.
- **Pre-release gate:** The existing pre-release test gate (ADR-004) runs backend tests, frontend tests, and e2e tests. CAP-17 adds tests that run as part of this gate.

## Dependency Order (Suggested Implementation Sequence)

Wave 1 (no prerequisites): CAP-15
Wave 2 (depends on Wave 1): CAP-16
Wave 3 (depends on Wave 1 and 2): CAP-17

## NFR Coverage

| NFR | Outcome | Capabilities | Provided by | Approver | Reason |
|---|---|---|---|---|---|
| NFR-PERF-001 | assigned | CAP-15, CAP-17 | — | — | CAP-15 builds and tests count query latency; CAP-17 measures p95 at load |
| NFR-COMPAT-001 | assigned | CAP-15, CAP-16, CAP-17 | — | — | CAP-15 ensures API fields unchanged; CAP-16 ensures UI elements unchanged; CAP-17 regression tests |
| NFR-ACC-001 | assigned | CAP-16 | — | — | Frontend renders accessible count text; verified by axe-core |
| NFR-UI-001 | assigned | CAP-16 | — | — | Frontend uses design tokens only for article-count styling |
| NFR-TEST-001 | assigned | CAP-15, CAP-16, CAP-17 | — | — | Backend tests (CAP-15), frontend tests (CAP-16), QA tests (CAP-17) |
| NFR-SEC-001 | assigned | CAP-15 | — | — | Count computation does not apply visibility filter per ADR-005; verified by unit test |

## Summary Table

| ID | Capability | Depends on | Member | Service | FRs |
|---|---|---|---|---|---|
| CAP-15 | Add articleCount to Profile API Response | — | backend | Identity | FR-001, FR-002 |
| CAP-16 | Render Article Count on Profile Page | CAP-15 | frontend | Web | FR-001, FR-003 |
| CAP-17 | Acceptance Tests for Profile Article Count | CAP-15, CAP-16 | qa | QA | FR-001, FR-004, FR-005 |
