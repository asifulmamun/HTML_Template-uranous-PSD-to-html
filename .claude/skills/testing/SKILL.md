---
name: testing
description: Use when checking a change, to know what checks exist and which to suggest.
---
# Testing

- No tests, linters, or CI exist in this repo.
- Ad-hoc check used during setup: parse `index.html` with Python's `html.parser` and confirm every non-void tag (void: meta, link, img, br, input, hr) is closed in order. Run Python with `-I`.
- Planned (T-007): HTML validation and link checking. Suggested commands for the user to run (not installed):
  - `npx html-validate index.html`
  - `npx stylelint "css/style.css"` (needs a config)
- Manual check after a change: open the browser console (no errors), click every nav link, scroll to check WOW animations, hover team images, resize below 990px, 768px and 480px.
- Report honestly what was and wasn't checked.
