# Navigation

# Golf Guns & Guitars

## Purpose

This document specifies the *behavior* of the global navigation system — desktop, mobile, sticky behavior, search, dropdowns, scrolling, focus, and accessibility. It does not contain implementation code; it is the interaction model engineering should build against.

The visual chrome (wordmark, nav links, Subscribe button) is already defined in the Homepage and Article Page mockups and is not repeated here — see `docs/design-system.md` and `docs/article-page.md`.

---

# Structure

```text
Header
├── Wordmark ("Golf Guns & Guitars")
├── Primary Navigation
│   ├── Golf
│   ├── Guns & Hunting
│   ├── Guitars
│   ├── Gear
│   └── Field Notes
└── Utility
    ├── Search  → links to /discover (see Part 2, Search & Discover)
    └── Subscribe (primary button)
```

There is one navigation, reused unchanged across every page. No page gets a bespoke header.

---

# Desktop Behavior (≥880px)

* All five primary links, Search, and Subscribe are visible at all times — no overflow menu.
* The link for the section a visitor is currently in gets `aria-current="page"` and a quiet brass underline (see the Golf link on the Category mockup). This is the only wayfinding cue; there is no breadcrumb trail elsewhere in the system.
* Hover state: link color shifts from `--ink-soft` to `--moss`. No underline animation, no background fill — a color shift is the entire hover language for text links site-wide, kept identical everywhere for predictability.
* **No dropdown submenus.** This is a deliberate omission, not an oversight: a mega-menu is exactly the "busy layout" / "dashboard-style interface" AGENTS.md asks us to avoid, and it doesn't survive the mobile transition cleanly. Each primary link goes straight to its Category page, and the Category page's own Editorial Collections section is where subtopics live. If a future need for sub-navigation emerges, revisit this decision explicitly rather than bolting on a hover menu.
* Subscribe is the only filled/button-styled element in the header. It is the one deliberate call-to-action in the global chrome; everything else is a plain text link so Subscribe doesn't have to compete with anything.

---

# Mobile Behavior (<880px)

* Primary navigation collapses; Wordmark and a menu toggle remain in the header bar (Search and Subscribe may also collapse into the menu, or Subscribe can remain visible as the one persistent action — recommend keeping Subscribe visible and folding Search + primary links into the toggle, since Subscribe is the header's single business-critical action).
* The toggle opens a full-height panel (not a short dropdown) listing, in order: Golf, Guns & Hunting, Guitars, Gear, Field Notes, then a divider, then Search and Subscribe.
* No slide/fade animation beyond a simple, fast (150–200ms) opacity or transform transition — respect `prefers-reduced-motion` by disabling it entirely for users who request that.
* Opening the panel traps focus within it (Tab/Shift+Tab cycle through its links only) and sets `aria-expanded="true"` on the toggle button, with `aria-controls` pointing at the panel's id.
* **Escape** closes the panel and returns focus to the toggle button. Clicking outside the panel also closes it.
* The panel is removed from the accessibility tree when closed (`hidden` attribute or `inert`, not just `display:none` via a class that assistive tech might still traverse incorrectly — use the native `hidden` attribute for a guarantee).

---

# Sticky Behavior

The header is **not** sticky on the Article Page. Reading is the core product; a header that follows the scroll is exactly the kind of persistent interface chrome the brief explicitly rules out ("readers should lose track of the interface"). An article's own length already tells a reader where they are — no floating wayfinding is needed.

The header **is** sticky on browsing-oriented pages — Homepage, Category, Discover, Author, About — because those pages exist to help someone move somewhere else, and a header that scrolls away forces a scroll back up to navigate. Recommended treatment: a simple `position: sticky; top: 0` with the same 1px `--rule` bottom border already in place — no shrinking, no background blur, no shadow-on-scroll effect. It should look identical whether sticky or not; the only thing that changes is that it stays put.

This is one rule, not a page-by-page judgment call: **sticky everywhere except while reading an article.**

---

# Search Interaction

Clicking "Search" in the header navigates to `/discover` (see the Discover mockup). It does **not** open a modal, overlay, or expanding inline field.

**Why:** AGENTS.md asks for progressive enhancement and minimal JavaScript, and explicitly rules out popups. A dedicated page:

* Works with zero JavaScript (a plain link to a plain page).
* Gives search a permanent, linkable, bookmarkable home rather than transient UI state.
* Lets "search" be a browsing destination in its own right (suggested searches, the subject index, editorial collections) rather than only a query box — which is the entire design premise of the Discover page.

The Discover page's own search field is a standard labeled `<form role="search">` with visible `<label>` text ("What are you looking for?") — never a placeholder-only input, per the accessible-forms requirement in `AGENTS.md`.

---

# Scrolling Behavior

* No parallax.
* No scroll-triggered reveal/fade-in animations on any section.
* No reading-progress bar (explicitly ruled out in the Article Page brief).
* The only scroll-linked behavior anywhere in the system is the header's sticky positioning described above — nothing else responds to scroll position.

---

# Focus States

* Every interactive element (links, the Subscribe button, the mobile toggle, form inputs, filter links on Discover) gets the same visible focus treatment already defined in the design tokens: `outline: 2px solid var(--moss); outline-offset: 3px`, applied via `:focus-visible` so it appears for keyboard users without adding a permanent ring around mouse clicks.
* Tab order follows visual order: skip link → wordmark → primary nav (desktop) or menu toggle (mobile) → Search → Subscribe → page content.
* Every page begins with a "Skip to main content" link (or "Skip to article" on the Article Page specifically, since that page's one piece of content is the article itself), visually hidden until focused. This is already implemented identically across the Homepage, Article, Category, Discover, About, Author, and 404 mockups.

---

# Accessibility Summary

* `<header>`, `<nav>`, `<main>`, `<footer>` landmarks on every page — one `<main>` per page, containing all primary content (including sections like Related Stories that sit visually "below" the main content block).
* `aria-current="page"` on the active primary nav link, and on the active Search/filter link where relevant (Discover page's Pursuit/Type filters).
* Mobile menu toggle: `aria-expanded`, `aria-controls`, focus trap, Escape-to-close, focus return.
* Color contrast: every text color in the system must clear WCAG AA (4.5:1 for text under 18px, 3:1 for larger/bold text) — see the contrast audit in `docs/article-page.md` for the specific token corrections (`--stone`, `--brass-text`) already carried into every new page built since.
* Reduced motion: every transition in the system (nav hover, mobile panel open/close) is disabled under `prefers-reduced-motion: reduce`.

---

# Why This Supports the Mission

Per the Decision Hierarchy in `AGENTS.md`: a reader should be able to predict, on any page, where the navigation is, what it does, and how to escape it — without re-learning anything between the homepage and an article. The single biggest lever for that is *doing less*: no dropdowns, no modal search, no scroll gimmicks, one sticky rule instead of a per-page exception list. Simplicity here is not a stylistic preference; it's what makes the navigation invisible, which is the explicit goal of the whole design system.
