# Challenge 3: File Checker with Permissions

## Commands:
```bash
#!/bin/bash

# Ask the user for a filename
read -p "Enter filename:" filename

# Stop if the file does not exist
if [ ! -f "$filename" ]; then
    echo "File does not exist"
    exit 1
fi

# Check if the file is readable
if [ -r "$filename" ]; then
    echo "File is readable"
else
    echo "File is not readable"
fi

# Check if the file is writable
if [ -w "$filename" ]; then
    echo "File is writeable"
else
    echo "File is not writeable"
fi

# Check if the file is executable
if [ -x "$filename" ]; then
    echo "File is executable"
else
    echo "File is not executable"
fi
```

## Explanation:
- `read -p "..." filename` asks for a filename and saves it (no `$` when storing a value)
- `[ ! -f "$filename" ]` is true when the file does not exist, `!` means "not"
- `echo` then `exit 1` prints the error and stops the script, echo has to come first
- `-r`, `-w` and `-x` check if the file is readable, writable and executable
- `else` prints the "not" message when a check is false
- `"$filename"` in quotes keeps a name with a space as one word

## Result:
Without quotes around `$filename`:
```
Enter filename:Bash File
Bash Game: line 5: [: Bash: binary operator expected
Bash Game: line 10: [: Bash: binary operator expected
File is not readable
Bash Game: line 16: [: Bash: binary operator expected
File is not writeable
Bash Game: line 22: [: Bash: binary operator expected
File is not executable
```
- Bash split `Bash File` into two words, so every check broke
- The script didn't stop and gave wrong answers instead

With quotes:
```
Enter filename:Bash File
File does not exist

Enter filename:Bash Game
File is readable
File is writeable
File is not executable

$ chmod +x "Bash Game"
Enter filename:Bash Game
File is readable
File is writeable
File is executable
```
- Missing file is caught and the script stops
- After `chmod +x` the same file shows as executable

## What I learned:
Always quote variables like `"$filename"`, because a name with a space breaks the test and the script gives wrong answers without stopping.
