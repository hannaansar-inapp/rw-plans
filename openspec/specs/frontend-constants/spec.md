# Baseline: constants

<!-- Current-state baseline generated on 2026-12-03.
     Derived exclusively from source code. Every field below references the
     code location where it was identified.
     Baseline confidence: High
     Reason: Single source file, all 36 constants are named exports with
     string values identical to export names — trivially verifiable. -->

## EXISTING Requirements

---

### Group: Action Type Constants

#### Requirement: Exports 36 named action type string constants

<!-- Evidence: src/constants/actionTypes.js :: module exports -->

The constants module SHALL export 36 named string constants, each serving as
a Redux action type identifier consumed by reducers and components throughout
the application.

##### Scenario: Reducer imports action types

- GIVEN a reducer file (e.g. `src/reducers/auth.js`)
- WHEN it imports action types from `src/constants/actionTypes`
- THEN it receives named string constants (e.g. `LOGIN`, `LOGOUT`, `REGISTER`)

##### Scenario: Component dispatches action using typed constant

- GIVEN a component file (e.g. `src/components/Login.js`)
- WHEN it dispatches a Redux action
- THEN it uses an imported action type constant as the `type` field

---

#### Requirement: Each constant string value equals its export name

<!-- Evidence: src/constants/actionTypes.js :: lines 1-36 -->

The constants module SHALL define each constant as a string literal whose value
is identical to the export name. Every line follows the pattern:
`export const NAME = 'NAME';`.

##### Scenario: APP_LOAD constant

- GIVEN the constant `APP_LOAD` is imported
- THEN its value is the string `'APP_LOAD'`
<!-- Evidence: src/constants/actionTypes.js :: line 1 -->

##### Scenario: LOGIN constant

- GIVEN the constant `LOGIN` is imported
- THEN its value is the string `'LOGIN'`
<!-- Evidence: src/constants/actionTypes.js :: line 20 -->

##### Scenario: ASYNC_START constant

- GIVEN the constant `ASYNC_START` is imported
- THEN its value is the string `'ASYNC_START'`
<!-- Evidence: src/constants/actionTypes.js :: line 25 -->

---

#### Requirement: Provides navigation lifecycle action types

<!-- Evidence: src/constants/actionTypes.js :: lines 7-10, 18-19, 23-24, 27-28, 35-36 -->

The constants module SHALL define paired `*_PAGE_LOADED` and `*_PAGE_UNLOADED`
action types for six page lifecycle events: Home, Article, Profile, Login,
Register, Editor, and ProfileFavorites.

##### Scenario: Page loaded/unloaded pair exists

- GIVEN a page lifecycle action type (e.g. `HOME_PAGE_LOADED`)
- THEN a corresponding `*_PAGE_UNLOADED` counterpart exists (e.g. `HOME_PAGE_UNLOADED`)

##### Scenario: Missing settings page loaded action

- GIVEN the constants module is inspected for `SETTINGS_PAGE_LOADED`
- THEN it does not exist — only `SETTINGS_PAGE_UNLOADED` is defined
<!-- Evidence: src/constants/actionTypes.js :: line 6 -->
<!-- RISK [Medium]: SETTINGS_PAGE_UNLOADED exists (line 6) but SETTINGS_PAGE_LOADED
     does not — only the unload action is defined for the Settings page. This asymmetry
     means reducers relying on a loaded trigger for Settings will not fire. -->

---

#### Requirement: Provides CRUD and interaction action types for articles, comments, tags, and auth

<!-- Evidence: src/constants/actionTypes.js :: lines 3-14, 16-17, 20-22, 29-34 -->

The constants module SHALL define action types covering:

- Article CRUD: `ARTICLE_SUBMITTED` (line 3), `DELETE_ARTICLE` (line 5)
- Article interactions: `ARTICLE_FAVORITED` (line 13), `ARTICLE_UNFAVORITED` (line 14)
- Comment CRUD: `ADD_COMMENT` (line 11), `DELETE_COMMENT` (line 12)
- Tag management: `APPLY_TAG_FILTER` (line 16), `ADD_TAG` (line 29), `REMOVE_TAG` (line 30)
- Pagination: `SET_PAGE` (line 15)
- Tab switching: `CHANGE_TAB` (line 17)
- Authentication: `LOGIN` (line 20), `LOGOUT` (line 21), `REGISTER` (line 22)
- User follow: `FOLLOW_USER` (line 33), `UNFOLLOW_USER` (line 34)
- Settings: `SETTINGS_SAVED` (line 4)

