# Architecture

## Files
| Path | Role |
|---|---|
| `index.html` | The only page. |
| `css/style.css` | Theme CSS. |
| `css/animate.min.css` | animate.css 3.5.2 (used through WOW.js). |
| `css/bootstrap.min.css`, `js/bootstrap.min.js` | Bootstrap 3.3.7 (grid and helpers used; no JS components used). |
| `js/jquery.min.js` | jQuery 3.2.1 (needed only by Bootstrap JS). |
| `js/wow.js` | WOW.js 1.1.3. |
| `js/theme.js` | `new WOW().init();` |
| `images/` | All images used by the page. |

## Load order (`index.html`)
1. `<head>` CSS (L9-L13): bootstrap → animate.min → style (theme last).
2. End of `<body>` (L255-L261): jquery → bootstrap → wow → theme.

## Sections
| Order | Element / id | Lines | Purpose | Background |
|---|---|---|---|---|
| 1 | `<header>` | L17-L47 | Logo `images/logo.png`, nav (5 links to `#home`), headline, register strip | `images/header_bg.png`, fixed, yellow top border |
| 2 | `#aboutUs` | L51-L84 | 4 feature icons (`print_ic`, `pn_ic`, `pc_ic`, `pen_ic`) around a centered `phone.png` | body `#0A0E15` |
| 3 | `#team` | L88-L127 | "Meet our team", 4 members (`t1-4.png`) | `#ffd800` |
| 4 | `#statistic` | L131-L141 | Text + absolutely positioned `full_pc.png` | `#ffe347` |
| 5 | `#statistic2` | L145-L156 | Text + "DOWNLOAD NOW" button | `#fff` |
| 6 | `#appWork` | L160-L194 | "How our app works", 4 steps (`w1-4.png`), button | `images/header_bg.png`, fixed |
| 7 | `<footer>` | L196-L252 | 4 link columns + paragraph | `#191b29` |

## Scripts behavior
- `js/theme.js` starts WOW.js; elements with class `wow` get their animate.css class when scrolled into view.
- No other custom JS. No smooth scroll, no scrollspy, no mobile menu toggle.

## Data flow
None. No API calls; the register inputs and buttons do nothing.

## Environments
- Local: open `index.html`, or the user runs a static server.
- Production: unknown; any static host. No env variables.
