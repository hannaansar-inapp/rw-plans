# frontend-reading-list Specification

## Purpose
Delivers the reading-list screen at `/reading-list` for signed-in readers: their saved articles displayed newest-saved-first with total count, paging at page size 10, and all required states (loading, empty, error, populated). Cites SCR-003, CMP-002, CMP-003, CMP-004, CMP-006.

## Requirements

### Requirement: A signed-in navigation entry

The header SHALL show `ReadingListLink` between "New Post" and "Settings" for signed-in readers only.

#### Scenario: Signed-in header

- **WHEN** a signed-in reader views any screen
- **THEN** "Reading list" appears between New Post and Settings and links to `/reading-list`

#### Scenario: Signed-out header

- **WHEN** a signed-out visitor views any screen
- **THEN** no "Reading list" link appears

### Requirement: The reading-list route

`App.js` SHALL route `/reading-list` to the reading-list view.

#### Scenario: Navigate from the header

- **WHEN** the reader activates the header link
- **THEN** the reading-list view renders at `/reading-list`

#### Scenario: Direct URL while signed out

- **WHEN** a signed-out visitor opens `/reading-list`
- **THEN** no saved articles are shown and the sign-in flow is presented

### Requirement: The list shows the reader's saves newest first

The view SHALL load page 0 with limit 10 and render the returned articles in the API order.

#### Scenario: Newest saved first

- **WHEN** the reader saved A then B
- **THEN** B is rendered above A

#### Scenario: Paging

- **WHEN** there are more than 10 saves
- **THEN** the pager renders page numbers using page size 10 and loads the selected page

### Requirement: The total count is shown

The view SHALL show "N saved articles", with a singular form for 1, and hide the line when the list is empty.

#### Scenario: Count line

- **WHEN** the reader has 12 saves
- **THEN** the view shows "12 saved articles"

#### Scenario: Singular

- **WHEN** the reader has exactly 1 save
- **THEN** the view shows "1 saved article"

#### Scenario: Empty

- **WHEN** the reader has 0 saves
- **THEN** the count line is hidden and the empty message is shown

### Requirement: The empty state uses the required copy

The view SHALL display the exact copy "Your reading list is empty." when the list has zero saves.

#### Scenario: Empty list

- **WHEN** the list loads with `articlesCount: 0`
- **THEN** the view shows "Your reading list is empty."

### Requirement: Loading and error states are covered

The view SHALL show a loading indicator while the list request is in flight, and an error message when the request fails.

#### Scenario: Loading

- **WHEN** the list request is in flight
- **THEN** the view shows a loading state, not the empty message

#### Scenario: Error

- **WHEN** the list request fails
- **THEN** the view shows the usual error message and does not show a false empty state

### Requirement: Removing from the list updates it in place

When the reader removes an article from the list via SaveToggle, the article SHALL disappear from the current page without a full reload. The count SHALL decrease and the toggle state SHALL be consistent.

#### Scenario: Remove one

- **WHEN** the reader removes an article in the list
- **THEN** it disappears without a reload, the count decreases, and the toggle state is consistent

#### Scenario: Last item removed

- **WHEN** the removal empties the current page
- **THEN** the view shows the empty state (or loads the previous page if one exists)
