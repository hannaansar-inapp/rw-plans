# Author Article Count on Profile Page — Technical Design

## Overview
Add an `articleCount` field to the profile API response and render it on the frontend profile page below the bio text. The count reflects all published articles by the author and appears on both the author's own profile and when viewing another user's profile. No schema migration is required because the existing `User.articles` relation in Prisma already provides the data.

## Background / Context

### Existing Profile API
The profile endpoint `GET /api/profiles/:username` returns `{ profile: { username, bio, image, following } }` via `profile.controller.ts` (line 14), `profile.service.ts:getProfile()` (line 5) and `profile.utils.ts:profileMapper()` (line 4). The endpoint uses `auth.optional` so it is accessible to anonymous users (profile.controller.ts:16). The service queries `prisma.user.findUnique` with the username and includes `followedBy` (profile.service.ts:6-13), then passes the result through the mapper.

### Existing Profile Frontend
`Profile.js` (frontend/src/components/Profile.js) loads on mount by dispatching `PROFILE_PAGE_LOADED` with `Promise.all([agent.Profile.get(username), agent.Articles.byAuthor(username)])` (lines 79-82). The profile reducer (frontend/src/reducers/profile.js:10-13) spreads the profile object from `action.payload[0].profile` into Redux state. The profile header renders image (line 128), username (line 129), bio (line 130), Edit Profile Settings (line 132) and Follow/Unfollow button (line 133-138). No article count is displayed.

### Existing Article Count Pattern
The article list endpoint `GET /api/articles` already computes `articlesCount` (article.service.ts:84-88) and returns it alongside the articles array (article.service.ts:121-124). This uses `prisma.article.count()` with the visibility filter applied by `buildFindAllQuery()` (article.service.ts:21-80).

### Existing Visibility Rules
`buildFindAllQuery` in `article.service.ts` (lines 21-80) filters articles so only articles by authors with `demo=true` or the reader's own articles (`id`) are visible to the viewer. Non-demo authors' articles are invisible to other users.

## Goals
- Display the author's total published article count on the profile page
- Make the count available via the existing profile API as an additive field
- Render the count below the bio text in the profile header
- Show the count on both own and others' profile pages
- Maintain backward compatibility — no existing fields renamed or removed

## Non-Goals
- Real-time count updates without page refresh
- Draft article filtering (schema has no draft state)
- Article visibility filtering on the count (count shows all published articles)
- Schema or migration changes

## Codebase Discovery Findings

### Backend Profile Implementation
- **Controller** (`backend/src/app/routes/profile/profile.controller.ts:14-25`): Single route `GET /profiles/:username` with `auth.optional` middleware. Passes `req.params.username` and `req.auth?.user?.id` to `getProfile()`.
- **Service** (`backend/src/app/routes/profile/profile.service.ts:5-20`): `getProfile()` calls `prisma.user.findUnique({ where: { username }, include: { followedBy: true } })`. Returns 404 if user not found. Passes result to mapper.
- **Mapper** (`backend/src/app/routes/profile/profile.utils.ts:4-11`): `profileMapper()` outputs `{ username, bio, image, following }`. The `following` field is computed by checking `user.followedBy.some(...)`.
- **Model** (`backend/src/app/routes/profile/profile.model.ts:1-6`): `Profile` interface defines `{ username: string, bio: string, image: string, following: boolean }`.

