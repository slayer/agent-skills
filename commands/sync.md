# Sync with Git Master Branch

Synchronize the current branch with the master branch by merging master into the current branch and fixing any merge conflicts that arise.

## Steps

1. Check the current git status:
   - Verify we're in a git repository
   - Identify the current branch
   - Check for uncommitted changes

2. If there are uncommitted changes:
   - Ask the user if they want to stash, commit, or abort
   - Handle accordingly

3. Fetch the latest changes from remote:
   - Run `git fetch origin master`

4. Attempt to merge master into the current branch:
   - Run `git merge origin/master`

5. If merge conflicts occur:
   - Identify the conflicted files
   - Show the user which files have conflicts
   - For each conflicted file:
     - Read the file to understand the conflicts
     - Analyze both sides of the conflict (current branch vs master)
     - Propose a resolution or ask the user for guidance
     - Apply the resolution
   - Stage the resolved files
   - Complete the merge with a commit

6. If no conflicts:
   - Confirm the merge was successful
   - Show a summary of changes

## Important Notes

- Always verify git status before starting
- Preserve user's work by offering to stash uncommitted changes
- For complex conflicts, explain both sides and ask for user input
- After resolving conflicts, ensure the code still builds/runs if possible
- Use clear commit messages that explain what was merged and what conflicts were resolved
