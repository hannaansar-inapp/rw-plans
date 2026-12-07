# Baseline: components

<!-- Current-state baseline generated on 2026-12-03.
     Derived exclusively from source code. Every field below references the
     code location where it was identified.
     Baseline confidence: High
     Reason: 22 component files across 14 top-level components, 8 Article
     sub-components, and 4 Home sub-components. All directly readable, behaviors
     are concrete React rendering and Redux dispatch logic. -->

## Purpose
Describes the React 16 + Redux 3 + react-router 4 frontend component library for the Conduit publishing application, including App Shell, article display, user authentication, and navigation. Each component maps to source code in `src/components/` with concrete rendering and Redux dispatch logic.

## EXISTING Requirements

---

### Group: App Shell & Routing

#### Requirement: App component routes nine paths to page components

<!-- Evidence: src/components/App.js :: lines 58-68 -->

The App component SHALL render a `<Switch>` with nine `<Route>` entries mapping
URL paths to page components:

| Route path | Component |
| ---------- | --------- |
| `/` (exact) | Home |
| `/login` | Login |
| `/register` | Register |
| `/editor/:slug` | Editor |
| `/editor` | Editor |
| `/article/:id` | Article |
| `/settings` | Settings |
| `/@:username/favorites` | ProfileFavorites |
| `/@:username` | Profile |

##### Scenario: Navigate to article page

- GIVEN the URL is `/article/my-post`
- WHEN the router matches
- THEN the Article component is rendered with `match.params.id === 'my-post'`

##### Scenario: Navigate to edit existing article

- GIVEN the URL is `/editor/my-post`
- WHEN the router matches
- THEN the Editor component is rendered with `match.params.slug === 'my-post'`

---

#### Requirement: App component hydrates from localStorage on mount

<!-- Evidence: src/components/App.js :: lines 42-49 -->

The App component SHALL, on `componentWillMount`, read JWT from
`window.localStorage.getItem('jwt')`, set it on the agent if present,
then dispatch `APP_LOAD` with the current user data (if authenticated) or
null payload (if not).

##### Scenario: App mounts with existing JWT

- GIVEN `localStorage['jwt']` is `'token-abc'`
- WHEN the App component mounts
- THEN `agent.setToken('token-abc')` is called
- AND `APP_LOAD` is dispatched with `payload: agent.Auth.current()` and `token: 'token-abc'`
<!-- Evidence: src/components/App.js :: lines 43-48 -->

##### Scenario: App mounts without JWT

- GIVEN `localStorage['jwt']` is `null`
- WHEN the App component mounts
- THEN `APP_LOAD` is dispatched with `payload: null` and `token: null`

---

#### Requirement: App component navigates on redirectTo state change

<!-- Evidence: src/components/App.js :: lines 34-40 -->

The App component SHALL, in `componentWillReceiveProps`, check for a
non-null `redirectTo` in the new props. When present, it SHALL dispatch
`push(nextProps.redirectTo)` via the Redux store and then dispatch `REDIRECT`
to consume the redirect flag.

##### Scenario: Redirect after article submission

- GIVEN common state has `redirectTo: '/article/my-post'`
- WHEN props update with the new redirect
- THEN the router navigates to `/article/my-post` via `store.dispatch(push(...))`
- AND `REDIRECT` action is dispatched, clearing the flag
<!-- Evidence: src/components/App.js :: lines 35-39 -->

---

#### Requirement: App component renders Header unconditionally

<!-- Evidence: src/components/App.js :: lines 55-57, 74-76 -->

The App component SHALL always render the Header component with `appName` and
`currentUser` from Redux state, both when `appLoaded` is true (with routes)
and when it is false (standalone header only).

##### Scenario: Loading state renders header only

- GIVEN `appLoaded` is false
- WHEN the App renders
- THEN only the Header is rendered (no route switch)

---

### Group: Header

#### Requirement: Header renders logged-out navigation when no current user

<!-- Evidence: src/components/Header.js :: lines 4-31 -->

The Header component SHALL render a `<LoggedOutView>` when `currentUser` is
null/undefined, showing links to Home, Sign in, and Sign up.

##### Scenario: Logged out user sees auth links

- GIVEN `currentUser` is null
- WHEN the Header renders
- THEN it shows three navigation links: Home (`/`), Sign in (`/login`), Sign up (`/register`)

##### Scenario: Logged in user sees no logged-out links

- GIVEN `currentUser` is a non-null object
- WHEN `<LoggedOutView>` renders
- THEN it returns `null`

---

#### Requirement: Header renders logged-in navigation with user profile link

<!-- Evidence: src/components/Header.js :: lines 33-70 -->

