# Baseline: core

<!-- Current-state baseline generated on 2026-12-03.
     Derived exclusively from source code. Every field below references the
     code location where it was identified.
     Baseline confidence: High
     Reason: Five source files, all directly readable, behaviors are
     concrete HTTP calls, Redux wiring, and middleware dispatch logic. -->

## EXISTING Requirements

---

### Group: API Agent & Entry Points

#### Requirement: HTTP client targets a hardcoded API root URL

<!-- Evidence: src/agent.js :: line 6 -->

The agent SHALL define `API_ROOT` as `'https://conduit.productionready.io/api'`
and prepend it to every HTTP request URL.

##### Scenario: Agent constructs full URL for GET

- GIVEN the `requests.get('/user')` method is called
- THEN it issues a GET to `https://conduit.productionready.io/api/user`
<!-- Evidence: src/agent.js :: lines 6, 21-22 -->

##### Scenario: Agent constructs full URL for POST

- GIVEN `requests.post('/users', { user: {...} })` is called
- THEN it issues a POST to `https://conduit.productionready.io/api/users` with the body
<!-- Evidence: src/agent.js :: lines 6, 25-26 -->

---

#### Requirement: Agent provides four HTTP method wrappers

<!-- Evidence: src/agent.js :: lines 18-27 -->

The agent SHALL expose `del`, `get`, `put`, and `post` functions on an internal
`requests` object, each delegating to `superagent` with the `tokenPlugin` and
returning a promise that resolves to `response.body`.

##### Scenario: GET request returns body

- GIVEN a GET request to a valid endpoint
- THEN the returned promise resolves to `response.body` (the parsed JSON)
<!-- Evidence: src/agent.js :: lines 9, 21-22 -->

##### Scenario: PUT request sends body and returns response body

- GIVEN a PUT request with a body object
- THEN it sends the body to the endpoint and resolves to `response.body`
<!-- Evidence: src/agent.js :: lines 9, 23-24 -->

---

#### Requirement: Agent attaches JWT authorization header when token is set

<!-- Evidence: src/agent.js :: lines 11-16 -->

The agent SHALL maintain a mutable `token` variable (initialized `null`) and
attach `Authorization: Token <token>` to every request when the token is
non-null, via the `tokenPlugin` middleware.

##### Scenario: Authenticated request includes header

- GIVEN `agent.setToken('abc123')` has been called
- WHEN any request method is invoked
- THEN the request includes header `Authorization: Token abc123`
<!-- Evidence: src/agent.js :: lines 12-16, 95 -->

##### Scenario: Unauthenticated request omits header

- GIVEN `token` is `null` (initial state or after `setToken(null)`)
- WHEN any request method is invoked
- THEN the request does not include an `Authorization` header
<!-- Evidence: src/agent.js :: lines 11-16 -->

---

#### Requirement: Auth namespace provides current, login, register, and save operations

<!-- Evidence: src/agent.js :: lines 29-38 -->

The agent SHALL export an `Auth` object with:

| Method | Parameters | HTTP | Endpoint |
| ------ | ---------- | ---- | -------- |
| `current` | none | GET | `/user` |
| `login` | `email, password` | POST | `/users/login` with `{ user: { email, password } }` |
| `register` | `username, email, password` | POST | `/users` with `{ user: { username, email, password } }` |
| `save` | `user` object | PUT | `/user` with `{ user }` |

##### Scenario: Login request

- GIVEN email `'user@example.com'` and password `'secret'`
- WHEN `agent.Auth.login(email, password)` is called
- THEN it POSTs to `/users/login` with body `{ user: { email, password } }`
<!-- Evidence: src/agent.js :: lines 32-33 -->

##### Scenario: Save user profile

- GIVEN a user object `{ username, email, bio, image }`
- WHEN `agent.Auth.save(user)` is called
- THEN it PUTs to `/user` with body `{ user }`
<!-- Evidence: src/agent.js :: lines 36-37 -->

---

#### Requirement: Tags namespace provides getAll operation

<!-- Evidence: src/agent.js :: lines 40-42 -->

The agent SHALL export a `Tags` object with a single method `getAll` that
issues GET `/tags`.

##### Scenario: Fetch all tags

- WHEN `agent.Tags.getAll()` is called
- THEN it GETs `/tags` and resolves to the response body

---

#### Requirement: Articles namespace provides 10 article operations with pagination

<!-- Evidence: src/agent.js :: lines 44-69 -->

The agent SHALL export an `Articles` object with methods for listing,
retrieving, creating, updating, deleting, favoriting/unfavoriting, and
filtering articles. The `limit` helper (line 44) and `omitSlug` helper
(line 45) are used internally.

