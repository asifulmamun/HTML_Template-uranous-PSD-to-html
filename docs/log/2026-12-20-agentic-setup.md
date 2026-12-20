# 2026-12-20 Agentic setup

## What was done
Analyzed the static site and added AI agent docs, skills, and task/log tracking. No application files changed.

## Files changed
- Added: `AGENTS.md`, `CLAUDE.md`, `.gitignore`, `docs/` (index, project-analysis, architecture, design-system, tasks, log), `.claude/skills/` (project-safety, frontend, design-system, page-sections, animations, run-local, testing, task-log-manage, commit)
- Updated: `README.md` (AI / Agent docs section)

## Result
Tasks T-001 to T-008 created from findings. Skipped `backend-api` doc/skill (no backend) and `.mcp.json` (no tool installed).

## Checks run
- Tag-balance check (Python html.parser, void tags meta, link, img, br, input, hr) on `index.html`: all tags balanced, 0 mismatches, 0 unclosed. No other tools available.

## Open issues
- Is this practice project still maintained, or archive-only? Decides whether T-004 (Bootstrap 3 → 5 or removing Bootstrap JS/jQuery) is worth it.
- Nav link mapping (T-001), sign-up backend and download URLs (T-002).