The Header component SHALL render a `<LoggedInView>` when `currentUser` is
present, showing links to Home, New Post (`/editor`), Settings (`/settings`),
and the user's profile page (`/@{username}`) with their avatar image.

##### Scenario: Logged in user sees profile link with avatar

- GIVEN `currentUser: { username: 'jane', image: 'https://...' }`
- WHEN the Header renders
- THEN the navigation includes a link to `/@jane` with an `<img>` of the user's avatar

---

#### Requirement: Header renders app name as brand link to home

<!-- Evidence: src/components/Header.js :: lines 78-80 -->

The Header component SHALL render the `appName` prop (lowercased) as a
`<Link to="/">` brand link.

---

### Group: Home Page

#### Requirement: Home component selects feed or global tab based on authentication

<!-- Evidence: src/components/Home/index.js :: lines 31-38 -->

The Home component SHALL, on mount, choose `tab: 'feed'` when a JWT token is
present (authenticated user) and `tab: 'all'` when absent (unauthenticated),
then dispatch `HOME_PAGE_LOADED` with the corresponding article list
(`agent.Articles.feed` or `agent.Articles.all`) and tags from
`agent.Tags.getAll()`.

##### Scenario: Authenticated user sees feed tab

- GIVEN `token` is non-null
- WHEN the Home component mounts
- THEN `HOME_PAGE_LOADED` is dispatched with `tab: 'feed'` and `agent.Articles.feed`

##### Scenario: Unauthenticated user sees global tab

- GIVEN `token` is null
- WHEN the Home component mounts
- THEN `HOME_PAGE_LOADED` is dispatched with `tab: 'all'` and `agent.Articles.all`

---

#### Requirement: Home component dispatches HOME_PAGE_UNLOADED on unmount

<!-- Evidence: src/components/Home/index.js :: lines 40-42 -->

The Home component SHALL dispatch `HOME_PAGE_UNLOADED` in `componentWillUnmount`.

---

#### Requirement: Banner hides when user is authenticated

<!-- Evidence: src/components/Home/Banner.js :: lines 3-17 -->

The Banner component SHALL return `null` when `token` is truthy, and render
the app name and tagline when `token` is falsy.

##### Scenario: Authenticated user sees no banner

- GIVEN `token` is `'abc123'`
- WHEN Banner renders
- THEN it returns `null`

##### Scenario: Unauthenticated user sees banner

- GIVEN `token` is `null` and `appName` is `'Conduit'`
- WHEN Banner renders
- THEN it displays `'conduit'` and `'A place to share your knowledge.'`

---

#### Requirement: MainView renders three tab options: Your Feed, Global Feed, Tag Filter

<!-- Evidence: src/components/Home/MainView.js :: lines 7-96 -->

The MainView component SHALL render three tab items within a feed toggle:
`YourFeedTab` (visible only when authenticated), `GlobalFeedTab` (always visible),
and `TagFilterTab` (visible only when a tag filter is active).

##### Scenario: Your Feed tab visible for authenticated user

- GIVEN `token` is non-null
- WHEN MainView renders
- THEN the 'Your Feed' tab is rendered

##### Scenario: Your Feed tab hidden for unauthenticated user

- GIVEN `token` is null
- WHEN MainView renders
- THEN the 'Your Feed' tab is not rendered (returns `null`)
<!-- Evidence: src/components/Home/MainView.js :: lines 8-25 -->

##### Scenario: Tag Filter tab shows active tag

- GIVEN `tag` is `'react'`
- WHEN MainView renders
- THEN the tab shows `# react` as the active filter

---

#### Requirement: MainView dispatches CHANGE_TAB on tab click

<!-- Evidence: src/components/Home/MainView.js :: lines 64-66 -->

The MainView component SHALL dispatch `CHANGE_TAB` with `tab`, `pager`, and
`payload` when the user clicks a tab link.

##### Scenario: Switch to Your Feed tab

- GIVEN the user clicks the 'Your Feed' tab
- WHEN the click handler fires
- THEN `CHANGE_TAB` is dispatched with `tab: 'feed'`, `pager: agent.Articles.feed`, `payload: agent.Articles.feed()`

---

#### Requirement: Tags component dispatches APPLY_TAG_FILTER on tag click

<!-- Evidence: src/components/Home/Tags.js :: lines 4-36 -->

The Tags component SHALL render each tag as a clickable link. On click, it
dispatches `APPLY_TAG_FILTER` via `props.onClickTag` with the tag name, a
pager function, and the article list promise.

##### Scenario: Click tag to filter articles