##### Scenario: Article favorite/unfavorite pair

- GIVEN an article is favorited
- THEN action type `ARTICLE_FAVORITED` is available for dispatch
<!-- Evidence: src/constants/actionTypes.js :: line 13 -->

##### Scenario: Comment update action is absent

- GIVEN the constants module is inspected for a comment update action
- THEN it does not exist — `ADD_COMMENT` and `DELETE_COMMENT` are present but no update variant
<!-- Evidence: src/constants/actionTypes.js :: lines 11-12 -->
<!-- ZOMBIE CANDIDATE: No UPDATE_COMMENT action type — the README states "CR*D Comments"
     (no updating required), confirming this is intentional rather than an oversight. -->

---

#### Requirement: Provides form field update action types

<!-- Evidence: src/constants/actionTypes.js :: lines 31-32 -->

The constants module SHALL define two form field update action types:
`UPDATE_FIELD_AUTH` (line 31) for authentication forms and
`UPDATE_FIELD_EDITOR` (line 32) for the article editor form.

##### Scenario: Auth form field update

- GIVEN a user types into a login/register form field
- THEN the `UPDATE_FIELD_AUTH` action type is available for dispatch

##### Scenario: Editor form field update

- GIVEN a user types into the article editor
- THEN the `UPDATE_FIELD_EDITOR` action type is available for dispatch

---

#### Requirement: Provides async tracking action types

<!-- Evidence: src/constants/actionTypes.js :: lines 25-26 -->

The constants module SHALL define `ASYNC_START` and `ASYNC_END` action types
used by the promise middleware to track asynchronous action progress.

##### Scenario: Promise middleware dispatches ASYNC_START

- GIVEN a dispatch contains a promise as `action.payload`
- THEN the promise middleware dispatches `{ type: ASYNC_START, subtype: action.type }`
<!-- Evidence: src/middleware.js :: lines 11-12 -->

---

#### Requirement: Provides app lifecycle and routing action types

<!-- Evidence: src/constants/actionTypes.js :: lines 1-2 -->

The constants module SHALL define `APP_LOAD` for initial application data loading
and `REDIRECT` for programmatic navigation triggered from Redux actions.

##### Scenario: App loads initial data on startup

- GIVEN the application is mounting
- THEN the App component dispatches `APP_LOAD` to hydrate initial state
<!-- Evidence: src/components/App.js :: line 5, line 21 (componentDidMount) -->

---

### Group: Field Inventory

<!-- Only fields that actually appear in the code. Every row MUST cite the
     code location where the field name was identified. -->

#### Entity / Resource: Action Type Constants

<!-- Source: src/constants/actionTypes.js :: module exports -->

