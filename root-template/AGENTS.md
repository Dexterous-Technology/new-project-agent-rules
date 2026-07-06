# Root Project Directory — Agent Rules

This directory is the local root for one project. Each subdirectory is a separate git repo (e.g. `frontend/`, `backend/`, `superadmin-frontend/`). Agents are spun up from here so they can work across all repos of the project.

## Rules

- Each repo has its own `AGENTS.md` and `CLAUDE.md`. Before touching a repo, read that repo's `AGENTS.md` and follow it — the rules there are mandatory.
- Each repo has its own `.ai/` memory (`.ai/sessions/` and `.ai/decisions/`). Follow each repo's `repo-memory` skill (`.claude/skills/repo-memory/SKILL.md`).
- Session and decision files are written inside the repo the work belongs to. Work spanning repos gets a session file in each affected repo.
- Never write memory files, code, or config at this root level. This directory holds repos, nothing else.
- Git operations (branch, commit) happen per repo, inside that repo.

## Repos in this project

<!-- List the repos and what each one is, e.g.:
- `frontend/` — customer-facing web app
- `backend/` — API server
- `superadmin-frontend/` — internal admin panel
-->
