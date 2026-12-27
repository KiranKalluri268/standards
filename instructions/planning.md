# Planning

Make a plan and get approval before starting a new project, a feature or a bug fix.

## What a plan contains

- The goal, what is out of scope, and for a bug, the root cause.
- What will change and how, listed file by file and in order.
- How it affects the rest of the project. Trace callers, shared code, data, APIs, permissions and tests while planning, not while making the change.
- Code diffs wherever the exact change matters.
- Which deterministic checks will be added or updated to protect the change.
- The planned commits, how each will be verified, and any risks.

Make it clear and detailed enough for a smaller model to implement correctly without guessing.

## Keep the plan up to date

Save the plan in the project, in `docs/plans/` unless the project has its own place. Keep these parts:

1. **Initial plan:** leave it as approved. Do not rewrite it.
2. **Changes and decisions:** for each one, record what was planned, what changed, why, and who decided.
3. **Progress:** at the end. Every commit includes an update describing what that commit completed.

If the approach needs to change, explain why and get approval before continuing.
