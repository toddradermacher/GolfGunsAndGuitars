# Article Page

# Golf Guns & Guitars

## Purpose

This document specifies the article template — the page every long-form story, review, and buying guide will render through. It extends the approved Modern Heritage visual direction (see `docs/design-system.md`) into the reading experience, which is the core product of this publication.

Live mockup: [Article Template — Modern Heritage](https://claude.ai/code/artifact/1f16a24e-a92b-4b1c-adb0-9d71af80a1d9)
Reference: [Homepage — Concept D: Modern Heritage](https://claude.ai/code/artifact/f8677ca5-1b66-40ba-bf39-18f156111e37)

The mockup is a single responsive document, not separate mobile/desktop files — resize it (or open it on a phone) to see both. This follows the design system's own rule: *"Layouts should adapt gracefully without creating separate visual identities."* Building two versions would have meant two things to keep in sync forever.

---

# Reading This Document Alongside the Mockup

Every token, size, and spacing value below is already implemented in the mockup's inline `<style>` block. This document explains *why* those values were chosen and gives the specification a durable home that will survive the artifact being superseded by real Astro components.

---

# Design Tokens

Carried forward unchanged from Concept D, with two additions made here (`--stone`, `--brass-text`) to correct a contrast problem — see Accessibility Audit below.

| Token | Value | Use |
|---|---|---|
| `--paper` | `#F8F4EB` | Page background |
| `--paper-2` | `#F1EBDD` | Recessed panels (Review Summary, Bottom Line, Gear Note) |
| `--ink` | `#2A241C` | Primary text, headlines |
| `--ink-soft` | `#5B5546` | Deck, byline, body of muted callouts |
| `--stone` | `#726B5C` *(darkened from `#7A7364`)* | Captions, table headers, meta text |
| `--moss` | `#47543F` | Links, Tip callout, focus ring |
| `--brass` | `#A6813F` | Decorative only — Waypoint dots/lines, quote-mark rules, panel borders |
| `--brass-text` | `#7A5E2A` *(new)* | Brass-hued text — category eyebrows, "Our pick," Bottom Line labels |
| `--walnut` | `#4A331F` | Field Note callout, author avatar |
| `--rule` | `#E4DBC7` | Hairlines |
| `--serif` | Iowan Old Style → Palatino → Book Antiqua → Georgia | Headlines, deck, pull quotes, review verdict |
| `--sans` | System UI stack | Body copy, navigation, labels |

**Why system fonts, not a webfont:** a webfont download is the single most common cause of layout shift and delayed text rendering on editorial sites. Iowan Old Style (Apple platforms) and Palatino (everywhere else) already deliver the humanist, book-like serif the brand calls for, at zero network cost. This is the "every dependency should justify its existence" principle applied to typography specifically.

---

# Typography Hierarchy

| Role | Font | Size | Line height | Weight/style |
|---|---|---|---|---|
| Article title (H1) | Serif | `clamp(34px, 5vw, 54px)` | 1.08 | 400, `text-wrap: balance` |
| Deck | Serif italic | `clamp(18px, 2vw, 21px)` | 1.5 | 400 |
| Section heading (H2) | Serif | `clamp(24px, 2.6vw, 30px)` | 1.2 | 400 |
| Body paragraph | Sans | 19px (17px below 700px) | 1.8 (1.75 mobile) | 400 |
| Pull quote | Serif italic | `clamp(24px, 2.6vw, 30px)` | 1.35 | 400, max 44ch |
| Callout body | Sans | 16.5px | 1.65 | 400 |
| Caption | Sans | 13px | 1.4 | 400, `--stone` |
| Category eyebrow / label | Sans, uppercase | 11–12px | — | 600–700, `.14em` tracking |
| Byline / meta | Sans | 13px | — | 400, `--ink-soft` |

The body column runs at 19px/1.8 rather than the more common 17–18px because the brand's own words — *"readers should lose track of the interface"* and 20–30 minutes of uninterrupted reading — call for the lower end of "generous," not the average. At a 680px measure this holds ~68–71 characters per line, inside the classic 45–75cpl comfortable range, without feeling cramped.

Headings use `text-wrap: balance` so multi-line titles and pull quotes never end on an orphaned word — a small detail, but one that matters more on a page meant to be looked at as much as read.

---

# Spacing System

| Token | Value | Purpose |
|---|---|---|
| `--gutter` | 32px | Page-edge padding at all widths |
| `--measure` | 680px | Prose column width |
| `--breakout` | 940px | Width for pull quotes, callouts, tables, panels |
| Full breakout | 1180px | Width for full-bleed inline photography |
| Section rhythm | 48px mobile / 64px tablet / 80px desktop | Space between major page sections — see `docs/design-system.md` § Section Rhythm, which supersedes the two-tier value this row originally listed |
| Paragraph rhythm | 22px gap | Space between consecutive prose blocks |
| Article bottom padding | 88px | Breathing room before Related Stories |

The article body uses a three-column CSS grid (`1fr min(680px,100%) 1fr`) so most content sits in the narrow reading column, while pull quotes, callouts, tables, and the Bottom Line panel can declare `.breakout` to widen to 940px — enough to feel like a deliberate visual event, never enough to feel like a different page. This is one grid, not a prose column plus a separately-coded "wide" layout, keeping the component model simple per AGENTS.md.

---

# Component Specifications

## Article Header
Category (Waypoint label) → Headline (H1) → Deck (serif italic) → byline (author · date · reading time). Nothing else. No share icons, no tags, no related-article teasers — the brief was explicit that the top of the page should hold only what helps a reader decide whether, and how, to read.

## Hero Photograph
Full-bleed, `16:8.4` on desktop, `4:5` on mobile (a taller crop keeps a single strong subject legible on a narrow screen rather than shrinking a wide scene into it). Caption sits directly beneath, in the reading column, marked with the same small brass dot as inline captions — never overlaid on the image itself, which would compete with the photography.

## Pull Quote
A single 2px brass rule on the left edge, serif italic text, capped at 44 characters wide so it can never sprawl into a paragraph-length block. No quotation marks, no background tint, no icon — restraint was the explicit brief, and the rule + italic combination is already enough to make it unmistakable at a glance while scrolling.

## Callouts (five types)
All five share one shape (left border + label + body) so a reader learns the pattern once. Only the border color, label color, and body treatment change:

| Type | Border/label color | Body style | When to use |
|---|---|---|---|
| Tip | Moss | Sans | A practical, actionable aside |
| Lessons Learned | Brass | Sans | Retrospective insight after testing |
| Field Notes | Walnut | Serif italic | A first-person, in-the-moment observation |
| Gear Notes | Stone | Definition list | Structured specs (tube type, weight, etc.) |
| Historical Context | Ink-soft | Serif italic | Background that isn't the writer's own experience |

Field Notes and Historical Context are set in italic serif deliberately — they read as a different *voice* (a notebook entry, an encyclopedia aside) rather than another instructional box, so five components never start to feel like five flavors of the same alert.

## Review Summary Panel
Appears only on Review-type articles, directly under the hero. Four at-a-glance fields (category, price, power/spec, best-for) plus a "Jump to the Bottom Line" anchor — for a reader who wants the verdict before the story. This is a Review-article-only module; How-To guides, Field Reports, and Opinion pieces skip it entirely.

## Bottom Line Panel (signature component)
A recessed panel with a heavy brass top border — the one moment in the page where a rule is thick enough to feel like a stamp of finality. Four fields (Who It's For / Who Should Skip / What Impressed Us / What Could Be Better) in a two-column grid, then a single italic serif verdict sentence below a hairline. This directly implements the Reviews Policy in `docs/content-strategy.md` (What We Like / What Could Be Better / Best For / Not Ideal For / Bottom Line) in visual form.

## Comparison Table
Serif row headers (product names) read like a small headline per row; sans-serif data cells stay quiet. One `recommended` row is marked with an "Our pick" tag — never a checkmark grid or a highlighted column fill, which would tip into spreadsheet aesthetics. Below 700px the table restacks into labeled key/value rows rather than forcing horizontal scroll on a table, since scroll-to-read defeats the point of a comparison.

## Captions
Every caption — hero, inline photo — uses the same pattern: a small brass dot, then 13px sans text in `--stone`. Consistent placement (directly under the image, in the reading column width) and consistent voice (descriptive, specific, never "Photo: Getty Images" style credits) make captions feel like they belong in the same hand that wrote the article.

## Related Stories
Exactly three cards, labeled "Continue Reading" — never "You may also like." Editorial photography, category, headline. No description text, no "read more" button; a headline and a photograph are enough to earn a click or not.

## Author Bio
A monogram, name, and one sentence. Placed after the Bottom Line, before Related Stories — present, but positioned so the article's own conclusion remains the last thing a reader focuses on before the piece ends.

---

# Responsive Behavior

| Breakpoint | Change |
|---|---|
| ≥880px | Full nav visible |
| ≤860px | Review Summary and Related grids collapse to fewer columns |
| ≤700px | Hero crops to 4:5; section padding drops 80px→56px; body 19px→17px; comparison table restacks to key/value rows; nav collapses (mobile nav pattern to be specified when the global header component is built) |

No layout in this template uses a different visual language at mobile width — only column count, image aspect ratio, and type size change. This was the same discipline applied to the homepage.

---

# Accessibility Audit

Two real WCAG 2.1 AA contrast failures were found in the tokens inherited from the homepage concept, both from using a light, purely-decorative accent color as *text*:

1. **`--stone` (`#7A7364`) as caption/meta text on `--paper`** — contrast ratio ≈4.29:1, below the 4.5:1 AA minimum for text under 18px. Fixed by darkening to `#726B5C` (≈4.82:1). The color still reads as the same warm neutral gray; the shift is not visually perceptible at a glance.
2. **`--brass` (`#A6813F`) used as text** for category eyebrows, "Our pick," and Bottom Line field labels — contrast ratio ≈3.28:1 against `--paper`, below AA even accounting for bold weight (these labels sit under the 14px-bold "large text" threshold). Fixed by introducing `--brass-text` (`#7A5E2A`), a darker bronze reserved for text, while `--brass` itself stays reserved for decorative use (Waypoint dots/lines, borders) where contrast rules don't apply.

Other fixes made while assembling the template:
- The hero `<figcaption>` was a sibling of `<figure>` rather than nested inside it — invalid and semantically disconnects the caption from its image for assistive tech. Fixed.
- The Related Stories section sat outside `<main>` — moved inside, since it's part of the primary content flow, not page chrome.
- Added a "Skip to article" link, visually hidden until focused, ahead of the header/nav — meaningful on a page whose entire point is a long single article a keyboard user shouldn't have to tab through global nav to reach.
- Removed an unused `.prose h3.kicker` rule that had no corresponding markup.

**Recommendation:** back-port the `--stone` and `--brass-text` token changes to the homepage's own stylesheet the next time it's touched, so the two pages share one accessible palette rather than two slightly different ones.

---

# Why This Supports the Mission

Measured against the Decision Hierarchy in `AGENTS.md` (reader experience → editorial quality → simplicity → performance → maintainability → flexibility → developer convenience):

- **Reader experience** — one grid, one measure, one caption pattern, one callout shape. A returning reader learns the page once and never has to re-learn it on a review versus a field report.
- **Editorial quality** — the Bottom Line and Review Summary panels exist because `docs/content-strategy.md` requires honest, structured verdicts on every review; the template makes that structure impossible to skip.
- **Simplicity** — five callout variants share one CSS shape; the responsive grid is one set of rules, not a parallel mobile template.
- **Performance** — no webfont, no client JavaScript, one stylesheet. This will compile to static Astro markup with zero hydration.
- **Restraint on the Waypoint motif** — used three times in the entire reading column (category label, Bottom Line heading, Continue Reading label), never as generic bullet decoration — consistent with "reserve it for meaningful editorial moments."

---

# Implementation Path (Next Step, Not Done Here)

This document and the linked mockup are the approved design spec, not yet code. Following `docs/architecture.md`'s component categories, the natural Astro breakdown is:

```text
src/components/article/
  ArticleHeader.astro
  ArticleHero.astro
  PullQuote.astro
  Callout.astro          (variant prop: tip | lesson | field | gear | history)
  ReviewSummary.astro
  ComparisonTable.astro
  BottomLine.astro
  AuthorBio.astro
  RelatedStories.astro
```

Recommend implementing these once the underlying content collection schema (frontmatter for author, reading time, article type, etc.) is defined, so the components can be typed against real data from the start rather than retrofitted.
