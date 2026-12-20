---
name: animations
description: Use when adding or changing scroll animations or hover effects (WOW.js and animate.css).
---
# Animations

- WOW.js 1.1.3 is initialized in `js/theme.js` (`new WOW().init();`); classes come from `css/animate.min.css` (3.5.2).
- To animate on scroll, add `wow` plus an animate.css class: `class="col-md-6 wow slideInLeft"`. Without `wow` the class does nothing (see the `wpw` typo at `index.html` L132, T-005).
- Classes in use: `slideInLeft`, `slideInRight`, `slideInDown`, `slideInUp`, `bounceInDown`.
- Don't nest a `.wow` element inside another `.wow` element (existing case at L69/L75; T-005).
- Hover zoom pattern: `.teamMember img:hover { transform: scale(1.3); }` with 0.3s transition; wrap the image in `.overflowHidden` (note: that class only applies ≤990px today; T-005).
- Don't add new animation libraries. Consider `prefers-reduced-motion` (T-003).
