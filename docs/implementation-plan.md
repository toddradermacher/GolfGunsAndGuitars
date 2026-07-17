# Implementation Plan

# Golf Guns & Guitars

## Purpose

`docs/roadmap.md` describes the strategic phases of the publication (Foundation → Launch → Authority → ...). This document is the tactical build order underneath Phase 1 (Foundation) and the start of Phase 2 (Launch): the specific, small, PR-sized steps to go from the current empty Astro starter to a working site built from the approved design system.

Every step below is scoped to be one focused branch and one focused pull request, per `AGENTS.md`'s Git Workflow. Steps are ordered so each one only depends on what's already merged — nothing requires jumping ahead.

Design references for every component named below live in `docs/components.md`, `docs/article-page.md`, `docs/design-system.md`, and `docs/navigation.md`.

---

# Stage 0 — Foundation (no visible UI yet)

**1. `feature/tailwind-setup`**
Install and configure Tailwind CSS. Port the design tokens from the mockups (`--paper`, `--ink`, `--moss`, `--brass`, `--brass-text`, `--stone`, `--walnut`, `--rule`, the serif/sans stacks, `--maxw`/`--gutter`/`--measure`/`--breakout`) into `tailwind.config.mjs` as theme extensions, not raw CSS custom properties duplicated by hand.
*Verify:* a throwaway test page renders the paper background and both font stacks correctly.

**2. `feature/global-layout`**
`BaseLayout.astro` — `<html>`, `<head>` (meta, title, OG placeholders, favicon), global CSS reset, `<slot />`. No header/footer yet.
*Verify:* `index.astro` renders through the layout with no visual regressions from a blank page.

**3. `feature/skip-link-and-landmarks`**
`SkipLink.astro`. Establish the `<main id="main-content">` (or `id="article-start"` for the article layout) convention project-wide.
*Verify:* Tab from a fresh page load lands on the skip link first.

---

# Stage 1 — Navigation Shell

**4. `feature/waypoint`**
`Waypoint.astro` and `WordMark.astro` — the two smallest, most-reused atoms. Build and verify these before anything that depends on them.

**5. `feature/navigation-desktop`**
`Navigation.astro` (horizontal variant), `Header.astro` composing WordMark + Navigation + Search link + `Button` (Subscribe). Static links, no mobile behavior yet.
*Verify:* header matches the mockup at ≥880px; `aria-current` works when a test page sets `activeSection`.

**6. `feature/navigation-mobile`**
`MobileNav.astro` with the toggle, panel, focus trap, and Escape-to-close behavior specified in `docs/navigation.md`. This is the one component in the system needing client JS — keep that JS scoped to this component only.
*Verify:* keyboard-only walkthrough — Tab in, trap works, Escape closes, focus returns to the toggle.

**7. `feature/footer`**
`Footer.astro`, config-driven link columns.
*Verify:* matches mockup at all three grid breakpoints (4-col / 2-col).

**8. `feature/sticky-header-rule`**
Add the `sticky` prop to `Header`/`BaseLayout` and apply it per `docs/navigation.md`'s rule (sticky everywhere except `ArticleLayout`).

---

# Stage 2 — Content Model

**9. `feature/content-collections`**
Define the Astro content collection schema for articles: title, dek, author, date, readingTime, category, type (review / buying-guide / how-to / field-report / opinion), heroImage, tags. This unblocks every content-driven component after this point — do it before building more article components against fake data.
*Verify:* a `zod` schema validates one real sample article per type (at minimum a Review, to exercise every optional module).

---

# Stage 3 — Homepage Components

**10. `feature/hero-component`**
`Hero.astro` with the `story`/`category` variant split. Wire it into the homepage with real (or seed) content.

**11. `feature/story-components`**
`StoryCard.astro`, `StoryList.astro` (with the `showTime` prop), `FeaturedStory.astro`.

