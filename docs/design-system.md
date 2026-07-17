# Design System

# Golf Guns & Guitars

## Design Philosophy

The design should disappear behind the content.

Readers should notice the writing, photography, and craftsmanship—not the interface.

Every design decision should reinforce the feeling of reading a premium editorial publication.

---

# Core Principles

## Editorial First

The website exists to present stories.

Design should support reading rather than compete with it.

---

## Timeless

Avoid design trends that will feel dated in a few years.

Favor classic typography, generous spacing, and restrained color palettes.

---

## Calm

The interface should reduce cognitive load.

Whitespace is intentional.

Animations are subtle.

Navigation is predictable.

---

## Performance

Visual quality should never come at the expense of performance.

Optimize every image.

Minimize JavaScript.

Prefer native browser capabilities.

---

# Layout

## Maximum Content Width

Readable text should never stretch excessively across large displays.

Target comfortable reading widths rather than filling the screen.

---

## Whitespace

Whitespace is part of the design—not empty space.

Favor generous margins and padding.

Never crowd elements together.

---

## Grid

Use simple layouts.

Prefer:

* Single-column reading experiences
* Two-column layouts where appropriate
* Three-column layouts only for collections or galleries

Avoid overly complex grids.

---

# Typography

Typography is the primary design element.

## Characteristics

* Elegant
* Highly readable
* Editorial
* Spacious
* Understated

Typography should create hierarchy through:

* Size
* Weight
* Spacing

—not excessive color or decoration.

---

## Headings

Headings should feel confident without dominating the page.

Favor clear hierarchy.

Avoid decorative styling.

---

## Body Text

Body copy should be optimized for long-form reading.

Comfortable line length.

Generous line height.

Consistent spacing between paragraphs.

---

# Color

Color should support the content.

It should rarely become the focal point.

Primary inspiration:

* Forests
* Fairways
* Mountains
* Wood
* Steel
* Leather
* Stone

Accent colors should be used intentionally.

Most pages should rely primarily on neutral tones.

## Color Mode

Golf Guns & Guitars launches with a single, carefully designed light theme.

Dark mode is intentionally excluded from Version 1 to preserve editorial consistency, avoid introducing an unapproved secondary palette, and limit additional design, accessibility, and testing complexity.

Dark mode may be evaluated in a future design phase, but it must not be inferred automatically from the operating system or implemented without an approved design specification.

---

# Photography

Photography is a first-class design element.

Use:

* Large hero imagery
* Full-width editorial photography
* Detail photography
* Environmental photography

Avoid decorative imagery.

Every image should add context or emotion.

---

# Navigation

Navigation should feel effortless.

Users should always know:

* Where they are
* Where they can go
* How to return

Favor simplicity over feature-rich navigation.

---

# Components

## Buttons

Buttons communicate actions.

Primary actions should be obvious.

Secondary actions should remain visually restrained.

Avoid decorative buttons.

---

## Cards

Cards should group related information—not decorate the interface.

Use subtle elevation, borders, or background contrast only when they improve readability.

---

## Lists

Lists should prioritize scanning.

Spacing is more important than decorative separators.

---

## Forms

Forms should ask for the minimum information necessary.

Labels should always remain visible.

Error messages should clearly explain how to recover.

---

# Motion

Animation should communicate—not entertain.

Use motion only to:

* Clarify interactions
* Reinforce hierarchy
* Improve usability

Avoid:

* Large entrance animations
* Auto-playing effects
* Motion that distracts from reading

---

# Responsive Design

Design mobile-first.

The experience should feel equally intentional on:

* Phone
* Tablet
* Laptop
* Desktop
* Large displays

Layouts should adapt gracefully without creating separate visual identities.

---

# Accessibility

Accessibility is fundamental.

Every feature should support:

* Keyboard navigation
* Screen readers
* Sufficient color contrast
* Clear focus indicators
* Semantic HTML

Accessibility improvements are product improvements.

---

# Performance Standards

Target:

* Lighthouse 95+
* Excellent Core Web Vitals
* Minimal JavaScript
* Optimized images
* Fast initial render

Performance is part of the user experience.

---

# Visual Consistency

Reuse patterns whenever possible.

If two components solve the same problem, they should look and behave similarly.

Avoid introducing one-off visual styles.

Consistency builds familiarity.

---
## Section Rhythm

Major page sections use the following responsive vertical spacing:

- Mobile: 48px
- Tablet: 64px
- Desktop: 80px

Components may use smaller internal spacing values, but top-level page sections should follow this shared rhythm unless a documented page specification explicitly requires otherwise.
---

# Design Review Checklist

Before approving any new interface, ask:

* Does this improve the reading experience?
* Is the layout simpler than before?
* Is every element necessary?
* Does the photography have room to breathe?
* Would removing an element make the page better?
* Does this align with our editorial aesthetic?
* Does it perform well on mobile?
* Is it accessible?
* Will this still look good in five years?

If the answer to any question is "no," revisit the design.

---

# Page-Specific Specifications

This document covers the global system. Individual page templates have their own specs where the detail warrants it:

* [Article Page](./article-page.md) — the long-form reading template: typography hierarchy, spacing system, pull quotes, callouts, Bottom Line panel, comparison tables.
* [Navigation](./navigation.md) — the complete interaction model: desktop/mobile behavior, sticky rules, search, focus, and accessibility.
* [Component Inventory](./components.md) — every reusable component across the site, with props, variants, and Astro filenames.
* [Implementation Plan](./implementation-plan.md) — the PR-sized build order for turning this design system into the actual site.

---

# Design North Star

The best interface is the one readers barely notice.

When someone leaves Golf Guns & Guitars, we want them to remember:

* The story.
* The photography.
* The ideas.

Not the interface itself.

