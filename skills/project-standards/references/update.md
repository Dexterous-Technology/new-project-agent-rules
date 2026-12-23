# Update

1. In the repo's `AGENTS.md`, find the block between `project-standards:start` and `project-standards:end`. If it is missing, use `setup.md` instead.
2. Compare that block with the one in `templates/AGENTS.template.md`. The version is in the start marker.
   - Same text: say the repo is up to date and stop.
   - The repo's version is newer than the template's: this installed skill is old. Tell the user to update the skill, and stop.
3. Look for local edits inside the block, meaning rules that differ from the template and were not simply changed by the new version. `git log -p -- AGENTS.md` helps. Suggest moving them to "Overrides" so they survive.
4. Show the user what changes in plain words, and wait for approval.
5. Replace only the block, markers included. Leave everything outside it as it is.
6. Compare `.ai/README.md` and `CLAUDE.md` with their templates, and offer any useful change separately.
7. Check that "Project rules" and "Overrides" still make sense with the new block. Report any new conflict.
