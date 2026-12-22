# Bash Scripting

My notes and scripts from the Bash module of my DevOps training with CoderCo. Each challenge has its own file with the script, what each part does, the real output and what I learned.

## Challenges

1. [Calculator](labs/challenge1-calculator.md) - asks for two numbers, does all four operations and stops with an error if you try to divide by 0
2. [File operations](labs/challenge2-file-operations.md) - makes a folder and a file, writes the current date into it and shows the contents
3. [File checker](labs/challenge3-file-checker.md) - asks for a filename, checks it exists, then checks if it's readable, writable and executable
4. [Backup](labs/challenge4-backup.md) - copies all .txt files from a folder into a new backup folder with the date and time in its name, then shows how many were copied

## Key learnings

1. `echo` has to come before `exit 1`, otherwise the script stops before the message shows
2. Variables need quotes, like `"$filename"`, or a name with a space breaks the script
3. `$(( ))` is for maths and `$( )` runs a command, like `$(date)`
4. Saving a timestamp in a variable once means every line uses the same value
5. Bash scripts should be run with `bash` or `./`, not `sh`. One of my practice scripts left `$HOSTNAME` blank when I ran it with `sh`

## A challenge I overcame

My file checker broke when I typed a filename with a space in it. Bash split `Bash File` into two words, so every check gave this error:

```
[: Bash: binary operator expected
```

The script didn't stop either. It carried on and said the file wasn't readable, writable or executable, when the file didn't even exist. Putting quotes around `"$filename"` fixed it, and it now says "File does not exist" and stops.

## Why Bash matters in DevOps

A lot of DevOps work is done on Linux servers and in pipelines, and Bash is already there on most of them. It lets you turn commands you would type by hand into a script that runs the same way every time, for things like backups, checks and deployments.
