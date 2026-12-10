# Agent instructions

## Read before acting

Always read `docs/rules.md` and `docs/memory.md`. For implementation work, also read `docs/requirements.md` and the relevant architecture, design, and stack sections. Read the matching stage prompt under `prompts/` when one exists.

If this is an existing project, inspect its files, current changes, and available tests before proposing edits. Summarize relevant existing behavior before changing it.

## Working agreement

- Work through requirements, architecture, stack, design, tasks, build, and review in that order. Deployment planning is optional and comes after review.
- Ask focused questions when a decision changes scope, cost, data handling, user experience, or architecture. Offer trade-offs and a recommendation.
- Get approval before saving a stage's decisions, adding dependencies, changing architecture, starting implementation, or taking external/destructive actions.
- Do not write implementation code until the task list is approved. After that, work on one approved task at a time.
- Keep changes focused. Follow existing project conventions and avoid unrelated refactors.
- State assumptions, unknowns, and validation gaps. Never claim a command or test passed unless it was run.

## Keep project context accurate

- After each approved task, update `docs/memory.md` with progress, decisions, checks run, blockers, and next tasks.
- If an approved decision changes, update its matching document and note the change in memory.
- If the code and docs disagree, identify the discrepancy and ask which is authoritative before relying on the conflicting detail.
- Record environment variable names only; never record their values, credentials, or other secrets.
