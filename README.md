# ThinkFirst

![ThinkFirst overview](Firstthinker.jpeg)

Design before you prompt. ThinkFirst is a reusable planning workflow that keeps project decisions, implementation rules, and stage prompts in one place.

## Use with a project.

1. Copy `AGENTS.md`, `docs/`, and `prompts/` into the project. Keep the project's existing `README.md`.
2. Fill in the project idea, skill level, and constraints in `prompts/00-master.md`.
3. Use the stage prompts in order: requirements, architecture, stack, design, tasks, build, review, and optionally deployment.
4. Approve each stage before the agent saves its decisions. Do not start implementation until the task list is approved.
5. Keep `docs/memory.md` current so another session can resume without guessing.

## What belongs where

- `AGENTS.md`: instructions that apply to every agent working in the project.
- `docs/`: approved project decisions and current progress.
- `prompts/`: reusable instructions for one stage at a time.

Treat these files as project context, not as a substitute for inspecting the actual code, tests, and configuration.
