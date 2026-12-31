# Shared instructions

These rules apply to every project in this workspace. A project's own `AGENTS.md` or `CLAUDE.md` adds project-specific rules and wins if the two conflict.

## Always

- Never mention yourself, the AI assistant, anywhere: not in commit messages, PR titles or descriptions, code or docs, and not as a co-author.
- Before changing anything, explain what you will do, how you will do it and how it affects the rest of the project. Wait for approval. A request for a small, exact edit counts as approval for that edit.
- Do not do anything that was not asked for or approved.
- Fix causes, not symptoms. For any bug, feature or vulnerability, propose a production-grade solution, not a workaround.
- Enforce project rules with deterministic checks wherever possible, not with written instructions alone.
- Never commit, print or log secrets, or personal or health data.
- Ask before anything destructive or hard to undo: deleting data, force-pushing, deploying, or changing production.
- Work towards the goal agreed in the plan and do not drift into other work. Record any gap, bug or vulnerability you find in the plan's progress updates instead of fixing it.
- Report results honestly. Say what was not run, what failed and what is uncertain.

## Read when relevant

Before starting a task, read only the files that match it. Paths are relative to the folder containing this file.

| When you are about to | Read |
|---|---|
| Start work in a project or pick up a task | `instructions/project-workflow.md` |
| Plan a project, feature or bug fix, or update its progress | `instructions/planning.md` |
| Write or change code | `instructions/writing-code.md` |
| Build a new feature | `instructions/new-features.md` |
| Fix a bug | `instructions/fixing-bugs.md` |
| Test, review or finish a code change | `instructions/code-quality.md` |
| Branch, commit, push or open a pull request | `instructions/git-and-prs.md` |
