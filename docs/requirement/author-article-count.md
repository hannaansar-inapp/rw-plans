# End-to-End Discovery and Requirements Baseline: Author Article Count on Profile Page

**Date:** 2026-12-24
**Codebase:** existing (brownfield)
**Workspace:** Realworld (backend, frontend, devops, qa)
**Store:** rw-plans (C:/rw/Realworld/rw-plans)

---

## 1. Business Context and Goal

### 1.1 What is being built

Add an article count to the author's profile page, so any visitor can see how many articles the author has published. The count appears on the existing `/profile/:username` page and reflects the number of published articles associated with that author.

### 1.2 Why it matters

The requirement source is minimal: *"Show the author's article count on their profile page"*. This is a lightweight enhancement to an existing feature. The profile page already loads the author's articles via `Agent.Articles.byAuthor()` on mount (Frontend, `Profile.js`). The backend already has a `User.articles` relation in the Prisma schema. The count is **derivable from existing data** — no new persistence layer is needed.

### 1.3 Success criteria

A visitor navigates to `/profile/:username` and sees the number of articles that author has published, displayed in a visible and readable way. The count updates when the author publishes or removes an article (subject to NFR decisions below).

---

## 2. Current State (Brownfield Baseline)

### 2.1 Profile Page (Frontend)

**File:** `frontend/src/components/Profile.js` (lines 1-170)

The current profile page:
- Loads on `componentDidMount` via two API calls:
  - `Agent.Profile.get(username)` → dispatches `LOAD_PROFILE` → populates `state.profile`
  - `Agent.Articles.byAuthor(username, limit, page)` → dispatches `LOAD_ARTICLES` → populates `state.articles`
- Renders profile header with:
  - Author's profile image (`profile.image`)
  - Author's username (`profile.username`)
  - Author's bio (`profile.bio`)
  - Follow/Unfollow button (signed-in users only, based on `profile.following`)
  - "Edit Profile" link (when viewing own profile)
- Renders the article list below the header (via `ArticleList` component)
- **No article count is displayed** — but the `state.articles.articles` array is already loaded and contains the articles

### 2.2 Profile API (Backend)

**Files:**
- `backend/src/app/routes/profile/profile.controller.ts` — routes and auth middleware
- `backend/src/app/routes/profile/profile.service.ts` — Prisma queries and business logic
- `backend/src/app/routes/profile/profile.utils.ts` — mapper (response shaping)
- `backend/src/app/routes/profile/profile.model.ts` — TypeScript types

**Current API contract:**
- `GET /api/profiles/:username` — returns `{ profile: { username, bio, image, following } }`
- `GET /api/users/:username/profile` — same response shape
- Auth: `auth.optional` (anonymous users can view profiles)

**Mapper output (`profile.utils.ts`):**
```typescript
export const profileMapper = (profile: { username: string; bio: string | null; image: string | null; following: boolean }) => ({
  username: profile.username,
  bio: profile.bio,
  image: profile.image,
  following: profile.following,
});
```

### 2.3 Database Schema

**File:** `backend/src/prisma/schema.prisma`

The `User` model already has:
```prisma
model User {
  id         Int      @default(autoincrement()) @id
  username   String   @unique
  email      String   @unique
  password   String
  bio        String?
  image      String?
  demo       Boolean  @default(false)
  articles   Article[]
  // ... (followedBy, readingListEntries from reading-list feature)
}
```

The `User.articles Article[]` relation is **already defined** and **already populated**. The article count is derivable via `prisma.user.findUnique(...)._count.articles` or by counting the loaded `articles` relation. **No schema change is needed.**

### 2.4 Frontend State Management

**Files:**
- `frontend/src/reducers/profile.js` — profile state reducer
- `frontend/src/reducers/article.js` — article state reducer
- `frontend/src/agent.js` — HTTP client
- `frontend/src/constants/actionTypes.js` — action type constants

The profile reducer handles `LOAD_PROFILE` (and `UNLOAD_PROFILE`). The article reducer handles `LOAD_ARTICLES` (and `UNLOAD_ARTICLES`). Both are already dispatched when the profile page mounts. The `state.profile` shape is `{ username, bio, image, following }`.

### 2.5 Existing Tests

**Backend:** `backend/src/tests/services/profile.service.test.ts` — tests `getProfile`, `followUser`, `unfollowUser` with deep Prisma mock

