# Git Lab Notes

Practice lab in its own repo (`~/git-lab`), with a second clone in `~/teammate` acting as a teammate. Restore, reset, revert, amend and rebase are in [undoing-and-rewriting.md](undoing-and-rewriting.md).

## Pushing and Pull Requests

Commands:

```bash
git init
git add .
git commit -m "message"
git push origin main
git pull
```

Explanation:

- `git init` - turns a folder into a Git repo
- `git add .` - stages all the changes in the current folder
- `git commit -m "message"` - saves what is staged as a commit
- `git push origin main` - pushes main to GitHub. Plain `git push` does the same once the branch has an upstream set
- `git pull` - brings down new commits from GitHub and adds them to my branch

Result:

- Changed the README on a separate branch, opened PR #1 and merged it (5fa74f2)
- The branch still showed in `~/teammate` after I deleted it on GitHub

What I learned: deleting a branch on GitHub doesn't delete it from anyone's local clone.

## Stash

Commands:

```bash
git stash push -m "WIP: feature.txt changes"
git stash pop
```

Explanation:

- `git stash push -m "..."` - puts unfinished work to one side with a label, so I can work on something else
- `git stash pop` - brings the latest stash back and removes it from the stash list

Result:

- Stashed feature.txt, committed and pushed a hotfix on main (e6ea3ba), then popped the stash and feature.txt came back
- An untracked file was not stashed
- `git stash pop feature.txt` gave "error: feature.txt is not a valid reference", because pop takes a stash and not a filename
- Missing the closing quote on `-m` left me at a `>` prompt. Ctrl+C got me out

What I learned: stash skips untracked files by default, so new files need `git add` first.

## Cherry-pick

Commands:

```bash
git cherry-pick <commit-id>
```

Explanation:

- `git cherry-pick <commit-id>` - copies one commit from another branch onto the branch I'm on

What I learned: cherry-pick is for when I want one commit and not the whole branch.

## .gitignore

Commands:

```bash
cat .gitignore
git ls-files
```

Explanation:

- `cat .gitignore` - shows the files Git is told to ignore
- `git ls-files` - lists the files Git is already tracking

Result:

```
.env
.DS_Store
```

What I learned: .gitignore does nothing for a file that is already tracked. It needs `git rm --cached` first.

## Pre-commit

Commands:

```bash
pre-commit install
git add .pre-commit-config.yaml
git commit -m "Add pre-commit config"
```

Config used (`.pre-commit-config.yaml`):

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: detect-private-key
```

Explanation:

- `pre-commit install` - sets up the hook so the checks run on every commit
- `git add` - stages the config file
- `git commit` - runs the checks first, and only commits if they all pass

Result:

- `pre-commit installed at .git/hooks/pre-commit`
- First commit: trailing-whitespace failed and fixed the file for me
- After `git add` and committing again, all four passed (70ba931)

What I learned: when a hook fixes a file, the commit is stopped, so I have to `git add` the file and commit again.
