# Maintaining code quality

- Run the project's formatting, lint, type and unit test checks that apply before calling work done.
- Test behaviour, including important failures and edge cases, rather than implementation details.
- Never delete, skip or weaken a check just to make it pass.
- Try user-facing changes in the running app where possible.
- Review the full diff for mistakes, leftover debug code, dead code and unrelated changes.
- Consider security, privacy, accessibility and performance where the change affects them.
- If a failure existed before the change, show that and report it separately.

## Prevent drift with checks

- When a rule can be checked by a tool, build the check: lint rules, strict types, formatting, architecture and import boundaries, schema validation, or tests.
- Checks must be deterministic: the same code always gives the same result. Do not rely on an AI model to judge.
- Run fast checks before each commit, and all required checks in CI so that failures block merging.
- Make each failure message say what is wrong and how to fix it.
- When a bug or review finds a repeatable mistake, propose a check that prevents it from happening again.
- If existing code already breaks a new rule, record those cases and block new ones. Do not turn the check off.
