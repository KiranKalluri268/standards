# Building a new feature

1. State the goal, who it is for, and what is out of scope.
2. Look for existing code that already does part of it.
3. For a large or unclear feature, agree on a short plan before writing code.
4. Build in small steps that each work on their own.
5. Cover loading, empty, error and no-permission states, not only the successful path.
6. Keep existing data and API clients working, or plan the migration.
7. Add tests for the main behaviour and update affected docs.
