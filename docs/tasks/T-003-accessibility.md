# T-003 Accessibility fixes
**Goal:** Basic WCAG compliance.
**Context:** Alts like "t1", "full_pc", "logo"; `pc_ic.png` alt "print icon" and `pen_ic.png` alt "phone icon" (L71, L76); `#appWork` `w1-4.png` use alts "t1-t4" (L169-L184); no `lang` on `<html>`; multiple `<h1>` per section; inputs without labels; heavy slide animations with no reduced-motion option.
**Steps:** Fix alt texts (empty alt for decorative icons), add `lang`, fix heading levels, add labels, add `@media (prefers-reduced-motion: reduce)` to disable WOW animations, check contrast.
**Acceptance criteria:** Accessibility checker (e.g. axe/Lighthouse) shows no critical issues.
**Related files:** `index.html`, `css/style.css`
