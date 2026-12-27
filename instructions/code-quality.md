# Maintaining code quality

- Run the project's formatting, lint, type and unit test checks that apply before calling work done.
- Test behaviour, including important failures and edge cases, rather than implementation details.
- Never delete, skip or weaken a check just to make it pass.
- Try user-facing changes in the running app where possible.
- Review the full diff for mistakes, leftover debug code, dead code and unrelated changes.
- Consider security, privacy, accessibility and performance where the change affects them.
- If a failure existed before the change, show that and report it separately.
