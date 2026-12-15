# File permissions

Challenge: create a file that I can read and write, but everyone else can only read.

Commands:

```bash
touch challengefile.txt
chmod 644 challengefile.txt
ls -l challengefile.txt
```

Explanation:

- `touch` makes an empty file
- `chmod 644` sets the permissions. 6 is read + write for me, 4 is read only for the group, 4 is read only for others
- `ls -l` shows the permissions so I can check it worked

Result:

```
-rw-r--r--  1 yasiin   yasiin    0 Dec 14 20:38  challengefile.txt
```

What I learned: you can do the same thing with letters, `chmod u=rw,g=r,o=r challengefile.txt`.
