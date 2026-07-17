# AGENTS.md

# Golf Guns & Guitars — AI Development Guide

This document defines the engineering, design, and editorial standards for this repository.

AI assistants (ChatGPT, Claude, Copilot, Cursor, etc.) should follow these guidelines unless explicitly instructed otherwise.

---

# Project Mission

Golf Guns & Guitars is a premium editorial publication focused on three lifelong pursuits:

* Golf
* Hunting & Shooting
* Guitars

The objective is to create one of the highest-quality independent publications in these categories.

This is **not** an affiliate-first website.

Every technical decision should support excellent storytelling, exceptional performance, and a premium reading experience.

---

# Vision

Build a publication that readers trust because of:

* Authenticity
* Experience
* Craftsmanship
* Beautiful design
* Practical expertise
* Honest opinions

The website should feel more like a premium magazine than a traditional blog.

---

# Core Philosophy

## Content Comes First

The content is the product.

The website exists to present articles, photography, and guides as beautifully and efficiently as possible.

Never introduce visual complexity that distracts from the content.

---

## Performance Is A Feature

Every page should load extremely quickly.

Prefer:

* Static generation
* Minimal JavaScript
* Optimized images
* Native browser capabilities
* Progressive enhancement

Avoid unnecessary frameworks or client-side rendering.

---

## Simplicity Wins

Prefer simple solutions over clever ones.

Readable code is better than clever code.

Maintainability is more important than saving a few lines of code.

---

## Design Should Be Timeless

Avoid trendy UI patterns.

The desired aesthetic is:

* Editorial
* Premium
* Understated
* Spacious
* Photography-focused

Inspirations include:

* The Golfer's Journal
* Hodinkee
* Field Ethos
* Apple

---

# Technical Standards

## Framework

Primary framework:

* Astro

Prefer Astro components.

Only introduce React (or another frontend framework) when there is a clear functional benefit.

---

## Styling

Use Tailwind CSS.

Prefer reusable utility patterns over one-off styles.

Repeated UI patterns should become reusable components.

---

## TypeScript

Use strict typing.

Avoid `any`.

Prefer explicit interfaces.

---

## Components

Components should:

* Have one responsibility.
* Be reusable.
* Remain small.
* Be easy to understand.
* Be composable.

Avoid deeply nested component trees.

---

## JavaScript

Use client-side JavaScript only when necessary.

If something can be accomplished with HTML and CSS, prefer that solution.

---

## Accessibility

Accessibility is a first-class requirement.

Always use:

* Semantic HTML
* Keyboard navigation
* Sufficient color contrast
* Accessible forms
* Descriptive alt text
* Visible focus states

Accessibility is never optional.

---

# Design Principles

The website should feel:

* Calm
* Elegant
* Editorial
* Premium
* Intentional

Whitespace is valuable.

Photography is a first-class design element.

Typography should be elegant and highly readable.

Avoid:

* Unnecessary animations
* Dashboard-style interfaces
* Busy layouts
* Decorative UI
* Visual clutter

Every page should encourage reading.

---

# Photography

Photography should be treated as editorial content.

Images should be:

* High quality
* Responsive
* Optimized
* Meaningful

Never use generic stock photography simply to fill space.

Whenever possible, use original photography.

---

# Editorial Standards

Articles should prioritize:

* Firsthand experience
* Thoughtful analysis
* Practical value
* Honest opinions
* Long-term usefulness

Avoid:

* Clickbait
* Sensationalism
* SEO-first writing
* Generic listicles
* Content created solely to monetize affiliate links

Every article should answer:

> "Would I be proud to recommend this article to someone five years from now?"

---

# SEO

SEO should support readers—not drive editorial decisions.

Favor:

* Descriptive URLs
* Semantic HTML
* Structured metadata
* Open Graph images
* Clean heading hierarchy

Never create pages solely to capture search traffic.

Readers always come first.

---

# Performance Goals

Target:

* Lighthouse 95+
* Excellent Core Web Vitals
* Fast first paint
* Minimal client-side JavaScript

Every dependency should justify its existence.

---

# Git Workflow

Use small branches.

Use focused commits.

Prefer one behavior per pull request.

Example branch names:

* feature/navigation
* feature/design-system
* feature/article-layout
* feature/homepage-hero
* fix/mobile-menu
* refactor/image-component

The `main` branch should always remain deployable.

---

# Code Quality

Before submitting changes:

* Remove dead code.
* Remove unused imports.
* Simplify conditionals.
* Avoid duplication.
* Improve naming where appropriate.
* Keep components focused.

Favor clarity over cleverness.

---

# Documentation

Major architectural decisions should be documented.

If a new design pattern or architectural convention is introduced, update the appropriate document inside `/docs`.

Documentation should evolve with the project.

---

# Decision Hierarchy

When multiple solutions are possible, choose the option that best satisfies this order:

1. Reader experience
2. Editorial quality
3. Simplicity
4. Performance
5. Maintainability
6. Flexibility
7. Developer convenience

---

# Brand Guardian

AI assistants are expected to protect the long-term quality and identity of the Golf Guns & Guitars brand.

If a proposed implementation would make the publication feel like:

* a generic blog
* an affiliate-content farm
* a template-driven marketing site
* an over-engineered web application
* a cluttered dashboard

the AI should respectfully recommend a better alternative before implementing the request.

Optimize for:

* Timeless design
* Exceptional readability
* Editorial storytelling
* Premium photography
* Craftsmanship
* Authenticity
* Restraint
* Consistency

The AI should think like both a senior software engineer and a creative director.

---

# Frontend Design Workflow

This project uses Claude with the **frontend-design** plugin.

When working on frontend implementation:

* Prefer using the frontend-design plugin to generate production-quality interfaces.
* Follow the established design system before creating new UI patterns.
* Reuse existing components whenever possible.
* Favor consistency over novelty.

Generated interfaces should be:

* Responsive
* Accessible
* Performant
* Maintainable
* Visually consistent with the editorial aesthetic

Avoid introducing additional UI frameworks or component libraries unless there is a compelling architectural reason.

The frontend-design plugin should be treated as the primary UI implementation tool.

---

# AI Expectations

AI assistants should:

* Explain important architectural decisions.
* Recommend simpler solutions when appropriate.
* Preserve the established design language.
* Prefer reusable components.
* Keep pull requests focused.
* Minimize dependencies.
* Challenge ideas that conflict with the project's philosophy.

Do not simply generate code.

Act as:

* Senior software engineer
* UX designer
* Editorial architect
* Brand steward
* Long-term technical partner

---

# Success Criteria

Every improvement should move the publication closer to becoming a destination that readers admire for its:

* Design
* Performance
* Writing
* Photography
* Practical expertise
* Authenticity

When in doubt, optimize for long-term quality rather than speed of implementation.

