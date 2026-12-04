# frontend-reading-list-place Specification

## Purpose
Places the `SaveToggle` component in every article preview and on the article page so a signed-in reader can see saved state, add or remove articles from their reading list, and recover from a failure — all without a page reload.

## Requirements

### Requirement: Article preview shows save toggle for signed-in readers
Every article preview (home feed, profile, tag search) SHALL render `SaveToggle` beside the favourite heart when the reader is signed in.

#### Scenario: Unsaved article preview
- **WHEN** a signed-in reader views a list containing an unsaved article
- **THEN** the preview renders the toggle labelled "Save" with `aria-pressed="false"`

#### Scenario: Saved article preview
- **WHEN** a signed-in reader views a list containing an article with `inReadingList: true`
- **THEN** the preview renders the toggle labelled "Saved" with `aria-pressed="true"`

#### Scenario: Toggle flips in place
- **WHEN** the reader activates the toggle in a preview
- **THEN** the label and `aria-pressed` flip without a page reload and the article remains in the list

#### Scenario: Signed-out visitor sees no toggle
- **WHEN** a signed-out visitor views an article list
- **THEN** no save toggle is rendered in any preview

### Requirement: Article page shows toggle in banner and below body
The article page SHALL render `SaveToggle` in the header meta bar (banner) and below the article body for signed-in readers.

#### Scenario: Both placements reflect saved state
- **WHEN** a signed-in reader opens a saved article page
- **THEN** both toggle placements show "Saved" and `aria-pressed="true"`

#### Scenario: One toggle flips both placements
- **WHEN** the reader toggles from either the banner or post-body placement
- **THEN** both placements update without a reload

#### Scenario: Signed-out article page has no toggle
- **WHEN** a signed-out visitor views an article page
- **THEN** no save toggle is rendered in the banner or below the body

### Requirement: Failed toggle preserves state and shows error
When an add or remove request fails, the toggle SHALL keep its previous visual state and the usual error message SHALL be shown.

#### Scenario: Failed add recovery
- **WHEN** an add fails
- **THEN** the button remains "Save" with `aria-pressed="false"` and the existing error message component is displayed

#### Scenario: Failed remove recovery
- **WHEN** a remove fails
- **THEN** the button remains "Saved" with `aria-pressed="true"` and the existing error message component is displayed

### Requirement: Favourite control remains independent
The existing favourite heart SHALL continue to operate independently of the save toggle.

#### Scenario: Favourite state unchanged
- **WHEN** the reader uses the heart on an article that is in their reading list
- **THEN** the favourite count and `favorited` state change exactly as before, and the save toggle's state is unaffected

### Requirement: Toggle is keyboard accessible
The toggle SHALL be operable by keyboard and announce its state change.

#### Scenario: Keyboard toggle
- **WHEN** the reader tabs to the toggle and presses Enter or Space
- **THEN** the state toggles, focus remains visible, and the live region announces "Saved" or "Save for later"

Cites: SCR-001, SCR-002, CMP-001, CMP-005, CMP-006. RS-004, RS-005, RS-006, RS-010.
