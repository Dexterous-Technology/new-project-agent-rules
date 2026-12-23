# Audit

Read only. Change nothing, not even formatting.

## Check

**Rules and memory**
- `AGENTS.md` has the shared block, and its version matches `templates/AGENTS.template.md`.
- `CLAUDE.md` imports `AGENTS.md` and does not contradict it.
- Paths and commands named in the docs exist. Compare a few claims in `docs/ai/README.md` with the code.
- Recent code changes in `git log` have matching session files, and big changes have a decision.

**Code**, using `mern-standards.md` and the repo's own "Project rules" (project rules win):
- Look at the largest source files and the most recently changed ones, then follow two or three features from start to end.
- Look for: missing input validation, missing access checks, secrets in code, swallowed errors, business logic inside routes or components, abstractions with one user, dead code, near-identical copies in three or more places.
- A large file or an unusual pattern is only a finding if it causes a real problem. Do not report style preferences.

**Checks**
- Run the `check` command only if reading its scripts shows it is safe.

## Report

List findings with the most serious first. For each: the file and line, what is wrong, what it can cause, and the smallest sensible fix. Separate what you confirmed from what you suspect. Say which parts of the repo you did not look at. If something is fine, one line is enough.

End with at most three things to fix first. Wait for the user before fixing any of them.
