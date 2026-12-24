# ADR-005: Profile Article Count — No Visibility Filter

**Status:** Proposed
**Date:** 2026-12-24
**Deciders:** Architect (Hanna Ansar), Product Owner (at Design gate)

## Context

The existing article listing endpoint (`GET /api/articles`) applies a visibility filter via `buildFindAllQuery()` in `article.service.ts` (lines 21-80). This filter ensures that articles by non-demo authors (`demo=false`) are only visible to the author themselves, not to other readers. This is an established pattern in the codebase for cross-reader article visibility.

The Author Article Count feature adds an `articleCount` field to the profile API response (`GET /api/profiles/:username`). The requirement explicitly states:

> *"Count includes: all published articles (not just visible ones to the viewer)."*

This creates a tension with the established visibility pattern. If the count applied the same filter used by article listing, a viewer of a non-demo author's profile would see a count lower than the actual number of articles — and potentially zero — because the filtered articles are not listed to them. This would make the count misleading (the author clearly has articles, the profile exists, but the count says zero).

Additionally, the schema has no `published`, `draft`, or `publishedAt` field — every record in the `articles` table is effectively "published." The Prisma `User.articles` relation contains all articles for a user without filtering.

## Decision

**The profile article count does NOT apply the visibility filter used by article listing.**

The count returns the total number of articles in the `articles` table for the given `authorId`, regardless of whether the viewer can see those articles in the article listing endpoint. This means:

- A non-demo author viewed by themselves: sees their full article count (e.g., 7)
- A non-demo author viewed by another user: sees the same full count (e.g., 7), even though they cannot see any of those 7 articles in the listing

The implementation uses `prisma.user.findUnique` with `_count: { select: { articles: true } }` (see TDD Proposed Design, section "Backend Changes 1"), which counts all rows in the relation without applying the `buildFindAllQuery` filter.

## Alternatives Considered

| Alternative | Rationale | Why rejected |
| --- | --- | --- |
| **Apply visibility filter to count** | Maintains consistency with article listing; a reader never sees more than what they can access | Contradicts the explicit requirement statement; produces misleading counts (e.g., zero) on profiles where the author clearly has content |
| **Count only demo articles** | A middle ground — only count articles the viewer can actually see (demo authors' articles) | Inconsistent count for same profile depending on viewer; still contradicts requirement |
| **Omit count for non-demo authors viewed by others** | Avoids the privacy concern entirely by showing nothing | Breaks the goal of showing count on both own and others' profiles; creates an empty/misleading profile experience |

## Consequences

### Positive
- **Consistent count**: The author sees the same count as other users view, avoiding confusion
- **Requirement compliance**: Directly satisfies the stated requirement without workarounds
- **Simple implementation**: Uses the existing `User.articles` relation count, no additional query logic

### Negative
- **Information disclosure**: The count reveals the existence of articles by a non-demo author to a viewer who cannot see those articles in the listing. A viewer knows the author has N articles even though they can't browse them.
- **Divergence from established pattern**: This is the one place in the API where article count and article visibility are decoupled. Future maintainers may expect the count to match filtered results.

### Mitigation
- The information disclosure risk is assessed as **Medium/Medium** (TDD Risks table): a count alone reveals only the number of articles, not their content, titles, or slugs. An attacker gains no article content, only that the author has N published articles.
- The divergence is documented in this ADR and cross-referenced in the TDD's Key Design Tension section, so future maintainers see the intentional decision rather than treating it as a bug.
- The QA acceptance test suite includes test case RS-003 ("Non-demo author viewed by other: count shows all articles") to verify this behavior and guard against accidental regressions that reintroduce visibility filtering.

## Dependencies

- **TDD:** `docs/design/author-article-count.md` — this ADR documents the decision referenced in its Risks section (line 263) and Key Design Tension (line 58)
- **ADR-003:** Reading-list API shape — established the additive-only API convention followed here; the count field is additive, not a modification of existing behavior
- **Existing visibility pattern:** `article.service.ts:buildFindAllQuery` — this ADR intentionally diverges from this pattern for the profile count only
