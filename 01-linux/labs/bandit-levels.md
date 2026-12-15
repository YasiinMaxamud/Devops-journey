## Bandit Level 0

**Challenge:** Log in to the game server using SSH. Host `bandit.labs.overthewire.org`, port `2220`, username `bandit0`. The password is given on the Bandit website.

**Solution:**
```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

**Explanation:**
- `ssh` connects to a remote server
- `bandit0@` is the username to log in as
- `-p 2220` sets the port. SSH uses port 22 by default, so it has to be given here

**What I learned:** How to log in to a remote server with SSH on a non-default port.

---

## Bandit Level 0 → Level 1

**Challenge:** The password is stored in a file called `readme` in the home directory.

**Solution:**
```bash
ls
cat readme
```

**Explanation:**
- `ls` lists the files in the current folder
- `cat` prints a file's contents

**What I learned:** Use ls to see what's there, then cat to read it.

---

## Bandit Level 1 → Level 2

**Challenge:** The password is stored in a file called `-` in the home directory.

**Solution:**
```bash
cat ./-
```

**Explanation:**
- On its own, `-` tells `cat` to read from the keyboard instead of a file
- `./` means "in this folder", which makes `-` a file path

**Debugging:**
- `cat "-"` just sat there waiting. The quotes didn't help, because `cat` still saw `-` and waited for keyboard input. `Ctrl+C` stopped it

**What I learned:** Put ./ in front of a filename that starts with a dash.

---

## Bandit Level 2 → Level 3

**Challenge:** The password is stored in a file called `--spaces in this filename--` in the home directory.

**Solution:**
```bash
cat ./"--spaces in this filename--"
```

**Explanation:**
- Quotes keep the spaces as part of one filename
- `./` stops the leading `--` being read as an option

**Debugging:**
1. `cat "--spaces in this filename--"` gave `unexpected argument`. With quotes but no `./`, `cat` still read it as an option
2. `cat /"--space in this filename--"` failed. `/` on its own means the top of the server, not this folder, and I'd also typed "space" instead of "spaces"
3. `cat /--spaces in this filename--` without quotes split it into four separate filenames

**What I learned:** Quotes keep spaces together, and ./ means this folder, but / means the top of the server.

---

## Bandit Level 3 → Level 4

**Challenge:** The password is stored in a hidden file in the `inhere` directory.

**Solution:**
```bash
cd inhere
ls -lah
cat "<hidden file>"
```

**Explanation:**
- Files starting with `.` are hidden and don't show with plain `ls`
- `ls -a` (here `-lah`) shows all files, including hidden ones

**Debugging:**
- `cat` failed the first time because the filename starts with dots, which I'd left out

**What I learned:** Use ls -a to see hidden files, and copy filenames exactly.

---

## Bandit Level 4 → Level 5

**Challenge:** The password is stored in the only human-readable file in the `inhere` directory.

**Solution:**
```bash
cd inhere
file ./*
cat ./<the ASCII text file>
```

**Explanation:**
- `file ./*` shows the type of every file without printing its contents
- Only one file showed `ASCII text`. Two others showed "Non-ISO extended-ASCII text", which isn't plain readable text
- `./` is needed because the filenames start with `-`

**Debugging:**
1. `cat ./*` and `cat ./-file*` printed every file at once. Most were binary, so I got garbage with the password mixed in
2. `cat ./"*"` gave `No such file`. Putting `*` in quotes stops it working as a wildcard, so `cat` looked for a file literally called `*`

**What I learned:** Use file to check what a file is before opening it. cat prints everything, even binary garbage.

---

## Bandit Level 5 → Level 6

**Challenge:** The password is stored in a file somewhere under the `inhere` directory and has all of these properties:
- Human-readable
- 1033 bytes in size
- Not executable

**Solution:**
```bash
cd inhere
find . -type f -size 1033c ! -executable
cat <the file find showed>
```

**Explanation:**
- `find .` searches the current folder and every folder inside it (`inhere` has 20 subfolders)
- `-type f` only lists regular files, not folders
- `-size 1033c` means exactly 1033 bytes (`c` = bytes; without it, find counts in 512-byte blocks)
- `! -executable` excludes files that can be run
- Only one file matched, so there was no need to check the others

**What I learned:** find can search through lots of folders at once by size and permissions.

---

## Bandit Level 6 → Level 7

**Challenge:** The password is stored somewhere on the server and has all of these properties:
- Owned by user bandit7
- Owned by group bandit6
- 33 bytes in size

**Solution:**
```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
cat <the file find showed>
```

**Explanation:**
- `find /` searches the whole server, starting from the top of the filesystem
- `-user bandit7` and `-group bandit6` match the owner and group
- `-size 33c` means exactly 33 bytes
- `2>/dev/null` sends error messages (stderr, channel 2) to `/dev/null`, which throws them away, so only the result shows

**Debugging:**
1. Logging in, I typed `bandit6@bandit.labs.overthewire.org -p 2220` without `ssh` and got `command not found`. `ssh !!` reran the last command with `ssh` in front
2. `find bandit7:bandit6 -size33c` gave `unknown predicate`. `find` read `bandit7:bandit6` as a folder to search, and `-size33c` needs a space. User and group are separate options
3. `find / -user bandit7 -group bandit6 -size 33c` worked, but the one result was buried in over 100 `Permission denied` lines
4. Adding `&> /dev/null` returned nothing at all. `&>` redirects normal output as well as errors, so the result was thrown away too
5. `2> /dev/null` only redirects errors, so the result still showed

**What I learned:** 2> hides only errors. &> hides everything, including the answer.

---

## Bandit Level 7 → Level 8

**Challenge:** The password is stored in `data.txt` next to the word `millionth`.

**Solution:**
```bash
grep "millionth" data.txt
```

**Explanation:**
- `data.txt` is about 4 MB, far too much to read by hand
- `grep` prints only the lines that contain the word, so the password shows on the same line

**What I learned:** grep finds a line in a big file instantly.

---

## Bandit Level 8 → Level 9

**Challenge:** The password is stored in `data.txt` and is the only line of text that occurs only once.

**Solution:**
```bash
sort data.txt | uniq -u
```

**Explanation:**
- `sort` puts identical lines next to each other. `uniq` only spots duplicates that are next to each other, so sorting first is required
- `uniq -u` prints only the lines that appear exactly once
- I first used `sort data.txt | uniq -c | sort -n`, which counts every line and puts the smallest count first. The answer was the only line with a count of 1; every other line appeared 10 times

**Debugging:**
1. `uniq -q` isn't a real option, so it gave an error
2. `head -n` needs a number after it, like `head -n 5`

**What I learned:** Always sort before uniq, because uniq only compares lines next to each other.

---

## Bandit Level 9 → Level 10

**Challenge:** The password is stored in `data.txt` in one of the few human-readable strings, preceded by several `=` characters.

**Solution:**
```bash
strings data.txt | grep "=="
```

**Explanation:**
- `data.txt` is mostly binary, so `strings` pulls out only the readable text
- `|` sends that text into `grep`
- `grep "=="` keeps lines containing at least two `=` in a row. The password was on the line after `========== is`

**Debugging:**
1. `grep "` with an unclosed quote left the shell waiting with a `>` prompt. `Ctrl+C` got out of it
2. `grep "=" | executable` failed. `executable` isn't a command, and `grep` had no file to search

**What I learned:** strings pulls readable text out of a binary file.

---

## Bandit Level 10 → Level 11

**Challenge:** The password is stored in `data.txt`, which contains base64-encoded data.

**Solution:**
```bash
base64 -d data.txt
```

**Explanation:**
- Base64 is a way of writing data using only letters, numbers, `+`, `/` and `=`. It's encoding, not encryption, so anyone can reverse it
- `-d` means decode

**Debugging:**
1. `base64 data.txt` without `-d` encoded the already-encoded text again
2. `base64 -de` isn't valid, because `-e` isn't an option

**What I learned:** base64 encodes by default; -d decodes.

---

## Bandit Level 11 → Level 12

**Challenge:** The password is stored in `data.txt`, where all lowercase (a-z) and uppercase (A-Z) letters have been rotated by 13 positions.

**Solution:**
```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

**Explanation:**
- This is ROT13: every letter moves 13 places along the alphabet, wrapping round from Z to A
- 13 is half of 26, so doing it again decodes it
- `tr` swaps characters one-for-one between two lists:
  - `A-Z` becomes `N-Z` then `A-M`
  - `a-z` becomes `n-z` then `a-m`

**Debugging:**
1. `tr 'A-Za-z'` on its own gave `missing operand`. `tr` needs two lists: what to replace and what to replace it with
2. Ending a line with `|` left the shell waiting for the next command with a `>` prompt

**What I learned:** tr swaps characters one-for-one between two lists.

---

## Bandit Level 12 → Level 13

**Challenge:** The password is stored in `data.txt`, which is a hexdump of a file that has been repeatedly compressed.

**Solution:**
```bash
mkdir /tmp/<my folder>
cd /tmp/<my folder>
cp ~/data.txt .
xxd -r data.txt > data
file data
# then repeat: check the type with file, rename, decompress
mv data data.gz && gzip -d data.gz      # if file says gzip
mv data data.bz2 && bzip2 -d data.bz2   # if file says bzip2
tar -xf <file>                          # if file says tar, then ls -l to see the new file's name
```

**Explanation:**
- The home folder is read-only, so work in a folder under `/tmp`
- `xxd -r` turns the hexdump back into the real binary file
- `file` shows the type at each step instead of trusting the file extension
- gzip needs the right extension before it decompresses. bzip2 works without it, but adds `.out` to the name
- tar is an archive, not compression, so it uses `-x` (extract), not `-d`, and the file inside has its own name. I found `-x` in `tar --help`
- Layers: gzip, bzip2, gzip, tar, tar, bzip2, tar, gzip, then plain text

**Debugging:**
1. `ls` in `/tmp` gave `Permission denied`. Players aren't allowed to list `/tmp`, but you can still go into your own folder
2. `cp data.txt /tmp/<my folder>` from inside `/tmp` gave `cannot stat`. The file was in my home folder, so I went back home with `cd` and copied it from there
3. `xxd -r data.txt` without `> data` printed binary to the screen instead of saving it
4. `mv data > data.gz` created an empty `data.gz`. `>` is a shell redirect, not part of `mv`. The correct form is `mv data data.gz`
5. Renaming to `.bzip2` instead of `.bz2` made bzip2 save the output as `data.bzip2.out`
6. `mv data data.bzip2.out` had the arguments backwards. Then `mv data.txt data.bzip2.out` overwrote my decompressed file with the hexdump, because `mv` doesn't ask before overwriting. I recovered by copying the original from my home folder again and redoing the steps

**What I learned:** mv is old name first, new name second, and it overwrites without asking.

---

## Bandit Level 13 → Level 14

**Challenge:** The password for the next level is stored in a file that only user bandit14 can read. This level gives a private SSH key instead of a password.

**Solution:**
```bash
# on my own computer, after logging out of Bandit
scp -P 2220 bandit13@bandit.labs.overthewire.org:sshkey.private .
chmod 600 sshkey.private
ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220

# now logged in to Bandit as bandit14
cat /etc/bandit_pass/bandit14
```

**Explanation:**
- The `HINT` file says you can't log in from one level to another via localhost, so I had to use the key from my own computer
- `scp` copies the key over SSH. The `.` at the end means save it in the folder I'm in
- `chmod 600` means only I can read and write the key. SSH refuses keys other people could read
- `ssh -i` logs in with the key instead of a password

**Debugging:**
1. `-p 222-` and later `-p 2220~` were both typos, and SSH said `Bad port`
2. Typing the path to the password file without `cat` tried to run the file as a program
3. Using `cat` on the password file as bandit13 gave `Permission denied`, because only bandit14 can read it
4. I forgot the `.` at the end of `scp`, so it just printed the usage message. It needs to know where to save the file
5. `chmod u=rw` left the group with read access, because `u=` only changes my own permissions. `chmod 600` sets all three

**What I learned:** You can log in with a key file instead of a password. The port is -P in scp but -p in ssh.

---

## Bandit Level 14 → Level 15

**Challenge:** Get the next password by sending the current level's password to port `30000` on localhost.

**Solution:**
```bash
telnet localhost 30000
# then paste the bandit14 password and press Enter
```

**Explanation:**
- `localhost` means the computer I'm on, so this has to be run while logged in to the Bandit server, not from my laptop
- `telnet` connects to a port and sends whatever I type
- There's no username because it isn't a login, just a connection to a port
- It replied with the next password, then closed the connection

**Debugging:**
- `telnet localhost -p 30000` gave `invalid option -- 'p'`. `telnet` takes the port straight after the host, without `-p`

**What I learned:** Not every tool uses -p for the port, so check the man page.

---

## Bandit Level 15 → Level 16

**Challenge:** Get the next password by sending the current level's password to port `30001` on localhost, this time using SSL/TLS encryption.

**Solution:**
```bash
openssl s_client -connect localhost:30001
# then paste the bandit15 password and press Enter
```

**Explanation:**
- `telnet` sends plain text, so it can't be used for an encrypted connection
- `openssl s_client` connects to a port using SSL/TLS
- `-connect` takes the host and port together with a `:` between them
- It prints the certificate and connection details first, then waits at `read R BLOCK` for me to type

**Debugging:**
1. `man ssl` wasn't the page I needed. `man openssl` led me to `s_client`, and `man openssl-s_client` had the `-connect` option
2. It showed `verify error: self-signed certificate`, but it had still connected. It means the server made its own certificate instead of getting one from a trusted authority

**What I learned:** openssl s_client is like telnet, but encrypted.

