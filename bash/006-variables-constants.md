# Variables & Constants

## Variable Declaration

### Basic Variables

```bash
# No spaces around =
name="John"
age=30
path="/home/user"

# Wrong syntax (causes errors)
# name = "John"    # Error: command 'name' not found
# age= 30          # Error

# Empty variable
empty=""
unset_var=

# Multi-word values require quotes
message="Hello, World!"
```

### Variable Naming Rules

```bash
# Valid variable names
name="value"
first_name="John"
firstName="John"
NAME="value"
_private="value"
var123="value"

# Invalid variable names
# 123var="value"    # Cannot start with number
# first-name="value" # Cannot contain hyphen
# first.name="value" # Cannot contain dot
# @var="value"       # Cannot contain special chars
```

## Variable Usage

### Accessing Variables

```bash
name="John"

# Simple syntax
echo $name

# Braced syntax (preferred)
echo ${name}

# Concatenation
full_name="${name} Doe"
echo "Hello, ${name}!"

# In arithmetic
count=5
echo $((count + 1))
```

### Variable Scope

```bash
# Global variable (accessible in functions)
global_var="I'm global"

function my_function() {
    # Local variable (only in function)
    local local_var="I'm local"
    echo "$global_var"
    echo "$local_var"
}

my_function
echo "$global_var"   # Works
# echo "$local_var"  # Error: variable not set

# Variables in subshells
var="original"
(
    var="changed"
    echo $var  # changed
)
echo $var      # original (unchanged)
```

## Environment Variables

### System Environment Variables

```bash
# Common environment variables
echo $HOME      # User's home directory
echo $USER      # Current username
echo $SHELL     # Current shell path
echo $PATH      # Executable search paths
echo $PWD       # Present working directory
echo $OLDPWD    # Previous working directory
echo $HOSTNAME  # System hostname
echo $LANG      # System language
echo $TERM      # Terminal type

# Process information
echo $$         # Current process ID
echo $PPID      # Parent process ID
echo $?         # Exit status of last command
echo $!         # PID of last background job
```

### Setting Environment Variables

```bash
# Set for current session
export MY_VAR="value"

# Set for single command
MY_VAR="value" command

# Add to PATH
export PATH="$HOME/bin:$PATH"
export PATH="$PATH:/new/path"

# Unset variable
unset MY_VAR

# Make variable read-only
readonly CONSTANT="value"
declare -r CONSTANT="value"

# View all environment variables
env
printenv
declare -x
```

### Configuration Files

```bash
# ~/.bashrc - Non-login interactive shells
export EDITOR=vim
export PATH="$HOME/bin:$PATH"

# ~/.bash_profile or ~/.profile - Login shells
if [ -f ~/.bashrc ]; then
    source ~/.bashrc
fi

# Apply changes
source ~/.bashrc
# or
. ~/.bashrc
```

## Special Variables

### Positional Parameters

```bash
#!/bin/bash
# script.sh

echo "Script name: $0"
echo "First arg: $1"
echo "Second arg: $2"
echo "Third arg: $3"

# All arguments
echo "All args (@): $@"
echo "All args (*): $*"

# Number of arguments
echo "Argument count: $#"

# Shift parameters
shift  # $2 becomes $1, $3 becomes $2, etc.
echo "After shift, first arg: $1"
```

### Special Parameters

```bash
# Process IDs
$$    # Current shell PID
$!    # Last background process PID
$PPID # Parent process ID

# Exit status
$?    # Exit code of last command

# Examples
ls /nonexistent
echo $?  # Non-zero (error)

ls /home
echo $?  # 0 (success)

# Last argument
$_    # Last argument of previous command
```

## Variable Manipulation

### Default Values

```bash
# Use default if unset
echo "${var:-default}"

# Assign default if unset
echo "${var:=default}"
echo $var  # Now set to "default"

# Error if unset
echo "${var:?Variable not set}"

# Use alternative if set
var="value"
echo "${var:+alternative}"  # Outputs "alternative"
```

### String Operations

```bash
text="Hello, World!"

# Length
echo ${#text}  # 13

# Substring (offset, length)
echo ${text:0:5}   # Hello
echo ${text:7}     # World!
echo ${text:7:5}   # World

# Remove from beginning
filename="photo.jpg"
echo ${filename#*.}    # jpg (remove shortest match)
echo ${filename##*.}   # jpg (remove longest match)

# Remove from end
path="/home/user/file.txt"
echo ${path%/*}      # /home/user (remove shortest)
echo ${path%%/*}     # (empty - remove longest)

# Replace
text="Hello, World!"
echo ${text/World/Universe}     # Replace first
echo ${text//o/0}               # Replace all

# Uppercase/Lowercase (Bash 4+)
text="Hello"
echo ${text^^}     # HELLO (all uppercase)
echo ${text,,}     # hello (all lowercase)
echo ${text^}      # Hello (first char uppercase)
echo ${text,}      # hello (first char lowercase)
```