| Method | Parameters | HTTP | Endpoint |
| ------ | ---------- | ---- | -------- |
| `all` | `page` | GET | `/articles?limit=10&offset=...` |
| `byAuthor` | `author, page` | GET | `/articles?author=...&limit=5&offset=...` |
| `byTag` | `tag, page` | GET | `/articles?tag=...&limit=10&offset=...` |
| `del` | `slug` | DELETE | `/articles/{slug}` |
| `favorite` | `slug` | POST | `/articles/{slug}/favorite` |
| `favoritedBy` | `author, page` | GET | `/articles?favorited=...&limit=5&offset=...` |
| `feed` | none | GET | `/articles/feed?limit=10&offset=0` |
| `get` | `slug` | GET | `/articles/{slug}` |
| `unfavorite` | `slug` | DELETE | `/articles/{slug}/favorite` |
| `update` | `article` object | PUT | `/articles/{article.slug}` with `{ article: omitSlug(article) }` |
| `create` | `article` object | POST | `/articles` with `{ article }` |

##### Scenario: Global article list with pagination

- GIVEN page index `2`
- WHEN `agent.Articles.all(2)` is called
- THEN it GETs `/articles?limit=10&offset=20`
<!-- Evidence: src/agent.js :: lines 44, 47-48 -->

##### Scenario: Feed articles (always page 0)

- WHEN `agent.Articles.feed()` is called
- THEN it GETs `/articles/feed?limit=10&offset=0`
<!-- Evidence: src/agent.js :: lines 59-60 -->

##### Scenario: Update article omits slug from body

- GIVEN an article `{ slug: 'my-post', title: 'New Title', ... }`
- WHEN `agent.Articles.update(article)` is called
- THEN it PUTs to `/articles/my-post` with body `{ article: { title: 'New Title', ... } }` (slug stripped)
<!-- Evidence: src/agent.js :: lines 45, 65-66 -->

<!-- RISK [Low]: `omitSlug` uses `Object.assign({}, article, { slug: undefined })` —
     the slug key still exists in the result object with value `undefined`, not removed.
     Some backends may serialize `{ slug: undefined }` as `"slug":null` or omit it;
     behavior depends on the JSON serializer. -->

---

#### Requirement: Comments namespace provides create, delete, and list operations

<!-- Evidence: src/agent.js :: lines 71-78 -->

The agent SHALL export a `Comments` object with:

| Method | Parameters | HTTP | Endpoint |
| ------ | ---------- | ---- | -------- |
| `create` | `slug, comment` | POST | `/articles/{slug}/comments` with `{ comment }` |
| `delete` | `slug, commentId` | DELETE | `/articles/{slug}/comments/{commentId}` |
| `forArticle` | `slug` | GET | `/articles/{slug}/comments` |

##### Scenario: Create comment on article

- GIVEN slug `'my-post'` and comment `{ body: 'Great article!' }`
- WHEN `agent.Comments.create(slug, comment)` is called
- THEN it POSTs to `/articles/my-post/comments` with body `{ comment: { body: 'Great article!' } }`

##### Scenario: Delete comment by ID

- GIVEN slug `'my-post'` and commentId `42`
- WHEN `agent.Comments.delete(slug, commentId)` is called
- THEN it DELETEs `/articles/my-post/comments/42`

---

#### Requirement: Profile namespace provides follow, get, and unfollow operations

<!-- Evidence: src/agent.js :: lines 80-87 -->

The agent SHALL export a `Profile` object with:

| Method | Parameters | HTTP | Endpoint |
| ------ | ---------- | ---- | -------- |
| `follow` | `username` | POST | `/profiles/{username}/follow` |
| `get` | `username` | GET | `/profiles/{username}` |
| `unfollow` | `username` | DELETE | `/profiles/{username}/follow` |

---

#### Requirement: Agent exports setToken for runtime token management

<!-- Evidence: src/agent.js :: line 95 -->

The agent SHALL export `setToken(_token)` which assigns the given value to
the module-scoped `token` variable, controlling which requests include
authorization headers.

##### Scenario: Set token

- WHEN `agent.setToken('new-token')` is called
- THEN subsequent requests include `Authorization: Token new-token`
<!-- Evidence: src/agent.js :: lines 12-15, 95 -->

##### Scenario: Clear token

- WHEN `agent.setToken(null)` is called
- THEN subsequent requests omit the `Authorization` header
<!-- Evidence: src/agent.js :: lines 12-15, 95 -->

---

### Group: Application Bootstrap

#### Requirement: Entry point renders React tree into DOM root

<!-- Evidence: src/index.js :: lines 1-20 -->

The entry point SHALL render a React component tree wrapped in
`<Provider store={store}>` and `<ConnectedRouter history={history}>`
into the DOM element with id `'root'`.

##### Scenario: Application mounts

- GIVEN the DOM contains an element `#root`
- WHEN the application starts
- THEN ReactDOM renders the full component tree into that element

##### Scenario: Single route catches all paths

