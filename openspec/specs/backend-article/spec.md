# Baseline: article

<!-- Current-state baseline generated on 2026-12-03.
     Derived exclusively from source code. Every field below references the
     code location where it was identified.
     Baseline confidence: High
     Reason: All routes, services, mappers, models, and tests read end-to-end.
             The article module includes articles, comments, favorites, and tags. -->

## EXISTING Requirements

---

### Group: API & Entry Points

#### Requirement: GET /api/articles returns paginated articles

<!-- Evidence: src/app/routes/article/article.controller.ts :: router.get('/articles') line 30 -->

The system SHALL accept a GET request to `/api/articles` with optional query parameters `offset`, `limit`, `tag`, `author`, and `favorited`, returning a paginated list of articles with total count. The route uses `auth.optional` so it works with or without authentication.

##### Scenario: Paginated article list

- GIVEN articles exist in the database
- WHEN a GET request is sent to `/api/articles?offset=0&limit=5`
- THEN the response body contains `{ "articles": [...], "articlesCount": <number> }`
- AND the `articles` array contains at most 5 items

##### Scenario: Filter by tag

- WHEN a GET request is sent to `/api/articles?tag=javascript`
- THEN only articles tagged with `javascript` are returned
<!-- Evidence: src/app/routes/article/article.service.ts :: buildFindAllQuery line 44-52 -->

##### Scenario: Filter by author

- WHEN a GET request is sent to `/api/articles?author=someuser`
- THEN only articles authored by `someuser` are returned
<!-- Evidence: src/app/routes/article/article.service.ts :: buildFindAllQuery line 27-33 -->

##### Scenario: Filter by favorited user

- WHEN a GET request is sent to `/api/articles?favorited=someuser`
- THEN only articles favorited by `someuser` are returned
<!-- Evidence: src/app/routes/article/article.service.ts :: buildFindAllQuery line 54-63 -->

##### Scenario: Default pagination

- WHEN a GET request is sent to `/api/articles` with no offset/limit
- THEN the response defaults to offset 0 and limit 10
<!-- Evidence: src/app/routes/article/article.service.ts :: getArticles line 82-83 -->

---

#### Requirement: GET /api/articles/feed returns articles from followed users

<!-- Evidence: src/app/routes/article/article.controller.ts :: router.get('/articles/feed') line 45 -->

The system SHALL accept a GET request to `/api/articles/feed` with a valid JWT and optional `offset`/`limit` query parameters, returning articles authored by users the requesting user follows, ordered by creation date descending.

##### Scenario: Feed for authenticated user

- GIVEN the authenticated user follows at least one other user who has published articles
- WHEN a GET request is sent to `/api/articles/feed`
- THEN the response contains only articles from followed users
<!-- Evidence: src/app/routes/article/article.service.ts :: getFeed line 113-160 -->

##### Scenario: Empty feed

- GIVEN the authenticated user follows no users
- WHEN a GET request is sent to `/api/articles/feed`
- THEN the response is `{ "articles": [], "articlesCount": 0 }`

---

#### Requirement: POST /api/articles creates a new article

<!-- Evidence: src/app/routes/article/article.controller.ts :: router.post('/articles') line 71 -->

The system SHALL accept a POST request to `/api/articles` with a valid JWT and body containing `article` with `title`, `description`, `body`, and optional `tagList`, creating the article and returning it with a 201 status.

##### Scenario: Successful article creation

- GIVEN a valid JWT is present
- WHEN a POST request is sent with `{ "article": { "title": "Title", "description": "Desc", "body": "Content" } }`
- THEN the response status is 201
- AND the response body contains `{ "article": { "slug": "...", "title": "...", ... } }`

##### Scenario: Blank title rejection

- WHEN a POST request is sent with no title
- THEN the response status is 422
- AND the body contains `{ "errors": { "title": ["can't be blank"] } }`
<!-- Evidence: src/app/routes/article/article.service.ts :: createArticle line 166-168 -->

##### Scenario: Blank description rejection

- WHEN a POST request is sent with no description
- THEN the response status is 422
- AND the body contains `{ "errors": { "description": ["can't be blank"] } }`
<!-- Evidence: src/app/routes/article/article.service.ts :: createArticle line 170-172 -->

##### Scenario: Blank body rejection

