# Baseline: reducers

<!-- Current-state baseline generated on 2026-12-03.
     Derived exclusively from source code. Every field below references the
     code location where it was identified.
     Baseline confidence: High
     Reason: Eight source files, each a single pure reducer function with
     switch-case over known action types. No external dependencies beyond
     the action type constants. -->

## EXISTING Requirements

---

### Group: article Reducer

#### Requirement: article reducer manages current article and its comments

<!-- Evidence: src/reducers/article.js :: lines 1-35 -->

The article reducer SHALL maintain state with `article` and `comments` keys,
populated on `ARTICLE_PAGE_LOADED` from a dual-payload action (two parallel
API responses), and cleared to `{}` on `ARTICLE_PAGE_UNLOADED`.

##### Scenario: Article page loads with article and comments

- GIVEN action `{ type: ARTICLE_PAGE_LOADED, payload: [{ article: {...} }, { comments: [...] }] }`
- WHEN the reducer handles it
- THEN state is `{ article: payload[0].article, comments: payload[1].comments }`
<!-- Evidence: src/reducers/article.js :: lines 10-15 -->

##### Scenario: Article page unloads

- GIVEN action `{ type: ARTICLE_PAGE_UNLOADED }`
- WHEN the reducer handles it
- THEN state is reset to `{}`
<!-- Evidence: src/reducers/article.js :: lines 16-17 -->

---

#### Requirement: article reducer appends comments on ADD_COMMENT

<!-- Evidence: src/reducers/article.js :: lines 18-25 -->

The article reducer SHALL, on `ADD_COMMENT`, append `action.payload.comment`
to the existing `comments` array and set `commentErrors` to the error payload
when `action.error` is true.

##### Scenario: Successful comment add

- GIVEN state `{ article: {...}, comments: [c1] }` and action with `error: false`
- WHEN the reducer handles `ADD_COMMENT`
- THEN state is `{ article: {...}, comments: [c1, c2], commentErrors: null }`

##### Scenario: Failed comment add

- GIVEN action with `error: true` and `payload.errors: { body: 'too short' }`
- WHEN the reducer handles `ADD_COMMENT`
- THEN state sets `commentErrors` to the errors object
- AND comments remain unchanged (the error path sets comments to `null` on this branch)
<!-- Evidence: src/reducers/article.js :: lines 22-24 -->
<!-- RISK [Medium]: On error, `comments` is set to `null` (line 23) rather than preserved.
     This clears all comments on a failed add attempt. -->

---

#### Requirement: article reducer removes comment by ID on DELETE_COMMENT

<!-- Evidence: src/reducers/article.js :: lines 26-31 -->

The article reducer SHALL, on `DELETE_COMMENT`, read `action.commentId` and
filter it from the `comments` array.

##### Scenario: Comment removed from list

- GIVEN state `{ comments: [{ id: 1 }, { id: 2 }] }` and action `{ commentId: 1 }`
- WHEN the reducer handles `DELETE_COMMENT`
- THEN state is `{ comments: [{ id: 2 }] }`

---

### Group: articleList Reducer

#### Requirement: articleList reducer manages paginated article listing state

<!-- Evidence: src/reducers/articleList.js :: lines 1-86 -->

The articleList reducer SHALL maintain state with `articles`, `articlesCount`,
`currentPage`, `tab`, `tag`, and `pager` keys, handling listing across
Home, Profile, and ProfileFavorites pages.

##### Scenario: Page changes

- GIVEN action `{ type: SET_PAGE, payload: { articles: [...], articlesCount: 42 }, page: 2 }`
- WHEN the reducer handles it
- THEN state updates articles, articlesCount, and currentPage from action fields
<!-- Evidence: src/reducers/articleList.js :: lines 32-38 -->

##### Scenario: Tag filter applied

- GIVEN action `{ type: APPLY_TAG_FILTER, payload: {...}, tag: 'react', pager: {...} }`
- WHEN the reducer handles it
- THEN state sets tab to `null`, tag to action.tag, currentPage to 0
<!-- Evidence: src/reducers/articleList.js :: lines 39-48 -->

