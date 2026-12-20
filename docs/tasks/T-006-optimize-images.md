# T-006 Optimize images
**Goal:** Faster load.
**Context:** `images/header_bg.png` is ~2.8 MB, used as fixed background in `header` and `#appWork` (`css/style.css` L29, L198). `full_pc.png` ~175 KB.
**Steps:** Convert `header_bg.png` to compressed JPEG/WebP, resize to max needed width; consider dropping `background-attachment: fixed` on mobile.
**Acceptance criteria:** Total image weight well under 1 MB; no visible quality loss.
**Related files:** `images/`, `css/style.css`