### Array-like Operations

```bash
text="one two three"

# Split into array
IFS=' ' read -ra words <<< "$text"
echo "${words[0]}"  # one
echo "${words[1]}"  # two

# Join array
arr=("one" "two" "three")
joined=$(IFS=,; echo "${arr[*]}")
echo $joined  # one,two,three
```

## Constants

### Read-only Variables

```bash
# Using readonly
readonly PI=3.14159
PI=3  # Error: PI: readonly variable

# Using declare -r
declare -r MAX_SIZE=100
MAX_SIZE=200  # Error: readonly variable

# Check if readonly
readonly -p  # List all readonly variables

# Convention: use UPPERCASE for constants
readonly DATABASE_HOST="localhost"
readonly DATABASE_PORT=5432
readonly MAX_RETRIES=3
```

### Immutable Arrays

```bash
# Read-only array
declare -ra ALLOWED_TYPES=("jpg" "png" "gif")
# ALLOWED_TYPES[0]="bmp"  # Error: readonly

# Read-only associative array (Bash 4+)
declare -Ar CONFIG=(
    [host]="localhost"
    [port]="8080"
)
# CONFIG[host]="example.com"  # Error: readonly
```

## Variable Types

### Integer Variables

```bash
# Declare as integer
declare -i count=0
count=count+5  # Arithmetic without $(())
echo $count    # 5

# Type remains integer
count="text"
echo $count    # 0 (converted to integer)
```

### Arrays

```bash
# Indexed array
fruits=("apple" "banana" "cherry")
echo ${fruits[0]}      # apple
echo ${fruits[@]}      # All elements
echo ${#fruits[@]}     # Array length

# Associative array (Bash 4+)
declare -A person
person[name]="John"
person[age]=30
echo ${person[name]}   # John
echo ${!person[@]}     # All keys
```

### Export Variables

```bash
# Regular variable (not inherited)
VAR1="value"

# Exported variable (inherited by child processes)
export VAR2="value"

# Or in one line
export VAR3="value"

# Check exported variables
declare -x
```

## Variable Expansion

### Command Substitution

```bash
# Modern syntax (preferred)
current_date=$(date +%Y-%m-%d)
file_count=$(ls | wc -l)
user=$(whoami)

# Old syntax (deprecated)
current_date=`date +%Y-%m-%d`

# Nested substitution (only with $())
path=$(dirname $(which bash))
```

### Arithmetic Expansion

```bash
# Basic arithmetic
result=$((5 + 3))
result=$((10 * 2))

# With variables
a=10
b=5
sum=$((a + b))
product=$((a * b))

# Increment/decrement
count=0
((count++))
((count += 5))
((count--))

# Complex expressions
result=$(( (a + b) * 2 ))
```

### Process Substitution

```bash
# Compare output of two commands
diff <(ls dir1) <(ls dir2)

# Read from command output
while read line; do
    echo "Line: $line"
done < <(cat file.txt)
```

## Good to Know

- Variables in bash are `untyped` by default (all strings), but can be treated as integers in arithmetic contexts
- Always `quote variables` to prevent word splitting: `"$variable"`
- Use `${variable}` instead of `$variable` to avoid ambiguity
- Environment variables are conventionally `UPPERCASE`, local variables are `lowercase`
- The `local` keyword only works inside functions
- `readonly` variables cannot be unset
- Variables set in subshells don't affect the parent shell
- The `declare` command is a bash builtin for declaring variables with attributes
- Using `:=` to set default values modifies the variable, while `:-` doesn't
- String manipulation using `${var#pattern}` is faster than calling external commands like `sed` or `cut`
- Array indexing starts at 0
- In Bash 4+, you can use `${var^^}` for uppercase and `${var,,}` for lowercase

## References

- [Bash Manual - Shell Parameters](https://www.gnu.org/software/bash/manual/html_node/Shell-Parameters.html)
- [Bash Manual - Shell Expansions](https://www.gnu.org/software/bash/manual/html_node/Shell-Expansions.html)
- [Advanced Bash-Scripting Guide - Variables](https://tldp.org/LDP/abs/html/variables.html)
- [Bash Guide - Parameters](https://mywiki.wooledge.org/BashGuide/Parameters)
- [Google Shell Style Guide - Variables](https://google.github.io/styleguide/shellguide.html#s7-naming-conventions)

---

**Next Section**: [Data Types](007-data-types.md)

---

**Generated by AI**: Claude Sonnet 4.5  
**Created at**: 2026-01-23 00:00