---

#### Requirement: articleList reducer updates favorite count inline on article list

<!-- Evidence: src/reducers/articleList.js :: lines 17-31 -->

The articleList reducer SHALL, on `ARTICLE_FAVORITED` or `ARTICLE_UNFAVORITED`,
find the matching article by slug in `state.articles` and update its
`favorited` and `favoritesCount` fields from `action.payload.article`.

##### Scenario: Article favorited in list

- GIVEN state with `articles: [{ slug: 'post-1', favorited: false, favoritesCount: 5 }]`
- WHEN action `{ type: ARTICLE_FAVORITED, payload: { article: { slug: 'post-1', favorited: true, favoritesCount: 6 } } }` is dispatched
- THEN the article in the list is updated to `{ slug: 'post-1', favorited: true, favoritesCount: 6 }`

---

#### Requirement: articleList reducer resets to empty on page unload

<!-- Evidence: src/reducers/articleList.js :: lines 59-60, 80-82 -->

The articleList reducer SHALL reset state to `{}` on `HOME_PAGE_UNLOADED`,
`PROFILE_PAGE_UNLOADED`, and `PROFILE_FAVORITES_PAGE_UNLOADED`.

##### Scenario: Home page unloads

- GIVEN any non-empty state and action `{ type: HOME_PAGE_UNLOADED }`
- WHEN the reducer handles it
- THEN state is `{}`

---

#### Requirement: articleList reducer loads listing data on Home and Profile page loads

<!-- Evidence: src/reducers/articleList.js :: lines 49-58, 71-79 -->

The articleList reducer SHALL, on `HOME_PAGE_LOADED`, extract tags from
`payload[0].tags` and articles from `payload[1].articles` and `payload[1].articlesCount`,
and set `tab` from `action.tab`. On `PROFILE_PAGE_LOADED` and
`PROFILE_FAVORITES_PAGE_LOADED`, it extracts only article data from `payload[1]`.

##### Scenario: Home page loads with tags and articles

- GIVEN action with `payload: [{ tags: [...] }, { articles: [...], articlesCount: 100 }]`
- WHEN the reducer handles `HOME_PAGE_LOADED`
- THEN state includes tags, articles, articlesCount, currentPage: 0, and tab from action

---

### Group: auth Reducer

#### Requirement: auth reducer manages login/register form state

<!-- Evidence: src/reducers/auth.js :: lines 1-34 -->

The auth reducer SHALL maintain form field values via dynamic key-value storage
(`UPDATE_FIELD_AUTH`), track in-progress state during async submissions,
and report errors from failed login/register attempts.

##### Scenario: Form field updated dynamically

- GIVEN action `{ type: UPDATE_FIELD_AUTH, key: 'email', value: 'user@test.com' }`
- WHEN the reducer handles it
- THEN state sets `state['email']` to `'user@test.com'`
<!-- Evidence: src/reducers/auth.js :: lines 27-28 -->

##### Scenario: Login in progress

- GIVEN action `{ type: ASYNC_START, subtype: LOGIN }`
- WHEN the reducer handles it
- THEN state sets `inProgress: true`
<!-- Evidence: src/reducers/auth.js :: lines 22-25 -->

##### Scenario: Login completes with error

- GIVEN action `{ type: LOGIN, error: true, payload: { errors: { email: 'required' } } }`
- WHEN the reducer handles it
- THEN state sets `inProgress: false` and `errors` to the error object
<!-- Evidence: src/reducers/auth.js :: lines 12-18 -->

##### Scenario: Auth page unloads

- GIVEN action `{ type: LOGIN_PAGE_UNLOADED }` or `{ type: REGISTER_PAGE_UNLOADED }`
- WHEN the reducer handles it
- THEN state is reset to `{}`
<!-- Evidence: src/reducers/auth.js :: lines 19-21 -->

---

### Group: common Reducer

#### Requirement: common reducer maintains shared application state

<!-- Evidence: src/reducers/common.js :: lines 20-24 -->

The common reducer SHALL maintain a default state with three keys:
`appName: 'Conduit'`, `token: null`, and `viewChangeCounter: 0`.

