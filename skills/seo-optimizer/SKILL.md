---
name: seo-optimizer
description: Ensures frontend components meet SEO and accessibility standards (meta tags, semantic HTML).
---

# Skill: SEO & Accessibility Optimizer

## Context
Triggered when editing `page.tsx`, `layout.tsx`, or `html` files.

## Checklist
1. **Meta Tags**:
   - `title`: Present and < 60 chars?
   - `description`: Present and < 160 chars?
   - `og:image`: Is a social preview defined?
2. **Semantic HTML**:
   - `<h1>`: Only ONE per page?
   - `<img>`: Does it have an `alt` attribute?
   - Links: Do they have descriptive text (not "click here")?
   - Buttons: Do they have `aria-label` if icon-only?

## Action
If any check fails, propose the fix immediately in the code snippet.
