---
name: project-safety
description: Use at the start of any change in this repo, to check the hard rules before editing files.
---
# Project safety

## Hard rules
- No `git commit` / `git push`; print a message (see `commit` skill).
- No servers or background processes; the user runs them.
- No package installs; give the command.
- No UI/style/markup changes unless asked; log bugs as tasks.
- Never edit vendored files: `css/bootstrap.min.css`, `css/animate.min.css`, `js/jquery.min.js`, `js/bootstrap.min.js`, `js/wow.js`.

## Pre-change checklist
1. Read `AGENTS.md` and the relevant doc in `docs/`.
2. Check `docs/tasks/index.md` for a matching task.
3. Keep CSS and JS load order in `index.html` (see AGENTS.md rule 7).
4. Every nav `href="#id"` must match a real section id (currently none do; T-001).
5. Confirm image paths exist in `images/`.
6. After the change, update the task status and add a log entry.
