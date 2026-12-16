# Instructions for AI assistants

## Start every task with a draft pull request

Before changing anything, open a draft pull request for the task, then do the work in it:

1. Create a branch from the latest default branch.
2. Make a first commit, which may be empty (`git commit --allow-empty -m "Start: <task>"`), push the branch, and open the pull request as a **draft** (`gh pr create --draft`). Give it a plain title and a short description of what the task is.
3. Commit and push to that branch as you go, so the work can be followed in the pull request.
4. Mark it ready for review only when the work is finished and the checks pass.

One task, one draft pull request. Never commit straight to the default branch, and don't start work before the draft exists.
