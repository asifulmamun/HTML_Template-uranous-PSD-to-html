# T-005 Clean markup and CSS
**Goal:** Valid, predictable markup and CSS.
**Context:** `class="wpw slideInRight"` typo (L132); nested WOW animations (L69, L75); non-column wrappers between `.row` and `.col-*` (`.aboutContent`, `.phone`, `.abtCol-2`, `.teamMember`). CSS: `.overflowHidden` only inside the ≤990px query (L246) so team image zoom spills on desktop; `overflow:hidden` on `img:hover` (L159) does nothing; unterminated comment at file end (L346); `body{min-height:200vh}` (L4); `button,a:hover,...` selector (L20) likely meant `button:hover`; mixed-case colors.
**Steps:** Fix each item one at a time, checking the page visually after each.
**Acceptance criteria:** Same look; WOW on `full_pc.png` works; no hover overflow on desktop; CSS validates.
**Related files:** `index.html`, `css/style.css`
