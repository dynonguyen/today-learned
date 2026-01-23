# Functions

## Function Declaration

### Basic Syntax

```bash
# Method 1: function keyword
function greet() {
    echo "Hello, World!"
}

# Method 2: POSIX syntax (more portable)
greet() {
    echo "Hello, World!"
}

# Call the function
greet
```

### Function with Parameters

```bash
# Parameters are accessed via $1, $2, etc.
greet() {
    local name=$1
    echo "Hello, $name!"
}

greet "John"  # Output: Hello, John!

# Multiple parameters
add() {
    local a=$1
    local b=$2
    echo $((a + b))
}

result=$(add 5 3)
echo $result  # 8
```

## Function Parameters

### Positional Parameters

```bash
show_params() {
    echo "Function name: $0"
    echo "First param: $1"
    echo "Second param: $2"
    echo "Third param: $3"
    echo "All params (@): $@"
    echo "All params (*): $*"
    echo "Param count: $#"
}

show_params arg1 arg2 arg3
```

### Default Parameters

```bash
greet() {
    local name=${1:-"Guest"}
    echo "Hello, $name!"
}

greet          # Hello, Guest!
greet "John"   # Hello, John!

# Multiple defaults
connect() {
    local host=${1:-"localhost"}
    local port=${2:-8080}
    echo "Connecting to $host:$port"
}

connect                    # localhost:8080
connect "example.com"      # example.com:8080
connect "example.com" 443  # example.com:443
```

### Variable Number of Arguments

```bash
sum_all() {
    local total=0
    for num in "$@"; do
        ((total += num))
    done
    echo $total
}

sum_all 1 2 3 4 5  # 15

# Process each argument
print_all() {
    for arg in "$@"; do
        echo "Arg: $arg"
    done
}

print_all one two three
```

## Return Values

### Return Status Code

```bash
# Return 0 for success, non-zero for failure
is_even() {
    local num=$1
    if (( num % 2 == 0 )); then
        return 0  # Success
    else
        return 1  # Failure
    fi
}

# Use in conditional
if is_even 4; then
    echo "4 is even"
fi

# Check return value
is_even 5
if [ $? -eq 0 ]; then
    echo "Even"
else
    echo "Odd"
fi
```

### Return Values via echo

```bash
# Return string via stdout
get_username() {
    echo "john_doe"
}

username=$(get_username)
echo "Username: $username"

# Return multiple values
get_dimensions() {
    local width=1920
    local height=1080
    echo "$width $height"
}

read width height <<< $(get_dimensions)
echo "Width: $width, Height: $height"

# Return array-like data
get_colors() {
    echo "red green blue"
}

colors=($(get_colors))
echo "First color: ${colors[0]}"
```

### Global Variables

```bash
# Modify global variable
result=0

set_result() {
    result=42
}

set_result
echo $result  # 42
```

## Local Variables

```bash
# Use 'local' keyword inside functions
calculate() {
    local temp=10  # Local to function
    global_var=20  # Global variable

    echo "Local: $temp"
    echo "Global: $global_var"
}

calculate
# echo $temp  # Error: variable not set
echo $global_var  # 20 (accessible)

# Local arrays
process_data() {
    local -a data=("one" "two" "three")
    echo ${data[@]}
}
```

## Function Scope

```bash
global_var="global"

outer_function() {
    local outer_var="outer"

    inner_function() {
        local inner_var="inner"
        echo "Global: $global_var"
        echo "Outer: $outer_var"
        echo "Inner: $inner_var"
    }

    inner_function
    # echo $inner_var  # Error: not accessible
}

outer_function
# inner_function  # Error: not defined outside outer_function
```

## Function Arguments and Arrays

### Pass Array to Function

```bash
# Method 1: Pass elements
process_array() {
    local arr=("$@")
    for item in "${arr[@]}"; do
        echo "Item: $item"
    done
}

my_array=("apple" "banana" "cherry")
process_array "${my_array[@]}"

# Method 2: Pass array by name (Bash 4.3+)
process_array_by_name() {
    local -n arr=$1
    for item in "${arr[@]}"; do
        echo "Item: $item"
    done
}

my_array=("apple" "banana" "cherry")
process_array_by_name my_array
```

### Return Array from Function

```bash
# Via stdout
create_array() {
    local arr=("one" "two" "three")
    echo "${arr[@]}"
}

result=($(create_array))
echo ${result[@]}

# Modify by reference (Bash 4.3+)
populate_array() {
    local -n arr=$1
    arr=("apple" "banana" "cherry")
}

my_array=()
populate_array my_array
echo ${my_array[@]}
```

## Recursive Functions

```bash
# Factorial
factorial() {
    local n=$1
    if [ $n -le 1 ]; then
        echo 1
    else
        local prev=$(factorial $((n-1)))
        echo $((n * prev))
    fi
}

result=$(factorial 5)
echo "5! = $result"  # 120

# Fibonacci
fibonacci() {
    local n=$1
    if [ $n -le 1 ]; then
        echo $n
    else
        local a=$(fibonacci $((n-1)))
        local b=$(fibonacci $((n-2)))
        echo $((a + b))
    fi
}

result=$(fibonacci 10)
echo "fib(10) = $result"  # 55

# Directory tree
print_tree() {
    local dir=$1
    local indent=${2:-""}

    echo "${indent}${dir##*/}/"

    for item in "$dir"/*; do
        if [ -d "$item" ]; then
            print_tree "$item" "$indent  "
        else
            echo "$indent  ${item##*/}"
        fi
    done
}

print_tree /path/to/dir
```