- GIVEN the router has a single `<Route path="/" component={App} />`
- WHEN the user navigates to any URL path
- THEN the `App` component is rendered
<!-- Evidence: src/index.js :: lines 14-16 -->

---

### Group: Redux Middleware

#### Requirement: promiseMiddleware handles actions with promise payloads

<!-- Evidence: src/middleware.js :: lines 10-47 -->

The `promiseMiddleware` SHALL detect when `action.payload` is a promise (has
a `.then` method), dispatch `ASYNC_START` before resolution, and dispatch the
original action with the resolved value (or error) after settlement.

##### Scenario: Promise resolves successfully

- GIVEN an action `{ type: 'LOGIN', payload: Promise<...> }` is dispatched
- WHEN the middleware intercepts it
- THEN it dispatches `{ type: ASYNC_START, subtype: 'LOGIN' }`
- AND after resolution, sets `action.payload = response` and dispatches `{ type: ASYNC_END, promise: response }`
- AND then dispatches the original action with the resolved payload
<!-- Evidence: src/middleware.js :: lines 11-27 -->

##### Scenario: Promise rejects with error

- GIVEN an action with a promise payload that rejects
- WHEN the middleware intercepts it
- THEN it sets `action.error = true` and `action.payload = error.response.body`
- AND dispatches `{ type: ASYNC_END, promise: action.payload }` (unless `skipTracking` is true)
- AND then dispatches the original action with error data
<!-- Evidence: src/middleware.js :: lines 28-40 -->

<!-- RISK [Medium]: `console.log('RESULT', res)` and `console.log('ERROR', error)` at
     lines 23 and 33 execute in all environments — these log to the browser console
     in production as well, potentially exposing sensitive response data. -->

---

#### Requirement: promiseMiddleware skips stale responses on view change

<!-- Evidence: src/middleware.js :: lines 14-15, 19-22, 29-32 -->

The `promiseMiddleware` SHALL record `viewChangeCounter` from Redux state at
dispatch time and skip further dispatch (both success and error paths) if
the counter has changed by the time the promise settles, unless
`action.skipTracking` is true.

##### Scenario: User navigates away during async request

- GIVEN a promise action is dispatched with `viewChangeCounter = 5`
- WHEN the user navigates to another page (counter changes to 6)
- AND the promise resolves
- THEN the middleware skips dispatch (returns early at line 21 or 31)

##### Scenario: Action with skipTracking always dispatches

- GIVEN a promise action with `skipTracking: true`
- WHEN the promise resolves after a view change
- THEN the middleware dispatches the result regardless of `viewChangeCounter`
<!-- Evidence: src/middleware.js :: lines 20, 30 -->

<!-- RISK [Medium]: The `viewChangeCounter` guard is checked but the action still
     mutates `action.payload` and `action.error` before the early return at lines 20-21
     and 30-31. The return skips the dispatch, but the mutation already occurred. -->

---

#### Requirement: localStorageMiddleware persists JWT on LOGIN and REGISTER

<!-- Evidence: src/middleware.js :: lines 49-54 -->

The `localStorageMiddleware` SHALL, on successful LOGIN or REGISTER actions,
store `action.payload.user.token` in `window.localStorage` under key `'jwt'`
and pass it to `agent.setToken()`.

##### Scenario: Login stores JWT

- GIVEN a successful LOGIN action with `{ payload: { user: { token: 'abc123' } } }`
- WHEN the middleware intercepts it
- THEN `localStorage['jwt']` is set to `'abc123'`
- AND `agent.setToken('abc123')` is called
<!-- Evidence: src/middleware.js :: lines 50-53 -->

##### Scenario: Failed login does not store JWT

- GIVEN a LOGIN action with `error: true`
- WHEN the middleware intercepts it
- THEN localStorage is not modified and `agent.setToken` is not called
<!-- Evidence: src/middleware.js :: line 51 -->

---

#### Requirement: localStorageMiddleware clears JWT on LOGOUT

<!-- Evidence: src/middleware.js :: lines 55-58 -->

The `localStorageMiddleware` SHALL, on any LOGOUT action, clear
`localStorage['jwt']` to an empty string and call `agent.setToken(null)`.

##### Scenario: Logout clears JWT

- GIVEN a LOGOUT action is dispatched
- WHEN the middleware intercepts it
- THEN `localStorage['jwt']` is set to `''`
- AND `agent.setToken(null)` is called

---

### Group: Root Reducer

#### Requirement: Root reducer combines 8 domain reducers and routerReducer

<!-- Evidence: src/reducer.js :: lines 1-22 -->

The root reducer SHALL use Redux's `combineReducers` to compose state from
eight domain reducers and one router reducer:

