# Conditionals & Loops

## If Statements

### Basic If

```bash
# Single condition
if [ condition ]; then
    # commands
fi

# Example
age=25
if [ $age -ge 18 ]; then
    echo "You are an adult"
fi

# Modern syntax (recommended)
if [[ $age -ge 18 ]]; then
    echo "You are an adult"
fi
```

### If-Else

```bash
age=15

if [ $age -ge 18 ]; then
    echo "You are an adult"
else
    echo "You are a minor"
fi
```

### If-Elif-Else

```bash
score=85

if [ $score -ge 90 ]; then
    echo "Grade: A"
elif [ $score -ge 80 ]; then
    echo "Grade: B"
elif [ $score -ge 70 ]; then
    echo "Grade: C"
elif [ $score -ge 60 ]; then
    echo "Grade: D"
else
    echo "Grade: F"
fi
```

### Nested If

```bash
age=25
has_license=true

if [ $age -ge 18 ]; then
    if [ "$has_license" = "true" ]; then
        echo "You can drive"
    else
        echo "You need a license"
    fi
else
    echo "You are too young to drive"
fi
```

### One-liner If

```bash
# Short form
[ condition ] && echo "True" || echo "False"

# Ternary-like
result=$( [ $age -ge 18 ] && echo "adult" || echo "minor" )

# With command
[ -f file.txt ] && cat file.txt || echo "File not found"
```

## Test Operators

### File Test Operators

```bash
# File existence and type
[ -e file ]    # File exists
[ -f file ]    # Regular file exists
[ -d dir ]     # Directory exists
[ -L link ]    # Symbolic link exists
[ -p pipe ]    # Named pipe exists
[ -S socket ]  # Socket exists
[ -b file ]    # Block device
[ -c file ]    # Character device

# File permissions
[ -r file ]    # Readable
[ -w file ]    # Writable
[ -x file ]    # Executable
[ -u file ]    # SUID bit set
[ -g file ]    # SGID bit set
[ -k file ]    # Sticky bit set

# File properties
[ -s file ]    # File size > 0
[ -t fd ]      # File descriptor is terminal

# File comparison
[ file1 -nt file2 ]  # file1 newer than file2
[ file1 -ot file2 ]  # file1 older than file2
[ file1 -ef file2 ]  # Same file (hard link)
```

### String Test Operators

```bash
str1="hello"
str2="world"

# String comparison
[ "$str1" = "$str2" ]     # Equal
[ "$str1" != "$str2" ]    # Not equal
[ -z "$str1" ]            # String is empty
[ -n "$str1" ]            # String is not empty

# Modern syntax (supports pattern matching)
[[ $str1 == $str2 ]]      # Equal
[[ $str1 != $str2 ]]      # Not equal
[[ $str1 < $str2 ]]       # Less than (alphabetically)
[[ $str1 > $str2 ]]       # Greater than
[[ $str1 == h* ]]         # Pattern matching
[[ $str1 =~ ^h.* ]]       # Regex matching
```

### Numeric Test Operators

```bash
num1=10
num2=20

# Comparison
[ $num1 -eq $num2 ]    # Equal
[ $num1 -ne $num2 ]    # Not equal
[ $num1 -lt $num2 ]    # Less than
[ $num1 -le $num2 ]    # Less than or equal
[ $num1 -gt $num2 ]    # Greater than
[ $num1 -ge $num2 ]    # Greater than or equal

# Modern arithmetic comparison
(( num1 == num2 ))
(( num1 != num2 ))
(( num1 < num2 ))
(( num1 <= num2 ))
(( num1 > num2 ))
(( num1 >= num2 ))
```

### Logical Operators

```bash
# AND
[ condition1 ] && [ condition2 ]
[[ condition1 && condition2 ]]
[ condition1 -a condition2 ]  # Old syntax, avoid

# OR
[ condition1 ] || [ condition2 ]
[[ condition1 || condition2 ]]
[ condition1 -o condition2 ]  # Old syntax, avoid

# NOT
! [ condition ]
[[ ! condition ]]

# Examples
if [[ $age -ge 18 && $age -le 65 ]]; then
    echo "Working age"
fi

if [[ $day == "Saturday" || $day == "Sunday" ]]; then
    echo "Weekend"
fi

if [[ ! -f file.txt ]]; then
    echo "File does not exist"
fi
```

## Case Statements

### Basic Case

```bash
fruit="apple"

case $fruit in
    apple)
        echo "It's an apple"
        ;;
    banana)
        echo "It's a banana"
        ;;
    cherry)
        echo "It's a cherry"
        ;;
    *)
        echo "Unknown fruit"
        ;;
esac
```

### Multiple Patterns

```bash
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

### Pattern Matching

```bash
filename="document.pdf"

case $filename in
    *.txt)
        echo "Text file"
        ;;
    *.pdf)
        echo "PDF file"
        ;;
    *.jpg|*.png|*.gif)
        echo "Image file"
        ;;
    [0-9]*)
        echo "Starts with a number"
        ;;
    *)
        echo "Unknown file type"
        ;;
esac
```

### Fall-through with ;;&

```bash
# Bash 4+: Continue matching after match
value=5

case $value in
    [0-9])
        echo "Single digit"
        ;;&
    [0-5])
        echo "Between 0 and 5"
        ;;&
    5)
        echo "Exactly 5"
        ;;
esac
# Output:
# Single digit
# Between 0 and 5
# Exactly 5
```

## For Loops

### Iterate Over List

```bash
# List of items
for item in apple banana cherry; do
    echo $item
done

# With variables
fruits="apple banana cherry"
for fruit in $fruits; do
    echo $fruit
