# Git

My notes and labs from the Git module. I practised in a separate repo with two clones on my laptop, one as me and one acting as a teammate, so I could push, pull and cause conflicts like you would on a team.

## Notes

- [Git lab notes](notes/git-lab-notes.md) - pull requests, stash, cherry-pick, .gitignore and pre-commit
- [Undoing and rewriting commits](notes/undoing-and-rewriting.md) - restore, reset, revert, amend and rebase

## Labs

1. [Merge conflict](labs/merge-conflict.md) - two clones change the same line, then I fix the conflict
2. [Port check script](labs/port-check.md) - a small script taken through a branch, a pull request and a merge

## Things that caught me out

- A failed pre-commit check stops the commit. I pushed anyway and my work wasn't on GitHub
- `git commit --amend` changes the last commit, which might not be the one you think it is
- `git reset --hard` clears your files too, not just the commit
- `git pull` downloads other branches but doesn't switch you to them
- `sed` gives no error when it finds nothing to replace