**12. `feature/category-tile-and-notebook-quote`**
`CategoryTile.astro`, `NotebookQuote.astro` (remember the rename from the mockup's "Field Notes" — see `docs/components.md`).

**13. `feature/newsletter-static`**
`Newsletter.astro`, static markup only — no provider wired yet (tracked as a separate future step once a provider is chosen).

**14. `feature/homepage-assembly`**
Compose all of the above into the real `index.astro`, replacing the current Astro starter template entirely.
*Verify:* Lighthouse pass, visual diff against the Concept D mockup.

---

# Stage 4 — Article Page Components

**15. `feature/article-header-hero`**
`ArticleHeader.astro`, the article-specific use of `Hero`/`ImageWithCaption` for the hero photo.

**16. `feature/article-prose`**
Prose typography styles, `PullQuote.astro`, `ImageWithCaption.astro`.

**17. `feature/callout-component`**
`Callout.astro` with all five variants (`tip`/`lesson`/`field`/`gear`/`history`) and the `specs` slot for the gear variant.

**18. `feature/review-components`**
`ReviewSummary.astro`, `ComparisonTable.astro`, `BottomLine.astro` — all scoped to render only when `article.type === "review"`.

**19. `feature/author-bio-and-continue-reading`**
`AuthorBio.astro`, `ContinueReading.astro` (composes `StoryCard`).

**20. `feature/article-page-assembly`**
`ArticleLayout.astro` + `src/pages/[category]/[...slug].astro`, wired to the content collection from Step 9.
*Verify:* render the sample Review article end-to-end; confirm non-sticky header; confirm the hero `<figcaption>` nesting and skip-link target both work (both were real bugs caught in the design pass).

---

# Stage 5 — Remaining Pages

**21. `feature/category-page`**
`CategoryIntroduction.astro`, `CollectionList.astro`, category page template, dynamic route for Golf / Guns & Hunting / Guitars.

**22. `feature/discover-page`**
`SearchField.astro`, `FilterGroup.astro`, `SuggestedSearches.astro`, `TopicIndex.astro`, static `/discover` page. Ship without a working query backend first — the page is a browsing hub by design; see Step 25.

**23. `feature/about-page`**
`PhilosophyStatement.astro`, `PursuitRationale.astro`, `EditorialStandardsList.astro`, static `/about` page.

**24. `feature/author-pages`**
`AuthorHeader.astro`, dynamic route per author, filtered `StoryList` query.

**25. `feature/404-page`**
`NotFoundMessage.astro`, `src/pages/404.astro`.

---

# Stage 6 — Cross-Cutting Passes

**26. `feature/search-functionality`**
Wire actual full-text search into the Discover page's `SearchField`. Recommend **Pagefind** — a static-index search library built for exactly this (Astro/Jamstack sites), requiring no server and no database, consistent with the Static First / Keep the Stack Small principles in `docs/architecture.md`. This is deliberately sequenced *after* the Discover page ships as a browsing experience, not before — the page should be useful before it's searchable.

**27. `feature/seo-and-og`**
Per-page OG image generation, canonical URLs, sitemap, structured data (Article/Review schema.org markup — a natural fit given the Bottom Line panel's already-structured verdict data).

**28. `feature/accessibility-pass`**
A dedicated keyboard-only and screen-reader walkthrough of every page template, after all of them exist — not per-component (already checked during build) but as a full-site pass, since interactions between pages (focus after navigation, skip-link targets, landmark uniqueness) can only be verified once everything is assembled.

**29. `feature/performance-pass`**
Real image optimization audit (replacing every gradient placeholder with `astro:assets` `<Image>` and responsive `srcset`), font-loading verification, Lighthouse ≥95 confirmation across all templates.

---

# What's Deliberately Not in This List

* **Newsletter provider integration** — static markup ships in Step 13; wiring an actual ESP is a separate decision (which provider, GDPR/consent copy) outside this design phase's scope.
* **Search backend** — sequenced late (Step 26) on purpose; see rationale above.
* **A CMS** — per `docs/architecture.md`, Markdown/MDX in the repo stays the content model unless editorial needs outgrow it. Not scheduled here.
* **Homepage token back-port** — `docs/article-page.md` recommends porting the corrected `--stone`/`--brass-text` values back to the (not-yet-built) homepage implementation. Fold that into Step 1 (`feature/tailwind-setup`) rather than treating it as a separate step — by the time Tailwind config exists, there's only one token set for the whole site anyway.

---

# Sequencing Rationale

Foundation and Navigation (Stages 0–1) come first because every later page depends on `BaseLayout` and `Header`/`Footer` existing — building the homepage first would mean rebuilding its chrome once navigation is formalized. Content Collections (Stage 2) come before any content-driven component so components are built against real typed data from the start rather than retrofitted, which was called out as a risk in `docs/article-page.md`. Homepage before Article Page (Stages 3–4) because the Homepage's components (`Hero`, `StoryCard`, `StoryList`) are reused inside the Article Page (`ContinueReading`), not the other way around. Everything in Stage 5 depends on Stage 4's content model and component patterns being settled. Stage 6 is explicitly last — search, SEO, and performance passes are strongest when there's a whole site to search, index, and measure.