| Field / Column / Key | Type (as in code) | Allowed values (only if enumerated in code) | Reference (where identified) |
| -------------------- | ----------------- | ------------------------------------------- | ---------------------------- |
| APP_LOAD | string | `'APP_LOAD'` | src/constants/actionTypes.js :: line 1 |
| REDIRECT | string | `'REDIRECT'` | src/constants/actionTypes.js :: line 2 |
| ARTICLE_SUBMITTED | string | `'ARTICLE_SUBMITTED'` | src/constants/actionTypes.js :: line 3 |
| SETTINGS_SAVED | string | `'SETTINGS_SAVED'` | src/constants/actionTypes.js :: line 4 |
| DELETE_ARTICLE | string | `'DELETE_ARTICLE'` | src/constants/actionTypes.js :: line 5 |
| SETTINGS_PAGE_UNLOADED | string | `'SETTINGS_PAGE_UNLOADED'` | src/constants/actionTypes.js :: line 6 |
| HOME_PAGE_LOADED | string | `'HOME_PAGE_LOADED'` | src/constants/actionTypes.js :: line 7 |
| HOME_PAGE_UNLOADED | string | `'HOME_PAGE_UNLOADED'` | src/constants/actionTypes.js :: line 8 |
| ARTICLE_PAGE_LOADED | string | `'ARTICLE_PAGE_LOADED'` | src/constants/actionTypes.js :: line 9 |
| ARTICLE_PAGE_UNLOADED | string | `'ARTICLE_PAGE_UNLOADED'` | src/constants/actionTypes.js :: line 10 |
| ADD_COMMENT | string | `'ADD_COMMENT'` | src/constants/actionTypes.js :: line 11 |
| DELETE_COMMENT | string | `'DELETE_COMMENT'` | src/constants/actionTypes.js :: line 12 |
| ARTICLE_FAVORITED | string | `'ARTICLE_FAVORITED'` | src/constants/actionTypes.js :: line 13 |
| ARTICLE_UNFAVORITED | string | `'ARTICLE_UNFAVORITED'` | src/constants/actionTypes.js :: line 14 |
| SET_PAGE | string | `'SET_PAGE'` | src/constants/actionTypes.js :: line 15 |
| APPLY_TAG_FILTER | string | `'APPLY_TAG_FILTER'` | src/constants/actionTypes.js :: line 16 |
| CHANGE_TAB | string | `'CHANGE_TAB'` | src/constants/actionTypes.js :: line 17 |
| PROFILE_PAGE_LOADED | string | `'PROFILE_PAGE_LOADED'` | src/constants/actionTypes.js :: line 18 |
| PROFILE_PAGE_UNLOADED | string | `'PROFILE_PAGE_UNLOADED'` | src/constants/actionTypes.js :: line 19 |
| LOGIN | string | `'LOGIN'` | src/constants/actionTypes.js :: line 20 |
| LOGOUT | string | `'LOGOUT'` | src/constants/actionTypes.js :: line 21 |
| REGISTER | string | `'REGISTER'` | src/constants/actionTypes.js :: line 22 |
| LOGIN_PAGE_UNLOADED | string | `'LOGIN_PAGE_UNLOADED'` | src/constants/actionTypes.js :: line 23 |
| REGISTER_PAGE_UNLOADED | string | `'REGISTER_PAGE_UNLOADED'` | src/constants/actionTypes.js :: line 24 |
| ASYNC_START | string | `'ASYNC_START'` | src/constants/actionTypes.js :: line 25 |
| ASYNC_END | string | `'ASYNC_END'` | src/constants/actionTypes.js :: line 26 |
| EDITOR_PAGE_LOADED | string | `'EDITOR_PAGE_LOADED'` | src/constants/actionTypes.js :: line 27 |
| EDITOR_PAGE_UNLOADED | string | `'EDITOR_PAGE_UNLOADED'` | src/constants/actionTypes.js :: line 28 |
| ADD_TAG | string | `'ADD_TAG'` | src/constants/actionTypes.js :: line 29 |
| REMOVE_TAG | string | `'REMOVE_TAG'` | src/constants/actionTypes.js :: line 30 |
| UPDATE_FIELD_AUTH | string | `'UPDATE_FIELD_AUTH'` | src/constants/actionTypes.js :: line 31 |
| UPDATE_FIELD_EDITOR | string | `'UPDATE_FIELD_EDITOR'` | src/constants/actionTypes.js :: line 32 |
| FOLLOW_USER | string | `'FOLLOW_USER'` | src/constants/actionTypes.js :: line 33 |
| UNFOLLOW_USER | string | `'UNFOLLOW_USER'` | src/constants/actionTypes.js :: line 34 |
| PROFILE_FAVORITES_PAGE_UNLOADED | string | `'PROFILE_FAVORITES_PAGE_UNLOADED'` | src/constants/actionTypes.js :: line 35 |
| PROFILE_FAVORITES_PAGE_LOADED | string | `'PROFILE_FAVORITES_PAGE_LOADED'` | src/constants/actionTypes.js :: line 36 |
