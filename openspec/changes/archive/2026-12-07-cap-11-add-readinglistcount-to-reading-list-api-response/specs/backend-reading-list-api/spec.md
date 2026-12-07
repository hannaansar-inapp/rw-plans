## ADDED Requirements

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

## MODIFIED Requirements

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
