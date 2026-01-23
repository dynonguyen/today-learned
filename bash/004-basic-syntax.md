# Basic Syntax

## Script Structure

```bash
#!/bin/bash
# Script description
# Author: Your Name
# Date: 2026-01-23

# Script content here
echo "Hello, World!"
```

## Comments

```bash
# Single line comment

# Multi-line approach
# Line 1 of comment
# Line 2 of comment

: '
Multi-line comment block
This is a way to do multi-line comments
Though not officially supported
'

# Inline comment
echo "Hello"  # This prints Hello
```

## Basic Commands

```bash
# Print to console
echo "Hello, World!"
printf "Hello, %s!\n" "World"

# Variables
name="John"
echo "Hello, $name"

# Command execution
ls -la
pwd
date
```

## Statement Termination

```bash
# Newline terminates a statement
echo "Line 1"
echo "Line 2"

# Semicolon separates statements on same line
echo "Line 1"; echo "Line 2"

# Backslash continues to next line
echo "This is a very long \
line that continues"

# Pipelines
ls -l | grep "txt"
```

## Variable Assignment

```bash
# No spaces around =
name="value"
count=42

# Wrong syntax (will cause error)
# name = "value"    # Error: command 'name' not found

# Using command output
current_date=$(date +%Y-%m-%d)
files=$(ls)

# Read from user input
read -p "Enter name: " username
```

## Variable Usage

```bash
name="John"

# Simple usage
echo $name

# Preferred (with braces)
echo ${name}

# Concatenation
full_name="${name} Doe"

# In strings
echo "Hello, ${name}!"

# Default values
echo "${undefined_var:-default}"  # Returns "default"
echo "${name:-default}"           # Returns "John"
```

## Command Substitution

```bash
# Modern syntax (preferred)
current_dir=$(pwd)
file_count=$(ls | wc -l)

# Old syntax (deprecated)
current_dir=`pwd`
file_count=`ls | wc -l`

# Nested substitution (only works with $())
result=$(echo "Path: $(pwd)")
```

## Arithmetic

```bash
# Arithmetic expansion
result=$((5 + 3))
echo $((10 * 2))

# Increment/decrement
count=0
((count++))
((count += 5))
echo $count  # 6

# let command
let "result = 5 + 3"
let "result++"

# expr command (old style)
result=$(expr 5 + 3)
```

## Conditionals

### If Statements

```bash
# Basic if
if [ $count -gt 10 ]; then
    echo "Greater than 10"
fi

# If-else
if [ $count -eq 10 ]; then
    echo "Equal to 10"
else
    echo "Not equal to 10"
fi

# If-elif-else
if [ $count -lt 10 ]; then
    echo "Less than 10"
elif [ $count -eq 10 ]; then
    echo "Equal to 10"
else
    echo "Greater than 10"
fi

# Modern test syntax (recommended)
if [[ $name == "John" ]]; then
    echo "Hello, John!"
fi

# One-liner
if [ -f "file.txt" ]; then echo "File exists"; fi
```

### Case Statements

```bash
case $variable in
    pattern1)
        echo "Matches pattern1"
        ;;
    pattern2|pattern3)
        echo "Matches pattern2 or pattern3"
        ;;
    *)
        echo "Default case"
        ;;
esac

# Example with user input
read -p "Enter (y/n): " answer
case $answer in
    y|Y|yes|YES)
        echo "You said yes"
        ;;
    n|N|no|NO)
        echo "You said no"
        ;;
    *)
        echo "Invalid input"
        ;;
esac
```

## Loops

### For Loops

```bash
# Iterate over list
for item in apple banana cherry; do
    echo $item
done

# Iterate over range
for i in {1..5}; do
    echo "Number: $i"
done

# Iterate over files
for file in *.txt; do
    echo "Processing: $file"
done

# C-style for loop
for ((i=0; i<5; i++)); do
    echo "Count: $i"
done

# Iterate over array
fruits=("apple" "banana" "cherry")
for fruit in "${fruits[@]}"; do
    echo $fruit
done
```

### While Loops

```bash
# Basic while loop
count=0
while [ $count -lt 5 ]; do
    echo "Count: $count"
    ((count++))
done

# Read file line by line
while IFS= read -r line; do
    echo "Line: $line"
done < file.txt

# Infinite loop
while true; do
    echo "Press Ctrl+C to stop"
    sleep 1
done

# While with multiple conditions
while [[ $count -lt 10 && $running == true ]]; do
    echo $count
    ((count++))
done
```

### Until Loops

```bash
# Runs until condition is true
count=0
until [ $count -ge 5 ]; do
    echo "Count: $count"
    ((count++))
done
```

### Loop Control

