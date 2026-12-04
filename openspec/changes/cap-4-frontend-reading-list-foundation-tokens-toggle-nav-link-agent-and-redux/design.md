## Context

The frontend is a React 16 + Redux 3 + react-router 4 app built with Create React App (react-scripts 1.1.1). The design-system token stylesheet (`frontend/src/design-system/conduit-tokens.css`) exists but is not yet imported. The app has no tests and no frontend CI. The existing pattern uses `promiseMiddleware` in `middleware.js` that dispatches the same action with `action.error = true` on failure.

## Goals / Non-Goals

**Goals:**
- Wire design-system tokens into the app as the first import in `index.js`
- Create reusable `SaveToggle` component (CMP-001) with proper accessibility (`aria-pressed`, keyboard operable, visible focus)
- Create `ReadingListLink` component (CMP-002) for navigation
- Create live-region announcer component (CMP-005) for accessibility announcements
- Add agent methods for three reading-list endpoints
- Add Redux action types and reducers with `action.error` guards
- Follow existing conventions: action types in `constants/actionTypes.js`, HTTP calls in `agent.js`, reducers in `reducers/`

**Non-Goals:**
- Placing toggle on article lists (CAP-5)
- Building reading-list view screen (CAP-6)
- Adding frontend tests or CI (CAP-7)
- Fixing existing bugs (profile page-size, JWT fallback, hardcoded API root, favouritedBy over-fetch)

## Decisions

### Token import order
The `conduit-tokens.css` import is placed first in `index.js`, before all other imports. This ensures tokens are available to all components and their cascade order is correct. CRA 1.1.1 supports CSS imports from JS.

### SaveToggle implementation
The component is a function component connected via `connect()`. It receives:
- `article` (prop): the article object with `inReadingList` field
- `currentUser` (from state): determines if toggle is shown
- `isPending` (from state): determines disabled state

The component dispatches `READING_LIST_ADDED` or `READING_LIST_REMOVED` based on current `inReadingList` value. The button uses `var(--accent)` for saved state and outlined style for unsaved state, per the UI contract.

### Live-region announcer
The component is a visually hidden `<div>` with `aria-live="polite"` and `aria-atomic="true"`. It is updated by the reducer when `READING_LIST_ADDED` or `READING_LIST_REMOVED` succeeds. The text is "Saved" for add and "Save for later" for remove.

### Agent methods
The three methods are added to the existing `Articles` object in `agent.js`:
- `addToReadingList(slug)`: POST `/articles/:slug/reading-list`
- `removeFromReadingList(slug)`: DELETE `/articles/:slug/reading-list`
- `readingList(page)`: GET `/articles/reading-list?limit=10&offset=${page * 10}`

The `limit(count, page)` helper is reused for the list request.

### Redux reducers
A new `reducers/reading-list.js` handles the reading-list state (array of articles for the `/reading-list` view). The existing `reducers/articleList.js` and `reducers/article.js` are extended to handle reading-list actions and update `inReadingList` in place. All reducers guard `action.error` and leave state unchanged on failure.

## Risks / Trade-offs

[React 16 compatibility] → React 16 supports CSS imports and function components with `connect()`. No compatibility issues expected.

[Toolchain constraints] → react-scripts 1.1.1 and Node 16 are compatible. The existing `npm test` command works for baseline tests.

[Action.error guards] → Existing reducers may not have `action.error` guards (per codebase discovery). Adding guards is additive and defensive; it does not change existing behavior for successful actions.
