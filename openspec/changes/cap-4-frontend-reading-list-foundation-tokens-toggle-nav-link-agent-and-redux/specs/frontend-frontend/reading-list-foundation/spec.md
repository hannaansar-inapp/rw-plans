## Purpose

Establishes the frontend building blocks for the reading-list feature: design-system tokens, reusable save toggle component, navigation link, live-region announcer, agent methods, and Redux state management.

## ADDED Requirements

### Requirement: Design-system tokens are loaded first
The `frontend/src/index.js` SHALL import `./design-system/conduit-tokens.css` as its first import, before any other import.

#### Scenario: Tokens are available to new controls
- **WHEN** the app builds and renders a new reading-list control
- **THEN** the control's styles resolve `var(--accent)`, `var(--focus-ring)` and the other tokens from `conduit-tokens.css`

#### Scenario: Existing stylesheet is retained
- **WHEN** the token import is added
- **THEN** the existing external `//demo.productionready.io/main.css` link remains

### Requirement: Reusable save toggle component
The frontend SHALL provide a `SaveToggle` component (CMP-001) that renders a real `<button>` with `aria-pressed` and a bookmark icon.

#### Scenario: Unsaved state
- **WHEN** the article's `inReadingList` is `false` and the reader is signed in
- **THEN** the button shows "Save", `aria-pressed="false"`, and the outlined token style

#### Scenario: Saved state
- **WHEN** `inReadingList` is `true`
- **THEN** the button shows "Saved", `aria-pressed="true"`, and the solid accent style

#### Scenario: Pending state
- **WHEN** an add or remove request is in flight
- **THEN** the button is disabled and shows the pending style

#### Scenario: Click toggles without navigation
- **WHEN** the reader activates the button
- **THEN** it dispatches the add or remove action and the page does not navigate

### Requirement: Signed-out visitors see no toggle
`SaveToggle` SHALL render nothing when there is no `currentUser`.

#### Scenario: Anonymous render
- **WHEN** there is no `currentUser`
- **THEN** `SaveToggle` renders nothing

### Requirement: Navigation link component
The frontend SHALL provide a `ReadingListLink` component (CMP-002) with the bookmark icon and the text "Reading list".

#### Scenario: Signed-in render
- **WHEN** a signed-in reader renders the header
- **THEN** the link is available and marks the current page

#### Scenario: Signed-out render
- **WHEN** there is no `currentUser`
- **THEN** the link renders nothing

### Requirement: Live-region announcer
The frontend SHALL provide a visually hidden polite live region (CMP-005).

#### Scenario: Announcement after success
- **WHEN** an add succeeds
- **THEN** the live region announces "Saved"

#### Scenario: Announcement after removal
- **WHEN** a remove succeeds
- **THEN** the live region announces "Save for later"

### Requirement: Agent methods for the three endpoints
`agent.js` SHALL expose `Articles.addToReadingList(slug)`, `Articles.removeFromReadingList(slug)` and `Articles.readingList(page)`.

#### Scenario: List request uses page size 10
- **WHEN** `Articles.readingList(0)` is called
- **THEN** it requests `/articles/reading-list?limit=10&offset=0`

### Requirement: Redux actions and reducers handle saved state
New action types `READING_LIST_ADDED` and `READING_LIST_REMOVED` SHALL update `articleList`, `article` and a reading-list reducer.

#### Scenario: Add updates matching articles in place
- **WHEN** `READING_LIST_ADDED` succeeds for a slug
- **THEN** every matching article in `articleList.articles` and `article.article` gets `inReadingList: true` without a reload

#### Scenario: Remove updates matching articles and the list
- **WHEN** `READING_LIST_REMOVED` succeeds for a slug
- **THEN** matching articles get `inReadingList: false`, and the reading-list reducer removes the entry

#### Scenario: Error leaves state unchanged
- **WHEN** the action arrives with `action.error`
- **THEN** the reducers keep the previous `inReadingList` values, set the usual error state, and do not remove an entry

## Modified Requirements

### Requirement: Article list reducer handles reading-list actions
The `articleList` reducer SHALL handle `READING_LIST_ADDED` and `READING_LIST_REMOVED` actions.

#### Scenario: Existing favourite actions continue to work
- **WHEN** a favourite action is dispatched
- **THEN** the reducer updates the favourite state without affecting `inReadingList`

#### Scenario: Reading-list actions update in place
- **WHEN** `READING_LIST_ADDED` or `READING_LIST_REMOVED` is dispatched
- **THEN** matching articles in `articleList.articles` are updated in place without a reload