| State key | Reducer source |
| --------- | -------------- |
| `article` | `./reducers/article` |
| `articleList` | `./reducers/articleList` |
| `auth` | `./reducers/auth` |
| `common` | `./reducers/common` |
| `editor` | `./reducers/editor` |
| `home` | `./reducers/home` |
| `profile` | `./reducers/profile` |
| `settings` | `./reducers/settings` |
| `router` | `react-router-redux` routerReducer |

##### Scenario: Redux state shape includes all nine keys

- GIVEN the Redux store is created with the root reducer
- WHEN the initial state is read
- THEN the state object has keys: article, articleList, auth, common, editor, home, profile, settings, router

---

### Group: Redux Store

#### Requirement: Store applies three middleware in pipeline order

<!-- Evidence: src/store.js :: lines 13-17, 24-25 -->

The store SHALL apply middleware in this order:
1. `myRouterMiddleware` (react-router-redux, bound to `history`)
2. `promiseMiddleware` (async action handling)
3. `localStorageMiddleware` (JWT persistence)

##### Scenario: Middleware order in production

- GIVEN `process.env.NODE_ENV === 'production'`
- WHEN the store is created
- THEN middleware is applied in order: router, promise, localStorage
<!-- Evidence: src/store.js :: lines 16-17 -->

##### Scenario: Additional logger in non-production

- GIVEN `process.env.NODE_ENV !== 'production'`
- WHEN the store is created
- THEN a fourth middleware `createLogger()` from redux-logger is appended
<!-- Evidence: src/store.js :: lines 18-20 -->

---

#### Requirement: Store uses BrowserHistory for routing

<!-- Evidence: src/store.js :: line 10 -->

The store SHALL create a `history` instance via `createBrowserHistory()` from
the `history` package, exporting it for use by `ConnectedRouter` and
`routerMiddleware`.

---

#### Requirement: Store composes with Redux DevTools extension

<!-- Evidence: src/store.js :: line 25 -->

The store SHALL wrap middleware composition with `composeWithDevTools`
from `redux-devtools-extension/developmentOnly`, enabling Redux DevTools
integration when the browser extension is installed.

---

### Group: Field Inventory

<!-- Only fields that actually appear in the code. Every row MUST cite the
     code location where the field name was identified. -->

#### Entity / Resource: API Agent Config

<!-- Source: src/agent.js :: module-level declarations -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| API_ROOT | string | `'https://conduit.productionready.io/api'` | src/agent.js :: line 6 |
| token | string or null | not enumerated in code | src/agent.js :: line 11 |

#### Entity / Resource: Auth API Body

<!-- Source: src/agent.js :: lines 32-37 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| user.email | string | not enumerated in code | src/agent.js :: line 33 |
| user.password | string | not enumerated in code | src/agent.js :: line 33 |
| user.username | string | not enumerated in code | src/agent.js :: line 35 |

#### Entity / Resource: Article API Body

<!-- Source: src/agent.js :: lines 45, 65-68 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| article | object | not enumerated in code | src/agent.js :: line 68 |
| article.slug | string | not enumerated in code | src/agent.js :: line 66 |

#### Entity / Resource: Comment API Body

<!-- Source: src/agent.js :: lines 72-73 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| comment | object | not enumerated in code | src/agent.js :: line 73 |

#### Entity / Resource: Redux State Keys

<!-- Source: src/reducer.js :: lines 12-22 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| article | object | not enumerated in code | src/reducer.js :: line 13 |
| articleList | object | not enumerated in code | src/reducer.js :: line 14 |
| auth | object | not enumerated in code | src/reducer.js :: line 15 |
| common | object | not enumerated in code | src/reducer.js :: line 16 |
| editor | object | not enumerated in code | src/reducer.js :: line 17 |
| home | object | not enumerated in code | src/reducer.js :: line 18 |
| profile | object | not enumerated in code | src/reducer.js :: line 19 |
| settings | object | not enumerated in code | src/reducer.js :: line 20 |
| router | object | not enumerated in code | src/reducer.js :: line 21 |

#### Entity / Resource: localStorage Keys

<!-- Source: src/middleware.js :: lines 52, 56 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| jwt | string | not enumerated in code | src/middleware.js :: lines 52, 56 |

#### Entity / Resource: Promise Middleware Action Fields

<!-- Source: src/middleware.js :: lines 10-47 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| action.type | string | not enumerated in code | src/middleware.js :: line 12 |
| action.payload | Promise or any | not enumerated in code | src/middleware.js :: line 11 |
| action.skipTracking | boolean | `true`, `false` | src/middleware.js :: lines 15, 20, 30, 36 |
| action.error | boolean | `true`, `false` | src/middleware.js :: line 34 |

#### Entity / Resource: LocalStorage Middleware Action Fields

<!-- Source: src/middleware.js :: lines 50-53 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| action.payload.user.token | string | not enumerated in code | src/middleware.js :: line 52 |