- GIVEN tag `'react'` is clicked
- WHEN the click handler fires
- THEN `onClickTag` is called with `tag: 'react'`, `pager: (page) => agent.Articles.byTag('react', page)`, `payload: agent.Articles.byTag('react')`

---

### Group: Auth Forms (Login & Register)

#### Requirement: Login form collects email and password

<!-- Evidence: src/components/Login.js :: lines 40-94 -->

The Login component SHALL render a form with email and password inputs, backed
by Redux state fields `email` and `password` via `UPDATE_FIELD_AUTH` actions.

##### Scenario: User types email

- GIVEN the user types `'user@test.com'` into the email field
- WHEN the onChange fires
- THEN `UPDATE_FIELD_AUTH` is dispatched with `key: 'email', value: 'user@test.com'`

---

#### Requirement: Login form dispatches LOGIN with promise payload

<!-- Evidence: src/components/Login.js :: lines 19-20 -->

The Login component SHALL dispatch `LOGIN` with `payload: agent.Auth.login(email, password)`
on form submission.

##### Scenario: Login form submitted

- GIVEN email `'user@test.com'` and password `'secret'`
- WHEN the form is submitted
- THEN `LOGIN` is dispatched with `payload: agent.Auth.login('user@test.com', 'secret')`

---

#### Requirement: Login form disables submit button during async operation

<!-- Evidence: src/components/Login.js :: line 82 -->

The Login component SHALL disable the submit button when `inProgress` is true
(from auth reducer state).

---

#### Requirement: Login component dispatches LOGIN_PAGE_UNLOADED on unmount

<!-- Evidence: src/components/Login.js :: lines 36-38 -->

The Login component SHALL dispatch `LOGIN_PAGE_UNLOADED` in `componentWillUnmount`.

---

#### Requirement: Register form collects username, email, and password

<!-- Evidence: src/components/Register.js :: lines 45-111 -->

The Register component SHALL render a form with username, email, and password
inputs, backed by Redux state fields via `UPDATE_FIELD_AUTH` actions.

##### Scenario: User types username

- GIVEN the user types `'jane'` into the username field
- WHEN the onChange fires
- THEN `UPDATE_FIELD_AUTH` is dispatched with `key: 'username', value: 'jane'`

---

#### Requirement: Register form dispatches REGISTER with promise payload

<!-- Evidence: src/components/Register.js :: lines 21-24 -->

The Register component SHALL dispatch `REGISTER` with
`payload: agent.Auth.register(username, email, password)` on form submission.

---

#### Requirement: Register component dispatches REGISTER_PAGE_UNLOADED on unmount

<!-- Evidence: src/components/Register.js :: lines 41-43 -->

The Register component SHALL dispatch `REGISTER_PAGE_UNLOADED` in `componentWillUnmount`.

---

### Group: Settings

#### Requirement: Settings form maintains local state for five profile fields

<!-- Evidence: src/components/Settings.js :: lines 11-39 -->

The SettingsForm component SHALL maintain local component state with five fields:
`image`, `username`, `bio`, `email`, and `password`, initialized from
`currentUser` on mount and updated via `componentWillReceiveProps`.

##### Scenario: Form prepopulated from current user

- GIVEN `currentUser: { username: 'jane', email: 'jane@test.com', bio: '...' }`
- WHEN the component mounts
- THEN local state is populated with `image`, `username`, `bio`, `email` from currentUser
- AND `password` is `''`
<!-- Evidence: src/components/Settings.js :: lines 41-50 -->

---

#### Requirement: Settings form omits password when empty on submit

<!-- Evidence: src/components/Settings.js :: lines 32-35 -->

The SettingsForm component SHALL, on form submission, delete the `password` key
from the user object if it is empty/falsy.

##### Scenario: Submit without password change

- GIVEN local state `password` is `''`
- WHEN the form is submitted
- THEN the `password` key is not included in the user object sent to `agent.Auth.save`

---

#### Requirement: Settings component dispatches SETTINGS_SAVED with promise payload

<!-- Evidence: src/components/Settings.js :: lines 134-135 -->

The Settings component SHALL dispatch `SETTINGS_SAVED` with
`payload: agent.Auth.save(user)` on form submission.

---

#### Requirement: Settings component provides logout button

<!-- Evidence: src/components/Settings.js :: lines 157-161 -->

The Settings component SHALL render a logout button that dispatches `LOGOUT`
on click.

---

#### Requirement: Settings component dispatches SETTINGS_PAGE_UNLOADED on unmount

<!-- Evidence: src/components/Settings.js :: line 136 -->

The Settings component SHALL dispatch `SETTINGS_PAGE_UNLOADED` on unmount via
`mapDispatchToProps.onUnload`.
<!-- Note: The mapDispatchToProps defines `onUnload` but the Settings component
     itself does not call componentWillUnmount. The SettingsForm inner component
     also does not call it. This means the unload action is defined but never
     invoked. -->
