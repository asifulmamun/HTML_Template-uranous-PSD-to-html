---
name: page-sections
description: Use when adding, removing, renaming, or reordering a section on index.html, or changing its nav link.
---
# Page sections

Current sections, ids and line ranges are listed in `docs/architecture.md`.

## Steps
1. Add `<section id="newId">` with `<!-- new section -->` / `<!-- end new section -->` comments, in page order.
2. Add a nav `<li><a href="#newId">Label</a></li>` inside `header nav ul` (`index.html` L25-L31).
3. Add a `/* new */` block in `css/style.css` in page order, with `padding: 60px 0`.
4. Add mobile overrides in the nested `max-width: 990px` / `768px` blocks.
5. Check every nav `href` matches an existing id (today all point to missing `#home`; T-001).
