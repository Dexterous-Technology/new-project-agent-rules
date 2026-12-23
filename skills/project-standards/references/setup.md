# Setup

## 1. Inspect (read only)

Find out, from the files:

- **Git state:** the repo root, branch and uncommitted changes. If a file you need to edit has uncommitted changes, tell the user first.
- **Shape:** single app, workspace monorepo, or one of several sibling repos.
- **Stack:** JavaScript or TypeScript, framework, database library, validation, test tool, package manager (from the lockfile).
- **Existing rules:** `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `.github/copilot-instructions.md`, `.claude/skills/`, `.agents/skills/`, `.ai/`, `memory/`, `docs/`, `STATUS.md` or similar.
- **How the code is really organised:** open two or three typical features from entry point to database, and note the pattern they share.
- **Scripts:** what each relevant `package.json` script actually runs.

An empty or new repo has little to inspect. Ask what is being built and which stack it will use.

## 2. Ask

Ask only what the files cannot answer, in one short batch. Usually:

- Do real users depend on this project? Does the local `.env` point at live services?
- Which names must not change (routes, payload fields, collections, env vars, webhook URLs)?
- For split repos: which one owns the API contract, if there is one?
- How to settle each conflict (common one: older Dexterous repos forbid sub-agents, while the shared rules use a worker) between an existing rule and a shared one.

## 3. Propose

Show the list of files to add or change, any merge of an existing file, the `check` command, and the project rules you will write. Wait for approval.

## 4. Write

**`AGENTS.md`** from `templates/AGENTS.template.md`.
- Keep the text between the `project-standards:start` and `project-standards:end` markers exactly as it is. Updates replace that block.
- Everything specific to this repo goes under "Project rules", below the end marker. Fill it from the inspection, the user's answers and the parts of `mern-standards.md` that fit. Read the "How to use" note at the top of that file.
- Existing `AGENTS.md`: put the shared block first and keep the repo's own rules under "Project rules". Drop a rule only if the shared block already says the same thing.
- If the project overrides a shared rule, state it under "Overrides".
- Keep the whole file under 200 lines. Move long detail into `docs/ai/`. Codex stops loading instruction files at 32 KB in total by default.

**`CLAUDE.md`** from `templates/CLAUDE.template.md`, so Claude Code loads the same rules. If one exists, move its shared-interest rules into `AGENTS.md`, keep anything truly specific to Claude below the import line, and avoid having the same rule in both.

**`.ai/README.md`** from `templates/ai-README.template.md`. Do not create empty topic folders. If the repo already keeps sessions, decisions or plans elsewhere, ask whether to keep that place. An existing `.ai/` folder with sessions and decisions already fits: keep it and its files. If so, adjust the paths under "Overrides" and do not add `.ai/`. Never move or rewrite old history. If an older `repo-memory` skill is present, point out that `AGENTS.md` now covers it and ask before removing it.

**`docs/ai/README.md`** from `templates/docs-ai-README.template.md`: a short map of the code as it is now. If the repo already has such a document, link to it instead of writing a second one. Add further files only when a topic is too long for the map. A small repo needs just this one.

**`check` script** in `package.json`:
- Chain the scripts that already exist, in this order, skipping any that are missing: typecheck, lint, test, build. Use the repo's package manager.
- Read each script first. Use a form that ends by itself (`vitest run`, not watch mode). Leave out any that change files, deploy, or reach a live database or service, and say so.
- If a `check` script already exists, keep it.
- Do not add tools. If there are no useful scripts, add no `check` script. State in "Project rules" how to verify instead, and mention the gap in your report.

## 5. Verify

1. Confirm every path and command named in the new files exists.
2. Run the `check` command if it is safe. A failure that was there before is not yours to fix: record it under "Known problems" in `docs/ai/README.md`.
3. Confirm with `git status` and `git diff` that only the approved files changed.
4. Write the first session file, as `.ai/README.md` describes.

## 6. Report

Say what was added, the result of `check`, conflicts and how they were settled, problems noticed but not fixed, and anything not verified.
