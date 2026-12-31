# Planning

Make a plan and get approval before starting a new project, a feature or a bug fix.

## Agree on a clear goal first

- Before writing the plan, ask the user questions until the goal is clear: the result they want, who it is for, how you will both know it is done, and what is out of scope. Do not guess the answers. Skip only what the user has already answered.
- Put the agreed goal at the top of the plan file, in one or two sentences, followed by the checks that show it is met.
- Test every step against the goal. If a step does not serve it, leave it out.

## Start with a branch and a plan file

1. Create a new branch from the up-to-date working branch.
2. Add the detailed plan to it as a Markdown file.
3. Explain the plan to the user, then wait for approval before changing any code.

## Explain the plan

Write for someone who has not read the code. In the plan file, before the technical details, include:

- **What you need to know:** how it works today, what will change, the key ideas, and side effects on other features.
- **Decisions needed:** every choice the user has to make, with the options, what each one means, and a recommendation with the reason.

## What a plan contains

- The agreed goal and its checks, what is out of scope, and for a bug, the root cause.
- What will change and how, listed file by file and in order.
- How it affects the rest of the project. Trace callers, shared code, data, APIs, permissions and tests while planning, not while making the change.
- Code diffs wherever the exact change matters.
- Which deterministic checks will be added or updated to protect the change.
- The planned commits, how each will be verified, and any risks.

Make it clear and detailed enough for a smaller model to implement correctly without guessing.

## Keep the plan up to date

Keep the plan file in the project, in `docs/plans/` unless the project has its own place. Keep these parts:

1. **Initial plan:** leave it as approved. Do not rewrite it.
2. **Changes and decisions:** for each one, record what was planned, what changed, why, and who decided.
3. **Progress updates:** at the end. Every commit includes an update describing what that commit completed. Gaps, bugs and vulnerabilities found during the work are recorded here too.

If the approach needs to change, explain why and get approval before continuing.

## Stay on the goal

- Do not drift into other work, even when it looks small or useful.
- When you find a gap, bug or vulnerability during the work, record it under **Progress updates**: what it is, where it is, how serious it is, and whether it blocks the goal. Then continue with the goal.
- If it blocks the goal, or is a serious risk to data, privacy or security, stop and tell the user straight away.
- Fix anything else only if the user approves it, as its own piece of work.
- Do not put secrets, personal data or steps for attacking a live system in the plan file.
- When the work is finished, list everything recorded and ask the user what to do with it.