- WHEN a POST request is sent with no body content
- THEN the response status is 422
- AND the body contains `{ "errors": { "body": ["can't be blank"] } }`
<!-- Evidence: src/app/routes/article/article.service.ts :: createArticle line 174-176 -->

##### Scenario: Duplicate title rejection

- GIVEN an article with a slug derived from the same title and author already exists
- WHEN a POST request is sent with the same title
- THEN the response status is 422
- AND the body contains `{ "errors": { "title": ["must be unique"] } }`
<!-- Evidence: src/app/routes/article/article.service.ts :: createArticle line 189-191 -->

---

#### Requirement: GET /api/articles/:slug returns a single article

<!-- Evidence: src/app/routes/article/article.controller.ts :: router.get('/articles/:slug') line 87 -->

The system SHALL accept a GET request to `/api/articles/:slug` and return the article identified by its slug. Uses `auth.optional` so anonymous users can read.

##### Scenario: Existing article

- GIVEN an article with slug `my-article-123` exists
- WHEN a GET request is sent to `/api/articles/my-article-123`
- THEN the response body contains `{ "article": { "slug": "...", "title": "...", ... } }`

##### Scenario: Article not found

- GIVEN no article with the given slug exists
- WHEN a GET request is sent to that slug
- THEN the response status is 404
- AND the body contains `{ "errors": { "article": ["not found"] } }`
<!-- Evidence: src/app/routes/article/article.service.ts :: getArticle line 269-271 -->

---

#### Requirement: PUT /api/articles/:slug updates an article

<!-- Evidence: src/app/routes/article/article.controller.ts :: router.put('/articles/:slug') line 110 -->

The system SHALL accept a PUT request to `/api/articles/:slug` with a valid JWT and partial article data, update only the fields provided, and return the updated article. The requester must be the article's author.

##### Scenario: Successful update by author

- GIVEN the authenticated user is the article's author
- WHEN a PUT request is sent with `{ "article": { "title": "New title" } }`
- THEN the article's title is updated and the full article is returned

##### Scenario: Update by non-author rejection

- GIVEN the authenticated user is NOT the article's author
- WHEN a PUT request is sent to update the article
- THEN the response status is 403
- AND the body contains `{ "message": "You are not authorized to update this article" }`
<!-- Evidence: src/app/routes/article/article.service.ts :: updateArticle line 310-314 -->

##### Scenario: Update non-existent article

- GIVEN no article with the given slug exists
- WHEN a PUT request is sent
- THEN the response status is 404
<!-- Evidence: src/app/routes/article/article.service.ts :: updateArticle line 306-308 -->

---

#### Requirement: DELETE /api/articles/:slug deletes an article

<!-- Evidence: src/app/routes/article/article.controller.ts :: router.delete('/articles/:slug') line 129 -->

The system SHALL accept a DELETE request to `/api/articles/:slug` with a valid JWT, delete the article, and return 204 No Content. The requester must be the article's author.

##### Scenario: Successful deletion by author

- GIVEN the authenticated user is the article's author
- WHEN a DELETE request is sent
- THEN the response status is 204
- AND the article is removed from the database

##### Scenario: Deletion by non-author rejection

- GIVEN the authenticated user is NOT the article's author
- WHEN a DELETE request is sent
- THEN the response status is 403
- AND the body contains `{ "message": "You are not authorized to delete this article" }`
<!-- Evidence: src/app/routes/article/article.service.ts :: deleteArticle line 404-408 -->

---

#### Requirement: POST /api/articles/:slug/favorite favorites an article

<!-- Evidence: src/app/routes/article/article.controller.ts :: router.post('/articles/:slug/favorite') line 210 -->

The system SHALL accept a POST request to `/api/articles/:slug/favorite` with a valid JWT, add the user to the article's `favoritedBy` relation, and return the updated article with `favorited: true` and `favoritesCount`.

##### Scenario: Successful favorite

- GIVEN the article exists
- WHEN a POST request is sent by an authenticated user
- THEN the response contains the article with `favorited: true`
<!-- Evidence: src/app/routes/article/article.service.ts :: favoriteArticle line 562-606 -->

---

#### Requirement: DELETE /api/articles/:slug/favorite unfavorites an article

<!-- Evidence: src/app/routes/article/article.controller.ts :: router.delete('/articles/:slug/favorite') line 230 -->

