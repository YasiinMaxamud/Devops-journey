# Challenge 1: Basic Arithmetic Calculator

## Commands:
```bash
#!/bin/bash

# Ask the user for two numbers
read -p "Enter the first number: " num1
read -p "Enter the second number: " num2

# Addition, subtraction and multiplication
echo "Addition: $num1 + $num2 = $((num1 + num2))"
echo "Subtraction: $num1 - $num2 = $((num1 - num2))"
echo "Multiplication: $num1 * $num2 = $((num1 * num2))"

# Stop before dividing if the second number is 0
if [ "$num2" -eq 0 ]; then
    echo "Division by 0 not possible"
    exit 1
fi

# Division
echo "Division: $num1 / $num2 = $((num1 / num2))"
```

## Explanation:
- `#!/bin/bash` tells the system to run the script with Bash
- `read -p "..." num1` shows a message and saves what the user types into `num1`
- `$(( ))` does the maths, for example `$((num1 + num2))`
- `echo` prints each result
- `if [ "$num2" -eq 0 ]` checks if the second number is 0
- `exit 1` stops the script with an error code, so the division line never runs
- `fi` closes the if statement

## Result:
```
Enter the first number: 4
Enter the second number: 5
Addition: 4 + 5 = 9
Subtraction: 4 - 5 = -1
Multiplication: 4 * 5 = 20
Division: 4 / 5 = 0

Enter the first number: 4
Enter the second number: 0
Addition: 4 + 0 = 4
Subtraction: 4 - 0 = 4
Multiplication: 4 * 0 = 0
Division by 0 not possible
```
- With 4 and 5, all four operations ran
- 4 / 5 gave 0 because Bash only does whole numbers and drops the decimal
- With 0, the script printed the error and stopped before dividing

## What I learned:
The zero check has to come before the division, and the echo has to come before exit 1, otherwise the message never shows.
