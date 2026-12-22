# Challenge 2: File Operations

## Commands:
```bash
#!/bin/bash

# Create a directory called bash_demo (-p stops an error if it already exists)
mkdir -p bash_demo

# Move into the bash_demo directory
cd bash_demo

# Create an empty file called demo.txt
touch demo.txt

# Write a line with today's date into demo.txt ($(date) runs the date command)
echo "The date of the script is $(date)" > demo.txt

# Display what is inside demo.txt
cat demo.txt
```

## Explanation:
- `mkdir -p bash_demo` creates the folder, and `-p` means no error if it's already there
- `cd bash_demo` moves into the folder
- `touch demo.txt` creates an empty file
- `echo "..." > demo.txt` writes the text into the file instead of the screen
- `$(date)` runs the `date` command and puts today's date into the text
- `cat demo.txt` shows what's inside the file

## Result:
```
The date of the script is Sun Dec 20 17:15:43 GMT 2026
```
- The date was filled in automatically when the script ran
- `cat` printed the file's contents

## What I learned:
`$(date)` runs a command and uses its output, while `$date` would look for a variable that doesn't exist and print nothing.