```bash
# break - exit loop
for i in {1..10}; do
    if [ $i -eq 5 ]; then
        break
    fi
    echo $i
done

# continue - skip to next iteration
for i in {1..5}; do
    if [ $i -eq 3 ]; then
        continue
    fi
    echo $i
done  # Outputs: 1 2 4 5
```

## Operators

### Comparison Operators (Numbers)

```bash
[ $a -eq $b ]  # Equal
[ $a -ne $b ]  # Not equal
[ $a -lt $b ]  # Less than
[ $a -le $b ]  # Less than or equal
[ $a -gt $b ]  # Greater than
[ $a -ge $b ]  # Greater than or equal
```

### Comparison Operators (Strings)

```bash
[ "$a" = "$b" ]   # Equal
[ "$a" != "$b" ]  # Not equal
[ -z "$a" ]       # String is empty
[ -n "$a" ]       # String is not empty

# Modern syntax (recommended)
[[ $a == $b ]]    # Equal
[[ $a != $b ]]    # Not equal
[[ $a < $b ]]     # Less than (alphabetically)
[[ $a > $b ]]     # Greater than (alphabetically)
```

### File Test Operators

```bash
[ -e file ]  # File exists
[ -f file ]  # Is regular file
[ -d file ]  # Is directory
[ -L file ]  # Is symbolic link
[ -r file ]  # Is readable
[ -w file ]  # Is writable
[ -x file ]  # Is executable
[ -s file ]  # File size > 0

# Compare file modification times
[ file1 -nt file2 ]  # file1 is newer than file2
[ file1 -ot file2 ]  # file1 is older than file2
```

### Logical Operators

```bash
# AND
[ $a -gt 0 ] && [ $a -lt 10 ]
[[ $a -gt 0 && $a -lt 10 ]]

# OR
[ $a -eq 0 ] || [ $a -eq 1 ]
[[ $a -eq 0 || $a -eq 1 ]]

# NOT
[ ! -f file ]
[[ ! -f file ]]
```

## Grouping Commands

```bash
# Execute in subshell (variables don't persist)
(cd /tmp; pwd)
echo $PWD  # Original directory

# Execute in current shell
{ cd /tmp; pwd; }
echo $PWD  # Now in /tmp

# Conditional execution
command1 && command2  # Execute command2 if command1 succeeds
command1 || command2  # Execute command2 if command1 fails

# Examples
mkdir test && cd test
rm file.txt || echo "File doesn't exist"
```

## Quoting

```bash
# Single quotes - literal string
echo 'Value: $HOME'  # Output: Value: $HOME

# Double quotes - variable expansion
echo "Value: $HOME"  # Output: Value: /home/user

# No quotes - word splitting and globbing
files=$(ls)
echo $files    # Word splitting applied
echo "$files"  # Preserves formatting

# Escaping
echo "Price: \$5"
echo "Line 1\nLine 2"  # Doesn't interpret \n
echo $'Line 1\nLine 2'  # Interprets \n
```

## Special Parameters

```bash
$0    # Script name
$1-$9 # Positional parameters (arguments)
$#    # Number of arguments
$@    # All arguments (as separate words)
$*    # All arguments (as single word)
$$    # Current process ID
$?    # Exit status of last command
$!    # PID of last background process
$_    # Last argument of previous command

# Example script
#!/bin/bash
echo "Script name: $0"
echo "First argument: $1"
echo "All arguments: $@"
echo "Number of arguments: $#"
echo "Process ID: $$"
```

## Good to Know

- Bash is `whitespace-sensitive` around operators (e.g., `=`, `[`, `]`)
- Always `quote variables` to prevent word splitting: `"$variable"`
- Use `[[` instead of `[` for conditionals in bash - it's more powerful and handles empty variables better
- The `$()` syntax for command substitution is preferred over backticks because it can nest
- Arithmetic can be done with `$(())` which is faster than calling external commands like `expr`
- `case` statements are often more readable than multiple `if-elif` statements
- Always use `#!/bin/bash` instead of `#!/bin/sh` if you use bash-specific features
- The semicolon `;` is a command terminator, not a separator like in other languages
- Variables in bash are untyped (they're all strings), but can be treated as integers in arithmetic contexts

## References

- [Bash Manual - Shell Grammar](https://www.gnu.org/software/bash/manual/html_node/Shell-Syntax.html)
- [Bash Guide for Beginners - Basics](https://tldp.org/LDP/Bash-Beginners-Guide/html/sect_02_01.html)
- [Advanced Bash-Scripting Guide - Basics](https://tldp.org/LDP/abs/html/basics.html)
- [ShellCheck - Script Analysis Tool](https://www.shellcheck.net/)
- [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html)

---

**Next Section**: [Printing & Logging](005-printing-logging.md)

---

**Generated by AI**: Claude Sonnet 4.5  
**Created at**: 2026-01-23 00:00
