# Linux Basics: Practice Notes

## Navigation

### cd
Moves me into a folder. /var/log is where Linux keeps log files.

```bash
cd /var/log
```

### ls -lah
Lists files: -l long format, -a includes hidden files, -h readable sizes.

```bash
ls -lah
```

Example output (trimmed):

```
drwxrwxr-x   9 root    syslog  4.0K Dec 12 14:34 .
drwxr-xr-x  13 root    root    4.0K Dec  7 20:31 ..
-rw-r-----   1 syslog  adm      56K Dec 12 16:17 auth.log
-rw-r-----   1 syslog  adm     1.1M Dec 12 16:46 syslog
```

Columns: permissions, links, owner, group, size, date, name.
First letter: d = folder, - = file, l = link.
rw-r----- = owner can read/write, group can read, others nothing.

### pwd
Shows which folder I'm in.

```bash
pwd
```

Output:

```
/var/log
```

# Files and Folders


Commands:
```bash
touch test.txt
mkdir -p projects/demo
cp test.txt projects/demo/
mv projects/demo/test.txt projects/demo/backup.txt
rm projects/demo/backup.txt
```

Explanation:
- `touch` creates an empty file
- `mkdir -p` creates a folder and any missing parent folders, with no error if they already exist
- `cp` copies a file. The original stays where it is
- `mv` renames a file when both paths are in the same folder. Old name first, new name second
- `rm` deletes a file permanently. No recycle bin, no confirmation

Result: The original `test.txt` is untouched (and empty), and `projects/demo` is empty.

Lessons learned: Work on a copy, and remember rm doesn't ask before deleting



# Viewing System Files and Logs

Commands:
```bash
cat /etc/passwd
less /var/log/syslog
head -n 20 /etc/services
tail -f /var/log/auth.log
```

Explanation:
- `cat /etc/passwd` prints the list of user accounts on the system
- `less /var/log/syslog` opens the main system log to scroll through. 
- `head -n 20 /etc/services` shows the first 20 lines of the file that matches service names to port numbers
- `tail -f /var/log/auth.log` shows the last 10 lines of the login and permissions log, then keeps printing new lines live. `Ctrl+C` stops it

Result:

`/etc/passwd`: one line per user, with fields separated by `:`
```
yasiin:x:1000:1000::/home/yasiin:/usr/bin/zsh
```
- `yasiin` is the username
- `x` means the password is stored separately (in `/etc/shadow`), not in this file
- `1000` is the user ID, and the second `1000` is the group ID
- The empty field is for a description
- `/home/yasiin` is the home folder
- `/usr/bin/zsh` is the shell the user gets on login
- Most other accounts, like `www-data` and `syslog`, are system accounts used by services. Their shell is `/usr/sbin/nologin`, so nobody can log in as them

`/etc/services`: the first lines are comments starting with `#`, then entries like
```
echo            7/tcp
daytime         13/tcp
```
showing each service's name, port number and protocol. SSH's default is port 22, which is why Bandit needs `-p 2220`

What I learned: head shows the start of a file, tail shows the end, and tail -f watches a log live


# Permissions and Ownership

Commands:
```bash
# Create a script
echo '#!/bin/bash\necho "Hello DevOps"' > hello.sh

# Make it executable
chmod +x hello.sh

# Run it
./hello.sh

# Change ownership
sudo chown root:root hello.sh

# Check permissions
ls -l hello.sh
```

Output:
```
Hello DevOps
-rwxr-xr-x 1 root root 32 Dec 14 19:48 hello.sh
```

Explanation:
- `echo '...' > hello.sh` writes two lines into a new file. `>` saves the output to the file instead of printing it
- `#!/bin/bash`  on the first line tells the system to run the script with bash
- `chmod +x` adds execute permission, so the file can be run as a program
- `./hello.sh` runs the script from the current folder. The shell only looks for commands in the folders listed in `PATH`, and the current folder isn't one of them, so `./` gives the exact location
- `sudo chown root:root` makes root the owner and group. Needs `sudo` because only root can give a file to another user
- `bash hello.sh` also runs the script, without needing `./` or execute permission

Reading permissions: `-rwxr-xr-x`
- First character: `-` is a file, `d` is a folder
- Then three groups of three: owner `rwx`, group `r-x`, others `r-x`
- `r` = read, `w` = write, `x` = execute

