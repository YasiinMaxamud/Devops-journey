# Undoing and Rewriting Commits

Commands:

```bash
git restore undo.txt
git restore --staged undo.txt
git reset HEAD~1
git reset --hard HEAD~1
git revert HEAD
git commit --amend
git rebase -i HEAD~3
git rebase main
```

Explanation:

- `git restore undo.txt` - before `git add`. Throws away my edits to the file, and they can't be recovered
- `git restore --staged undo.txt` - after `git add`. Unstages the file but keeps my edits
- `git reset HEAD~1` - after a commit that isn't pushed. Removes the last commit but keeps the edits
- `git reset --hard HEAD~1` - removes the last commit and wipes the changes too
- `git revert HEAD` - after a push. Makes a new commit that undoes the last one, so the history stays the same for everyone else
- `git commit --amend` - replaces the last commit, to fix the message or add a file I forgot
- `git rebase -i HEAD~3` - opens the last 3 commits so I can squash, reword, reorder or drop them
- `git rebase main` - replays my branch's commits on top of the latest main

Result:

- `git restore --staged undo.txt` moved the file from "Changes to be committed" to "Changes not staged for commit"
- `git reset --hard HEAD~1` removed my "bad commit" (34ccba1)
- `git reset --hard HEAD~1` also removed a real commit by mistake. I had forgotten `git add`, so the commit I wanted to undo was never made
- `git commit --amend` turned 8e94e86 "feat: add note file" into f754526 "feat: add note file and meta", with both files in one commit
- `git rebase -i` squashed three commits on changes.txt into one

What I learned: restore is for changes I haven't committed, reset is for commits I haven't pushed, revert is for pushed commits, and amend and rebase give commits new IDs so I only use them before pushing.
