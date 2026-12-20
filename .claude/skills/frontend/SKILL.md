---
name: frontend
description: Use when editing index.html markup, css/style.css or js/theme.js, to follow existing conventions.
---
# Frontend conventions

## Markup (`index.html`)
- Bootstrap 3 grid: `.container > .row > .col-md-* .col-sm-*`. Avoid extra wrappers between `.row` and columns (existing `.aboutContent`, `.teamMember` do this; T-005).
- Each block is `<section id="camelCaseId">` with `<!-- name section -->` / `<!-- end name section -->` comments around it.
- Images in `images/`; centered images use `img-responsive myCenter`; icons use `floatLeft`.
- Class names are camelCase (`myCenter`, `floatLeft`, `overflowHidden`, `headerContent`).

## CSS (`css/style.css`)
- Global helpers at the top (`.myCenter`, `.floatLeft`, `.floatRight`), then one `/* section */` block per section in page order.
- Responsive overrides go in the nested `@media` blocks at the end: `max-width: 990px`, inside it `768px`, inside that `480px`.
- Transitions are 0.3s, written with vendor prefixes as in the existing rules.

## JS
- `js/theme.js` only initializes WOW. Add new custom JS there, after the vendor scripts.

## Don't
- Don't edit vendored files.
- Don't use Bootstrap 4/5 classes (`d-flex`, `col-*` without size); this is Bootstrap 3.
