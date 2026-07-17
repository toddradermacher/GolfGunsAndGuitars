# Golf Guns & Guitars

> **Three pursuits. A lifetime of practice.**

Golf Guns & Guitars is a premium digital publication dedicated to three lifelong passions: golf, hunting & shooting, and guitars. The goal is to create thoughtful, experience-driven content that helps readers make better decisions, improve their skills, and enjoy these pursuits more deeply.

This is **not** intended to be another affiliate blog or generic news site. Every article should be grounded in firsthand experience, careful research, and a commitment to quality.

---

# Vision

Create one of the most respected independent publications covering golf, hunting, shooting, and guitars.

The site should feel more like a premium editorial magazine than a traditional blog.

Our inspiration comes from publications that combine exceptional storytelling, photography, and design with genuine expertise.

---

# Guiding Principles

## Experience First

Whenever possible, articles should be based on firsthand experience rather than aggregated information.

## Quality Over Quantity

Publish fewer articles of higher quality.

Every article should be something we're proud to reference years later.

## Fast By Default

The website should be exceptionally fast.

Performance is a feature.

## Timeless Design

The design should be clean, elegant, and understated.

Content—not visual effects—should remain the focus.

## Progressive Enhancement

Pages should work perfectly without JavaScript whenever practical.

Client-side JavaScript should only be introduced when it meaningfully improves the user experience.

---

# Technology Stack

| Layer          | Technology     |
| -------------- | -------------- |
| Framework      | Astro          |
| Language       | TypeScript     |
| Styling        | Tailwind CSS   |
| Content        | Markdown / MDX |
| Hosting        | Vercel         |
| Source Control | GitHub         |

---

# Project Goals

The initial version of the website will include:

* Home page
* Golf section
* Guns & Hunting section
* Guitars section
* Gear section
* About page
* Article system
* Search
* Responsive design

Future capabilities may include:

* Gear database
* Interactive ballistics calculators
* Golf course database
* Equipment comparison tools
* Reader newsletter
* Product recommendations
* Digital field guides

---

# Development Philosophy

This repository should be maintained like a professional software project.

## Small Changes

Each branch should focus on a single behavior or improvement.

## Reusable Components

Avoid one-off implementations whenever possible.

If something is used more than once, consider making it a reusable component.

## Static First

Favor static rendering whenever possible.

Only introduce server-side rendering or client-side JavaScript when there is a clear benefit.

## Accessibility

Accessibility is a core requirement, not an afterthought.

Semantic HTML should be preferred over unnecessary abstractions.

---

# Branching Strategy

The `main` branch should always remain deployable.

Example workflow:

```
main
 ├── feature/install-tailwind
 ├── feature/design-system
 ├── feature/navigation
 ├── feature/article-layout
 └── feature/homepage-hero
```

Every branch should represent a focused improvement.

---

# Local Development

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

---

# Repository Structure

```
src/
    components/
    content/
    layouts/
    pages/
    styles/

public/

docs/
```

Additional directories will be introduced as the project grows.

---

# Documentation

Project documentation is maintained in the `/docs` directory.

Key documents include:

* Vision
* Brand Guidelines
* Design System
* Content Strategy
* Architecture
* Roadmap
* Article Page
* Navigation
* Component Inventory
* Implementation Plan

---

# Long-Term Objective

Build a publication that readers trust because of its authenticity, craftsmanship, and practical value.

Every design decision, technical decision, and editorial decision should support that objective.

