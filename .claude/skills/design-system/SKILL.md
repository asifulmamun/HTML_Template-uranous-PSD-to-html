---
name: design-system
description: Use when building or changing any visible UI, so it uses only the existing colors, sizes, and components.
---
# Design system

Source of truth: `docs/design-system.md`.

## Steps
1. Colors: accent yellow `#FFD800`, light yellow `#ffe347`, dark `#0A0E15` (page) and `#191b29` (buttons/footer), white text on dark/image backgrounds, `#c2c3c5` muted headings.
2. Buttons: bold, `padding: 15px 30px`, `border-radius: 3px`; dark (`#statistic2 button`) or yellow (`#appWork .teamMember button`) variant.
3. Section padding `60px 0` (or `50px 0`).
4. Center blocks with `.myCenter`; cards follow the `.teamMember` pattern.
5. Add motion only with the animations skill.

## Don't
- Don't introduce new colors, fonts, or radii without the user's approval.
- Don't use Bootstrap `btn-*` classes for theme buttons; existing buttons are plain `<button>` styled by section.