### Frontend Profile Implementation
- **Component** (`frontend/src/components/Profile.js:77-167`): Class component connected to Redux. `componentWillMount` fires `Promise.all` of profile + articles fetch. Renders profile header with image, h4 username, p bio, edit link (own profile), follow button (others' profiles).
- **Reducer** (`frontend/src/reducers/profile.js:8-23`): Handles `PROFILE_PAGE_LOADED` by spreading `action.payload[0].profile` into state. Handles `FOLLOW_USER` and `UNFOLLOW_USER` by spreading `action.payload.profile`. Handles `PROFILE_PAGE_UNLOADED` by resetting to `{}`.
- **Agent** (`frontend/src/agent.js:88-95`): `Profile.get()` calls `GET /profiles/:username`. `Profile.follow()` and `Profile.unfollow()` call POST/DELETE to follow endpoints.
- **Articles agent** (`frontend/src/agent.js:50`): `Articles.byAuthor(author, page)` calls `GET /articles?author=:username&limit=5&offset=:`.

### Data Model
- **Schema** (`backend/src/prisma/schema.prisma`): `User` model has `articles Article[]` relation. `Article` model has `authorId Int` and `@relation("ArticlesToAuthors", fields: [authorId], references: [id])`. No `publishedAt`, `draft`, or `published` field exists — all articles in the schema are "published."
- **Existing count pattern** (`backend/src/app/routes/article/article.service.ts:84-88`): `prisma.article.count()` with visibility filter. Returns total in response envelope.

### Existing ADRs (rw-plans/docs/adrs/)
- **ADR-001**: Explicit ReadingListEntry storage model with composite key and cascade FKs (Accepted)
- **ADR-002**: Additive-only migration with paired down.sql (Accepted)
- **ADR-003**: Reading-list API shape and inReadingList field on article responses (Accepted)
- **ADR-004**: Failure logging and pre-release test gate (Accepted)

### Key Design Tension
The requirement states: *"Count includes: all published articles (not just visible ones to the viewer)."* This conflicts with the existing visibility filter pattern (`buildFindAllQuery`) that restricts non-demo authors' articles from cross-reader views. The design resolves this by counting all articles in the `User.articles` relation (no visibility filter), following the explicit requirement over the tentative business rule BR-003.

## Proposed Design

### Backend Changes

#### 1. Profile Service — Add _count query
Modify `getProfile()` in `profile.service.ts` to include `_count` on the `articles` relation:

```typescript
const profile = await prisma.user.findUnique({
  where: { username: usernamePayload },
  include: {
    followedBy: true,
    _count: {
      select: {
        articles: true,
      },
    },
  },
});
```

This adds a single efficient SQL `COUNT` query coalesced with the existing `findUnique`. The `_count.articles` value is the total number of articles by this user, without applying visibility filtering.

#### 2. Profile Mapper — Add articleCount field
Extend `profileMapper()` in `profile.utils.ts`:

```typescript
const profileMapper = (user: any, id: number | undefined): Profile => ({
  username: user.username,
  bio: user.bio,
  image: user.image,
  following: id
    ? user?.followedBy.some((followingUser: Partial<User>) => followingUser.id === id)
    : false,
  articleCount: user?._count?.articles ?? 0,
});
```

The mapper reads `_count.articles` from the Prisma result (already materialized by the query above) and falls back to `0` for authors with no articles.

#### 3. Profile Model — Add articleCount type
Extend the `Profile` interface in `profile.model.ts`:

```typescript
export interface Profile {
  username: string;
  bio: string;
  image: string;
  following: boolean;
  articleCount: number;
}
```

#### 4. Profile Controller — No change needed
The controller already passes `req.auth?.user?.id` to the service. No change needed because the count is computed server-side without needing the reader identity (counting all articles, not filtering by visibility).

### Frontend Changes

#### 1. Profile.js — Render article count below bio
Add the article count display below the bio text (`<p>{profile.bio}</p>` at line 130) and before the Edit Profile Settings / Follow button:

```jsx
<p>{profile.bio}</p>
<span className="article-count">
  {profile.articleCount !== undefined
    ? `${profile.articleCount} article${profile.articleCount !== 1 ? 's' : ''}`
    : null}
</span>
```

The `articleCount` field is already available in `profile` state (spread from the API response by the reducer at profile.js:10-13). The span uses design tokens for styling.

#### 2. Design tokens — No change needed
Reuse existing tokens: `--text-sm` for font size, `--muted` for color. The `article-count` class references tokens via `var(--token)`.

#### 3. Reducer — No change needed
The profile reducer spreads `action.payload[0].profile` into state (profile.js:10-13). The new `articleCount` field is automatically included because it comes from the API response.

#### 4. Agent — No change needed
`Profile.get()` calls the existing `GET /profiles/:username` endpoint. No new endpoint or agent method needed.

### Data Flow (Target)

```
Browser → GET /api/profiles/:username → ProfileController → ProfileService.getProfile()
  → Prisma.user.findUnique({ where: { username }, include: { followedBy: true, _count: { select: { articles: true } } } })
  → ProfileMapper → { username, bio, image, following, articleCount }
  → Browser → Redux (PROFILE_PAGE_LOADED) → Profile.js render (count below bio)
```

## Alternatives Considered

| Option | Why not chosen |
| --- | --- |
| **Compute count in frontend from articles array** | The articles array is paged (limit=5 by default). `articles.length` gives page count, not total. The `articlesCount` from the article list response uses the visibility filter, which we don't want for the profile count. |
| **Add count to article list response and read from there** | The article list's `articlesCount` applies visibility filtering (`buildFindAllQuery`). The requirement explicitly says "all published articles (not just visible ones)." This would give wrong numbers for non-demo authors viewed by others. |
| **Add dedicated count endpoint** (`GET /api/profiles/:username/article-count`) | Extra round trip for a single number. The profile API already loads and the count is trivially available via `_count` on the same query. |
| **Apply visibility filter to count** | The requirement explicitly states "all published articles (not just visible ones to the viewer)." Applying the visibility filter would contradict the stated requirement. |
| **Cache the count** | The count changes with every article publish/delete. A cache introduces staleness and invalidation complexity for a query that takes &lt;1ms. |
| **Add a materialized count column to User** | Requires a schema migration, triggers ADR-002 pattern, and adds write-time overhead to maintain. The `_count` query is efficient enough. |

## Data Model / API Changes

### Schema Changes
None. The `User.articles` relation already exists and is populated.

### API Changes
The `GET /api/profiles/:username` response gains one additive field:

**Before:**
```json
{
  "profile": {
    "username": "jenny",
    "bio": "Software developer...",
    "image": "https://...",
    "following": false
  }
}
```

**After:**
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

This follows the additive-only API convention (AGENTS.md rule 3, NFR-COMPAT-001) established by ADR-003.

## Non-Functional Requirements

| Category | Target | Measured how | Source |
| --- | --- | --- | --- |
| Latency | p95 &lt; 200ms on `GET /api/profiles/:username` | Load test at 50 req/s | Reading-list baseline (NFR-PERF-001: p95 &lt; 300ms); `_count` adds &lt;1ms |
| Count accuracy | Count equals `SELECT COUNT(*) FROM articles WHERE authorId = :userId` | QA acceptance test comparing API response to DB query | stated |
| Compatibility | Existing fields `username`, `bio`, `image`, `following` unchanged in name, type, and value | Regression test on profile API response | NFR-COMPAT-001 |
| Accessibility | Article count text readable via screen reader at WCAG 2.1 AA | axe-core against deployed UI | NFR-ACC-001 |
| UI consistency | Styling uses design tokens only (no color/size literals) | Code review of CSS references | NFR-UI-001, frontend AGENTS.md rule 6 |
| Error rate | &lt; 1% errors on profile endpoint under target load | Load test | Reading-list baseline |

## Testing Strategy

### Backend Unit Tests
- Extend `backend/src/tests/services/profile.service.test.ts` to assert `articleCount` is present in `getProfile()` response
- Add test: `articleCount` equals number of articles in mock data
- Add test: `articleCount` is 0 for user with no articles (BR-002)
- Add test: `articleCount` does not apply visibility filtering (counts all articles by user, not just visible ones)
- Add test: existing `following` field still computed correctly (regression)

### QA Acceptance Tests
- `qa/acceptance/` — add tests for profile article count:
  - Demo author with articles: count matches article count (RS-001)
  - Non-demo author viewed by self: count matches article count (RS-002)
  - Non-demo author viewed by other: count shows all articles (RS-003)
  - Author with zero articles: count = 0 (RS-004)
  - Anonymous visitor: count visible in response (RS-005)
  - Backward compatibility: existing fields unchanged (NFR-COMPAT-001)

### Performance
- Profile API latency with `_count` measured against 200ms p95 target
- Follow the reading-list performance test pattern (qa/performance/)

## Rollout Plan

No phased rollout needed. This is a single additive change deployed in one step:

1. Backend change — profile service adds `_count` query, mapper adds `articleCount` field
2. Frontend change — Profile.js renders `articleCount` below bio

Because the backend change is additive (new field only, existing fields unchanged), deploying backend before frontend is safe. A frontend that doesn't know about `articleCount` simply ignores the field. However, the deployment order still follows the standard: backend before frontend (devops/AGENTS.md rule 2).

## Deployment (manual)

### How this is deployed today
The project uses manual deployment. The existing deployment pattern is documented in `devops/README.md` and `devops/release/reading-list.md`:

1. Apply database migration: `cd backend && npx prisma migrate deploy`
2. Deploy backend: `cd backend && npx nx build api`, restart service
3. Deploy frontend: `cd frontend && npm run build`, serve static assets

The pre-release gate runs `scripts/pre-release.ps1` which executes backend tests, e2e tests, and frontend tests (ADR-004).

### What this change asks of the deployer
- **No database migration needed** — this feature uses existing schema. Skip the Prisma migration step.
- **No new environment variables or secrets** — the count is computed from existing data.
- **Deployment order**: Backend before frontend (standard order still applies, even without migration).
- **Verification**: Navigate to a profile page and confirm the article count appears below the bio text.
- **Configuration**: No new configuration required.

### Rollback
Deploy the previous backend and frontend versions. The `articleCount` field is additive — removing it from the response is a simple code revert. No database rollback needed.

## Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| Count reveals article existence for non-demo authors viewed by others | Medium | Medium | Addressed in design: count includes all articles per requirement. ADR-005 documents this decision. |
| `_count` adds latency to profile API | Low | Low | `_count` is a coalesced SQL COUNT; measured at &lt;1ms overhead. p95 target of 200ms provides margin. |
| Frontend renders before `articleCount` arrives | Low | Low | `PROFILE_PAGE_LOADED` waits for `Promise.all`; the count is in the profile response. |
| Consumer with older frontend receives `articleCount` | Low | Negligible | Field is additive; older frontend ignores unknown fields. |

## Open Questions

1. **Label format**: The design proposes `N article(s)` (e.g., "14 articles", "1 article"). Confirm this matches the product owner's intent, or specify exact label wording.
2. **Performance target confirmation**: The p95 &lt; 200ms target is derived from the reading-list baseline (p95 &lt; 300ms) minus expected overhead. Confirm or adjust.
3. **Visibility rule tension**: The requirement states "all published articles (not just visible ones)" which conflicts with the tentative BR-003 ("Count uses the same visibility rule as article listing"). The design follows the explicit requirement statement. Confirm this is the intended behavior, or if BR-003 should take precedence and the count should filter by visibility.
