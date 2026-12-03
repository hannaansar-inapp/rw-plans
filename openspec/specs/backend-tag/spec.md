# Baseline: tag

<!-- Current-state baseline generated on 2026-12-03.
     Derived exclusively from source code. Every field below references the
     code location where it was identified.
     Baseline confidence: High
     Reason: All routes, service, and model files read end-to-end.
             The tag module is minimal: a single endpoint with one service function. -->

## EXISTING Requirements

---

### Group: API & Entry Points

#### Requirement: GET /api/tags returns the top 10 most popular tags

<!-- Evidence: src/app/routes/tag/tag.controller.ts :: router.get('/tags') line 13 -->

The system SHALL accept a GET request to `/api/tags` and return the 10 tags that have the most articles associated with them, sorted in descending order of article count. Uses `auth.optional` so it works with or without authentication.

##### Scenario: Tags returned as string array

- GIVEN tags with associated articles exist in the database
- WHEN a GET request is sent to `/api/tags`
- THEN the response body contains `{ "tags": ["tag1", "tag2", ...] }`
- AND the array contains at most 10 string elements

##### Scenario: Demo user articles are always included in tag counts

- GIVEN some tags are only associated with articles by demo users
- WHEN a GET request is sent to `/api/tags` without authentication
- THEN those tags are still included in the result
<!-- Evidence: src/app/routes/tag/tag.service.ts :: getTags line 6 -->

##### Scenario: Authenticated user sees their own tags too

- GIVEN an authenticated user has articles with tags
- WHEN a GET request is sent to `/api/tags` with a valid JWT
- THEN tags from that user's articles are included in the result
<!-- Evidence: src/app/routes/tag/tag.service.ts :: getTags line 8-14 -->

---

### Group: Business Rules

#### Requirement: Tag popularity ranking

<!-- Evidence: src/app/routes/tag/tag.service.ts :: getTags line 29-34 -->

The system SHALL rank tags by the count of associated articles in descending order, using Prisma's `orderBy` on the `articles._count` aggregate, and return only the top 10 via `take: 10`.

##### Scenario: Most popular tag first

- GIVEN tag A has 100 articles and tag B has 50 articles
- WHEN a GET request is sent to `/api/tags`
- THEN tag A appears before tag B in the response array

---

#### Requirement: Tag query filters by visible articles

<!-- Evidence: src/app/routes/tag/tag.service.ts :: getTags lines 5-14 -->

The system SHALL only count articles from demo users and, when authenticated, from the requesting user when computing tag popularity. Tags are filtered through a nested query: tags whose articles have an author matching `demo: true` OR the requesting user's ID.

---

#### Requirement: Tag response is string names only

<!-- Evidence: src/app/routes/tag/tag.service.ts :: getTags line 37 -->

The system SHALL return tag names as a plain array of strings (e.g., `["javascript", "react"]`), not objects or full tag records.

---

<!-- RISK [Medium]: The tag endpoint returns tags based only on articles from demo users and the authenticated user (src/app/routes/tag/tag.service.ts lines 5-14). An unauthenticated user will see a different (smaller) set of tags than an authenticated user. This means the "top tags" listing is personalized and not a global leaderboard — which may or may not be the intended behavior. -->

---

### Group: Field Inventory

<!-- Only fields that actually appear in the code. Every row MUST cite the
     code location where the field name was identified. -->

#### Entity / Resource: Tag (Prisma model)

<!-- Source: src/prisma/schema.prisma :: Tag model lines 37-41 -->

| Field / Column / Key | Type (as in code)   | Allowed values (only if enumerated in code) | Reference (where identified)                           |
| -------------------- | ------------------- | ------------------------------------------- | ------------------------------------------------------ |
| id | Int | autoincrement | src/prisma/schema.prisma :: Tag.id line 38 |
| name | String | not enumerated in code | src/prisma/schema.prisma :: Tag.name line 39 |

#### Entity / Resource: Tag (TypeScript interface)

<!-- Source: src/app/routes/tag/tag.model.ts :: Tag lines 1-3 -->

| Field / Column / Key | Type (as in code)   | Allowed values (only if enumerated in code) | Reference (where identified)                           |
| -------------------- | ------------------- | ------------------------------------------- | ------------------------------------------------------ |
| name | string | not enumerated in code | src/app/routes/tag/tag.model.ts line 2 |

#### Entity / Resource: MappedTag (API response shape)

<!-- Source: src/app/routes/tag/tag.service.ts :: getTags line 37 (tags.map) -->

| Field / Column / Key | Type (as in code)   | Allowed values (only if enumerated in code) | Reference (where identified)                           |
| -------------------- | ------------------- | ------------------------------------------- | ------------------------------------------------------ |
| tags | string[] | not enumerated in code | src/app/routes/tag/tag.service.ts line 37 |