Debugging:
- The `echo '...\n...'` line works in zsh, but in bash `echo` writes a literal `\n`, which breaks the script. `printf '#!/bin/bash\necho "Hello DevOps"\n' > hello.sh` works in both

What I learned: chown decides who owns a file, chmod decides what each person can do with it.



# Viewing and Managing Processes

Commands:
```bash
ps aux
ps aux | grep nginx
top
htop
sleep 100 &
jobs
fg %1
pgrep -a sleep
kill 784
killall sleep
```

Explanation:
- `ps aux` lists every process running at that moment, then exits
- `ps aux | grep nginx` only shows lines from that list containing "nginx"
- `top` shows processes live and keeps updating. `q` quits
- `htop` does the same as `top` but is easier to read. I had to install it with `sudo apt install htop`
- `sleep 100 &` waits for 100 seconds. The `&` runs it in the background so I can keep using the terminal
- `jobs` lists the background jobs in this terminal
- `fg %1` brings job 1 back to the foreground. `Ctrl+C` then stops it
- `pgrep -a sleep` finds running processes by name and shows their PID
- `kill 784` stops the process with PID 784
- `killall sleep` stops every process called sleep

Result:

`ps aux | grep nginx`: only found my own search, so nginx was not running
```
yasiin       452  0.0  0.0   4128  2428 pts/0    S+   15:31   0:00 grep nginx
```
- `yasiin` is the user running it
- `452` is the PID, the process's ID number
- `0.0  0.0` is the CPU and memory it is using, in %
- `grep nginx` at the end is the actual command

`sleep 100 &`: prints the job number, then the PID
```
[2] 784
```

`kill 784` and `killall sleep`: both confirmed the process had stopped
```
[2]  + terminated  sleep 100
[1]  + terminated  sleep 500
```

`fg %1`: gave `no such job` the first time because the `sleep` had already finished

What I learned: ps shows processes at one moment, top shows them live, and kill needs the PID while killall uses the name.

# Searching and Editing Text with grep, awk and sed

Commands:
```bash
grep "error" /var/log/syslog
grep -r "TODO" ~/projects
grep -i "failed" /var/log/auth.log | wc -l
ps aux | awk '{print $1, $11}'
cat /etc/passwd | awk -F: '{print $1, $6}'
sed 's/old/new/g' file.txt
sed -i 's/old/new/g' file.txt
sed -n '1,20p' errors.txt
cat /var/log/syslog | grep "error" | awk '{print $1, $2, $3}' | sort | uniq
```

Explanation:
- `grep "error" /var/log/syslog` prints every line in the system log that contains "error"
- `grep -r "TODO" ~/projects` searches every file in the folder and its subfolders
- `grep -i "failed" /var/log/auth.log | wc -l` counts the lines containing "failed". `-i` ignores capitals
- `ps aux | awk '{print $1, $11}'` prints only columns 1 and 11, the user and the command
- `cat /etc/passwd | awk -F: '{print $1, $6}'` prints each username and home folder. `-F:` tells awk the columns are separated by `:`
- `sed 's/old/new/g' file.txt` shows the text with "old" replaced by "new", but does not change the file
- `sed -i 's/old/new/g' file.txt` makes the same change and saves it to the file
- `sed -n '1,20p' errors.txt` prints only lines 1 to 20
- The last command finds the error lines, keeps the first 3 columns, sorts them, then removes duplicates

Result:

`grep "error"`: found 37 lines, but 30 of them only matched because they contain the words "error reports"

`grep -r "TODO"`: no output, so nothing matched

`awk` on `ps aux` and `/etc/passwd`:
```
root /sbin/init
www-data nginx:
```
```
root /root
yasiin /home/yasiin
```

`sed` without `-i`, then with it:
```
% sed 's/old/new/g' file.txt
my new laptop is new
% cat file.txt
my old laptop is old
% sed -i 's/old/new/g' file.txt
% cat file.txt
my new laptop is new
```

`sort | uniq`: still gave 37 lines. Every line has a different time, so there were no duplicates to remove

Mistakes:
- `grep` on `auth.log` said `binary file matches` and counted 0. The 0 is wrong, because grep found matches but did not print them. It needs `-a` to read the file as text
- Adding a `# comment` after `wc -l` gave errors, because zsh treated the words as file names
- `sed` on `projects` gave `Is a directory`, because sed works on files, not folders

What I learned: grep finds lines, awk picks columns, and sed replaces text but only saves it with -i.
