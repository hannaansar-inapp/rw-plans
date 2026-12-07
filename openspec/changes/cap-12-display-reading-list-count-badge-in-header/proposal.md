## Why

The frontend header needs a reading list count badge so signed-in readers can see at a glance how many articles they have saved. The backend reading-list API now provides `readingListCount` (CAP-11), making this field available for the badge.

## What Changes

- Add a numeric badge immediately after "Reading list" in the header navigation for signed-in readers.
- Badge shows the total count fetched from the reading-list API, hidden when count is 0 or when signed out.
- Badge stays in sync via Redux on add/remove actions (increment on add, decrement on remove).
- Add `READING_LIST_COUNT_LOADED` action type and `readingListCount` to the reading-list reducer state.
- Add `Articles.readingListCount()` helper to the agent.
- Create `ReadingListLink` component as a connected component fetching count on mount and rendering the badge.

## Capabilities

### New Capabilities

### Modified Capabilities

- `frontend-components`: The Header component gains a badge next to the "Reading list" link, showing the total count from `readingListCount` in the reading-list reducer state.

## Impact

- **Member:** `frontend`
- **UI:** Badge element in header navigation for signed-in readers only.
- **Code:** `src/constants/actionTypes.js` (new action type), `src/reducers/reading-list.js` (new state field and handlers), `src/agent.js` (new helper), `src/components/ReadingListLink.js` (new component), `src/components/Header.js` (uses ReadingListLink), `src/components/ReadingListLink.test.js` (new tests).
- **Governing ADRs:** ADR-003 (API shape), ADR-004 (failure logging).
- **Out of scope:** Changing the reading-list page's "N saved articles" display. Backend changes (CAP-11). Adding `readingListCount` to profile, settings or article page. devops or qa member changes.