<!-- ZOMBIE CANDIDATE: Settings mapDispatchToProps defines `onUnload` (line 136)
     but neither the Settings class nor SettingsForm calls `this.props.onUnload`
     in componentWillUnmount. The SETTINGS_PAGE_UNLOADED action is never dispatched
     from the Settings page. -->

---

### Group: Editor

#### Requirement: Editor component renders form with five input fields and tag management

<!-- Evidence: src/components/Editor.js :: lines 94-175 -->

The Editor component SHALL render a form with inputs for title, description,
body (textarea), and tag input, plus a tag list display with remove buttons
for each tag.

##### Scenario: New article form (no slug)

- GIVEN `match.params.slug` is undefined
- WHEN the component mounts
- THEN `EDITOR_PAGE_LOADED` is dispatched with `payload: null`, clearing the form

##### Scenario: Edit existing article (has slug)

- GIVEN `match.params.slug` is `'my-post'`
- WHEN the component mounts
- THEN `EDITOR_PAGE_LOADED` is dispatched with `payload: agent.Articles.get('my-post')`

---

#### Requirement: Editor component submits article via create or update

<!-- Evidence: src/components/Editor.js :: lines 55-70 -->

The Editor component SHALL, on form submission, construct an article object
from form fields. If `articleSlug` is present, it SHALL call
`agent.Articles.update` (PUT). Otherwise it SHALL call `agent.Articles.create`
(POST). In both cases, the promise is dispatched as `ARTICLE_SUBMITTED`.

##### Scenario: Create new article

- GIVEN `articleSlug` is empty
- WHEN the form is submitted
- THEN `agent.Articles.create(article)` is called and dispatched as `ARTICLE_SUBMITTED`

##### Scenario: Update existing article

- GIVEN `articleSlug` is `'my-post'`
- WHEN the form is submitted
- THEN `agent.Articles.update(Object.assign(article, { slug: 'my-post' }))` is called

---

#### Requirement: Editor component dispatches EDITOR_PAGE_UNLOADED on unmount

<!-- Evidence: src/components/Editor.js :: lines 90-92 -->

The Editor component SHALL dispatch `EDITOR_PAGE_UNLOADED` in `componentWillUnmount`.

---

#### Requirement: Editor component reloads on slug parameter change

<!-- Evidence: src/components/Editor.js :: lines 73-81 -->

The Editor component SHALL, in `componentWillReceiveProps`, detect when
`match.params.slug` changes. If the new slug is present, it SHALL first
dispatch `EDITOR_PAGE_UNLOADED` then `EDITOR_PAGE_LOADED` with the new article.

---

#### Requirement: Editor add-tag handler triggers on Enter key

<!-- Evidence: src/components/Editor.js :: lines 44-49 -->

The Editor component SHALL listen for `onKeyUp` on the tag input field and
dispatch `ADD_TAG` when the Enter key (keyCode 13) is pressed.

---

### Group: Article Page

#### Requirement: Article component loads article and comments in parallel

<!-- Evidence: src/components/Article/index.js :: lines 22-27 -->

The Article component SHALL, on mount, dispatch `ARTICLE_PAGE_LOADED` with
`payload: Promise.all([agent.Articles.get(id), agent.Comments.forArticle(id)])`.

##### Scenario: Article page loads with dual payload

- GIVEN `match.params.id` is `'my-post'`
- WHEN the component mounts
- THEN `ARTICLE_PAGE_LOADED` is dispatched with payload containing both article and comments data

---

#### Requirement: Article component renders markdown body with sanitize

<!-- Evidence: src/components/Article/index.js :: line 38 -->

The Article component SHALL render the article body by passing it through
`marked()` with `sanitize: true`, then setting `dangerouslySetInnerHTML`.

---

#### Requirement: Article component shows edit/delete controls only to author

<!-- Evidence: src/components/Article/index.js :: lines 39-40 -->

The Article component SHALL compute `canModify` as true only when the current
user exists and their username matches the article author's username, then
pass it to `ArticleMeta` (which passes to `ArticleActions`).

##### Scenario: Author sees edit and delete buttons

- GIVEN `currentUser.username === article.author.username`
- WHEN the Article renders
- THEN `ArticleActions` shows Edit and Delete Article buttons

##### Scenario: Non-author sees no edit/delete buttons

- GIVEN `currentUser.username !== article.author.username`
- WHEN the Article renders
- THEN `ArticleActions` renders an empty `<span>`

---

