# Data Types

## Overview

Bash is a `weakly typed` language - variables don't have explicit types and are treated as strings by default. However, Bash provides ways to work with different data types through context and special constructs.

## Strings

### String Declaration

```bash
# Basic strings
name="John"
message='Hello, World!'

# Empty string
empty=""

# Multi-line strings
multiline="Line 1
Line 2
Line 3"

# Here documents for long strings
read -r -d '' long_text << 'EOF'
This is a long
multi-line string
with many lines
EOF
```

### String Operations

```bash
text="Hello, World!"

# Concatenation
greeting="Hello"
name="John"
message="${greeting}, ${name}!"

# Length
echo ${#text}  # 13

# Substring
echo ${text:0:5}    # Hello
echo ${text:7}      # World!

# Find and replace
echo ${text/World/Universe}    # Replace first
echo ${text//o/0}              # Replace all 'o' with '0'

# Remove prefix/suffix
filename="archive.tar.gz"
echo ${filename%.gz}     # archive.tar
echo ${filename%.*}      # archive.tar
echo ${filename%%.*}     # archive
echo ${filename#*.}      # tar.gz
echo ${filename##*.}     # gz

# Case conversion (Bash 4+)
echo ${text^^}    # HELLO, WORLD! (uppercase)
echo ${text,,}    # hello, world! (lowercase)
echo ${text^}     # Hello, World! (first char upper)
```

### String Comparison

```bash
str1="hello"
str2="world"

# Equality
if [ "$str1" = "$str2" ]; then
    echo "Equal"
fi

# Inequality
if [ "$str1" != "$str2" ]; then
    echo "Not equal"
fi

# Modern syntax (recommended)
if [[ $str1 == $str2 ]]; then
    echo "Equal"
fi

# Pattern matching
if [[ $str1 == h* ]]; then
    echo "Starts with h"
fi

# Alphabetical comparison
if [[ $str1 < $str2 ]]; then
    echo "$str1 comes before $str2"
fi

# Check if empty
if [ -z "$str1" ]; then
    echo "String is empty"
fi

# Check if not empty
if [ -n "$str1" ]; then
    echo "String is not empty"
fi
```

## Integers

### Integer Operations

```bash
# Declare as integer
declare -i count=10

# Arithmetic operations
result=$((5 + 3))      # Addition
result=$((10 - 4))     # Subtraction
result=$((6 * 7))      # Multiplication
result=$((20 / 4))     # Division
result=$((17 % 5))     # Modulo
result=$((2 ** 8))     # Exponentiation

# With variables
a=10
b=3
sum=$((a + b))
product=$((a * b))
quotient=$((a / b))
remainder=$((a % b))

# Increment/decrement
count=0
((count++))      # count = 1
((count--))      # count = 0
((count += 5))   # count = 5
((count -= 2))   # count = 3
((count *= 2))   # count = 6
((count /= 3))   # count = 2
```

### Integer Comparison

```bash
num1=10
num2=20

# Comparison operators
[ $num1 -eq $num2 ]  # Equal
[ $num1 -ne $num2 ]  # Not equal
[ $num1 -lt $num2 ]  # Less than
[ $num1 -le $num2 ]  # Less than or equal
[ $num1 -gt $num2 ]  # Greater than
[ $num1 -ge $num2 ]  # Greater than or equal

# Modern arithmetic comparison
(( num1 == num2 ))
(( num1 != num2 ))
(( num1 < num2 ))
(( num1 <= num2 ))
(( num1 > num2 ))
(( num1 >= num2 ))

# Examples
if [ $num1 -lt $num2 ]; then
    echo "$num1 is less than $num2"
fi

if (( num1 < num2 )); then
    echo "$num1 is less than $num2"
fi
```

### Number Bases

```bash
# Different bases
decimal=42
binary=$((2#101010))      # Binary (base 2)
octal=$((8#52))           # Octal (base 8)
hexadecimal=$((16#2A))    # Hexadecimal (base 16)

echo $decimal      # 42
echo $binary       # 42
echo $octal        # 42
echo $hexadecimal  # 42

# Convert to different bases
num=42
echo "Binary: $((2#$(echo "obase=2; $num" | bc)))"
printf "Hex: %x\n" $num
printf "Octal: %o\n" $num
```

## Floating Point

Bash doesn't natively support floating-point arithmetic. Use `bc` or `awk` for decimal calculations.

### Using bc

```bash
# Basic operations
result=$(echo "scale=2; 10 / 3" | bc)
echo $result  # 3.33

# With variables
a=10.5
b=3.2
sum=$(echo "scale=2; $a + $b" | bc)
product=$(echo "scale=2; $a * $b" | bc)

# Mathematical functions
sqrt=$(echo "scale=2; sqrt(16)" | bc)
power=$(echo "scale=2; 2 ^ 8" | bc)

# More complex calculations
pi=$(echo "scale=10; 4*a(1)" | bc -l)
echo $pi  # 3.1415926535
```

### Using awk

```bash
# Basic operations
result=$(awk "BEGIN {print 10 / 3}")
echo $result  # 3.33333

# With variables
a=10.5
b=3.2
sum=$(awk "BEGIN {print $a + $b}")
product=$(awk "BEGIN {print $a * $b}")

# Rounding
rounded=$(awk "BEGIN {printf \"%.2f\", 10/3}")
echo $rounded  # 3.33
```

### Float Comparison

