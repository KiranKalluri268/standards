# Fixing a bug

Plan first: follow `instructions/planning.md`. Steps 1 and 2 are part of making the plan.

1. Reproduce the bug, or say clearly that you could not.
2. Find the root cause before changing code. Do not hide the symptom.
3. Write a test that fails because of the bug, where practical.
4. Make the simplest production-grade change that fixes the cause.
5. Check for the same mistake elsewhere, and report what you find.
6. Confirm that the original steps now work and related tests pass.
7. Explain the cause, the fix and how it was verified.
