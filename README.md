<img src="dexterous_logo.jpeg" alt="Dexterous Technology" width="120" />

# Dexterous Technology — Agent Setup for Projects

Standard AI-agent setup for all company repos. No BS: rules in `AGENTS.md`, memory in `.ai/`, one skill that teaches agents how to use it.

## Why this exists

AI agents write a lot of our code now, but they wake up with amnesia every session. Git history tells you *what* changed; it doesn't tell you *why* the business wanted it, what was tried and rejected, or what was left unfinished last Tuesday. Without that, every session restarts from zero: the agent re-explores the codebase, re-asks answered questions, and occasionally re-litigates decisions we already made.

So we keep the memory in the repo, next to the code it explains, versioned with it. Two kinds, deliberately separate: **session memory** (work history — cheap, disposable context for the next agent) and **decision history** (business reasoning — the durable record of why the product behaves the way it does). Mixing them is how you end up with neither.

The rest of the design falls out of three constraints:

- **Agents skim before they read.** Timestamps and feature summaries live in filenames so an agent can find relevant context by listing a folder, without loading everything.
- **Parallel developers, one git repo.** One level of topic folders, one file per session, append-only. Nobody edits a shared file, so merge conflicts on memory are near zero.
- **Rules nobody follows are decoration.** That's why this ships as a skill, not a wiki page — the agent is instructed to read and write memory as part of every session, not asked nicely.

And plan-first, always, with a single agent doing the work end to end — because the expensive failure mode of agentic coding isn't slow work, it's confident quick fixes that quietly fight the architecture.

## Install as a skill (no copy-pasting)

The `project-standards` skill sets up a repo for you: it inspects the code, asks what it cannot find out, shows the files it will add, and waits for approval. It works with Claude Code, Codex and OpenCode, and needs Node.js 22.20 or later.

Install it once per developer, for all their projects:

```
npx skills add git@github.com:Dexterous-Technology/new-project-agent-rules.git --skill project-standards -g -a claude-code -a codex -a opencode
```

Then open any project and tell the agent:

| To | Say |
|---|---|
| Set up a repo | "Set up our project standards in this repo" |
| Bring in newer shared rules | "Update the project standards in this repo" |
| Get a report, no changes | "Audit this repo against our project standards" |

Get the latest skill with `npx skills update project-standards -g`, then ask for the update in each project. Developers who only work in a repo that is already set up do not need the skill: the rules are in its `AGENTS.md`.

When you change the shared rules in `skills/project-standards/templates/AGENTS.template.md`, raise the version in its first line.

The `repo-template/` below is the older copy-by-hand setup. It has different rules (a single agent, no workers), so use one or the other in a repo.

## What's here

```
repo-template/          → copy into EVERY repo
├── AGENTS.md           # mandatory agent rules + project-specific placeholder
├── CLAUDE.md           # thin pointer to AGENTS.md
├── .ai/
│   ├── sessions/       # AI work history — one topic folder level, one file per session
│   └── decisions/      # business decision history — same structure, append-only
└── .claude/skills/repo-memory/
    └── SKILL.md        # teaches agents to read/write .ai/ every session

root-template/          → copy into the LOCAL root project directory
└── AGENTS.md           # multi-repo rules; list your repos at the bottom

rules-site/             → presentation web app (single index.html, host anywhere)
```

## Rollout per project

1. On your machine, keep all repos of a project under one root directory:

   ```
   my-project/
   ├── AGENTS.md            ← from root-template/ (fill in the repo list)
   ├── frontend/
   ├── backend/
   └── superadmin-frontend/
   ```

2. Copy the contents of `repo-template/` into each repo (including the hidden `.ai/` and `.claude/` folders) and commit.
3. In each repo's `AGENTS.md`, fill in the "Project-Specific Rules" section (or leave "(None yet.)").
4. Spin up the agent from the root directory so it can reach every repo. It reads each repo's rules and memory, and writes session/decision files into the right repo.

## The two memory folders, in one breath

- `.ai/sessions/<topic>/<YYYY-MM-DD-HHmm>--<4-5-word-feature-summary>.md` — new file every session, never append to old ones. What was done + open threads.
- `.ai/decisions/<topic>/<YYYY-MM-DD>--<short-title>.md` — one file per session per topic, append-only history. Business decisions and the why — no code detail.

Topic folders are one level deep and shared conventions: reuse before creating (`auth`, not `auth` + `authentication`). One file per session is what keeps git conflicts near zero across parallel developers.
