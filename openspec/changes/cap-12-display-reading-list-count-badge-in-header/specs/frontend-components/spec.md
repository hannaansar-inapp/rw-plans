## ADDED Requirements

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

## MODIFIED Requirements

#### Requirement: Header renders logged-in navigation with user profile link

The Header component SHALL render a `<LoggedInView>` when `currentUser` is present, showing links to Home, New Post (`/editor`), **Reading list** (with count badge), Settings (`/settings`), and the user's profile page (`/@{username}`) with their avatar image.

##### Scenario: Logged in user sees profile link with avatar

- **GIVEN** `currentUser: { username: 'jane', image: 'https://...' }`
- **WHEN** the Header renders
- **THEN** the navigation includes a link to `/@jane` with an `<img>` of the user's avatar
- **AND** the navigation includes a "Reading list" link with an optional count badge between New Post and Settings

##### Scenario: Reading list link with badge

- **GIVEN** `currentUser` is present and `readingListCount` is 5
- **WHEN** the Header renders
- **THEN** the "Reading list" link is displayed with a badge showing "5"
