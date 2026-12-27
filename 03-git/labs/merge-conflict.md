# Lab 1: Merge Conflict

Two clones of the same repo, `~/git-lab` as me and `~/teammate` as a teammate. Both change the port on the same line of `servers.txt`.

## Commands:
```bash
# As the teammate
cd ~/teammate
sed -i 's/8080/9090/' servers.txt
git add servers.txt
git commit -m "Port changed to 9090"
git push

# As me, without pulling first
cd ~/git-lab
sed -i 's/8080/443/' servers.txt
git add servers.txt
git commit -m "Port changed to 443"
git push
git pull --no-rebase

# After fixing the file
git add servers.txt
git commit -m "Merge teammate change, keep port 443"
git push
git log --oneline --graph -5
```

## Explanation:
- `git push` was rejected because GitHub had a commit I didn't have
- `git pull --no-rebase` gets that commit and merges it with mine
- Git marks the conflict in the file with `<<<<<<<`, `=======` and `>>>>>>>`. I kept the line I wanted and deleted the rest
- `git add` tells Git the conflict is fixed, and the commit finishes the merge

## Result:
```
Auto-merging servers.txt
CONFLICT (content): Merge conflict in servers.txt
Automatic merge failed; fix conflicts and then commit the result.
```

```
*   409279b Merge teammate change, keep port 443
|\
| * e859e78 Port changed to 9090
* | dd55b14 Port changed to 443
|/
* 8749a1b Port changed to 8080
```
- The history splits into two commits and joins again at the merge

My first try didn't cause a conflict. I told `sed` to replace 8080, but my copy still said 80 because I hadn't pulled:
```
nothing to commit, working tree clean
```
- `sed` changed nothing and gave no error, so there was nothing to commit and the pull just fast-forwarded

## What I learned:
A conflict needs two commits that change the same line, and Git can't tell you which one is right. Check the file really changed before committing.
