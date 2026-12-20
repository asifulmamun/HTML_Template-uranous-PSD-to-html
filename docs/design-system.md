# Design system (extracted)

A copy of what exists in `css/style.css` and `index.html`. Bootstrap 3.3.7 defaults apply elsewhere. No PSD preview is in the repo.

## Colors
| Token (informal) | Value | Used in |
|---|---|---|
| Page background (dark navy) | `#0A0E15` | `body` |
| Accent yellow | `#FFD800` / `#ffd800` | header top border, nav hover bg, submit button, `#team` bg, button hover |
| Light yellow | `#ffe347` | `#statistic` bg |
| Dark button / footer | `#191b29` | `#statistic2 button`, `footer` |
| Muted heading | `#c2c3c5` | `#appWork h1` |
| White | `#fff` | header/about/footer text, `#statistic2` bg, hover states |
| Black | `#000` | text on yellow buttons |

No CSS variables; colors are hard-coded (mixed case `#FFD800`/`#ffd800`).

## Typography
- Font family: Bootstrap 3 default (`"Helvetica Neue", Helvetica, Arial, sans-serif`). No custom fonts.
- Nav links: 12px, uppercase.
- Header `h1`: white; 20px at ≤768px.
- Buttons: bold.
- `#statistic2 p`: line-height 25px.

## Spacing
- Sections: `padding: 60px 0` (`#team`, `#statistic2`, `#appWork`), `50px 0` (`#statistic`), `30px 0` (`footer`).
- Header: `padding: 50px 0 150px`, `min-height: 100vh`; headline `padding-top: 120px`; register strip `padding-top: 40px`.
- About: `.aboutContent` `padding-top: 175px`, `.abtCol-2` `padding-top: 185px`, `#aboutUs` `min-height: 700px`.
- Buttons: `padding: 15px 30px`.

## Radius and shadows
- `3px`: nav links, buttons.
- `5px`: header inputs and submit.
- No shadows.

## Breakpoints
- Bootstrap 3: 768 / 992 / 1200. Grid uses `col-md-*` and `col-sm-*`.
- Custom, nested in `css/style.css`: `max-width: 990px` → `768px` → `480px`.

## Components
| Component | Markup | Notes |
|---|---|---|
| Nav link | `header nav ul li a` | Uppercase 12px white; hover yellow bg + 3px white bottom border. |
| Register strip | `.col-md-6.col-md-offset-3.input > input[type=text|password|submit]` | Transparent inputs 30% wide; yellow submit 25%; inverts on hover. Not a form. |
| Feature item | `.col-md-4.col-sm-6 > img.floatLeft + h3 + p` | Icon floated left, white `h3`. Stacks centered ≤768px. |
| Team / step card | `.teamMember > .col-md-3.col-sm-6 > (.overflowHidden >) img.img-responsive.myCenter + h1.text-center + p.text-center` | Image scales 1.3 on hover. |
| Dark button | `#statistic2 button` | `#191b29` bg, white text; hover yellow/black. |
| Yellow button | `#appWork .teamMember button` | `#ffd800` bg, black text; hover white/yellow. |
| Helpers | `.myCenter`, `.floatLeft`, `.floatRight`, `.overflowHidden` (≤990px only) | |

## Motion
- WOW.js + animate.css on scroll: `slideInLeft`, `slideInRight`, `slideInDown`, `slideInUp`, `bounceInDown`.
- Hover: `transform: scale(1.3)` on `.teamMember img`; 0.3s transitions on links/buttons.

## Icons
PNG images in `images/` (`print_ic`, `pn_ic`, `pc_ic`, `pen_ic`, `w1-4`). No icon font.

## Dark mode
None (the page is dark by default in the header/about area).
