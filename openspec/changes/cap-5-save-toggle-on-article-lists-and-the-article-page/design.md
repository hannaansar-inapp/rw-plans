# Design: Save toggle on article lists and the article page

## Context

CAP-4 delivered the `SaveToggle` component, the agent methods, Redux action types, and reducers. The component exists but is not placed anywhere in the UI. Article objects carry `inReadingList` from CAP-2's backend changes. The existing favourite heart in `ArticlePreview` works independently through `ARTICLE_FAVORITED`/`ARTICLE_UNFAVORITED` actions.

The article page (`src/components/Article/`) currently shows only title, meta bar (author/date), body, tags, and comments. No favourite or save control exists there today.

## Goals / Non-Goals

**Goals:**
- Place `SaveToggle` in `ArticlePreview` beside the heart for signed-in readers
- Place `SaveToggle` in the article page banner meta bar and below the body
- Both placements reflect the same Redux `inReadingList` state and toggle together
- Failed toggle preserves old state and shows existing error UI
- No new runtime dependencies; no API changes

**Non-Goals:**
- Reading-list view page (CAP-6)
- Profile page-size bug fix (deferred)
- Favourite heart refactoring or behaviour change
- JWT fallback secret or hardcoded API root

## Decisions

### 1. SaveToggle placement in ArticlePreview
The existing `ArticlePreview` has a `pull-xs-right` div containing the heart button. The mockup (SCR-001) places the save button **left of the heart**, both inside the same actions group. I will add the `SaveToggle` import and render it before the heart button, inside the same `pull-xs-right` container.

**Rationale:** Minimal layout change. The mockup shows both buttons inline; keeping them together preserves the existing meta row structure. The `SaveToggle` already renders `null` for signed-out users, so the conditional is handled inside the component.

**Alternative considered:** Adding a separate div beside the heart. Rejected — extra markup, misaligned with mockup, harder to style consistently.

### 2. Wiring currentUser through ArticleList → ArticlePreview
`ArticleList` is currently a stateless component (not connected to Redux). `SaveToggle` reads `currentUser` from `state.common` via its own `connect()`. However, `ArticlePreview` needs `currentUser` for its own conditional logic if `SaveToggle` already handles that internally.

Since `SaveToggle` is already connected and renders `null` when `currentUser` is falsy, I can place it unconditionally in `ArticlePreview` — the component itself handles the signed-out guard. **No mapStateToProps change needed on ArticlePreview or ArticleList.**

**Rationale:** `SaveToggle` is already connected via `mapStateToProps` in CAP-4, reading `state.common.currentUser`. Placing it unconditionally and letting the component self-filter avoids adding a second connection to `ArticlePreview` that would require reconciling two `connect()` calls.

### 3. Article page placements
**Banner meta bar:** I will add `SaveToggle` to `ArticleMeta.js`, which renders the author info and `ArticleActions`. The save toggle goes before the existing `ArticleActions` (Edit/Delete), inside the meta row.

**Below body:** I will add `SaveToggle` after the `<hr />` separator, inside the `article-actions` div that already exists in `Article/index.js`.

Both placements receive the same `article` prop, so they share the same `inReadingList` state through Redux. The existing `Article` component is already connected and passes `article` to `ArticleMeta`.

### 4. Error recovery
The reducers (CAP-4) guard `action.error` and leave state unchanged. `SaveToggle` derives its label from `article.inReadingList` which is Redux state. On a failed add, the reducer does not flip `inReadingList`, so the button remains "Save". The `ListErrors` component in `MainView` already surfaces error messages from the reducer's error state.

## Risks / Trade-offs

[Risk] `SaveToggle` uses `setTimeout` to clear pending state, which is a race if the network response arrives after 1s.
→ The pending state is visual only (opacity reduction); the actual `inReadingList` comes from Redux, so a late response still updates the label correctly. The timeout merely re-enables the button.

[Risk] Two `SaveToggle` instances on the article page both dispatch actions for the same article.
→ The reducer handles idempotent add/remove (CAP-2 backend enforces this). Both toggles read the same Redux `inReadingList` value and update in sync through the reducer.

[Risk] Adding `SaveToggle` to `ArticleMeta` changes the component's props interface.
→ `ArticleMeta` is a stateless presentational component. I will pass `article` through (it already receives it). `SaveToggle` is connected internally, so `ArticleMeta` needs no Redux wiring change.

## Open Questions

None. All decisions are derivable from ADR-003, the UI contract, and the existing component structure.