```bash
# Compare floating point numbers
compare_float() {
    awk -v n1="$1" -v n2="$2" 'BEGIN {
        if (n1 < n2) exit 0
        else exit 1
    }'
}

if compare_float 3.14 3.15; then
    echo "3.14 is less than 3.15"
fi
```

## Booleans

Bash doesn't have a native boolean type. Use integers (0 for true, non-zero for false) or strings.

### Boolean Values

```bash
# Using integers (0 = true/success, non-zero = false/failure)
true_val=0
false_val=1

if [ $true_val -eq 0 ]; then
    echo "True condition"
fi

# Using strings
enabled="true"
disabled="false"

if [ "$enabled" = "true" ]; then
    echo "Enabled"
fi

# Using built-in commands
true   # Always returns 0 (success)
false  # Always returns 1 (failure)

if true; then
    echo "This runs"
fi

if ! false; then
    echo "This also runs"
fi
```

### Boolean Operations

```bash
# Logical AND
if [ condition1 ] && [ condition2 ]; then
    echo "Both conditions true"
fi

# Logical OR
if [ condition1 ] || [ condition2 ]; then
    echo "At least one condition true"
fi

# Logical NOT
if ! [ condition ]; then
    echo "Condition is false"
fi

# With double brackets (recommended)
if [[ condition1 && condition2 ]]; then
    echo "Both conditions true"
fi

if [[ condition1 || condition2 ]]; then
    echo "At least one condition true"
fi

if [[ ! condition ]]; then
    echo "Condition is false"
fi
```

## Arrays

See [008-arrays.md](008-arrays.md) for detailed array documentation.

### Indexed Arrays

```bash
# Declaration
fruits=("apple" "banana" "cherry")

# Access
echo ${fruits[0]}      # apple
echo ${fruits[1]}      # banana

# All elements
echo ${fruits[@]}
echo ${fruits[*]}

# Array length
echo ${#fruits[@]}     # 3

# Add elements
fruits+=("date")
fruits[4]="elderberry"
```

### Associative Arrays (Bash 4+)

```bash
# Declaration
declare -A person

# Assignment
person[name]="John"
person[age]=30
person[city]="New York"

# Access
echo ${person[name]}   # John

# All keys
echo ${!person[@]}

# All values
echo ${person[@]}

# Length
echo ${#person[@]}
```

## Null and Undefined

```bash
# Unset variable
unset var
[ -z "$var" ] && echo "var is unset or empty"

# Empty string
var=""
[ -z "$var" ] && echo "var is empty"

# Check if variable is set
if [ -z ${var+x} ]; then
    echo "var is unset"
else
    echo "var is set"
fi

# Set variable if unset
: ${var:="default"}

# Parameter expansion
echo ${var:-"default"}  # Use default if unset/empty
echo ${var:="default"}  # Assign default if unset/empty
echo ${var:?"error"}    # Error if unset/empty
```

## Type Checking

```bash
# Check if variable is integer
is_integer() {
    [[ $1 =~ ^-?[0-9]+$ ]]
}

# Check if variable is float
is_float() {
    [[ $1 =~ ^-?[0-9]*\.?[0-9]+$ ]]
}

# Check if variable is alphanumeric
is_alnum() {
    [[ $1 =~ ^[a-zA-Z0-9]+$ ]]
}

# Examples
is_integer "123" && echo "It's an integer"
is_float "3.14" && echo "It's a float"
is_alnum "abc123" && echo "It's alphanumeric"
```

## Type Conversion

```bash
# String to integer
str="123"
num=$((str))
echo $num  # 123

# Integer to string
num=123
str="$num"
echo $str  # "123"

# Using printf for formatting
num=42
hex=$(printf "%x" $num)
octal=$(printf "%o" $num)
echo "Hex: $hex, Octal: $octal"

# String to array
text="one two three"
IFS=' ' read -ra array <<< "$text"
echo ${array[0]}  # one

# Array to string
array=("one" "two" "three")
text="${array[*]}"
echo $text  # one two three
```

## Good to Know

- Bash variables are `untyped` - they're stored as strings but interpreted based on context
- In arithmetic contexts `$(())`, variables are treated as integers
- Division in bash is `integer division` - use `bc` or `awk` for floating point
- The exit status convention: `0` means success/true, `non-zero` means failure/false
- Always `quote variables` in test conditions to handle empty strings correctly
- Use `[[ ]]` instead of `[ ]` for better string handling and pattern matching
- Bash 4.0+ supports `associative arrays`, but macOS ships with Bash 3.2 by default
- Regular expressions can be matched using `[[ $var =~ pattern ]]`
- The `declare` command can add attributes to variables (`-i` for integer, `-a` for array, `-A` for associative array)
- String comparison uses `=` or `==`, while numeric comparison uses `-eq`, `-lt`, etc.

## References

- [Bash Manual - Shell Arithmetic](https://www.gnu.org/software/bash/manual/html_node/Shell-Arithmetic.html)
- [Bash Manual - Arrays](https://www.gnu.org/software/bash/manual/html_node/Arrays.html)
- [Advanced Bash-Scripting Guide - Variables Revisited](https://tldp.org/LDP/abs/html/variables2.html)
- [Bash Guide - Parameters and Expansion](https://mywiki.wooledge.org/BashGuide/Parameters)
- [BC Manual](https://www.gnu.org/software/bc/manual/html_mono/bc.html)

---

**Next Section**: [Arrays](008-arrays.md)

---

**Generated by AI**: Claude Sonnet 4.5  
**Created at**: 2026-01-23 00:00
