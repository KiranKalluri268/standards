# Building a new feature

Plan first: follow `instructions/planning.md`.

1. State the goal, who it is for, and what is out of scope.
2. Look for existing code that already does part of it.
3. Build in small steps that each work on their own.
4. Cover loading, empty, error and no-permission states, not only the successful path.
5. Keep existing data and API clients working, or plan the migration.
6. Add tests for the main behaviour and update affected docs.
