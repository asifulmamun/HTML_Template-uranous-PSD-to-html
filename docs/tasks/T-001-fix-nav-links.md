# T-001 Fix navigation links
**Goal:** Every nav link scrolls to a real section.
**Context:** All five links in `header nav` (`index.html` L26-L30) use `href="#home"`; no `#home` exists. Real ids: `aboutUs`, `team`, `statistic`, `statistic2`, `appWork`. There is no portfolio or contact section.
**Steps:** Agree link-to-section mapping with the user; set hrefs; add ids for missing targets (e.g. header, footer) or drop links. Optional smooth scroll.
**Acceptance criteria:** Each nav link lands on its section; no dead `#` anchors in the nav.
**Related files:** `index.html`