##### Scenario: Initial state

- GIVEN the reducer receives an action before any state mutations
- THEN the initial state is `{ appName: 'Conduit', token: null, viewChangeCounter: 0 }`

---

#### Requirement: common reducer hydrates on APP_LOAD

<!-- Evidence: src/reducers/common.js :: lines 28-34 -->

The common reducer SHALL, on `APP_LOAD`, set `token` from `action.token`,
`appLoaded` to `true`, and `currentUser` from `action.payload.user`
(falling back to `null` if payload is absent).

##### Scenario: App loads with token and user

- GIVEN action `{ type: APP_LOAD, token: 'jwt-abc', payload: { user: { username: 'jane' } } }`
- WHEN the reducer handles it
- THEN state is `{ appName: 'Conduit', token: 'jwt-abc', appLoaded: true, currentUser: { username: 'jane' }, viewChangeCounter: 0 }`

---

#### Requirement: common reducer sets redirect URL on navigation-triggering actions

<!-- Evidence: src/reducers/common.js :: lines 35-57 -->

The common reducer SHALL set `redirectTo` on these actions:

| Action | redirectTo value |
| ------ | ---------------- |
| `REDIRECT` | `null` (consumes the redirect) |
| `LOGOUT` | `'/'` |
| `ARTICLE_SUBMITTED` | `'/article/{slug}'` from payload |
| `SETTINGS_SAVED` | `'/'` on success, `null` on error |
| `LOGIN` / `REGISTER` | `'/'` on success, `null` on error |
| `DELETE_ARTICLE` | `'/'` |

##### Scenario: Redirect after article submit

- GIVEN action `{ type: ARTICLE_SUBMITTED, payload: { article: { slug: 'my-post' } } }`
- WHEN the reducer handles it
- THEN state sets `redirectTo: '/article/my-post'`

##### Scenario: Redirect consumed

- GIVEN state with `redirectTo: '/article/my-post'`
- WHEN action `{ type: REDIRECT }` is dispatched
- THEN state sets `redirectTo: null`

---

#### Requirement: common reducer increments viewChangeCounter on every page unload

<!-- Evidence: src/reducers/common.js :: lines 58-66 -->

The common reducer SHALL increment `viewChangeCounter` by 1 on each of eight
page-unload actions: `ARTICLE_PAGE_UNLOADED`, `EDITOR_PAGE_UNLOADED`,
`HOME_PAGE_UNLOADED`, `PROFILE_PAGE_UNLOADED`, `PROFILE_FAVORITES_PAGE_UNLOADED`,
`SETTINGS_PAGE_UNLOADED`, `LOGIN_PAGE_UNLOADED`, `REGISTER_PAGE_UNLOADED`.

##### Scenario: View counter increments on article page unload

- GIVEN state `{ viewChangeCounter: 3 }`
- WHEN action `{ type: ARTICLE_PAGE_UNLOADED }` is dispatched
- THEN state is `{ viewChangeCounter: 4 }`

---

### Group: editor Reducer

#### Requirement: editor reducer manages article editor form state

<!-- Evidence: src/reducers/editor.js :: lines 1-54 -->

The editor reducer SHALL maintain form fields: `articleSlug`, `title`,
`description`, `body`, `tagInput`, and `tagList` (array), populated on
`EDITOR_PAGE_LOADED` from `action.payload.article` or reset to defaults.

##### Scenario: Editor page loads for new article

- GIVEN action `{ type: EDITOR_PAGE_LOADED }` with no payload
- WHEN the reducer handles it
- THEN state is `{ articleSlug: '', title: '', description: '', body: '', tagInput: '', tagList: [] }`
<!-- Evidence: src/reducers/editor.js :: lines 16-22 -->

##### Scenario: Editor page loads for existing article

- GIVEN action with `payload.article`
- WHEN the reducer handles `EDITOR_PAGE_LOADED`
- THEN state fields are populated from `payload.article` (slug, title, description, body, tagList)

---

#### Requirement: editor reducer manages tag list with add and remove operations