**QA:** `qa/acceptance/` — 14 test files for reading-list feature, mapped to reference scenarios (`RS-001` through `RS-010`) and security/NFR checks. Black-box HTTP tests against running backend.

### 2.6 Existing ADRs and Patterns (for reference)

The Reading List feature established the following accepted patterns:
- **ADR-001**: Explicit storage model with composite key and cascade FKs
- **ADR-002**: Additive-only migration with paired `down.sql`
- **ADR-003**: API shape and new response field on existing article responses
- **ADR-004**: Failure logging and pre-release test gate

Key patterns relevant to this feature:
- **Additive API only** (`AGENTS.md` rule 3, `NFR-COMPAT-001`): new response fields are permitted; existing fields must not be renamed or removed
- **Controller → Service → Mapper** separation (`AGENTS.md` rule 1): new profile field should flow through all three layers
- **No user id from path/body** (`AGENTS.md` rule 4): reader identity comes from `req.auth?.user?.id`
- **QA test structure**: black-box tests in `qa/acceptance/`, named after requirement IDs, using seeded data via fixtures

---

## 3. Functional Requirements

### 3.1 Requirements Elicitation

| ID | Requirement | Status | Source | Notes |
| --- | --- | --- | --- | --- |
| FR-001 | Profile page displays the author's article count | **Open** | source statement | Count must appear somewhere on `/profile/:username` |
| FR-002 | Article count reflects the number of published articles by the author | **Open** | source statement (implied) | Does "article count" mean published only, or all articles including drafts? |
| FR-003 | Article count is visible to any visitor (signed-in or anonymous) | **Open** | source statement (implied) | Profile page is already viewable by anonymous users; need to confirm count is included for them |
| FR-004 | Article count updates when the author publishes a new article | **Open** | implied by "count" semantics | Does it update in real-time, or on next page load? |
| FR-005 | Article count updates when the author deletes an article | **Open** | implied by "count" semantics | Does count reflect deleted articles until next page load? |

### 3.2 Detailed Requirements

#### FR-001: Display article count on profile page

**Description:** The `/profile/:username` page shows the number of articles authored by the profile's owner.

**Current state:** The profile header shows image, username, bio, follow button, and edit link. No count.

**Target state:** The profile header (or adjacent area) shows the article count.

**Open decisions:**
- **Placement:** Where exactly? (e.g., beside username, beside bio, in article list header, as part of stats row)
- **Label:** "N articles", "N article(s)", "Articles: N", or just the number?
- **Own vs other profiles:** Does the count appear on my own profile page as well as others'? (Source does not clarify)

#### FR-002: Count reflects published articles

**Description:** The count represents the number of articles the author has published.

**Open decisions:**
- **Published only vs all:** The existing `Article` model has a `title`, `description`, `body`, `slug`, `tagList`, `createdAt`, `updatedAt`, `publishedAt`? Need to check if draft state exists. The current schema may not distinguish published from draft.
- **Visibility filter:** Does the count include articles that the author has but are invisible to other users? (Existing visibility rule: demo=true authors or the reader themselves)

#### FR-003: Count visible to all viewers

**Description:** Any visitor to the profile page sees the count.

**Current state:** The profile page is viewable by anonymous users (`auth.optional`). The profile API returns `{username, bio, image, following}` to everyone.

**Implication:** The count should be added to the same API response, visible to anonymous users.

#### FR-004 / FR-005: Count accuracy on article state change

**Description:** The count reflects the current number of articles at the time of viewing.

**Open decisions:**
- **Real-time vs lazy:** The count is computed on each profile API call (lazy, always accurate). No caching is needed or proposed.
- **Push update:** Does the frontend update the count without a page refresh when an article is published/deleted? (Not specified; likely not needed for this lightweight feature)

---

## 4. Business Rules

| ID | Rule | Status | Source |
| --- | --- | --- | --- |
| BR-001 | Article count is non-negative integer | **Confirmed** | mathematical fact |
| BR-002 | A new author (no articles) has count = 0 | **Confirmed** | implied by count semantics |
| BR-003 | Count uses the same visibility rule as article listing | **Tentative** | follows existing BR-005 from reading-list | When viewing another user's profile, only articles visible to the viewer count |
| BR-004 | Count is additive — it does not replace or modify existing profile fields | **Confirmed** | `AGENTS.md` rule 3, `NFR-COMPAT-001` |

