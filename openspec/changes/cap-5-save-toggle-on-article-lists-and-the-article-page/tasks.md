## 1. Article preview — place SaveToggle beside the heart

- [x] 1.1 Import `SaveToggle` in `src/components/ArticlePreview.js` and render it before the heart button inside the `pull-xs-right` div. Verify the component mounts in the preview without breaking layout.
- [x] 1.2 Confirm a signed-out reader's preview renders no toggle (SaveToggle returns `null` when `currentUser` is falsy). Verify by inspecting the rendered output or the component's conditional.
- [x] 1.3 Confirm a saved article preview renders the toggle as "Saved" with `aria-pressed="true"`. Verify by rendering an `ArticlePreview` with `article.inReadingList: true` and checking the button label and attribute.
- [x] 1.4 Confirm an unsaved article preview renders the toggle as "Save" with `aria-pressed="false"`. Verify by rendering with `article.inReadingList: false`.
- [x] 1.5 Confirm toggling in the preview flips the label and `aria-pressed` in place without a reload. Verify through the Redux reducer: dispatch `READING_LIST_ADDED` and check the preview re-renders with updated state.

## 2. Article page banner — place SaveToggle in ArticleMeta

- [x] 2.1 Import `SaveToggle` in `src/components/Article/ArticleMeta.js` and render it before `ArticleActions` inside the meta row. Verify the toggle appears in the banner next to the author info.
- [x] 2.2 Confirm the banner toggle reflects the article's `inReadingList` state. Verify by rendering `ArticleMeta` with a saved article and checking the button label.
- [x] 2.3 Confirm a signed-out reader sees no toggle in the banner. Verify by rendering `ArticleMeta` without `currentUser`.

## 3. Article page body — place SaveToggle below the article

- [x] 3.1 Import `SaveToggle` in `src/components/Article/index.js` and render it inside the existing `article-actions` div, after the `<hr />` separator. Verify the toggle appears below the article body.
- [x] 3.2 Confirm the post-body toggle reflects the article's `inReadingList` state. Verify by rendering the article page with a saved article.
- [x] 3.3 Confirm toggling from either banner or post-body flips both placements. Verify through the shared Redux reducer: dispatch once and check both toggles update.

## 4. Error recovery

- [x] 4.1 Confirm a failed add leaves the button on "Save" with `aria-pressed="false"` and shows the existing `ListErrors` message. Verify by mocking a failed `addToReadingList` response and checking the rendered state.
- [x] 4.2 Confirm a failed remove leaves the button on "Saved" with `aria-pressed="true"` and shows the existing error. Verify by mocking a failed `removeFromReadingList` response.

## 5. Accessibility

- [x] 5.1 Verify the toggle is reachable via Tab and activatable with Enter and Space, with a visible focus ring (`--focus-ring` token). Verify manually or by checking the button's `className` includes `btn btn-sm save-toggle` and the tokens file defines focus-visible styling.
- [x] 5.2 Verify `aria-pressed` is correct for both states. Verify by reading the button's `aria-pressed` attribute in the DOM.
- [x] 5.3 Verify the live region announces "Saved" or "Save for later" after each toggle. Verify by checking `LiveRegionAnnouncer` in `App.js` receives the announcement from the reducer's `announcement` field.

## 6. Tests

- [x] 6.1 Add a component test for `ArticlePreview` rendering `SaveToggle` for a signed-in user with a saved article, verifying the button label, `aria-pressed`, and heart button independence. Verify test passes.
- [x] 6.2 Add a component test for `ArticlePreview` rendering `SaveToggle` for an unsaved article. Verify test passes.
- [x] 6.3 Add a component test for `ArticlePreview` rendering no toggle when `currentUser` is absent. Verify test passes.
- [x] 6.4 Add a component test for `ArticleMeta` rendering `SaveToggle` in the banner for a signed-in reader. Verify test passes.
- [x] 6.5 Add a component test for the article page rendering `SaveToggle` below the body, and that toggling from one placement updates the other. Verify test passes.
- [x] 6.6 Run `npm test` (Node 16.20.2) and confirm all existing tests still pass. Verify no regressions.