The system SHALL accept a DELETE request to `/api/articles/:slug/favorite` with a valid JWT, remove the user from the article's `favoritedBy` relation, and return the updated article with `favorited: false` and updated `favoritesCount`.

##### Scenario: Successful unfavorite

- GIVEN the article exists and the user has favorited it
- WHEN a DELETE request is sent by an authenticated user
- THEN the response contains the article with `favorited: false`
<!-- Evidence: src/app/routes/article/article.service.ts :: unfavoriteArticle line 608-652 -->

---

### Group: Comments API

#### Requirement: GET /api/articles/:slug/comments returns article comments

<!-- Evidence: src/app/routes/article/article.controller.ts :: router.get('/articles/:slug/comments') line 149 -->

The system SHALL accept a GET request to `/api/articles/:slug/comments` and return all comments on that article. Uses `auth.optional`. Comments from demo users are always visible; comments from other users are only visible to the article author or when the commenter is the requesting user.

##### Scenario: Comments visible to author

- GIVEN the requesting user is the article's author or a demo user is the commenter
- WHEN a GET request is sent to the comments endpoint
- THEN all applicable comments are returned

---

#### Requirement: POST /api/articles/:slug/comments adds a comment

<!-- Evidence: src/app/routes/article/article.controller.ts :: router.post('/articles/:slug/comments') line 170 -->

The system SHALL accept a POST request to `/api/articles/:slug/comments` with a valid JWT and body containing `comment.body`, creating the comment and returning it with the author's profile.

##### Scenario: Successful comment creation

- GIVEN the article exists and a valid JWT is present
- WHEN a POST request is sent with `{ "comment": { "body": "Great article!" } }`
- THEN the response contains the created comment with author info

##### Scenario: Blank body rejection

- WHEN a POST request is sent with empty comment body
- THEN the response status is 422
- AND the body contains `{ "errors": { "body": ["can't be blank"] } }`
<!-- Evidence: src/app/routes/article/article.service.ts :: addComment line 474-476 -->

---

#### Requirement: DELETE /api/articles/:slug/comments/:id deletes a comment

<!-- Evidence: src/app/routes/article/article.controller.ts :: router.delete('/articles/:slug/comments/:id') line 190 -->

The system SHALL accept a DELETE request to `/api/articles/:slug/comments/:id` with a valid JWT, delete the comment, and return 200. The requester must be the comment's author.

##### Scenario: Successful deletion by author

- GIVEN the authenticated user is the comment's author
- WHEN a DELETE request is sent
- THEN the response status is 200

##### Scenario: Deletion by non-author rejection

- GIVEN the authenticated user is NOT the comment's author
- WHEN a DELETE request is sent
- THEN the response status is 403
- AND the body contains `{ "message": "You are not authorized to delete this comment" }`
<!-- Evidence: src/app/routes/article/article.service.ts :: deleteComment line 549-553 -->

---

### Group: Business Rules

#### Requirement: Article slug generation

<!-- Evidence: src/app/routes/article/article.service.ts :: createArticle line 178 -->

The system SHALL generate the article slug by slugifying the title and appending the author's numeric ID, producing a format like `some-title-123`.

---

#### Requirement: Tag connect-or-create on article creation

<!-- Evidence: src/app/routes/article/article.service.ts :: createArticle line 203-208 -->

The system SHALL, when creating an article, connect each tag in the `tagList` to existing Tag records by name, or create a new Tag if it does not yet exist.

---

#### Requirement: Tag disconnect-and-reconnect on article update

<!-- Evidence: src/app/routes/article/article.service.ts :: updateArticle line 276-287; line 343 -->

The system SHALL, when updating an article's tags, first disconnect all existing tags from the article, then reconnect the new set using connect-or-create semantics.

---

#### Requirement: Article mapper output shape

<!-- Evidence: src/app/routes/article/article.mapper.ts lines 3-14 -->

The system SHALL transform article database records through the article mapper, producing an output object with: `slug`, `title`, `description`, `body`, `tagList` (as string array), `createdAt`, `updatedAt`, `favorited` (boolean based on current user), `favoritesCount` (array length), and `author` (mapped via authorMapper).

---

#### Requirement: Author mapper output shape