<!-- Evidence: src/reducers/editor.js :: lines 36-46 -->

The editor reducer SHALL, on `ADD_TAG`, append `state.tagInput` to `state.tagList`
and clear `tagInput` to `''`. On `REMOVE_TAG`, it SHALL filter out the tag
named in `action.tag` from `state.tagList`.

##### Scenario: Tag added from input

- GIVEN state `{ tagInput: 'react', tagList: ['javascript'] }`
- WHEN action `{ type: ADD_TAG }` is dispatched
- THEN state is `{ tagInput: '', tagList: ['javascript', 'react'] }`

##### Scenario: Tag removed from list

- GIVEN state `{ tagList: ['react', 'javascript'] }` and action `{ type: REMOVE_TAG, tag: 'react' }`
- WHEN the reducer handles it
- THEN state is `{ tagList: ['javascript'] }`

---

#### Requirement: editor reducer tracks article submission progress and errors

<!-- Evidence: src/reducers/editor.js :: lines 25-35 -->

The editor reducer SHALL set `inProgress: true` when `ASYNC_START` with
`subtype === ARTICLE_SUBMITTED` is dispatched, and set `inProgress: null`
plus `errors` on `ARTICLE_SUBMITTED` completion.

##### Scenario: Article submission in progress

- GIVEN action `{ type: ASYNC_START, subtype: ARTICLE_SUBMITTED }`
- WHEN the reducer handles it
- THEN state sets `inProgress: true`

##### Scenario: Article submitted with error

- GIVEN action `{ type: ARTICLE_SUBMITTED, error: true, payload: { errors: {...} } }`
- WHEN the reducer handles it
- THEN state sets `inProgress: null` and `errors` to the error object

---

### Group: home Reducer

#### Requirement: home reducer manages tags list for home page

<!-- Evidence: src/reducers/home.js :: lines 1-15 -->

The home reducer SHALL maintain `tags` from `action.payload[0].tags`
on `HOME_PAGE_LOADED` and reset to `{}` on `HOME_PAGE_UNLOADED`.

##### Scenario: Home page loads tags

- GIVEN action `{ type: HOME_PAGE_LOADED, payload: [{ tags: ['react', 'redux'] }] }`
- WHEN the reducer handles it
- THEN state is `{ tags: ['react', 'redux'] }`

---

### Group: profile Reducer

#### Requirement: profile reducer stores profile data on page load

<!-- Evidence: src/reducers/profile.js :: lines 1-24 -->

The profile reducer SHALL replace its entire state with `action.payload[0].profile`
on `PROFILE_PAGE_LOADED` (not merging, spreading the full profile object).

##### Scenario: Profile page loads

- GIVEN action `{ type: PROFILE_PAGE_LOADED, payload: [{ profile: { username: 'jane', bio: '...' } }] }`
- WHEN the reducer handles it
- THEN state is `{ username: 'jane', bio: '...' }` (spreading the profile)

---

#### Requirement: profile reducer updates follow status on follow/unfollow

<!-- Evidence: src/reducers/profile.js :: lines 16-20 -->

The profile reducer SHALL, on `FOLLOW_USER` or `UNFOLLOW_USER`, replace
state entirely with `action.payload.profile`.

##### Scenario: User followed

- GIVEN action `{ type: FOLLOW_USER, payload: { profile: { username: 'jane', following: true } } }`
- WHEN the reducer handles it
- THEN state is `{ username: 'jane', following: true }`

---

### Group: settings Reducer

#### Requirement: settings reducer manages settings save progress and errors

<!-- Evidence: src/reducers/settings.js :: lines 1-25 -->

The settings reducer SHALL set `inProgress: true` on `ASYNC_START` (without
checking subtype — any async action triggers it), and set `inProgress: false`
plus `errors` on `SETTINGS_SAVED` completion.

##### Scenario: Settings save in progress

- GIVEN action `{ type: ASYNC_START }`
- WHEN the reducer handles it
- THEN state sets `inProgress: true`
<!-- Evidence: src/reducers/settings.js :: lines 17-21 -->

