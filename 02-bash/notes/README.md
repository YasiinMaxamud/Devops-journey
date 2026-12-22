# Bash Notes

What I covered in the Bash module before doing the challenges. The first part is my practice scripts, the second part is short examples of the other topics.

## Practice scripts

### greet.sh

```bash
#!/bin/bash

# Greet the user and show the machine name
echo "Hello, $USER! Welcome to $HOSTNAME."
```

- `$USER` is the logged in user and `$HOSTNAME` is the machine name

Result with `bash greet.sh`:
```
Hello, yasiin! Welcome to LAPTOP-6RHC00RA.
```
- With `sh greet.sh` the machine name was blank, it ended in `Welcome to .`

**What I learned:** run Bash scripts with `bash` or `./`, not `sh`. It's a different shell and doesn't set everything Bash does.

### var.sh

```bash
#!/bin/bash

# Store three fruits in an array and print them all
fruits=("apple" "banana" "orange")
echo "${fruits[@]}"
```

- `fruits=( )` makes an array
- `"${fruits[@]}"` gets every item, `$fruits` only gets the first

Result:
```
apple banana orange
```
- My first try had commas between the items and only printed `apple,`

**What I learned:** arrays use spaces between items, not commas.

### arithmetic.sh

```bash
#!/bin/bash

# Get length and width from the command line
length=$1
width=$2

# Work out area and perimeter
area=$((length * width))
perimeter=$((2 * (length + width)))

echo "Area: $area"
echo "Perimeter: $perimeter"
```

- `$1` and `$2` are the values typed after the script name
- `$(( ))` does the maths

Result with `./arithmetic.sh 5 8`:
```
Area: 40
Perimeter: 26
```
- With no values typed, both came out as 0

**What I learned:** scripts that use `$1` and `$2` need values after the script name.

### if.sh

```bash
#!/bin/bash

# Check the name and greet Alice
name="Alice"

if [ "$name" == "Alice" ]; then
    echo "Hello, Alice"
fi
```

- `==` checks if two pieces of text match
- `fi` closes the if

Result:
```
Hello, Alice
```
- My first try gave ``line 6: [: missing `]'``

**What I learned:** `[` and `]` need a space on both sides.

## Other topics

### Checks

- Numbers: `-eq` equal, `-ne` not equal, `-gt` greater than, `-ge` greater or equal, `-lt` less than, `-le` less or equal
- Files: `-f` file exists, `-d` directory exists, `-r` readable, `-w` writable, `-x` executable
- `&&` runs the next command if the first worked, `||` runs it if the first failed

### Loops

```bash
# for loop, goes through a list
for fruit in apple banana orange; do
    echo "$fruit"
done

# while loop, runs until the check is false
count=1
while [ "$count" -le 3 ]; do
    echo "$count"
    ((count++))
done
```

- `break` leaves the loop, `continue` skips to the next round
- Without `((count++))` the while loop never ends

### Functions

```bash
greet() {
    local name=$1
    echo "Hello, $name"
}

greet "Yasiin"
```

- `$1` inside a function is the function's own argument, not the script's
- `local` keeps the variable inside the function
- `$#` is how many arguments there are, `$@` is all of them, `$0` is the script name

### Error handling

- `$?` is the exit code of the last command, 0 means it worked
- `exit 1` stops the script with an error
- `set -e` stops the script when a command fails
- `set -u` stops it if a variable was never set
- `set -x` prints each command as it runs, useful for debugging

```bash
# Stop if git isn't installed
if ! command -v git > /dev/null; then
    echo "git is not installed"
    exit 1
fi
```

### Reading and writing files

```bash
# Add a line to a file
echo "first line" >> notes.txt

# Read a file line by line
while IFS= read -r line; do
    echo "$line"
done < notes.txt

# Get a file's checksum
md5sum notes.txt
```

- `>` replaces what's in the file, `>>` adds to the end
- Two files with the same checksum have the same contents