<!-- Evidence: src/app/routes/article/author.mapper.ts lines 3-10 -->

The system SHALL transform author database records through the author mapper, producing: `username`, `bio`, `image`, and `following` (boolean — true if the requesting user follows the author, false otherwise; always false for unauthenticated requests).

---

#### Requirement: Demo user visibility

<!-- Evidence: src/app/routes/article/article.service.ts :: buildFindAllQuery line 13-17; getCommentsByArticle line 419-423 -->

The system SHALL always show articles and comments authored by users with `demo: true`, regardless of authentication state or follow relationships.

<!-- RISK [Medium]: Article slug generation uses `slugify(title) + '-' + id` (src/app/routes/article/article.service.ts line 178). If two authors have the same ID (impossible with autoincrement, but theoretically), or if titles collide, uniqueness enforcement via a separate check creates a race condition: the slug uniqueness check (line 180-191) is not atomic with the create. -->

<!-- RISK [Low]: The updateArticle service has `await await` on line 292 — a double-await bug that works by accident (awaiting a non-promise resolves immediately) but indicates a code quality issue. -->

<!-- CANONICAL PATTERN: articleMapper/authorMapper — the two mapper functions in src/app/routes/article/ provide a reusable pattern for transforming Prisma records to API response shapes. The authorMapper is also imported and used by profile/utils and article's favorite/unfavorite handlers. -->

---

### Group: Field Inventory

<!-- Only fields that actually appear in the code. Every row MUST cite the
     code location where the field name was identified. -->

#### Entity / Resource: Article (Prisma model)

<!-- Source: src/prisma/schema.prisma :: Article model lines 11-24 -->

| Field / Column / Key | Type (as in code)   | Allowed values (only if enumerated in code) | Reference (where identified)                           |
| -------------------- | ------------------- | ------------------------------------------- | ------------------------------------------------------ |
| id | Int | autoincrement | src/prisma/schema.prisma :: Article.id line 12 |
| slug | String | not enumerated in code | src/prisma/schema.prisma :: Article.slug line 13 |
| title | String | not enumerated in code | src/prisma/schema.prisma :: Article.title line 14 |
| description | String | not enumerated in code | src/prisma/schema.prisma :: Article.description line 15 |
| body | String | not enumerated in code | src/prisma/schema.prisma :: Article.body line 16 |
| createdAt | DateTime | default: `now()` | src/prisma/schema.prisma :: Article.createdAt line 17 |
| updatedAt | DateTime | default: `now()` | src/prisma/schema.prisma :: Article.updatedAt line 18 |
| authorId | Int | not enumerated in code | src/prisma/schema.prisma :: Article.authorId line 21 |

#### Entity / Resource: Comment (Prisma model)

<!-- Source: src/prisma/schema.prisma :: Comment model lines 26-35 -->

| Field / Column / Key | Type (as in code)   | Allowed values (only if enumerated in code) | Reference (where identified)                           |
| -------------------- | ------------------- | ------------------------------------------- | ------------------------------------------------------ |
| id | Int | autoincrement | src/prisma/schema.prisma :: Comment.id line 27 |
| createdAt | DateTime | default: `now()` | src/prisma/schema.prisma :: Comment.createdAt line 28 |
| updatedAt | DateTime | default: `now()` | src/prisma/schema.prisma :: Comment.updatedAt line 29 |
| body | String | not enumerated in code | src/prisma/schema.prisma :: Comment.body line 30 |
| articleId | Int | not enumerated in code | src/prisma/schema.prisma :: Comment.articleId line 32 |
| authorId | Int | not enumerated in code | src/prisma/schema.prisma :: Comment.authorId line 34 |

#### Entity / Resource: Article (TypeScript interface)

<!-- Source: src/app/routes/article/article.model.ts :: Article lines 3-10 -->

| Field / Column / Key | Type (as in code)   | Allowed values (only if enumerated in code) | Reference (where identified)                           |
| -------------------- | ------------------- | ------------------------------------------- | ------------------------------------------------------ |
| id | number | not enumerated in code | src/app/routes/article/article.model.ts line 4 |
| title | string | not enumerated in code | src/app/routes/article/article.model.ts line 5 |
| slug | string | not enumerated in code | src/app/routes/article/article.model.ts line 6 |
| description | string | not enumerated in code | src/app/routes/article/article.model.ts line 7 |
| comments | Comment[] | not enumerated in code | src/app/routes/article/article.model.ts line 8 |
| favorited | boolean | not enumerated in code | src/app/routes/article/article.model.ts line 9 |