## Anonymous Functions

Bash doesn't have true anonymous functions, but you can simulate them.

```bash
# Using eval (not recommended)
eval "$(cat <<'EOF'
    temp_func() {
        echo "Temporary function"
    }
EOF
)"

temp_func
unset -f temp_func

# Using command substitution
result=$(
    temp_add() {
        echo $(($1 + $2))
    }
    temp_add 5 3
)
echo $result  # 8
```

## Function Documentation

```bash
# Function with documentation
#######################################
# Greets a user by name
# Globals:
#   None
# Arguments:
#   $1 - Username
# Outputs:
#   Greeting message to stdout
# Returns:
#   0 on success, 1 on failure
#######################################
greet() {
    local name=$1

    if [ -z "$name" ]; then
        echo "Error: Name required" >&2
        return 1
    fi

    echo "Hello, $name!"
    return 0
}
```

## Function Libraries

### Creating a Library

```bash
# lib/utils.sh

is_number() {
    [[ $1 =~ ^[0-9]+$ ]]
}

is_email() {
    [[ $1 =~ ^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$ ]]
}

trim() {
    local var="$1"
    var="${var#"${var%%[![:space:]]*}"}"
    var="${var%"${var##*[![:space:]]}"}"
    echo "$var"
}
```

### Sourcing a Library

```bash
# script.sh
#!/bin/bash

# Source the library
source "lib/utils.sh"
# or
. "lib/utils.sh"

# Use library functions
if is_number "123"; then
    echo "It's a number"
fi

if is_email "user@example.com"; then
    echo "Valid email"
fi

cleaned=$(trim "  hello  ")
echo "Trimmed: '$cleaned'"
```

## Advanced Patterns

### Function Overloading (Simulation)

```bash
# Simulate overloading with parameter count
process() {
    case $# in
        1)
            echo "Processing single value: $1"
            ;;
        2)
            echo "Processing pair: $1 and $2"
            ;;
        *)
            echo "Processing multiple values: $@"
            ;;
    esac
}

process "one"
process "one" "two"
process "one" "two" "three"
```

### Function Factories

```bash
# Create functions dynamically
create_greeter() {
    local greeting=$1
    eval "greet_${greeting}() { echo '${greeting}, \$1!'; }"
}

create_greeter "hello"
create_greeter "bonjour"
create_greeter "hola"

greet_hello "John"      # hello, John!
greet_bonjour "Marie"   # bonjour, Marie!
greet_hola "Carlos"     # hola, Carlos!
```

### Callback Functions

```bash
# Pass function name as argument
process_with_callback() {
    local callback=$1
    local value=$2

    # Call the callback function
    $callback "$value"
}

# Define callbacks
double() {
    echo $(($1 * 2))
}

triple() {
    echo $(($1 * 3))
}

# Use callbacks
result=$(process_with_callback double 5)
echo $result  # 10

result=$(process_with_callback triple 5)
echo $result  # 15
```

### Memoization

```bash
# Cache function results
declare -A memo

fibonacci_memo() {
    local n=$1

    # Check cache
    if [[ -v memo[$n] ]]; then
        echo ${memo[$n]}
        return
    fi

    # Calculate
    if [ $n -le 1 ]; then
        memo[$n]=$n
    else
        local a=$(fibonacci_memo $((n-1)))
        local b=$(fibonacci_memo $((n-2)))
        memo[$n]=$((a + b))
    fi

    echo ${memo[$n]}
}

result=$(fibonacci_memo 30)
echo $result  # Much faster with memoization
```

## Good to Know

- Functions must be defined before they are called
- Use `local` keyword to keep variables within function scope
- Function names follow the same rules as variable names
- The `return` command returns an exit status (0-255), not a value
- To return values, use `echo` and capture with command substitution
- Functions inherit variables from parent scope unless declared `local`
- The `$0` parameter contains the script name, not the function name (use `${FUNCNAME[0]}` for function name)
- Recursive functions should have a base case to prevent infinite recursion
- `unset -f function_name` removes a function definition
- Function definitions can be exported to child processes with `export -f function_name`
- Use `declare -F` to list all defined functions
- Functions cannot directly modify arrays passed as arguments in Bash < 4.3 (use nameref in Bash 4.3+)

## References

- [Bash Manual - Shell Functions](https://www.gnu.org/software/bash/manual/html_node/Shell-Functions.html)
- [Advanced Bash-Scripting Guide - Functions](https://tldp.org/LDP/abs/html/functions.html)
- [Bash Guide - Functions](https://mywiki.wooledge.org/BashGuide/CompoundCommands#Functions)
- [Google Shell Style Guide - Functions](https://google.github.io/styleguide/shellguide.html#s5-function-comments)

---

**Next Section**: [Conditionals & Loops](010-conditionals-loops.md)

---

**Generated by AI**: Claude Sonnet 4.5  
**Created at**: 2026-01-23 00:00
