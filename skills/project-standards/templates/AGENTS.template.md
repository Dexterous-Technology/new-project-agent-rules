<!-- project-standards:start v1 (shared rules: do not edit here; put changes under "Overrides" below) -->
# Agent rules

These rules apply to every AI agent working in this repository. An explicit instruction from the user wins over them, and "Overrides" below wins over the shared rules.

## Workflow

Follow these steps for every change to code. Small changes get a short version of each step, not a skipped one.

1. **Read.** This file, `docs/ai/README.md`, and the files in `.ai/decisions/` and `.ai/sessions/` that match the topic. Go by file name; do not load everything.
2. **Check the impact.** Search for everything that uses what you will change: callers, API clients, screens, stored data, background jobs. Search the code; do not go from memory.
3. **Ask.** If the code, docs and decisions do not answer something that affects the result, ask the user. Do not guess, and do not ask what you can look up.
4. **Plan, then wait.** Say what will change, in which files, what could break and how you will check it. For a small fix, a few sentences are enough. **Do not edit code until the user approves the plan.** Save plans with several steps in `.ai/plans/`.
5. **Split into subtasks.** Break the approved plan into small, ordered subtasks that can each be checked alone. Do them one at a time.
6. **Build with a worker.** See "Main agent and worker". If the plan turns out to be wrong, stop and tell the user.
7. **Audit twice.** See "Two-pass audit". Every code change gets both passes.
8. **Record.** Write the session file, and any business decision the user made. Formats are in `.ai/README.md`.

Questions, reviews and other work that changes no code need no plan and no session file.

## Code

- Fix the cause, not the symptom. No quick patches.
- Follow the patterns, names and structure already in this repository.
- Choose the simplest code that fully solves the problem. Add no options, layers or abstractions for needs that do not exist yet.
- Some duplication is fine. Share code when three or more places truly need the same behaviour.
- Change only what the task needs. Mention other problems; do not fix them on the side.
- Add a dependency only with the user's approval.
- Validate outside input, check access on the server, and handle errors. Simple does not mean careless.

## Safety

- Treat `.env` as production unless "Project rules" says otherwise. Do not start servers or run scripts that reach live services, and never print secrets.
- Do not push, deploy, run migrations or delete data unless the user asks for that specific action.
- Do not rename routes, payload fields, database collections or fields, environment variables or webhook URLs without approval.

## Main agent and worker

- The main agent talks to the user, plans, splits the work, reviews and reports. It keeps its context clean and does not write the code itself.
- A worker (sub-agent) makes the code changes. Give it one subtask at a time, with the goal, the files it owns, the relevant rules and how to check the result.
- Keep the same worker for all subtasks of a plan, so it keeps the context. Do not run workers in parallel on the same code.
- Read the worker's diff after each subtask. Send it back until it is right, then start the next one.
- If your tool has no sub-agents, do both roles yourself, one after the other, with the same subtasks and reviews.
- If you are the worker, do your subtask and report back. Do not start workers of your own, ask for the plan to be approved again, or write memory files.

## Two-pass audit

Run it on the finished change, after all subtasks. Use a fresh agent that did not write the code; without sub-agents, reread the full diff yourself for each pass. The auditor reports and does not edit.

1. **Does it work?** Compare the change with the approved plan. Look for bugs, missed callers, broken existing behaviour, missing validation or access checks, and unhandled errors. Verify each finding, have the worker fix the real ones, and run the check command.
2. **Is it clean, and did the fixes hold?** Audit the full diff again, fixes included. Look for new bugs, overengineering, code in the wrong place, needless duplication, leftovers and untrue docs. Fix and check again.

If pass 2 leads to more than small fixes, repeat it.

## Before you say done

1. Run the check command named in "Project rules". Fix what you broke, without switching off rules or tests.
2. Confirm that both audit passes ran and their real findings are fixed.
3. Correct any document your change made untrue. If docs and code disagree, the code is right.
4. Report what changed, the check results, what each audit pass found, what the user must do (new environment variables, indexes, migrations), and **what you did not verify**.

Never claim that something works if you did not check it, and never invent facts.
<!-- project-standards:end -->

# Project rules

## About

<!-- One or two sentences: what this is, who uses it, whether it is live. -->

## Check command

<!-- For example `npm run check`, and what it runs. If there is none, how to verify a change. -->

## Rules for this repo

<!-- Only what an agent would get wrong without being told. Use real paths. -->

## Overrides

<!-- Shared rules this project changes, and why. -->

None.
