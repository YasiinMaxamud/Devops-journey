# Linux

My Linux notes and labs. I work in the terminal on my own laptop and on the OverTheWire Bandit server, which I log in to over SSH.

## Folders

- `notes` - notes.md has my general notes, file-system-notes.md is commands for finding and handling files
- `labs` - permissions, processes, text processing and the Bandit levels
- `projects` - scripts and small builds

## What I've covered

**Finding things.** `find` by size, owner and permissions, `grep` to search inside files, and `file` to check what something is before opening it.

**Working with text.** Pipes, `sort`, `uniq`, `tr`, `strings` and `base64`. Also sending errors somewhere else with `2>` so I can see the real output.

**Permissions.** Reading `ls -l` and changing access with `chmod`, using both letters and numbers.

**Archives.** Unpacking gzip, bzip2 and tar files, including one that was compressed several times over.

**Remote access.** Logging in with SSH using a password and then a key, copying files with `scp`, and connecting to ports with `telnet` and `openssl`.

## Things that caught me out

- `mv` overwrites without asking. I lost a file I'd been working on and had to redo the steps
- `&>` hides everything, not just the errors, so I threw away the answer I was looking for
- `chmod u=rw` only changes my own access. The group could still read my SSH key until I used `chmod 600`
- The port is `-p` in `ssh`, `-P` in `scp`, and `telnet` doesn't use a flag for it at all

## Bandit

I've done levels 0 to 15. Each one has the commands I used, why they work and what went wrong on the way. They're in [labs/bandit-levels.md](labs/bandit-levels.md).