done
```

### Iterate Over Range

```bash
# Sequence
for i in {1..5}; do
    echo "Number: $i"
done

# Step
for i in {0..10..2}; do
    echo $i  # 0 2 4 6 8 10
done

# Reverse
for i in {5..1}; do
    echo $i
done

# Using seq (older systems)
for i in $(seq 1 5); do
    echo $i
done
```

### C-style For Loop

```bash
# C-style syntax
for ((i=0; i<5; i++)); do
    echo "Count: $i"
done

# Multiple variables
for ((i=0, j=10; i<5; i++, j--)); do
    echo "i=$i, j=$j"
done
```

### Iterate Over Files

```bash
# All files in directory
for file in *; do
    echo "File: $file"
done

# Specific pattern
for file in *.txt; do
    echo "Text file: $file"
done

# Recursive (Bash 4+)
shopt -s globstar
for file in **/*.txt; do
    echo $file
done
```

### Iterate Over Command Output

```bash
# Using command substitution
for user in $(cat /etc/passwd | cut -d: -f1); do
    echo "User: $user"
done

# Better: while read loop
while IFS= read -r user; do
    echo "User: $user"
done < <(cut -d: -f1 /etc/passwd)
```

### Iterate Over Array

```bash
arr=("apple" "banana" "cherry")

# Elements
for item in "${arr[@]}"; do
    echo $item
done

# Indices and elements
for i in "${!arr[@]}"; do
    echo "Index $i: ${arr[$i]}"
done
```

## While Loops

### Basic While

```bash
count=1

while [ $count -le 5 ]; do
    echo "Count: $count"
    ((count++))
done
```

### While True (Infinite Loop)

```bash
while true; do
    echo "Press Ctrl+C to stop"
    sleep 1
done

# Alternative
while :; do
    echo "Running..."
    sleep 1
done
```

### Read File Line by Line

```bash
# Method 1
while IFS= read -r line; do
    echo "Line: $line"
done < file.txt

# Method 2: Process substitution
while IFS= read -r line; do
    echo "Line: $line"
done < <(cat file.txt)

# With line numbers
line_num=0
while IFS= read -r line; do
    ((line_num++))
    echo "$line_num: $line"
done < file.txt
```

### While with Multiple Conditions

```bash
count=0
max=10

while [[ $count -lt $max && $running == true ]]; do
    echo $count
    ((count++))
done
```

## Until Loops

```bash
# Runs until condition becomes true
count=0

until [ $count -ge 5 ]; do
    echo "Count: $count"
    ((count++))
done

# Wait for file
until [ -f /tmp/ready ]; do
    echo "Waiting for file..."
    sleep 1
done
```

## Loop Control

### Break

```bash
# Exit loop
for i in {1..10}; do
    if [ $i -eq 5 ]; then
        break
    fi
    echo $i
done  # Output: 1 2 3 4

# Break out of nested loops
for i in {1..3}; do
    for j in {1..3}; do
        if [ $j -eq 2 ]; then
            break 2  # Break out of both loops
        fi
        echo "i=$i, j=$j"
    done
done
```

### Continue

```bash
# Skip to next iteration
for i in {1..5}; do
    if [ $i -eq 3 ]; then
        continue
    fi
    echo $i
done  # Output: 1 2 4 5

# In nested loops
for i in {1..3}; do
    for j in {1..3}; do
        if [ $j -eq 2 ]; then
            continue 2  # Continue outer loop
        fi
        echo "i=$i, j=$j"
    done
done
```

## Select Statement

```bash
# Interactive menu
PS3="Choose an option: "
options=("Option 1" "Option 2" "Option 3" "Quit")

select opt in "${options[@]}"; do
    case $opt in
        "Option 1")
            echo "You chose Option 1"
            ;;
        "Option 2")
            echo "You chose Option 2"
            ;;
        "Option 3")
            echo "You chose Option 3"
            ;;
        "Quit")
            break
            ;;
        *)
            echo "Invalid option"
            ;;
    esac
done
```

## Short-circuit Evaluation

```bash
# AND: Execute second if first succeeds
mkdir test && cd test

# OR: Execute second if first fails
rm file.txt || echo "File doesn't exist"

# Combined
command1 && command2 || command3

# Example: Create and edit file
touch file.txt && vim file.txt || echo "Failed to create file"
```

## Good to Know

- Use `[[` instead of `[` for better string handling and pattern matching
- Always quote variables in test conditions: `[[ "$var" == "value" ]]`
- `[[` is a bash keyword, `[` is a command (test)
- For numeric comparison, `(( ))` is cleaner than `-eq`, `-lt`, etc.
- Case statements are often more readable than multiple if-elif
- `break` and `continue` can take a number to break/continue multiple nested loops
- While reading files, use `IFS=` to preserve leading/trailing whitespace
- `while read` is safer than `for` when dealing with filenames with spaces
- The `select` statement is useful for creating interactive menus
- Short-circuit evaluation (`&&` and `||`) can replace simple if statements
- Use `shopt -s globstar` to enable `**` for recursive file matching

## References

- [Bash Manual - Conditional Constructs](https://www.gnu.org/software/bash/manual/html_node/Conditional-Constructs.html)
- [Bash Manual - Looping Constructs](https://www.gnu.org/software/bash/manual/html_node/Looping-Constructs.html)
- [Advanced Bash-Scripting Guide - Tests](https://tldp.org/LDP/abs/html/tests.html)
- [Bash Guide - Conditional Blocks](https://mywiki.wooledge.org/BashGuide/TestsAndConditionals)
- [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html)

---

**Next Section**: [Error Handling](014-error-handling.md)

---

**Generated by AI**: Claude Sonnet 4.5  
**Created at**: 2026-01-23 00:00
