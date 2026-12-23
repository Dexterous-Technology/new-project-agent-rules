# Project memory

What was done, what was decided, and what is planned. Written for the next agent or developer.

| Folder | Holds | File name |
|---|---|---|
| `.ai/sessions/<topic>/` | What a work session did and what is still open | `YYYY-MM-DD-HHmm--short-summary.md` |
| `.ai/decisions/<topic>/` | Business decisions and rules the user confirmed, and why | `YYYY-MM-DD--short-title.md` |
| `.ai/plans/` | Plans with several steps, and their status | `YYYY-MM-DD--short-title.md` |

- A topic is one feature area, such as `auth` or `billing`. Reuse an existing folder where one fits. Create folders when you first need them.
- Take the date and time from the system. Do not guess them.
- Files are short. Do not repeat what the diff shows, and never include secrets or customer data.
- Current behaviour belongs in `docs/ai/`. This folder is history, and the code wins if they disagree.
- In a project with several repos, write in the repo the work belongs to.

## Session

One new file per session that changes code. Do not add to an older session's file.

```markdown
# <Summary>

- **Date:** YYYY-MM-DD HH:mm

**Request:** what the user asked for.
**Done:** what changed, with the main files.
**Learned:** anything surprising, and approaches that were rejected. Leave out if nothing.
**Checks:** what ran, the result, what each audit pass found, and what was not verified.
**Open:** unfinished work and risks, or "None".
```

## Decision

Write it as soon as the user confirms it. Use business language: what the product should do and why, not code detail. Record only what the user decided, not your own choices. Never rewrite an old decision: add a new file that names the one it replaces.

```markdown
# <Title>

- **Date:** YYYY-MM-DD
- **Replaces:** <older file, or "Nothing">

**Decision:** what was decided.
**Why:** the reason, and options that were turned down.
```

## Plan

Update the status as the work moves on.

```markdown
# <Title>

- **Status:** Draft | Approved YYYY-MM-DD | Done YYYY-MM-DD | Dropped

**Goal:**
**Affects:** files, screens, endpoints and data.
**Steps:** a numbered list, with how each is checked.
**Risks and open questions:**
```
