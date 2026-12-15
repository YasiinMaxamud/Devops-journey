# Challenge: List Users with /bin/bash

Task: Parse `/etc/passwd` to list all users with `/bin/bash` as their shell.

Commands:
```bash
cat /etc/passwd
grep "bin/bash" /etc/passwd
grep "bin/bash" /etc/passwd | awk -F: '{print $1,$7}'
```

Explanation:
- `cat /etc/passwd` shows every user account, one per line, so I could see how the file is laid out
- `grep "bin/bash" /etc/passwd` keeps only the lines that contain "bin/bash"
- `|` sends those lines to `awk`
- `awk -F: '{print $1,$7}'` prints column 1 (the username) and column 7 (the shell). `-F:` tells awk the columns are separated by `:`

Result:

`grep` on its own finds the right users but shows the full lines:
```
root:x:0:0:root:/root:/bin/bash
newuser1:x:1004:1004:,,,:/home/newuser1:/bin/bash
```

With `awk` added, it only shows the parts I need:
```
root /bin/bash
newuser1 /bin/bash
```
- Two users have `/bin/bash` as their shell: `root` and `newuser1`
- My own user is not listed because it uses `/usr/bin/zsh`

What I learned: grep picks the lines I want and awk picks the columns, so piping them together gives a clean list.