#### Entity / Resource: Comment (TypeScript interface)

<!-- Source: src/app/routes/article/comment.model.ts :: Comment lines 3-9 -->

| Field / Column / Key | Type (as in code)   | Allowed values (only if enumerated in code) | Reference (where identified)                           |
| -------------------- | ------------------- | ------------------------------------------- | ------------------------------------------------------ |
| id | number | not enumerated in code | src/app/routes/article/comment.model.ts line 4 |
| createdAt | Date | not enumerated in code | src/app/routes/article/comment.model.ts line 5 |
| updatedAt | Date | not enumerated in code | src/app/routes/article/comment.model.ts line 6 |
| body | string | not enumerated in code | src/app/routes/article/comment.model.ts line 7 |
| article | Article? | not enumerated in code | src/app/routes/article/comment.model.ts line 8 |

#### Entity / Resource: MappedArticle (API response shape)

<!-- Source: src/app/routes/article/article.mapper.ts lines 3-14 -->

| Field / Column / Key | Type (as in code)   | Allowed values (only if enumerated in code) | Reference (where identified)                           |
| -------------------- | ------------------- | ------------------------------------------- | ------------------------------------------------------ |
| slug | string | not enumerated in code | src/app/routes/article/article.mapper.ts line 4 |
| title | string | not enumerated in code | src/app/routes/article/article.mapper.ts line 5 |
| description | string | not enumerated in code | src/app/routes/article/article.mapper.ts line 6 |
| body | string | not enumerated in code | src/app/routes/article/article.mapper.ts line 7 |
| tagList | string[] | not enumerated in code | src/app/routes/article/article.mapper.ts line 8 |
| createdAt | Date | not enumerated in code | src/app/routes/article/article.mapper.ts line 9 |
| updatedAt | Date | not enumerated in code | src/app/routes/article/article.mapper.ts line 10 |
| favorited | boolean | not enumerated in code | src/app/routes/article/article.mapper.ts line 11 |
| favoritesCount | number | not enumerated in code | src/app/routes/article/article.mapper.ts line 12 |
| author | MappedAuthor | not enumerated in code | src/app/routes/article/article.mapper.ts line 13 |

#### Entity / Resource: MappedAuthor (API response shape)

<!-- Source: src/app/routes/article/author.mapper.ts lines 3-10 -->

| Field / Column / Key | Type (as in code)   | Allowed values (only if enumerated in code) | Reference (where identified)                           |
| -------------------- | ------------------- | ------------------------------------------- | ------------------------------------------------------ |
| username | string | not enumerated in code | src/app/routes/article/author.mapper.ts line 4 |
| bio | string \| null | not enumerated in code | src/app/routes/article/author.mapper.ts line 5 |
| image | any \| null | not enumerated in code | src/app/routes/article/author.mapper.ts line 6 |
| following | boolean | not enumerated in code | src/app/routes/article/author.mapper.ts line 7-9 |

#### Entity / Resource: MappedComment (API response shape)

<!-- Source: src/app/routes/article/article.service.ts :: addComment lines 513-524; getCommentsByArticle lines 460-468 -->

| Field / Column / Key | Type (as in code)   | Allowed values (only if enumerated in code) | Reference (where identified)                           |
| -------------------- | ------------------- | ------------------------------------------- | ------------------------------------------------------ |
| id | number | not enumerated in code | src/app/routes/article/article.service.ts line 514 |
| createdAt | Date | not enumerated in code | src/app/routes/article/article.service.ts line 515 |
| updatedAt | Date | not enumerated in code | src/app/routes/article/article.service.ts line 516 |
| body | string | not enumerated in code | src/app/routes/article/article.service.ts line 517 |
| author.username | string | not enumerated in code | src/app/routes/article/article.service.ts line 519 |
| author.bio | string \| null | not enumerated in code | src/app/routes/article/article.service.ts line 520 |
| author.image | any \| null | not enumerated in code | src/app/routes/article/article.service.ts line 521 |
| author.following | boolean | not enumerated in code | src/app/routes/article/article.service.ts line 522 |
