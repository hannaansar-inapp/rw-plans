# backend-reading-list-api Specification

## Purpose
Provides the three authenticated reading-list endpoints (add, remove, list) and the `inReadingList` boolean on every article response in the Conduit API, governed by ADR-003 and ADR-004.

## Requirements

### Requirement: Add an article to the reader's list
`POST /api/articles/:slug/reading-list` SHALL require authentication and SHALL add the article for `req.auth.user.id`.

#### Scenario: Add a visible article
- **WHEN** a signed-in reader posts to `/api/articles/:slug/reading-list` for a visible article
- **THEN** the response is 200 with `{article}` and `article.inReadingList` is `true`
- **AND** exactly one `ReadingListEntry` row exists for that reader and article

#### Scenario: Add is idempotent
- **WHEN** the same reader posts again for the same article
- **THEN** the response is 200 with `inReadingList: true`, the row count stays 1, and the original `savedAt` is unchanged

#### Scenario: Missing or invisible article
- **WHEN** the slug does not exist, or belongs to a non-demo author other than the reader
- **THEN** the response is 404 and no row is created

#### Scenario: Unauthenticated add
- **WHEN** the request has no token or an invalid token
- **THEN** the response is 401 and no row is created

### Requirement: Remove an article from the reader's list
`DELETE /api/articles/:slug/reading-list` SHALL require authentication and SHALL remove the article for `req.auth.user.id`.

#### Scenario: Remove a saved article
- **WHEN** a signed-in reader deletes a saved article
- **THEN** the response is 200 with `{article}` and `inReadingList: false`
- **AND** no row remains for that reader and article

#### Scenario: Remove is idempotent
- **WHEN** the reader removes an article that is not on their list
- **THEN** the response is 200 with `inReadingList: false` and no error

#### Scenario: Missing or invisible article
- **WHEN** the slug does not exist, or is not visible to the reader
- **THEN** the response is 404

#### Scenario: Unauthenticated remove
- **WHEN** the request has no token or an invalid token
- **THEN** the response is 401

### Requirement: List the reader's saved articles
`GET /api/articles/reading-list?offset&limit` SHALL require authentication and SHALL return `{articles, articlesCount, readingListCount}`.

#### Scenario: Newest saved first
- **WHEN** the reader saved article A then article B
- **THEN** B appears before A in the response

#### Scenario: Paging and total
- **WHEN** the reader has more than 10 saves and requests `offset=0&limit=10`
- **THEN** at most 10 articles are returned, `articlesCount` is the full number of visible saved articles, and `readingListCount` equals `articlesCount`

#### Scenario: Defaults
- **WHEN** no `offset` or `limit` is supplied
- **THEN** `offset` defaults to 0 and `limit` to 10

#### Scenario: Same article shape as other lists
- **WHEN** the list is returned
- **THEN** each article has the same fields as `GET /articles`, including `inReadingList: true`

#### Scenario: Tie-break is stable
- **WHEN** two saves have the same `savedAt`
- **THEN** `articleId` ascending breaks the tie

### Requirement: A list is private to its reader
The reader SHALL be taken from the token; no request input SHALL select a user.

#### Scenario: Reader B cannot see reader A's list
- **WHEN** reader B requests `GET /api/articles/reading-list`
- **THEN** B receives only B's entries (none of A's)

#### Scenario: No user id is accepted
- **WHEN** a caller adds `?userId=`, a body user id, or another reader's id to a reading-list request
- **THEN** the value is ignored and the token's reader is used

### Requirement: `inReadingList` is present on every article response
Every article object returned by get, list, feed, create, update, favourite and unfavourite SHALL include `inReadingList: boolean`.

#### Scenario: Saved state on get and lists
- **WHEN** a signed-in reader fetches a saved article by slug, or any list containing it
- **THEN** `inReadingList` is `true` for that article and `false` for articles the reader has not saved

#### Scenario: Saved state on favourite and unfavourite
- **WHEN** a signed-in reader favourites or unfavourites an article
- **THEN** the response includes `inReadingList` reflecting the reader's list

#### Scenario: Anonymous caller
- **WHEN** a request has no token
- **THEN** `inReadingList` is `false` and no reading-list query is added

### Requirement: Favourite responses keep their existing shape
Favourite and unfavourite SHALL keep their existing `id`, `authorId` and `favoritedBy` fields while gaining `inReadingList`.

#### Scenario: Existing favourite fields survive
- **WHEN** a reader favourites an article
- **THEN** the response still contains `id`, `authorId`, `favoritedBy`, `favorited` and `favoritesCount`, plus `inReadingList`

### Requirement: Saving does not change favourites or profiles
Saving or removing an article SHALL NOT modify `favoritesCount`, `favorited`, the author's profile or the favourites list.

#### Scenario: No favourites effect
- **WHEN** a reader saves or removes an article
- **THEN** `favoritesCount`, `favorited`, the author's profile and the favourites list are unchanged

### Requirement: Failed adds and removes are logged
A failed add or remove SHALL write one structured log line before the error is rethrown.

#### Scenario: Failure log entry
- **WHEN** an add or remove fails unexpectedly for a known reader and slug
- **THEN** one JSON line is written with level, message, `userId`, `slug` and error detail

### Requirement: Concurrent adds do not duplicate or fail
Concurrent add requests for the same reader and article SHALL both succeed and SHALL leave exactly one `ReadingListEntry` row.

#### Scenario: Concurrent add
- **WHEN** two adds for the same reader and article run concurrently
- **THEN** both succeed and exactly one row exists

### Requirement: Existing responses are otherwise unchanged
When existing article responses are compared with the previous version with `inReadingList` removed, every other field SHALL be identical.

#### Scenario: Additive compatibility
- **WHEN** existing article responses are compared with the previous version with `inReadingList` removed
- **THEN** every other field is identical

### Requirement: The fixed list route is not captured by the slug route
`GET /api/articles/reading-list` SHALL be handled by the reading-list handler, not by `GET /articles/:slug` with slug `reading-list`.

#### Scenario: Reading-list path wins
- **WHEN** a signed-in reader requests `GET /api/articles/reading-list`
- **THEN** the reading-list handler responds, not `GET /articles/:slug` with slug `reading-list`

### Requirement: readingListCount in reading-list response
`GET /api/articles/reading-list` SHALL include `readingListCount` (number) in its response body, alongside the existing `articlesCount`.

#### Scenario: Count in reading-list response
- **GIVEN** a signed-in reader has 5 visible articles saved to their reading list
- **WHEN** the reader requests `GET /api/articles/reading-list`
- **THEN** the response includes `articlesCount: 5` AND `readingListCount: 5`

#### Scenario: Count is zero when list is empty
- **GIVEN** a signed-in reader has no saved articles
- **WHEN** the reader requests `GET /api/articles/reading-list`
- **THEN** the response includes `articlesCount: 0` AND `readingListCount: 0`

#### Scenario: Existing fields are unchanged
- **GIVEN** the reading-list endpoint is called
- **THEN** the response still contains `articles` (array) and `articlesCount` (number) with identical values to before this change
