# Proposal: Save toggle on article lists and the article page

## Why

A signed-in reader cannot tell whether an article is in their reading list, nor add or remove it from lists and the article page. The `SaveToggle` component exists (CAP-4) but is not placed anywhere in the UI. This capability integrates it into every article preview and the article page so the reader can save/unsave articles without a page reload.

## What Changes

- `ArticlePreview` renders `SaveToggle` beside the existing favourite heart for signed-in readers.
- The article page places `SaveToggle` in the header meta bar and below the body.
- `ArticleList` gains a `mapStateToProps` connecting `currentUser` so previews can conditionally render the toggle.
- The article page's author meta bar and post-body area each render `SaveToggle` for signed-in readers.
- A failed add/remove keeps the old button state and shows the existing `ListErrors` message.
- All new styles use design tokens from `conduit-tokens.css`; no colour literals.

## Capabilities

### New Capabilities

- `frontend-reading-list-place`: Placing the `SaveToggle` component (CMP-001) in every article preview and both article-page positions. Covers wired props, in-place Redux state flip, error recovery, and accessibility (aria-pressed, keyboard, live-region announcement).

### Modified Capabilities

None.

## Impact

- `src/components/ArticlePreview.js` — adds `SaveToggle` import and render, gains `mapStateToProps` for `currentUser`.
- `src/components/ArticleMeta.js` or article-page header — adds `SaveToggle` in the meta bar for signed-in readers.
- `src/components/Article.js` (article page) — adds `SaveToggle` below the body, connects `currentUser` and `article`.
- `src/components/ArticleList.js` — passes `currentUser` through to `ArticlePreview` instances.
- No new runtime dependencies; no API or database changes. All additive.
- Governed by ADR-003 (API shape and `inReadingList`).
- Out of scope: profile page-size bug, reading-list view (CAP-6), JWT fallback secret, hardcoded API root, favouritedBy over-fetch.
