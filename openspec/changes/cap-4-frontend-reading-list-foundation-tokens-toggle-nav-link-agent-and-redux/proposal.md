## Why

The reading-list feature requires frontend foundation: design-system tokens wired into the app, a reusable save toggle component (CMP-001), a navigation link component (CMP-002), a live-region announcer (CMP-005), agent methods for the three reading-list endpoints, and Redux actions/reducers for saved state. This capability establishes the building blocks before screens are built in subsequent capabilities.

## What Changes

- Wire `frontend/src/design-system/conduit-tokens.css` as the first import in `frontend/src/index.js`
- Create `SaveToggle` component (CMP-001) with `aria-pressed`, bookmark icon, and token-driven styles for unsaved/saved/pending states
- Create `ReadingListLink` component (CMP-002) with bookmark icon and "Reading list" text, conditional on signed-in user
- Create live-region announcer component (CMP-005) for accessibility announcements after add/remove
- Add three agent methods to `agent.js`: `addToReadingList(slug)`, `removeFromReadingList(slug)`, `readingList(page)`
- Add action types `READING_LIST_ADDED` and `READING_LIST_REMOVED` to `constants/actionTypes.js`
- Add reducers in `reducers/reading-list.js` for saved state, with `action.error` guards
- Extend `reducers/articleList.js` and `reducers/article.js` to handle reading-list actions and update `inReadingList` in place

## Capabilities

### New Capabilities
- `frontend/reading-list-foundation`: Frontend building blocks for reading-list: token wiring, save toggle component, navigation link, live-region announcer, agent methods, and Redux state management. Serves FR-001, FR-002, FR-004, FR-005, FR-010; NFR-ACC-001.

### Modified Capabilities
<!-- No existing capabilities are being modified at the spec level. This is new frontend functionality. -->

## Impact

- **Frontend member only**: All code changes are in `frontend/src/`
- **Additive UI**: New components (`SaveToggle`, `ReadingListLink`, live-region) added; no existing component modified in this capability
- **Additive agent**: Three new methods added to existing `Articles` object in `agent.js`
- **Additive Redux**: New action types, new reducer, extensions to existing reducers (no field renamed/removed)
- **No new dependencies**: Uses existing React 16, Redux 3, superagent, and Ionicons 2.0.1 `ion-bookmark` icon
- **Governing ADRs**: ADR-003 (API shape and `inReadingList`), ADR-004 (failure logging and pre-release test gate)
- **Out of scope**: Placing toggle on article lists (CAP-5), building reading-list view screen (CAP-6), fixing existing bugs (profile page-size, JWT fallback, hardcoded API root, favouritedBy over-fetch)
