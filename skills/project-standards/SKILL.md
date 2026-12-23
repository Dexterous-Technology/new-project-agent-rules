---
name: project-standards
description: Set up, update or audit the shared agent rules in a code repository (AGENTS.md workflow, .ai/ session and decision memory, docs/ai codebase map, one local check command). Made for MERN and Node/React projects, in JavaScript or TypeScript. Use when the user asks to "set up project standards", "add our agent rules to this repo", "organise this codebase for AI agents", "update the project standards" or "audit this repo against our standards". Not for ordinary feature or bug work.
---

# Project Standards

Puts one set of working rules into a repository so that every coding agent (Claude Code, Codex, OpenCode or another) plans first, writes simple code, checks its work and leaves a record.

The rules end up in the repo's own files. After setup, daily work does not need this skill.

## Pick one mode

| The user wants | Follow |
|---|---|
| Rules added to a repo that lacks them, new or existing | `references/setup.md` |
| The shared rules refreshed in a repo that has them | `references/update.md` |
| A report on how well a repo follows them | `references/audit.md` |

A repo already has the standards when its `AGENTS.md` contains `project-standards:start`. If the request is unclear, use that marker to choose between setup and update, and say which you chose.

Read only the guide for your mode. It tells you when to open the templates and `references/mern-standards.md`. All paths are relative to this skill's folder.

## Rules for every mode

- **Look before writing.** Read the repo's existing rules, docs and `package.json` first.
- **Show, then write.** List every file you will add or change and wait for the user's approval. Audit mode writes nothing.
- **Never lose existing content.** Merge into existing files. If a rule conflicts with a shared one, show both and let the user choose.
- **Do not touch application code.** No refactors, moved files, new dependencies or formatting. Report problems instead.
- **Treat every `.env` as production** until the user says otherwise. Do not open it, and do not print secrets. Do not start servers or run migrations, seeds or scripts that reach a live service.
- **Write only facts you found in the code.** Ask or leave a point out; never fill a gap with a guess.
- **Do not commit or push** unless the user asks.
- **Several repos under one folder:** handle each Git repo separately, with its own files.