<!-- RISK [Medium]: The settings reducer's `ASYNC_START` handler does not check
     `action.subtype` (unlike auth.js which checks `subtype === LOGIN || subtype === REGISTER`).
     Any async action (e.g., fetching articles) will set `inProgress: true` in the
     settings reducer, even when the user is on a different page. -->

---

#### Requirement: settings reducer resets on page unload

<!-- Evidence: src/reducers/settings.js :: lines 15-16 -->

The settings reducer SHALL reset state to `{}` on `SETTINGS_PAGE_UNLOADED`.

---

### Group: Field Inventory

<!-- Only fields that actually appear in the code. Every row MUST cite the
     code location where the field name was identified. -->

#### Entity / Resource: article State

<!-- Source: src/reducers/article.js :: lines 8-35 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| article | object | not enumerated in code | src/reducers/article.js :: line 13 |
| comments | array | not enumerated in code | src/reducers/article.js :: line 14 |
| commentErrors | object or null | not enumerated in code | src/reducers/article.js :: line 21 |

#### Entity / Resource: articleList State

<!-- Source: src/reducers/articleList.js :: lines 15-86 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| articles | array | not enumerated in code | src/reducers/articleList.js :: line 21 |
| articlesCount | number | not enumerated in code | src/reducers/articleList.js :: line 36 |
| currentPage | number | not enumerated in code | src/reducers/articleList.js :: line 37 |
| tab | string or null | not enumerated in code | src/reducers/articleList.js :: line 45 |
| tag | string or null | not enumerated in code | src/reducers/articleList.js :: line 46 |
| pager | object | not enumerated in code | src/reducers/articleList.js :: line 42 |

#### Entity / Resource: auth State

<!-- Source: src/reducers/auth.js :: lines 10-34 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| inProgress | boolean | `true`, `false` | src/reducers/auth.js :: lines 16, 24 |
| errors | object or null | not enumerated in code | src/reducers/auth.js :: line 17 |
| [action.key] | dynamic | not enumerated in code | src/reducers/auth.js :: line 28 |

#### Entity / Resource: common State

<!-- Source: src/reducers/common.js :: lines 20-66 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| appName | string | `'Conduit'` | src/reducers/common.js :: line 21 |
| token | string or null | not enumerated in code | src/reducers/common.js :: line 22 |
| viewChangeCounter | number | not enumerated in code | src/reducers/common.js :: line 23 |
| appLoaded | boolean | `true` | src/reducers/common.js :: line 32 |
| currentUser | object or null | not enumerated in code | src/reducers/common.js :: line 33 |
| redirectTo | string or null | not enumerated in code | src/reducers/common.js :: lines 36-57 |

#### Entity / Resource: editor State

<!-- Source: src/reducers/editor.js :: lines 11-54 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| articleSlug | string | not enumerated in code | src/reducers/editor.js :: line 16 |
| title | string | not enumerated in code | src/reducers/editor.js :: line 17 |
| description | string | not enumerated in code | src/reducers/editor.js :: line 18 |
| body | string | not enumerated in code | src/reducers/editor.js :: line 19 |
| tagInput | string | not enumerated in code | src/reducers/editor.js :: line 20 |
| tagList | array | not enumerated in code | src/reducers/editor.js :: line 21 |
| inProgress | boolean or null | `true`, `null` | src/reducers/editor.js :: lines 28, 33 |
| errors | object or null | not enumerated in code | src/reducers/editor.js :: line 29 |

#### Entity / Resource: home State

<!-- Source: src/reducers/home.js :: lines 3-15 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| tags | array | not enumerated in code | src/reducers/home.js :: line 8 |

#### Entity / Resource: profile State

<!-- Source: src/reducers/profile.js :: lines 8-24 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| (profile properties) | dynamic | not enumerated in code | src/reducers/profile.js :: lines 12, 19 |

#### Entity / Resource: settings State

<!-- Source: src/reducers/settings.js :: lines 7-25 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| inProgress | boolean | `true`, `false` | src/reducers/settings.js :: lines 12, 20 |
| errors | object or null | not enumerated in code | src/reducers/settings.js :: line 13 |