---

## 5. Non-Functional Requirements

| ID | Category | Requirement | Status | Source |
| --- | --- | --- | --- | --- |
| NFR-PERF-001 | Performance | Profile API response time with count should not exceed existing p95 + acceptable margin | **Open** | No target stated; need to elicit |
| NFR-PERF-002 | Performance | Computing the count should not add more than X ms to the profile API call | **Open** | No target stated; need to elicit |
| NFR-COMPAT-001 | Compatibility | Existing profile response fields must not be renamed or removed | **Confirmed** | `AGENTS.md` rule 3; established by Reading List |
| NFR-ACC-001 | Accessibility | Article count in profile header is readable via assistive technology | **Open** | No target stated; WCAG 2.1 AA is pattern from reading-list (DEC-003, proposed not approved) |
| NFR-UI-001 | UI | Article count placement and styling follows the design system tokens | **Open** | `frontend/AGENTS.md` rule 6: design tokens for new styles |
| NFR-TEST-001 | Testability | Every functional requirement has at least one automated test | **Tentative** | Follows pattern from reading-list NFR-TEST-001 |
| NFR-SEC-001 | Security | Count computation respects existing visibility rules (no article data leak) | **Open** | Need to confirm |

---

## 6. Security and Privacy

### 6.1 Current Security Model

- Profile API uses `auth.optional` — accessible to signed-in and anonymous users
- Reader identity (for `following` field) comes from `req.auth?.user?.id`
- Article visibility: only articles by authors with `demo=true` or the reader's own articles are shown (existing rule from `article.service.ts`)

### 6.2 Security Considerations

| ID | Concern | Status | Assessment |
| --- | --- | --- | --- |
| SEC-001 | Count should not reveal information about articles the viewer should not see | **Open** | If BR-003 applies (visibility filter), then cross-reader count must respect visibility. If count is just "total published by author" regardless of visibility, then SEC-001 may not apply |
| SEC-002 | No new auth boundary needed | **Confirmed** | Count is part of existing `auth.optional` profile endpoint |
| SEC-003 | Count computation must not expose article content | **Confirmed** | A count is a number; it does not expose article body, title, or description |

### 6.3 Privacy Considerations

| ID | Concern | Status | Assessment |
| --- | --- | --- | --- |
| PRIV-001 | Article count is public information | **Open** | Source implies this (profile page is public), but need to confirm whether a user can choose to hide their article count |
| PRIV-002 | Count does not leak personal data | **Confirmed** | A number is not personally identifiable |

---

## 7. Data and Architecture

### 7.1 Data Flow (Current)

```
Browser → GET /api/profiles/:username → ProfileController → ProfileService.getProfile()
  → Prisma.user.findUnique({ where: { username } })
  → ProfileMapper → { username, bio, image, following }
  → Browser → Redux (LOAD_PROFILE) → Profile.js render
```

Separately:
```
Browser → GET /api/articles?author=:username → ArticleController → ArticleService.getArticles()
  → Prisma.article.findMany({ where: { author: { username } } })
  → ArticleMapper → { articles: [...], articlesCount: N }
  → Browser → Redux (LOAD_ARTICLES) → ArticleList render
```

### 7.2 Data Flow (Target — to be confirmed by Architect)

