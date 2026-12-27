# Lab 2: Port Check Script

A script that fails if `servers.txt` doesn't have port 443, added through a branch and a pull request.

## Script:
```bash
#!/bin/bash


if grep -q "443" servers.txt; then
        echo "Port 443 is in the file"
else
        echo "Port 443 is not in the file"
        exit 1
fi
```

## Commands:
```bash
git switch -c feature-check
git add check-port.sh
git commit -m "Script checks servers.txt port"
git push --set-upstream origin feature-check

# After merging the pull request on GitHub
git switch main
git pull
```

## Explanation:
- `grep -q` looks for the text without printing it. It returns 0 if it finds it and 1 if it doesn't
- `exit 1` makes the script fail, so a pipeline would stop
- `git switch -c` makes a new branch and moves onto it
- `--set-upstream` links the branch to GitHub, only needed the first time

## Result:
```
$ bash check-port.sh
Port 443 is in the file
$ echo $?
0
```
With the port changed to 80:
```
$ bash check-port.sh
Port 443 is not in the file
$ echo $?
1
```

## What went wrong:
Pre-commit stopped my first commit because of a blank line at the end of the file. I didn't notice and pushed, so the branch on GitHub had no script in it.

Then I ran `git commit --amend`, which added the script to my last real commit, a merge. `git reset --hard HEAD~1` removed that commit and the script went with it.

The commit was still stored, so I got the file back using its ID:
```bash
git restore --source=2233cec check-port.sh
```

## What I learned:
Check the commit went through before pushing. If something was committed it can usually be brought back, and `git reflog` shows the ID.
