# Git and pull requests

## Branches and commits

- Do not commit directly to a shared main branch unless asked. Use a short, descriptive branch name.
- Once the plan is approved, commit every meaningful code change without asking again.
- Push only with the user's approval.
- Run lint, build and available unit tests before every commit.
- Include the plan's progress update in the commit it describes.
- Keep each commit to one logical change, and stage only the files that belong to it.
- Keep messages short, clear and straight to the point. Say what changed. Add the reason when it is not obvious.
- Do not rewrite shared history or skip hooks without approval.

## Before pushing or merging

- Run end-to-end tests and other slow checks.
- Update the architecture diagrams to match the code being pushed or merged.
- Before merging, fetch the base branch and check whether anything was merged into it since the branch was last updated.
  - Check for conflicts and resolve them on the branch, not on the base branch.
  - If the new commits came from a pull request, read what it changed and check that merging would not undo or override it. Git can merge without conflicts and still do this.
  - If the branch was updated, run the required checks again before merging.

## Pull requests

- Write a professional description that explains only the changes. Never include or refer to the conversation with the user.
- Update from the target branch and run the project's required checks first.
- Keep the pull request focused and small enough to review.
- Describe what changed, why, how it was verified, and any risk or follow-up.
- Include screenshots for visible interface changes.
- Leave merging to the user unless asked.
