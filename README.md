# Uranous - PSD to HTML

A one-page app landing page template called "Uranous".
It was made from a PSD design using HTML, CSS and Bootstrap 3.

## Background

- This was made in 2017 in the LEDP program.
- **This is only a practice file for front-end. It is not a professional project.**

## Page sections

- Header with logo, menu, headline and a register strip
- About Us with 4 feature icons around a phone image
- Meet Our Team with 4 members
- Two statistic blocks, with a "Download Now" button
- How Our App Works in 4 steps
- Footer with 4 link columns

Elements slide and bounce in as you scroll (WOW.js and animate.css).

## Tech stack

All libraries are saved in the repo. There is no build step and no package manager.

- HTML5 and CSS3
- Bootstrap 3.3.7
- jQuery 3.2.1
- animate.css 3.5.2
- WOW.js 1.1.3
- Custom code: `css/style.css` and `js/theme.js`

## Project structure

```
.
├── index.html    # the only page
├── css/          # bootstrap, animate, style
├── js/           # jquery, bootstrap, wow, theme.js
├── images/       # page images
└── docs/         # project docs and tasks
```

## Getting started

You do not need to install or build anything.

1. Download or clone this repo.
2. Open `index.html` in your browser.

Or run a small local server in the project folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.

## Known issues

- All menu links point to `#home`, which does not exist.
- The register strip is not a real form, and the buttons and footer links do nothing.
- `images/header_bg.png` is about 2.8 MB, so the page loads slowly.
- A class typo (`wpw` instead of `wow`) stops one animation from running.

See the full list in [docs/tasks/index.md](docs/tasks/index.md).

## AI / Agent docs

- [AGENTS.md](AGENTS.md) - rules and quick guide for AI assistants
- [docs/index.md](docs/index.md) - project documentation

## License

This repo has no LICENSE file, so no license is given for the custom code.
The included libraries keep their own licenses, as written in their file headers.