#### Requirement: Article component dispatches ARTICLE_PAGE_UNLOADED on unmount

<!-- Evidence: src/components/Article/index.js :: lines 29-31 -->

The Article component SHALL dispatch `ARTICLE_PAGE_UNLOADED` in `componentWillUnmount`.

---

### Group: Article Meta & Actions

#### Requirement: ArticleMeta displays author link, avatar, and creation date

<!-- Evidence: src/components/Article/ArticleMeta.js :: lines 5-25 -->

The ArticleMeta component SHALL render the article author's avatar image,
username (as link to profile), and formatted creation date, plus the
`ArticleActions` component.

---

#### Requirement: ArticleActions dispatches DELETE_ARTICLE with promise payload

<!-- Evidence: src/components/Article/ArticleActions.js :: lines 7-10, 14-16 -->

The ArticleActions component SHALL, on delete button click, call
`agent.Articles.del(article.slug)` and dispatch `DELETE_ARTICLE` with the
promise as payload.

---

### Group: Comments

#### Requirement: CommentContainer shows comment input only for authenticated users

<!-- Evidence: src/components/Article/CommentContainer.js :: lines 6-38 -->

The CommentContainer component SHALL render `CommentInput` when `currentUser`
is present, and a sign-in/sign-up prompt when absent. In both cases it renders
`CommentList`.

##### Scenario: Authenticated user sees comment form

- GIVEN `currentUser` is non-null
- WHEN CommentContainer renders
- THEN `CommentInput` and `CommentList` are rendered

##### Scenario: Unauthenticated user sees sign-in prompt

- GIVEN `currentUser` is null
- WHEN CommentContainer renders
- THEN a paragraph with Sign in and sign up links is rendered, plus `CommentList`

<!-- RISK [Low]: Line 11 uses lowercase `<list-errors>` as a JSX component name,
     which React treats as an unknown HTML element rather than a component reference.
     The errors prop is passed but never actually rendered. -->
<!-- ZOMBIE CANDIDATE: `<list-errors errors={props.errors}></list-errors>` at
     src/components/Article/CommentContainer.js line 11 — lowercase tag name means
     React creates a raw DOM element, not the ListErrors component. Errors are never displayed. -->

---

#### Requirement: CommentInput maintains local body state and dispatches ADD_COMMENT

<!-- Evidence: src/components/Article/CommentInput.js :: lines 11-28 -->

The CommentInput component SHALL maintain local state `body: ''`, update it on
onChange, and on form submit call `agent.Comments.create(slug, { body })` then
dispatch `ADD_COMMENT` with the promise as payload, clearing local body.

---

#### Requirement: CommentList renders Comment for each comment in the array

<!-- Evidence: src/components/Article/CommentList.js :: lines 4-20 -->

The CommentList component SHALL map over `props.comments` and render a `<Comment>`
for each, passing `comment`, `currentUser`, `slug`, and `key={comment.id}`.

---

#### Requirement: Comment displays author info and conditional delete button

<!-- Evidence: src/components/Article/Comment.js :: lines 5-35 -->

The Comment component SHALL render the comment body, author avatar, author
username (linked to profile), creation date, and a `DeleteButton` that is
shown only when the current user is the comment's author.

---

#### Requirement: DeleteButton dispatches DELETE_COMMENT with promise and comment ID

<!-- Evidence: src/components/Article/DeleteButton.js :: lines 6-15 -->

The DeleteButton component SHALL, on icon click, call `agent.Comments.delete(slug, commentId)`
and dispatch `DELETE_COMMENT` with the promise as `payload` and `commentId` as a
separate action field.

---

### Group: Article Preview & List

#### Requirement: ArticlePreview renders article card with author, date, favorite button, and tags

<!-- Evidence: src/components/ArticlePreview.js :: lines 21-77 -->

The ArticlePreview component SHALL render a card containing the author's avatar
and username (linked to profile), creation date, a favorite/unfavorite toggle
button showing `favoritesCount`, the article title, description, and a list of
tag pills.

##### Scenario: Favorite button toggles state

- GIVEN `article.favorited` is `false`
- WHEN the user clicks the favorite button
- THEN `ARTICLE_UNFAVORITED` is NOT dispatched (the `else` branch fires `favorite`)
<!-- Evidence: src/components/ArticlePreview.js :: lines 27-34 -->

##### Scenario: Unfavorite button toggles state

- GIVEN `article.favorited` is `true`
- WHEN the user clicks the favorite button
- THEN `ARTICLE_UNFAVORITED` is dispatched via `props.unfavorite(article.slug)`

---

#### Requirement: ArticleList renders loading state, empty state, or article grid

<!-- Evidence: src/components/ArticleList.js :: lines 5-36 -->

