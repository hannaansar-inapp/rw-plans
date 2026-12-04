## 1. Wire design-system tokens

- [x] 1.1 Add `import './design-system/conduit-tokens.css';` as the first import in `frontend/src/index.js`; verify the app builds and the token stylesheet is in the output
- [x] 1.2 Verify the existing `//demo.productionready.io/main.css` link remains in the built output

## 2. SaveToggle component (CMP-001)

- [x] 2.1 Create `frontend/src/components/SaveToggle.js` as a function component connected via `connect()`; verify it renders a `<button>` with `aria-pressed` and an Ionicons `ion-bookmark` icon
- [x] 2.2 Implement unsaved state (text "Save", `aria-pressed="false"`, outlined style using `var(--token)`); verify the button displays correctly when `inReadingList` is `false`
- [x] 2.3 Implement saved state (text "Saved", `aria-pressed="true"`, solid accent fill using `var(--accent)`); verify the button displays correctly when `inReadingList` is `true`
- [x] 2.4 Implement pending state (button disabled, pending style); verify the button is disabled when an add/remove request is in flight
- [x] 2.5 Implement click handler that dispatches `READING_LIST_ADDED` or `READING_LIST_REMOVED` based on current `inReadingList`; verify the correct action is dispatched and the page does not navigate
- [x] 2.6 Implement signed-out guard (`SaveToggle` renders nothing when no `currentUser`); verify the component returns `null` for anonymous users

## 3. ReadingListLink component (CMP-002)

- [x] 3.1 Create `frontend/src/components/ReadingListLink.js` with bookmark icon and text "Reading list"; verify it renders a `<Link>` to `/reading-list` with the correct icon and text
- [x] 3.2 Implement signed-out guard (renders nothing when no `currentUser`); verify the component returns `null` for anonymous users

## 4. Live-region announcer (CMP-005)

- [x] 4.1 Create `frontend/src/components/LiveRegionAnnouncer.js` as a visually hidden `<div>` with `aria-live="polite"` and `aria-atomic="true"`; verify it is rendered but visually hidden
- [x] 4.2 Connect the component to Redux state for announcements; verify it announces "Saved" after `READING_LIST_ADDED` success and "Save for later" after `READING_LIST_REMOVED` success

## 5. Agent methods

- [x] 5.1 Add `Articles.addToReadingList(slug)` in `agent.js` as a POST to `/articles/:slug/reading-list`; verify the request is made with the correct method and path
- [x] 5.2 Add `Articles.removeFromReadingList(slug)` in `agent.js` as a DELETE to `/articles/:slug/reading-list`; verify the request is made with the correct method and path
- [x] 5.3 Add `Articles.readingList(page)` in `agent.js` as a GET to `/articles/reading-list?limit=10&offset=${page * 10}`; verify the request uses the existing `limit(count, page)` helper

## 6. Redux actions and reducers

- [x] 6.1 Add `READING_LIST_ADDED` and `READING_LIST_REMOVED` action types to `constants/actionTypes.js`; verify they are exported as named string constants
- [x] 6.2 Create `reducers/reading-list.js` with initial state and handlers for reading-list actions; verify it reduces the reading-list array on remove and returns the new state on add
- [x] 6.3 Extend `reducers/articleList.js` to handle reading-list actions and update `inReadingList` in place; verify matching articles are updated without a reload
- [x] 6.4 Extend `reducers/article.js` to handle reading-list actions and update `inReadingList` in place; verify the article is updated without a reload
- [x] 6.5 Add `action.error` guards to all reducers that handle reading-list actions; verify that when `action.error` is `true`, state is left unchanged and the error is surfaced through the existing error state
- [x] 6.6 Add the reading-list reducer to `reducer.js` (combineReducers); verify the reducer is included and the app builds

## 7. Accessibility verification

- [x] 7.1 Verify `SaveToggle` is keyboard operable (Enter/Space activate) and has visible focus; verify by testing keyboard interaction
- [x] 7.2 Verify the live region announcement fires after successful add/remove; verify by checking the live region's text content changes
