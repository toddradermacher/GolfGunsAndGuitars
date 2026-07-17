# Component Inventory

# Golf Guns & Guitars

## Purpose

This document extracts every reusable component from the approved mockups — Homepage, Article Page, Category Page, Discover, About, Author, and 404 — and specifies it for direct implementation: purpose, props, variants, responsive behavior, accessibility considerations, and suggested Astro filename.

This is the handoff document. Everything below should be buildable without re-opening a design conversation.

Source mockups:
* [Homepage — Concept D: Modern Heritage](https://claude.ai/code/artifact/f8677ca5-1b66-40ba-bf39-18f156111e37)
* [Article Template](https://claude.ai/code/artifact/1f16a24e-a92b-4b1c-adb0-9d71af80a1d9)
* [Category: Golf](https://claude.ai/code/artifact/efa51327-79c9-4bce-b6b3-c7b3a643988f)
* [Discover](https://claude.ai/code/artifact/df2d0237-c5cc-4f17-8e47-ff0d46dbde20)
* [About](https://claude.ai/code/artifact/eeb61ee9-8ac3-4e8f-859e-e874f649f955)
* [Author: Nora Kessler](https://claude.ai/code/artifact/a0bea09d-48a9-44bb-ad7e-5ad11d9117db)
* [404](https://claude.ai/code/artifact/fe056247-266b-496e-b73b-db1b9bff23fd)

---

# A Naming Fix Made During This Pass

The Homepage's "Field Notes" section (a grid of quote cards attributed to staff, e.g. *"Gun oil and cut grass arrive in the same week every year..."*) and the Article Page's **Field Notes** callout (`Callout` variant `field`, a first-person aside inside an article body) share a name but are different components with different shapes. Building both as literally "FieldNote.astro" would collide. **Resolution:** the homepage quote-card component is named `NotebookQuote.astro` below; the article callout variant keeps the label "Field Notes" as its *displayed* text but the component is `Callout.astro` with `variant="field"`. Flag this to engineering so nobody merges them.

---

# 1. Foundation / Primitives

## Waypoint
**Purpose:** The signature motif — a small brass dot, a short brass line, and an uppercase tracked label. Used as a section eyebrow throughout the system.
**Props:** `label: string`
**Variants:** None visually; used at one consistent size everywhere. Color of the dot/line stays brass in every context (light or dark section backgrounds already provide their own soft variant via CSS, not a prop).
**Responsive behavior:** None — same at every width.
**Accessibility:** Purely decorative dot/line (`aria-hidden` via `::before`/`::after`, already off the a11y tree since they're pseudo-elements); the label itself is real text, read normally.
**Restraint rule for engineering:** this is the one component most at risk of overuse. It should appear only as a section-level eyebrow (roughly once per major page section) — never as a bullet, never repeated inline multiple times in a list. See the frequency count in `docs/article-page.md`'s rationale section.
**Filename:** `src/components/ui/Waypoint.astro`

## WordMark
**Purpose:** The "Golf Guns & Guitars" logotype, including the styled ampersand with its brass dot.
**Props:** `href?: string` (defaults to `/`)
**Variants:** None.
**Responsive behavior:** Same at all sizes; never abbreviates to initials.
**Accessibility:** Rendered as a real link with visible text — never an image/logo requiring alt text.
**Filename:** `src/components/ui/WordMark.astro`

## Button
**Purpose:** The single filled call-to-action style (Subscribe, newsletter submit).
**Props:** `href?: string` (renders `<a>`) `| type?: "submit"` (renders `<button>`), `label: string`, `variant?: "primary"` (default; only one variant exists today — filled moss, ink on hover)
**Variants:** `primary` only. Do not add `secondary`/`ghost` variants speculatively — every other "action" in the system (jump links, view-all links, filter links) is intentionally a plain underlined text link, not a button. If a second button variant is ever needed, that's a design decision, not a default to reach for.
**Responsive behavior:** None; same size and padding at all widths.
**Accessibility:** Standard focus-visible ring; if `type="submit"`, must sit inside a real `<form>`.
**Filename:** `src/components/ui/Button.astro`

## Avatar
**Purpose:** The circular initials monogram used for authors and the founder (`OM`, `NK`, `TR`).
**Props:** `initials: string`, `name: string` (for a visually-hidden accessible label), `size?: "sm" | "md" | "lg"` (article AuthorBio uses `sm`/52px, Author page header uses `md`/72px, About page founder uses `lg`/64px — confirm exact sizes stay ≤3 to avoid a proliferating scale)
**Variants:** Size only, per above.
**Responsive behavior:** Fixed size regardless of viewport.
**Accessibility:** `aria-hidden="true"` on the visual circle if the adjacent name is already visible text (true in every current use); do not duplicate the name as redundant alt text.
**Filename:** `src/components/ui/Avatar.astro`

---

# 2. Layout

## Header
**Purpose:** Global site header — wraps WordMark, Navigation, Search link, Subscribe button.
**Props:** `activeSection?: string` (to set `aria-current` on the matching nav link), `sticky?: boolean` (see `docs/navigation.md` — `true` on every page except the Article Page)
**Variants:** Sticky / non-sticky (prop-driven, not a separate component).
**Responsive behavior:** Full nav ≥880px; collapses to WordMark + Subscribe + menu toggle below 880px (see Navigation).
**Accessibility:** `<header>` landmark; skip link lives just before it in the DOM (see SkipLink below).
**Filename:** `src/components/layout/Header.astro`

## Navigation
**Purpose:** The primary link list, extracted from Header so it can be reused inside the mobile panel without duplicating markup.
**Props:** `activeSection?: string`, `links: { label: string; href: string }[]`
**Variants:** `orientation: "horizontal" | "vertical"` (desktop bar vs. mobile panel)
**Responsive behavior:** Driven by the `orientation` prop, set by the parent based on viewport/menu-open state.
**Accessibility:** `<nav aria-label="Primary">`; `aria-current="page"` on the active link.
**Filename:** `src/components/navigation/Navigation.astro`

## MobileNav
**Purpose:** The toggle button + full-height panel described in `docs/navigation.md`.
**Props:** none beyond what it composes (`Navigation`, `Button` for Subscribe, a Search link)
**Variants:** None.
**Responsive behavior:** Only rendered/visible below 880px.
**Accessibility:** `aria-expanded`, `aria-controls`, focus trap while open, Escape closes and returns focus to the toggle, `hidden` attribute when closed (not just visually hidden).
**Filename:** `src/components/navigation/MobileNav.astro` (interactive parts need a small inline `<script>` — this is the one component in the entire system that requires client JS, per the Navigation doc's progressive-enhancement stance: the link list itself works with zero JS; only the show/hide/focus-trap behavior needs it.)

## SkipLink
**Purpose:** "Skip to main content" (or "Skip to article" on the Article Page), visually hidden until focused.
**Props:** `label?: string` (default "Skip to main content"), `target: string` (the id to jump to)
**Variants:** Label text only.
**Accessibility:** This entire component *is* an accessibility feature — must be the first focusable element in the DOM on every page.
**Filename:** `src/components/navigation/SkipLink.astro`

## Footer
**Purpose:** Global footer — WordMark + tagline, three link columns (Sections / Publication / Follow), copyright bar.
**Props:** none (fully static content, or a `sections`/`links` prop if link lists should come from config rather than being hardcoded — recommend config-driven so a new section doesn't require touching the component)
**Variants:** None.
**Responsive behavior:** Four-column grid → two-column below 700px.
**Accessibility:** `<footer>` landmark; link columns as `<nav aria-label="...">` + `<ul>`.
**Filename:** `src/components/layout/Footer.astro`

## BaseLayout
**Purpose:** The page shell — `<html>`, `<head>` (meta, OG tags, title, favicon), skip link, Header, `<main>` slot, Footer.
**Props:** `title: string`, `description: string`, `ogImage?: string`, `activeSection?: string`, `stickyHeader?: boolean`
**Filename:** `src/layouts/BaseLayout.astro`

## ArticleLayout
**Purpose:** Extends BaseLayout with the article-specific behavior: non-sticky header, "Skip to article" instead of "Skip to main content."
**Props:** extends BaseLayout props plus article frontmatter (see Content Collection note in `docs/implementation-plan.md`)
**Filename:** `src/layouts/ArticleLayout.astro`

---

# 3. Cross-Page Editorial Components

## Hero
**Purpose:** Full-bleed image + headline + dek, used as the Homepage's lead story hero and (via `variant="category"`) the Category page hero.
**Props:**
```
variant: "story" | "category"
image: { src: string; alt: string; caption?: string }
title: string
dek: string
meta?: { author?: string; date?: string; readingTime?: string }   // variant="story"
tags?: { label: string; href: string }[]                          // variant="category"
```
**Variants:** `story` (meta row shows author · date · reading time) vs `category` (no meta row here — the Category template renders topic tags in a separate Introduction section below the hero, not inside Hero itself; keep Hero focused on image + title + one-line tagline).
**Responsive behavior:** `16:8.2`–`16:7` aspect ratio on desktop, `4:5` below 700px. Title uses a `clamp()` fluid scale, never a fixed px jump at a breakpoint.
**Accessibility:** The image is a real `<img>` with descriptive `alt` in production (mockups use gradient placeholders with `aria-hidden`); caption is a real `<figcaption>` nested inside the same `<figure>` as the image — this was a real bug fixed in the Article Page pass, worth a regression check when this ships.
**Filename:** `src/components/article/Hero.astro` (shared; do not fork into `CategoryHero.astro` — it's a prop variant, not a different component)

## FeaturedStory
**Purpose:** The large "lead" card — big image, serif headline, dek, meta — used on the Homepage (Editor's Picks) and Category page (Editor's Pick).
**Props:** `image`, `title`, `dek`, `href`, `meta: { category?: string; author?: string; readingTime?: string }`, `layout?: "solo" | "with-minor"` (Homepage pairs it with two `StoryCard`s beside it; Category page runs it alone)
**Responsive behavior:** Two-column grid (`1.15fr .85fr` with minor cards) collapses to one column below ~900px.
**Accessibility:** Whole card wrapped in a single `<a>` where possible, or heading-as-link pattern (`<h3><a>...</a></h3>`) — avoid nested interactive elements.
**Filename:** `src/components/article/FeaturedStory.astro`

## StoryCard
**Purpose:** The smaller image + title (+ optional dek) card — Homepage's minor picks, Related Stories, Category Editorial Collections cross-links.
**Props:** `image?`, `title`, `href`, `dek?`, `category?`
**Variants:** `withImage` (default) / `textOnly` (no image — not currently used but worth allowing since not every list needs a thumbnail)
**Responsive behavior:** Sized by its parent grid; no independent breakpoint logic.
**Filename:** `src/components/article/StoryCard.astro`

## StoryList / StoryRow
**Purpose:** The typographic, image-free row list — Homepage "Recent Stories," Category "Recent Stories" and "Popular Guides," Discover "Popular Guides," Author "Recent Stories." This is the single most reused pattern in the system — one component, four different section headers around it.
**Props (StoryList):** `items: StoryRowProps[]`, `showTime?: boolean` (Popular Guides variants hide the date/time column since guides are evergreen, not chronological), `showCategory?: boolean`
**Props (StoryRow):** `category?: string`, `title: string`, `dek: string`, `href: string`, `date?: string`, `readingTime?: string`
**Variants:** "recent" (dated) vs "guide" (undated) — driven by `showTime`, not a separate component.
**Responsive behavior:** Three-column grid (`150px 1fr auto`) collapses to a single column below 700px; the time column is dropped entirely on mobile rather than wrapped.
**Accessibility:** Each row's title is a heading (`h3`) wrapping or containing the link; the small brass dot marker is decorative (`::before`, off the a11y tree).
**Filename:** `src/components/article/StoryList.astro` (renders `StoryRow.astro` internally, or inline — a separate `StoryRow.astro` is only worth the extra file if it's ever rendered outside a list)

## CategoryTile
**Purpose:** The image tile with an overlaid Waypoint label — Homepage's "Explore by Craft" grid.
**Props:** `image`, `label: string`, `title: string`, `dek: string`, `href: string`
**Responsive behavior:** Three-column grid → one column below ~860px.
**Accessibility:** Overlay label text must maintain contrast against the image (currently light text + dark gradient overlay — confirm per-photo when real images replace gradients, since a light photo could break this; consider a fixed scrim gradient behind the label regardless of image).
**Filename:** `src/components/article/CategoryTile.astro`

## NotebookQuote
**Purpose:** The Homepage's "Field Notes" quote card — a large decorative quotation mark, italic serif quote, attribution. (Renamed from the mockup's ambiguous "Field Notes" to avoid collision with the Article Page's `Callout variant="field"` — see naming note above.)
**Props:** `quote: string`, `attribution: string`
**Responsive behavior:** Three-column grid → one column below ~860px.
**Filename:** `src/components/article/NotebookQuote.astro`

## Newsletter
**Purpose:** The homepage email capture block. Marked **future** — no backend exists yet; ship the static markup now, wire it to a real provider later.
**Props:** `heading: string`, `dek: string`, `action?: string` (form endpoint, added when a provider is chosen)
**Accessibility:** Visible `<label>` (can be visually hidden but must exist — mockup currently relies on `aria-label` only on the input; recommend adding a visible label to match the Discover search field's pattern rather than mixing conventions) + `required` + `type="email"`.
**Filename:** `src/components/article/Newsletter.astro`

---

# 4. Article-Specific Components

## ArticleHeader
**Purpose:** Category · type eyebrow, H1 title, italic dek, byline (author · date · reading time).
**Props:** `category: string`, `type?: string` (e.g. "Review" — appended after a middot, as in "Guitars · Review"), `title: string`, `dek: string`, `author: string`, `date: string`, `readingTime: string`
**Filename:** `src/components/article/ArticleHeader.astro`

## PullQuote
**Purpose:** The signature 2px-brass-rule, italic serif quote treatment inside article prose.
**Props:** `quote: string` (no attribution prop — pull quotes are drawn from the article's own text, never separately attributed)
**Responsive behavior:** `clamp(24px,2.6vw,30px)` → fixed 22px below 700px; max-width 44ch at all sizes.
**Filename:** `src/components/article/PullQuote.astro`

## ImageWithCaption
**Purpose:** Inline editorial photography with a caption — used for in-article photos, the article hero photo, and the full-bleed photography breaks on Category/About pages.
**Props:** `image: { src: string; alt: string }`, `caption: string`, `width?: "measure" | "breakout" | "full"` (three widths already established: prose-column width is not used for photography in practice, but the prop exists for completeness; `breakout` = 940px, `full` = 1180px/full-bleed)
**Accessibility:** `<figure>` must contain both the image and its `<figcaption>` — do not split them across siblings (this exact bug was caught and fixed in the Article Page hero during the accessibility pass; treat it as a regression risk).
**Filename:** `src/components/article/ImageWithCaption.astro`

## Callout
**Purpose:** The five editorial aside types — Tip, Lessons Learned, Field Notes, Gear Notes, Historical Context — unified into one component so the pattern is learned once.
**Props:**
```
variant: "tip" | "lesson" | "field" | "gear" | "history"
label?: string   // defaults per variant: "Tip" / "Lessons Learned" / "Field Note" / "Gear Note" / "Historical Context"
```
**Slots:** default slot for prose variants (tip/lesson/field/history render a `<p>` or serif italic `<p>`); a `specs` slot or `specs: {label,value}[]` prop specifically for `variant="gear"`, which renders a definition list instead of prose.
**Responsive behavior:** None — same at all widths; padding doesn't change.
**Accessibility:** `<aside>` element (already asides in the mockup, correctly — these are tangential to the main reading flow); label uses variant-specific color, all now verified against WCAG AA (`lesson` uses `--brass-text`, not `--brass`, after the contrast fix).
**Filename:** `src/components/article/Callout.astro`

## ReviewSummary
**Purpose:** The at-a-glance strip under a Review article's hero — Category/Price/Spec/Best-For fields + "Jump to the Bottom Line" anchor.
**Props:** `fields: { label: string; value: string }[]` (flexible field count/labels — a rifle review needs different fields than an amp review), `jumpToId?: string`
**Article-type scoping:** only renders when `article.type === "review"` — not part of How-To, Field Report, or Opinion templates.
**Responsive behavior:** Four-field + jump-link grid → two-column below 860px, jump link drops to its own row.
**Filename:** `src/components/article/ReviewSummary.astro`

## ComparisonTable
**Purpose:** The elegant, non-spreadsheet comparison table for reviews and buying guides.
**Props:** `caption: string`, `columns: string[]`, `rows: { label: string; recommended?: boolean; cells: string[] }[]`
**Responsive behavior:** Restacks to labeled key/value rows below 700px (the `data-label` attribute technique) rather than horizontal scroll — confirmed intentional trade-off: this pattern does alter the table's accessible-tree semantics on some browsers once cells become `display:block`. Acceptable given the alternative (forcing scroll-to-read on a comparison, defeating the component's purpose), but worth a manual screen-reader spot-check once built.
**Filename:** `src/components/article/ComparisonTable.astro`

## BottomLine
**Purpose:** The signature review verdict panel — Who It's For / Who Should Skip / What Impressed Us / What Could Be Better, plus an overall verdict sentence.
**Props:** `productName: string`, `whoFor: string`, `whoSkip: string`, `impressed: string`, `couldImprove: string`, `overall: string`
**Article-type scoping:** Review articles only (directly implements the Reviews Policy structure from `docs/content-strategy.md`).
**Filename:** `src/components/article/BottomLine.astro`

## AuthorBio
**Purpose:** The compact author strip at the end of an article (Avatar + name + one-paragraph bio).
**Props:** `name: string`, `initials: string`, `bio: string`, `href?: string` (links to the full Author page)
**Note:** Distinct from the Author page's own header — see `AuthorHeader` below. They share the `Avatar` atom, not a parent component; the layouts are different enough (inline strip vs. page header with role + "Currently" line) that forcing them into one configurable component would cost more in prop branching than it saves.
**Filename:** `src/components/article/AuthorBio.astro`

## ContinueReading
**Purpose:** The three-card "Continue Reading" section that closes every article.
**Props:** `stories: StoryCardProps[]` (exactly 3 — enforce in the content query, not just by convention)
**Filename:** `src/components/article/ContinueReading.astro` (composes `StoryCard`)

---

# 5. New Components (Category / Discover / About / Author / 404)

## CategoryIntroduction
**Purpose:** The 2–3 sentence editorial mission paragraph beneath the Category hero, plus its row of subtopic quick-links.
**Props:** `intro: string`, `topics: { label: string; href: string }[]`
**Filename:** `src/components/category/CategoryIntroduction.astro`

## CollectionList
**Purpose:** The named, described editorial-collection rows — used on both the Category page (pursuit-specific collections) and Discover (cross-pursuit collections). One component, two contexts.
**Props:** `collections: { title: string; description: string; count: string; href: string }[]`
**Filename:** `src/components/article/CollectionList.astro` (kept in the shared `article/` folder rather than `category/`, since Discover also uses it)

## SearchField
**Purpose:** The Discover page's labeled search input + submit.
**Props:** `label: string` (visible, not placeholder-only), `placeholder?: string`, `action?: string`
**Accessibility:** Real `<label for>`, `role="search"` on the wrapping `<form>`.
**Filename:** `src/components/search/SearchField.astro`

## FilterGroup
**Purpose:** The Pursuit / Type filter toggle rows on Discover.
**Props:** `label: string`, `options: { label: string; href: string; active?: boolean }[]`
**Accessibility:** `aria-current="true"` on the active option; these are plain links (filtering via URL query params/static pages), not JS-driven toggle buttons, keeping the page functional without JavaScript — see `docs/implementation-plan.md` for how this interacts with the future search backend.
**Filename:** `src/components/search/FilterGroup.astro`

## SuggestedSearches
**Purpose:** The pill-styled row of example queries.
**Props:** `items: { label: string; href: string }[]`
**Filename:** `src/components/search/SuggestedSearches.astro`

## TopicIndex
**Purpose:** The three-column subject word-list ("The Full Index") — pulls directly from the content-strategy pillar taxonomy.
**Props:** `columns: { heading: string; topics: { label: string; href: string }[] }[]`
**Responsive behavior:** 3 columns → 2 below 760px → 1 below 520px.
**Filename:** `src/components/search/TopicIndex.astro`

## PhilosophyStatement
**Purpose:** The large centered manifesto text opening the About page.
**Props:** `statement: string`
**Note:** Not reused elsewhere currently — a one-off, large-scale expression of the same serif-italic tone as PullQuote, but at a different scale and without the left-rule treatment. Do not force it to share a component with PullQuote; they read differently (a page-level thesis vs. an in-article aside) even though both are "big italic text."
**Filename:** `src/components/about/PhilosophyStatement.astro`

## PursuitRationale
**Purpose:** The three-column "Why These Three Pursuits" triptych.
**Props:** `pursuits: { title: string; body: string }[]`
**Filename:** `src/components/about/PursuitRationale.astro`

## EditorialStandardsList
**Purpose:** The brass-dot bulleted list of editorial commitments.
**Props:** `standards: string[]`
**Filename:** `src/components/about/EditorialStandardsList.astro`

## AuthorHeader
**Purpose:** The full Author-page header — Avatar (md), name, role, bio, "Currently" line.
**Props:** `name: string`, `initials: string`, `role: string`, `bio: string`, `currently?: string`
**Filename:** `src/components/author/AuthorHeader.astro`

## NotFoundMessage
**Purpose:** The 404 page's centered message block — Waypoint mark, headline, body, list of ways back.
**Props:** `ways: { label: string; href: string }[]`
**Filename:** `src/components/errors/NotFoundMessage.astro`

---

# Summary Table

| Component | New or Existing | Reused Across |
|---|---|---|
| Waypoint | Existing | Every page |
| WordMark | Existing | Header, Footer |
| Button | Existing | Header, Newsletter, Discover search |
| Avatar | Existing | AuthorBio, AuthorHeader, About founder |
| Header / Navigation / MobileNav / SkipLink / Footer | Existing | Every page |
| Hero | Existing | Homepage, Category (via variant) |
| FeaturedStory | Existing | Homepage, Category |
| StoryCard | Existing | Homepage, ContinueReading, CollectionList thumbnails |
| StoryList / StoryRow | Existing | Homepage, Category (×2), Discover, Author |
| CategoryTile | Existing | Homepage |
| NotebookQuote | Existing (renamed) | Homepage |
| Newsletter | Existing (future) | Homepage |
| ArticleHeader / Hero(article) / PullQuote / ImageWithCaption / Callout / ReviewSummary / ComparisonTable / BottomLine / AuthorBio / ContinueReading | Existing | Article Page |
| CategoryIntroduction | New | Category |
| CollectionList | New | Category, Discover |
| SearchField / FilterGroup / SuggestedSearches / TopicIndex | New | Discover |
| PhilosophyStatement / PursuitRationale / EditorialStandardsList / AuthorHeader | New | About, Author |
| NotFoundMessage | New | 404 |

Roughly two-thirds of every new page is built from components that already exist. That ratio is the strongest evidence the design system is working as intended.