The ArticleList component SHALL render three states:
- `'Loading...'` when `props.articles` is falsy
- `'No articles are here... yet.'` when `props.articles.length === 0`
- A mapped list of `ArticlePreview` components plus `ListPagination` otherwise

---

#### Requirement: ListPagination renders page number links when articles exceed 10

<!-- Evidence: src/components/ListPagination.js :: lines 11-56 -->

The ListPagination component SHALL return `null` when `articlesCount <= 10`.
Otherwise it SHALL compute the number of pages as `Math.ceil(articlesCount / 10)`
and render a clickable link for each page number (1-indexed).

##### Scenario: Pagination hidden for small article count

- GIVEN `articlesCount` is `5`
- WHEN ListPagination renders
- THEN it returns `null`

##### Scenario: Pagination shows 3 pages for 25 articles

- GIVEN `articlesCount` is `25`
- WHEN ListPagination renders
- THEN three page links (1, 2, 3) are rendered

---

#### Requirement: ListPagination dispatches SET_PAGE on page click

<!-- Evidence: src/components/ListPagination.js :: lines 6-9, 21-27 -->

The ListPagination component SHALL dispatch `SET_PAGE` with `page` and `payload`
when a page link is clicked. The payload is `props.pager(page)` if a pager
function exists, otherwise `agent.Articles.all(page)`.

---

### Group: Profile & ProfileFavorites

#### Requirement: Profile component loads profile and author's articles in parallel

<!-- Evidence: src/components/Profile.js :: lines 78-83 -->

The Profile component SHALL, on mount, dispatch `PROFILE_PAGE_LOADED` with
`payload: Promise.all([agent.Profile.get(username), agent.Articles.byAuthor(username)])`.

---

#### Requirement: Profile component shows Edit Profile Settings link for own profile

<!-- Evidence: src/components/Profile.js :: lines 13-24, 117-118 -->

The Profile component SHALL render `EditProfileSettings` (linking to `/settings`)
only when viewing the current user's own profile.

##### Scenario: Own profile shows edit link

- GIVEN `profile.username === currentUser.username`
- WHEN the Profile renders
- THEN the 'Edit Profile Settings' link to `/settings` is visible

---

#### Requirement: Profile component shows Follow/Unfollow button for other users

<!-- Evidence: src/components/Profile.js :: lines 26-56, 133-138 -->

The Profile component SHALL render a `FollowUserButton` that dispatches
`FOLLOW_USER` or `UNFOLLOW_USER` based on the current `profile.following` state.
The button is hidden when viewing one's own profile.

---

#### Requirement: Profile component renders article tabs and ArticleList

<!-- Evidence: src/components/Profile.js :: lines 89-159 -->

The Profile component SHALL render two tabs ('My Articles' and 'Favorited Articles')
and an `ArticleList` with data from `state.articleList`.

---

#### Requirement: ProfileFavorites extends Profile to load favorited articles

<!-- Evidence: src/components/ProfileFavorites.js :: lines 18-51 -->

The ProfileFavorites component SHALL extend Profile, overriding `componentWillMount`
to dispatch `PROFILE_PAGE_LOADED` with articles from `agent.Articles.favoritedBy`
instead of `agent.Articles.byAuthor`, and overriding `renderTabs` to highlight
the 'Favorited Articles' tab.

---

### Group: Error Display

#### Requirement: ListErrors renders error keys and messages as a list

<!-- Evidence: src/components/ListErrors.js :: lines 3-26 -->

The ListErrors component SHALL render `null` when `errors` is falsy. When present,
it SHALL iterate `Object.keys(errors)` and render each key-value pair as a list
item in format `"{key} {errors[key]}"`.

##### Scenario: No errors — nothing rendered

- GIVEN `errors` is `null`
- WHEN ListErrors renders
- THEN it returns `null`

##### Scenario: Errors displayed as list

- GIVEN `errors: { email: 'required', password: 'too short' }`
- WHEN ListErrors renders
- THEN it renders two `<li>` elements: `'email required'` and `'password too short'`

---

### Group: Field Inventory

<!-- Only fields that actually appear in the code. Every row MUST cite the
     code location where the field name was identified. -->

#### Entity / Resource: App Component Props

<!-- Source: src/components/App.js :: lines 18-24 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| appLoaded | boolean | not enumerated in code | src/components/App.js :: line 20 |
| appName | string | not enumerated in code | src/components/App.js :: line 21 |
| currentUser | object or null | not enumerated in code | src/components/App.js :: line 22 |
| redirectTo | string or null | not enumerated in code | src/components/App.js :: line 23 |

#### Entity / Resource: Header Component Props

