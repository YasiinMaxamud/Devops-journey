# Challenge 4: Backup Script

## Commands:
```bash
#!/bin/bash

# Ask the user which directory to back up
read -p "Enter source directory: " source_dir

# Stop if the source directory does not exist
if [ ! -d "$source_dir" ]; then
    echo "Directory does not exist"
    exit 1
fi

# Make a backup directory name with the date and time in it
backup_dir="backup_$(date +%Y-%m-%d_%H-%M-%S)"

# Create the backup directory if it doesn't exist
mkdir -p "$backup_dir"

# Copy all .txt files from the source directory into the backup directory
cp "$source_dir"/*.txt "$backup_dir"

# Count the files in the backup directory
count=$(ls "$backup_dir" | wc -l)

echo "Backed up $count files to $backup_dir"
```

## Explanation:
- `read -p "..." source_dir` asks which folder to back up and saves it
- `[ ! -d "$source_dir" ]` is true when the folder doesn't exist, `-d` checks for a directory
- `date +%Y-%m-%d_%H-%M-%S` gives the date and time in a format with no spaces
- `backup_dir="backup_$(date ...)"` joins the text and the date into one folder name
- `mkdir -p "$backup_dir"` creates the backup folder
- `cp "$source_dir"/*.txt` copies only the .txt files, `cp` keeps the originals where `mv` would move them
- `ls "$backup_dir" | wc -l` lists the backed up files and counts the lines

## Result:
```
$ mkdir testdir
$ touch testdir/one.txt testdir/two.txt testdir/notes.log
$ bash "Bash Game"
Enter source directory: testdir
Backed up 2 files to backup_2026-12-20_19-28-02
```
- Only the 2 .txt files were copied, notes.log was skipped
- The backup folder has the date and time in its name

## What I learned:
Save the timestamp in a variable once, so every line uses the same folder name.