The article count can be derived in one of several ways:
1. **In the profile API response** — add `_count` to the Prisma query in `getProfile()`, add `articleCount` to the mapper output
2. **In the frontend** — compute from the `articles` array already loaded by `Agent.Articles.byAuthor()` (but this is only the current page's articles, not the total)
3. **Hybrid** — profile API returns `articlesCount` from the article list response (already includes `articlesCount` field)

**Key observation:** The article list endpoint `GET /api/articles?author=:username` already returns `{ articles: [...], articlesCount: N }` where `articlesCount` is the total count. This is **already available** and could be reused. However, the profile page currently does not surface this count in the UI.

### 7.3 Schema Impact

**No schema change needed.** The `User.articles` relation already exists. A `_count` query on this relation is sufficient.

---

## 8. Integration Points

| ID | Integration | Direction | Status | Notes |
| --- | --- | --- | --- | --- |
| INT-001 | Profile API (backend) → Profile Page (frontend) | Existing | **Confirmed** | Already connected; count added to existing response |
| INT-002 | Article list API (backend) → Profile Page (frontend) | Existing | **Confirmed** | Already connected; `articlesCount` is already available in response |
| INT-003 | Profile Page (frontend) → Design tokens (CSS) | Existing | **Confirmed** | `frontend/src/design-system/conduit-tokens.css` already exists |

---

## 9. Dependencies

| ID | Dependency | Type | Status | Notes |
| --- | --- | --- | --- | --- |
| DEP-001 | Existing profile API endpoint | Internal | **Available** | `GET /api/profiles/:username` exists and works |
| DEP-002 | Existing article list API | Internal | **Available** | `GET /api/articles?author=` exists and returns `articlesCount` |
| DEP-003 | Prisma `User.articles` relation | Internal | **Available** | Already defined in schema |
| DEP-004 | Frontend Redux state and reducers | Internal | **Available** | `profile` reducer and `articles` reducer exist |
| DEP-005 | UI design decision (visual placement) | External | **Open** | Must be provided or generated before implementation |

---

## 10. Operational and Deployment Considerations

| ID | Consideration | Status | Notes |
| --- | --- | --- | --- |
| OPS-001 | No migration needed | **Confirmed** | No schema change; count is computed from existing data |
| OPS-002 | Deployment order follows existing pattern | **Tentative** | Backend before frontend (per `devops/AGENTS.md` rule 2) |
| OPS-003 | Rollback is straightforward | **Confirmed** | Additive field; reverting means removing the field from mapper and UI |
| OPS-004 | No CI/CD change needed | **Confirmed** | Uses existing test command and release gate from ADR-004 |

---

## 11. Assumptions

| ID | Assumption | Risk if Wrong | Status |
| --- | --- | --- | --- |
| ASM-001 | The `Article` model does not have a draft state — all articles are "published" | Count may need to filter by `publishedAt` if drafts exist | **High** | Check schema; if draft state exists, this changes the requirement |
| ASM-002 | The profile API `getProfile()` is the only source of profile data for the frontend | If another endpoint or component loads profile data, it may need the count too | **Medium** | Profile.js uses `Agent.Profile.get()`; other components may not |
| ASM-003 | The `articlesCount` from the article list response is the total count, not page count | If it is page count, it cannot be used directly | **Medium** | Need to verify `article.service.ts` implementation |
| ASM-004 | The article count is visible on all profiles, including the user's own | If own profile is treated differently, scope changes | **Low** | Source does not distinguish |
| ASM-005 | No caching layer exists between the backend and database | If a cache exists, count staleness becomes a concern | **Low** | No evidence of caching in current codebase |
| ASM-006 | The existing article visibility rule (demo=true or self) applies to the count | If count shows all articles regardless of visibility, that's a different requirement | **Medium** | Need to confirm with product owner |

---

## 12. Risks

| ID | Risk | Likelihood | Impact | Mitigation | Status |
| --- | --- | --- | --- | --- | --- |
| RISK-001 | Article count shows draft articles that should be private | **Medium** | **High** | Verify if Article model has publishedAt/draft state; filter accordingly | **Open** — depends on ASM-001 |
| RISK-002 | Count computation adds noticeable latency to profile API | **Low** | **Medium** | Use Prisma `_count` (efficient); measure during QA | **Monitored** |
| RISK-003 | Frontend article list `articlesCount` is page count, not total | **Medium** | **Medium** | Verify in `article.service.ts`; if so, use profile API instead | **Open** — depends on ASM-003 |
| RISK-004 | Visual placement requires significant UI changes or design tokens update | **Low** | **Low** | Reuse existing tokens; minimal layout change | **Open** — depends on UI decision |
| RISK-005 | Cross-reader visibility conflict (count reveals article existence) | **Low** | **Medium** | Apply existing visibility filter to count | **Open** — depends on SEC-001 |

---

## 13. Decision Register

| ID | Decision | Status | Rationale | Made By |
| --- | --- | --- | --- | --- |
| DEC-001 | Add article count to profile API response (additive field) | **Proposed** | Follows controller→service→mapper pattern; minimal change | Architect |
| DEC-002 | No schema migration needed | **Confirmed** | `User.articles` relation already exists | Architect |
| DEC-003 | Use Prisma `_count` for efficient count query | **Proposed** | Standard Prisma pattern; avoids loading full array | Architect |
| DEC-004 | Visual placement and styling | **Open** | Requires UI design decision | UX / Product Owner |
| DEC-005 | Whether count applies to own profile vs others only | **Open** | Source does not specify | Product Owner |
| DEC-006 | Whether count respects article visibility rules | **Open** | Security/privacy implication | Product Owner / Security |
| DEC-007 | Count update strategy (lazy on page load vs real-time) | **Proposed: lazy** | Simplest approach; matches existing page-load pattern | Architect |

---

## 14. Per-Workstream Readiness

| Workstream | Readiness | Blockers | Notes |
| --- | --- | --- | --- |
| **Architecture** | Conditionally Ready | DEC-004 (UI placement), DEC-005 (viewer scope), DEC-006 (visibility filter), ASM-001 (draft state) | Data model and API approach are clear; UI and visibility decisions are open |
| **UX** | Not Ready | DEC-004 (visual placement and label not decided) | Cannot proceed until visual placement is decided; no UI design provided or generated |
| **Backend Development** | Conditionally Ready | DEC-004 (placement affects which API to modify), ASM-001 (draft state), ASM-003 (articlesCount semantics) | Controller→service→mapper pattern is clear; count computation is straightforward |
| **Frontend Development** | Conditionally Ready | DEC-004 (where to render), DEC-005 (own vs other profiles), NFR-ACC-001 (accessibility) | Data is already available in Redux; needs to know where and how to render |
| **QA** | Conditionally Ready | DEC-005, DEC-006 (test scenarios depend on scope decisions) | Test pattern is established (black-box, reference scenarios); needs final scope to write tests |
| **Security** | Conditionally Ready | SEC-001 (visibility rule for count) | No new auth boundary; count is a number; visibility filter question remains |
| **DevOps** | Ready | None | No migration, no CI/CD change; deployment follows existing pattern |
| **Operations** | Ready | None | Additive change; rollback is straightforward |

---

## 15. Open Questions for Product Owner

The following questions must be answered before the Architect can finalize the design and implementation can begin:

### Q1: Visual placement and label

**Where should the article count appear on the profile page, and what should it say?**

**Options:**
- **A — Beside the username:** e.g., "jenny · 14 articles" — prominent, part of the header identity
- **B — In the bio area:** e.g., below bio text, "Articles published: 14" — less prominent, contextual
- **C — In the article list header:** e.g., "14 articles" — above the article list, natural for list context
- **D — As a stats row:** e.g., alongside follow count or other stats — if stats row doesn't exist, this is more involved

**Technical:** This determines where in `Profile.js` the count is rendered, which component may need changes, and which design tokens apply.

---

### Q2: Own profile vs other profiles

**Should the article count appear when I view my own profile page, or only when I view someone else's profile?**

**Options:**
- **A — Both:** the count appears on all profile pages regardless of who is viewing
- **B — Others only:** the count appears when viewing another user's profile but not your own
- **C — Own only:** the count appears on your own profile but not when viewing others

**Technical:** If option B or C, the frontend needs to distinguish own-profile view (via `state.common.currentUser.username` vs `profile.username`) and conditionally render. Backend may also need to differentiate.

---

### Q3: Article visibility for count

**When viewing another user's profile, should the article count include articles that I cannot see (due to visibility rules), or only articles I can see?**

**Background:** The existing app only shows articles by demo authors or the reader's own articles. A non-demo author's articles are invisible to other users.

**Options:**
- **A — Count only visible articles:** if I can't see 3 of the author's 14 articles, the count shows 11
- **B — Count all published articles:** the count shows 14 regardless of what articles I can see
- **C — Same as article listing:** the count matches what the article list endpoint returns for this viewer

**Technical:** Option A requires the count query to apply the same visibility filter as article listing. Option B counts all articles by the author regardless. Option C reuses the existing `articlesCount` from the article list response.

---

### Q4: Draft articles

**Should the article count include draft articles, or only published articles?**

**Background:** Need to verify whether the `Article` model distinguishes published from draft. If it does, this matters.

**Options:**
- **A — Published only:** count only articles that are published (if draft state exists)
- **B — All articles:** count every article associated with the author
- **C — Not applicable:** the current schema has no draft state, so all articles are "published"

**Technical:** This depends on ASM-001. The Architect must verify the `Article` model. If `publishedAt` or `draft` field exists, the count query needs a `where` clause.

---

### Q5: Performance expectations

**Is there a specific performance target for the profile page load time with the article count?**

**Background:** Adding a `_count` query to the profile API is efficient (single query). The article list endpoint already computes `articlesCount` separately.

**Options:**
- **A — No specific target:** the existing profile page performance is acceptable
- **B — Profile API should stay under X ms:** provide a target if you have one
- **C — Follow reading-list pattern:** use the same performance measurement approach as the reading-list feature (NFR-PERF-001, p95 < 300 ms)

**Technical:** If option C, QA will add a performance test following the reading-list pattern.

---

## 16. Reference Scenarios

| ID | Scenario | Description | Covers |
| --- | --- | --- | --- |
| RS-001 | Demo author with articles | Visitor views a demo author's profile; count shows their published articles | FR-001, FR-002, FR-003 |
| RS-002 | Non-demo author viewed by self | Author views their own profile; count shows their articles | FR-001, FR-002 (if DEC-005 = both) |
| RS-003 | Non-demo author viewed by other | Other user views a non-demo author's profile; count follows visibility rule | FR-001, FR-003, SEC-001 |
| RS-004 | Author with zero articles | New author with no articles; count shows 0 | FR-001, BR-002 |
| RS-005 | Anonymous visitor | Unauthenticated user views a profile; count is visible | FR-003 |
| RS-006 | Article published | After author publishes an article, the count increments | FR-004 |
| RS-007 | Article deleted | After author deletes an article, the count decrements | FR-005 |

---

## 17. Test Plan Outline

| ID | Test | Type | Requirement |
| --- | --- | --- | --- |
| TEST-001 | Profile API returns `articleCount` field | Backend unit | FR-001 |
| TEST-002 | Profile API `articleCount` is 0 for new author | Backend unit | BR-002 |
| TEST-003 | Profile API `articleCount` counts visible articles only | Backend unit | SEC-001, BR-003 |
| TEST-004 | Profile page displays `articleCount` | Frontend unit | FR-001 |
| TEST-005 | Profile page `articleCount` updates on page reload after article publish | QA acceptance | FR-004 |
| TEST-006 | Anonymous user sees `articleCount` in profile response | QA acceptance | FR-003 |
| TEST-007 | Profile API response still contains `username`, `bio`, `image`, `following` | QA regression | NFR-COMPAT-001 |
| TEST-008 | Profile API p95 with count meets performance target | QA performance | NFR-PERF-001 |

---

## Appendix A: File Inventory

| File | Member | Relevance |
| --- | --- | --- |
| `frontend/src/components/Profile.js` | frontend | Primary: where count is rendered |
| `frontend/src/reducers/profile.js` | frontend | May need to handle `articleCount` in state |
| `frontend/src/agent.js` | frontend | `Profile.get()` and `Articles.byAuthor()` calls |
| `frontend/src/constants/actionTypes.js` | frontend | May need new action type for count |
| `frontend/src/design-system/conduit-tokens.css` | frontend | Design tokens for styling |
| `backend/src/app/routes/profile/profile.controller.ts` | backend | Route handler (likely unchanged) |
| `backend/src/app/routes/profile/profile.service.ts` | backend | Service: must add count to query |
| `backend/src/app/routes/profile/profile.utils.ts` | backend | Mapper: must add `articleCount` to output |
| `backend/src/app/routes/profile/profile.model.ts` | backend | Type: must add `articleCount` |
| `backend/src/prisma/schema.prisma` | backend | Schema: no change needed |
| `backend/src/tests/services/profile.service.test.ts` | backend | Test: extend with count assertions |
| `qa/acceptance/` | qa | Acceptance tests: add profile count scenarios |
| `qa/fixtures/` | qa | Fixtures: readers and articles |
| `devops/release/` | devops | Release runbook: may need update |

## Appendix B: Prior Art

The **Reading List** feature (ADR-001 through 004) established patterns that apply here:
- Additive API field (`inReadingList` on article response) → `articleCount` on profile response
- Controller → service → mapper separation
- Black-box QA tests mapped to reference scenarios
- Pre-release test gate (ADR-004)

The **Favourites** feature (implicit many-to-many `_UserFavorites`) shows the existing pattern for derived counts: `Article.favoritedBy` is loaded and counted in the mapper. The article count follows the same pattern but uses `User.articles` instead.