<!-- Source: src/components/Header.js :: lines 72-89 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| appName | string | not enumerated in code | src/components/Header.js :: line 79 |
| currentUser | object or null | not enumerated in code | src/components/Header.js :: line 82 |

#### Entity / Resource: Login Component Form Fields

<!-- Source: src/components/Login.js :: lines 12-34 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| email | string | not enumerated in code | src/components/Login.js :: line 41 |
| password | string | not enumerated in code | src/components/Login.js :: line 42 |
| errors | object or null | not enumerated in code | src/components/Login.js :: line 56 |
| inProgress | boolean | not enumerated in code | src/components/Login.js :: line 82 |

#### Entity / Resource: Register Component Form Fields

<!-- Source: src/components/Register.js :: lines 12-38 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| username | string | not enumerated in code | src/components/Register.js :: line 48 |
| email | string | not enumerated in code | src/components/Register.js :: line 46 |
| password | string | not enumerated in code | src/components/Register.js :: line 47 |
| errors | object or null | not enumerated in code | src/components/Register.js :: line 63 |
| inProgress | boolean | not enumerated in code | src/components/Register.js :: line 98 |

#### Entity / Resource: SettingsForm Local State

<!-- Source: src/components/Settings.js :: lines 15-21 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| image | string | not enumerated in code | src/components/Settings.js :: line 16 |
| username | string | not enumerated in code | src/components/Settings.js :: line 17 |
| bio | string | not enumerated in code | src/components/Settings.js :: line 18 |
| email | string | not enumerated in code | src/components/Settings.js :: line 19 |
| password | string | not enumerated in code | src/components/Settings.js :: line 20 |

#### Entity / Resource: Editor Component Form Fields (from Redux)

<!-- Source: src/components/Editor.js :: lines 14-16, 57-61 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| articleSlug | string | not enumerated in code | src/components/Editor.js :: line 64 |
| title | string | not enumerated in code | src/components/Editor.js :: line 58 |
| description | string | not enumerated in code | src/components/Editor.js :: line 59 |
| body | string | not enumerated in code | src/components/Editor.js :: line 60 |
| tagInput | string | not enumerated in code | src/components/Editor.js :: line 140 |
| tagList | array | not enumerated in code | src/components/Editor.js :: line 61 |
| inProgress | boolean or null | not enumerated in code | src/components/Editor.js :: line 162 |
| errors | object or null | not enumerated in code | src/components/Editor.js :: line 101 |

#### Entity / Resource: Article Preview Props

<!-- Source: src/components/ArticlePreview.js :: lines 21-77 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| article | object | not enumerated in code | src/components/ArticlePreview.js :: line 22 |
| article.slug | string | not enumerated in code | src/components/ArticlePreview.js :: line 25 |
| article.title | string | not enumerated in code | src/components/ArticlePreview.js :: line 60 |
| article.description | string | not enumerated in code | src/components/ArticlePreview.js :: line 61 |
| article.favorited | boolean | not enumerated in code | src/components/ArticlePreview.js :: line 23 |
| article.favoritesCount | number | not enumerated in code | src/components/ArticlePreview.js :: line 54 |
| article.author.username | string | not enumerated in code | src/components/ArticlePreview.js :: line 39 |
| article.author.image | string | not enumerated in code | src/components/ArticlePreview.js :: line 40 |
| article.createdAt | string | not enumerated in code | src/components/ArticlePreview.js :: line 48 |
| article.tagList | array | not enumerated in code | src/components/ArticlePreview.js :: line 65 |

#### Entity / Resource: Article Page Props

<!-- Source: src/components/Article/index.js :: lines 9-12, 23-26 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| article | object or null | not enumerated in code | src/components/Article/index.js :: line 34 |
| article.title | string | not enumerated in code | src/components/Article/index.js :: line 47 |
| article.body | string | not enumerated in code | src/components/Article/index.js :: line 38 |
| article.author.username | string | not enumerated in code | src/components/Article/index.js :: line 40 |
| article.tagList | array | not enumerated in code | src/components/Article/index.js :: line 64 |
| comments | array or null | not enumerated in code | src/components/Article/index.js :: line 87 |
| commentErrors | object or null | not enumerated in code | src/components/Article/index.js :: line 87 |

#### Entity / Resource: Comment Props

<!-- Source: src/components/Article/Comment.js :: lines 5-33 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| comment.body | string | not enumerated in code | src/components/Article/Comment.js :: line 12 |
| comment.author.username | string | not enumerated in code | src/components/Article/Comment.js :: line 24 |
| comment.author.image | string | not enumerated in code | src/components/Article/Comment.js :: line 18 |
| comment.createdAt | string | not enumerated in code | src/components/Article/Comment.js :: line 27 |
| comment.id | number | not enumerated in code | src/components/Article/Comment.js :: line 29 |

