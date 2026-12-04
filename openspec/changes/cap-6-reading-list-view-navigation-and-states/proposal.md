# Proposal: Reading list view, navigation and states

## Why

Signed-in readers need a dedicated screen to browse their saved articles. The save toggle and Redux foundation exist (CAP-4, CAP-5) but there is no `/reading-list` route, no header navigation entry pointing to it, and no view that displays the reader's list with count, paging, and all required states. This capability delivers the complete reading-list screen and its navigation entry.

## What Changes

- **Added:** `/reading-list` route in `App.js` routing to a new `ReadingList` component
- **Added:** `ReadingList` component (`src/components/ReadingList.js`) showing the reader's saved articles with count, pager, loading, empty and error states
- **Modified:** `Header.js` `LoggedInView` already includes `ReadingListLink` (CAP-4); no header change needed here — the link is already in place between New Post and Settings
- **Added:** Count line ("N saved articles" / "1 saved article") rendered above the list, hidden when count is 0
- **Added:** Empty state with exact copy "Your reading list is empty."
- **Added:** Loading state during list fetch (reusing ArticleList's existing "Loading..." display)
- **Added:** Error state on failed list fetch (reusing existing ListErrors pattern)
- **Added:** In-place removal via SaveToggle: removes article from list without reload, decrements count, navigates to previous page or shows empty state when page empties
- **Added:** Signed-out route guard: redirects to `/login` when not authenticated

## Capabilities

### New specs

- `frontend-reading-list/reading-list-view` — the reading-list screen, its states, count line, paging, and in-place removal behaviour

## Dependencies

- CAP-4 (frontend reading-list foundation): tokens, toggle component, nav link, agent calls, Redux actions and reducers
- CAP-5 (save toggle on article lists and the article page): SaveToggle rendered in ArticlePreview and Article page

## Risks

- `ArticleList` hardcodes its own empty text ("No articles are here... yet."); the reading-list view must override it with the required copy ("Your reading list is empty."). This is handled by rendering the reading-list empty state directly, bypassing ArticleList when the list is empty.
- The `reading-list` reducer (`readingList`) and the `articleList` reducer are separate; on mount the reading-list view loads into `readingList` via `SET_PAGE` but the existing ArticleList component reads from `articleList`. The ReadingList component must wire the correct state slice to ArticleList so its articles render from the reading-list reducer, not the global article list.
