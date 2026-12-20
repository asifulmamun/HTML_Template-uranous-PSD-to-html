# Project analysis

_Generated 2026-12-20 by an AI setup session. Grounded in the files listed; verify before relying on it._

## Stack summary
- Static single-page practice template ("uranous"), converted from a PSD in 2017 (per `README.md`: "Ledp Practice file - Not professional just for practice front-end").
- No build step, package manager, backend, tests, or CI. No PSD/preview image in the repo.
- Entry point: `index.html` (263 lines, `<title>Title_Name</title>`).
- Vendored libraries (versions from file headers):
  - Bootstrap **3.3.7** — `css/bootstrap.min.css`, `js/bootstrap.min.js`
  - jQuery **3.2.1** — `js/jquery.min.js`
  - animate.css **3.5.2** — `css/animate.min.css`
  - WOW.js **1.1.3** — `js/wow.js`
- Custom code: `css/style.css` (theme, 346 lines), `js/theme.js` (only `new WOW().init();`).

## Architecture overview
A `<header>` with logo, a plain `<nav><ul>` (no Bootstrap navbar, no collapse) and a register strip, then sections `#aboutUs`, `#team`, `#statistic`, `#statistic2`, `#appWork` and a `<footer>`. WOW.js triggers animate.css slide/bounce classes on scroll. Bootstrap JS is loaded but no Bootstrap JS component is used. See `docs/architecture.md`.

## Strengths
- Simple, opens directly in a browser.
- Theme CSS grouped by section with comments; consistent yellow accent `#FFD800`.
- Responsive overrides at ≤990px, ≤768px and ≤480px.

## Problems
| Problem | File | Task |
|---|---|---|
| All five nav links point to `#home`, which does not exist; real ids are `aboutUs`, `team`, `statistic`, `statistic2`, `appWork` | `index.html` L26-L30 | T-001 |
| Register strip is not a form: no `<form>`, no action, email is `type="text"`, no labels; password field collects input that goes nowhere | `index.html` L40-L44 | T-002 |
| "DOWNLOAD NOW" buttons and all footer links (`href="#"`) have no target | `index.html` L152, L189, L199-L246 | T-002 |
| Class typo `wpw` instead of `wow` on `full_pc.png`, so its `slideInRight` never runs | `index.html` L132 | T-005 |
| Nested WOW animations: `.abtCol-2.wow.slideInLeft` wraps a `.wow.slideInRight` column | `index.html` L69-L75 | T-005 |
| Layout markup: `.aboutContent`, `.phone`, `.abtCol-2`, `.teamMember` sit between `.row` and `.col-*`; several `<h1>` per section; no `lang` on `<html>` | `index.html` | T-005 |
| CSS: `.overflowHidden` defined only inside the ≤990px media query, so `scale(1.3)` hover on team images spills on desktop; `overflow:hidden` on `img:hover` has no effect; unterminated comment at end of file; `body{min-height:200vh}`; selector `button,a:hover,...` applies transition to every button | `css/style.css` L2-L26, L148-L160, L246, L346 | T-005 |
| `images/header_bg.png` is ~2.8 MB and used twice as a `background-attachment: fixed` background | `images/`, `css/style.css` L29, L198 | T-006 |
| Accessibility: alt text like "t1", "full_pc", wrong alts on `pc_ic.png`/`pen_ic.png` and on `#appWork` images (`w1-4` use "t1-t4"); white text on `#0A0E15`/yellow mix; no reduced-motion option | `index.html`, `css/style.css` | T-003 |
| Placeholder lorem ipsum; title "Title_Name"; typos "wold", "awsome", "Haw", "PASSSWORD", "desgners", "Cnsectetur" | `index.html` | T-008 |

## Tech debt
- Bootstrap 3 is end-of-life; its JS (and therefore jQuery) is loaded but unused.
- Vendor-prefixed transitions/transforms repeated by hand (`-ms-transition`, `-o-transform`).
- Nested `@media` blocks inside `@media` (valid but hard to read).

## Missing tests
- No HTML/CSS validation, link check, JS error check, or accessibility check. See T-007.

## Security risks
| Risk | Severity | File | Task |
|---|---|---|---|
| jQuery 3.2.1: CVE-2019-11358 (prototype pollution in `extend`), CVE-2020-11022/11023 (XSS in `htmlPrefilter`) | Medium (low exposure: no user input reaches jQuery) | `js/jquery.min.js` | T-004 |
| Bootstrap 3.3.7: CVE-2018-14040/14041/14042, CVE-2019-8331 (XSS via data attributes); Bootstrap 3 is EOL | Medium (low exposure: no Bootstrap JS components or user-controlled attributes) | `js/bootstrap.min.js` | T-004 |
| Password input on a page with no form/HTTPS handling; if wired later it must post over HTTPS to a real backend | Low (currently inert) | `index.html` L42 | T-002 |
| No Content-Security-Policy (depends on hosting) | Low | hosting | T-004 |
| Secrets in repo | None found | — | — |
| Backend auth/validation, CORS, SQL injection, mass assignment, debug mode | Not applicable (no backend) | — | — |