#### Entity / Resource: Profile Props

<!-- Source: src/components/Profile.js :: lines 58-62, 112-138 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| profile | object | not enumerated in code | src/components/Profile.js :: line 62 |
| profile.username | string | not enumerated in code | src/components/Profile.js :: line 95 |
| profile.image | string | not enumerated in code | src/components/Profile.js :: line 128 |
| profile.bio | string | not enumerated in code | src/components/Profile.js :: line 130 |
| profile.following | boolean | not enumerated in code | src/components/Profile.js :: line 32 |
| articles | array | not enumerated in code | src/components/Profile.js :: line 157 |
| articlesCount | number | not enumerated in code | src/components/Profile.js :: line 158 |
| currentPage | number | not enumerated in code | src/components/Profile.js :: line 158 |
| pager | function | not enumerated in code | src/components/Profile.js :: line 156 |

#### Entity / Resource: Home Component Props

<!-- Source: src/components/Home/index.js :: lines 15-19, 48-61 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| tags | array | not enumerated in code | src/components/Home/index.js :: line 16 |
| appName | string | not enumerated in code | src/components/Home/index.js :: line 17 |
| token | string or null | not enumerated in code | src/components/Home/index.js :: line 18 |

#### Entity / Resource: MainView Props

<!-- Source: src/components/Home/MainView.js :: lines 58-62, 68-92 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| token | string or null | not enumerated in code | src/components/Home/MainView.js :: line 61 |
| tab | string | `'feed'`, `'all'` | src/components/Home/MainView.js :: lines 17, 36 |
| tag | string or null | not enumerated in code | src/components/Home/MainView.js :: line 52 |
| pager | function | not enumerated in code | src/components/Home/MainView.js :: line 87 |
| articles | array | not enumerated in code | src/components/Home/MainView.js :: line 88 |
| articlesCount | number | not enumerated in code | src/components/Home/MainView.js :: line 90 |
| currentPage | number | not enumerated in code | src/components/Home/MainView.js :: line 91 |

#### Entity / Resource: CommentInput Local State

<!-- Source: src/components/Article/CommentInput.js :: lines 14-16 -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| body | string | not enumerated in code | src/components/Article/CommentInput.js :: line 15 |

## Requirements

### Requirement: Reading list count badge in header

The header SHALL display a numeric badge immediately after the "Reading list" link text for signed-in readers, showing the total number of articles in their reading list. The badge SHALL be hidden when the count is 0 or when the user is signed out.

Cites: CMP-002 (ReadingListLink).

#### Scenario: Badge shows count for signed-in reader

- **GIVEN** a signed-in reader has 3 articles in their reading list
- **WHEN** the header renders
- **THEN** a badge displaying "3" appears immediately after the "Reading list" link text

#### Scenario: Badge hides when list is empty

- **GIVEN** a signed-in reader has 0 articles in their reading list
- **WHEN** the header renders
- **THEN** no badge is visible next to "Reading list"

#### Scenario: Badge hides for signed-out visitor

- **GIVEN** a visitor is not signed in
- **WHEN** the header renders
- **THEN** no "Reading list" link and no badge appear in the navigation

#### Scenario: Badge updates on save

- **GIVEN** the badge shows "2"
- **WHEN** the reader saves an article from any page (via SaveToggle)
- **THEN** the badge updates to "3" without a full page reload

#### Scenario: Badge updates on remove

- **GIVEN** the badge shows "2"
- **WHEN** the reader removes an article from their reading list (via SaveToggle on the reading-list page)
- **THEN** the badge updates to "1" without a full page reload

### Requirement: Badge fetches count on mount

The ReadingListLink component SHALL fetch the total reading list count from the reading-list API when it mounts (for signed-in users only), and dispatch the count to Redux state.

#### Scenario: Count loaded on mount

- **GIVEN** a signed-in reader navigates to any page
- **WHEN** the header (ReadingListLink) mounts
- **THEN** the reading-list API is called with `limit=0&offset=0` and the returned `readingListCount` is stored in Redux state

### Requirement: Badge uses design tokens

The badge SHALL use design tokens from `conduit-tokens.css` for all styling: `var(--accent)` background, `var(--accent-on)` text, `var(--radius-pill)` border radius, `var(--text-xs)` font size, and `var(--elev-ring)` shadow.

#### Scenario: Badge styled with tokens

- **WHEN** the badge renders
- **THEN** its computed styles resolve from CSS custom properties defined in the token file, with no colour literals in component code
