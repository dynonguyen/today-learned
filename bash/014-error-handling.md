# Error Handling

## Exit Codes

### Understanding Exit Codes

```bash
# Convention:
# 0 = Success
# 1-255 = Error (non-zero)

# Check last command exit code
ls /existing/path
echo $?  # 0 (success)

ls /nonexistent/path
echo $?  # 2 (error)

# Use in conditional
if command; then
    echo "Success"
else
    echo "Failed"
fi
```

### Setting Exit Codes

```bash
#!/bin/bash

# Explicit exit
if [ ! -f "config.txt" ]; then
    echo "Error: Config file not found" >&2
    exit 1
fi

# Return from function
check_file() {
    if [ -f "$1" ]; then
        return 0
    else
        return 1
    fi
}

# Script exit code is last command's exit code
command1
command2
command3  # Exit code of command3 becomes script's exit code

# Force specific exit code
exit 0  # Always success
```

### Common Exit Codes

```bash
# Standard exit codes
exit 0    # Success
exit 1    # General error
exit 2    # Misuse of shell builtin
exit 126  # Command cannot execute
exit 127  # Command not found
exit 128  # Invalid exit argument
exit 130  # Terminated by Ctrl+C
exit 255  # Exit status out of range
```

## Set Options

### set -e (Exit on Error)

```bash
#!/bin/bash
set -e  # Exit immediately if any command fails

mkdir /tmp/test
cd /tmp/test
rm nonexistent.txt  # Script exits here
echo "This won't execute"
```

### set -u (Error on Undefined Variables)

```bash
#!/bin/bash
set -u  # Exit if undefined variable is used

name="John"
echo $name        # OK
echo $undefined   # Error: undefined: unbound variable
```

### set -o pipefail

```bash
#!/bin/bash
set -o pipefail  # Pipeline fails if any command fails

# Without pipefail
false | echo "hello"  # Exit code: 0 (from echo)

# With pipefail
set -o pipefail
false | echo "hello"  # Exit code: 1 (from false)

# Example
cat nonexistent.txt | grep "pattern"  # Fails properly
```

### Combined Set Options

```bash
#!/bin/bash
# Strict mode (recommended for robust scripts)
set -euo pipefail
IFS=$'\n\t'

# Or in one line
set -Eeuo pipefail

# Explanation:
# -e: Exit on error
# -u: Error on undefined variables
# -o pipefail: Pipeline fails if any command fails
# -E: ERR trap inherited by functions
```

## Error Trapping

### Trap Command

```bash
# Trap signals and errors
trap 'command' SIGNAL

# Common signals
trap 'echo "Interrupted"' INT   # Ctrl+C
trap 'cleanup' EXIT              # Script exit
trap 'handle_error' ERR          # Command failure
trap 'echo "Terminated"' TERM    # Termination signal
```

### Cleanup on Exit

```bash
#!/bin/bash

# Cleanup function
cleanup() {
    echo "Cleaning up..."
    rm -f /tmp/tempfile
    [ -d /tmp/myapp ] && rm -rf /tmp/myapp
    echo "Cleanup complete"
}

# Register cleanup
trap cleanup EXIT

# Script continues
echo "Creating temp files..."
touch /tmp/tempfile
mkdir /tmp/myapp

# Cleanup runs automatically on exit
exit 0
```

### Error Handler

```bash
#!/bin/bash
set -e

# Error handler
error_handler() {
    local line_no=$1
    local bash_lineno=$2
    local last_command=$3
    local error_code=$4

    echo "Error on line ${line_no}" >&2
    echo "Command: ${last_command}" >&2
    echo "Exit code: ${error_code}" >&2

    # Cleanup
    cleanup

    exit $error_code
}

# Register error handler
trap 'error_handler ${LINENO} ${BASH_LINENO} "$BASH_COMMAND" $?' ERR

# Your code here
echo "Running commands..."
false  # This will trigger error handler
```

### Advanced Error Trap

```bash
#!/bin/bash
set -Eeuo pipefail

# Detailed error handler
error_handler() {
    local line_no=$1
    shift
    local bash_lineno=("$@")

    echo "Error occurred:" >&2
    echo "  Line: ${line_no}" >&2
    echo "  Command: ${BASH_COMMAND}" >&2
    echo "  Exit code: $?" >&2

    # Stack trace
    echo "Stack trace:" >&2
    local frame=0
    while caller $frame; do
        ((frame++))
    done
}

trap 'error_handler ${LINENO} ${BASH_LINENO[@]}' ERR
```

## Try-Catch Pattern

### Simple Try-Catch

```bash
# Using if-else
try() {
    "$@"
}

catch() {
    echo "Error: Command failed" >&2
    return 1
}

if ! try command arg1 arg2; then
    catch
fi
```

### Function-based Try-Catch

```bash
# Try-catch pattern
try() {
    [[ $- = *e* ]]; SAVED_OPT_E=$?
    set +e
}

catch() {
    export exception_code=$?
    (( SAVED_OPT_E )) && set +e
    return $exception_code
}

throw() {
    exit $1
}

# Usage
try
(
    command1
    command2
    throw 1  # Throw error
)
catch || {
    case $exception_code in
        1)
            echo "Error code 1"
            ;;
        *)
            echo "Unknown error"
            ;;
    esac
}
```

## Defensive Programming

### Input Validation

```bash
#!/bin/bash

# Validate number of arguments
if [ $# -ne 2 ]; then
    echo "Usage: $0 <file> <pattern>" >&2
    exit 1
fi

# Validate argument values
file=$1
pattern=$2

if [ -z "$file" ]; then
    echo "Error: File name cannot be empty" >&2
    exit 1
fi

if [ ! -f "$file" ]; then
    echo "Error: File '$file' not found" >&2
    exit 1
fi

if [ ! -r "$file" ]; then
    echo "Error: File '$file' is not readable" >&2
    exit 1
fi
```

### Parameter Validation

```bash
# Require parameters
: ${1:?"Error: First argument required"}
: ${VAR:?"Error: VAR environment variable required"}

# Validate and set default
file=${1:-"default.txt"}

# Validate number
validate_number() {
    if ! [[ $1 =~ ^[0-9]+$ ]]; then
        echo "Error: '$1' is not a valid number" >&2
        return 1
    fi
}

validate_number "$input" || exit 1
```

### Command Availability

```bash
# Check if command exists
check_command() {
    if ! command -v "$1" &> /dev/null; then
        echo "Error: '$1' command not found" >&2
        echo "Please install $1 to continue" >&2
        exit 1
    fi
}

check_command "git"
check_command "docker"
check_command "node"

# Alternative using hash
if ! hash git 2>/dev/null; then
    echo "git not found" >&2
    exit 1
fi
```

## Error Messages

### Stderr Output

```bash
# Print to stderr
echo "Error message" >&2

# Function for error messages
error() {
    echo "ERROR: $*" >&2
}

warning() {
    echo "WARNING: $*" >&2
}

info() {
    echo "INFO: $*"
}

# Usage
error "Failed to connect to database"
warning "Low disk space"
info "Processing complete"
```

### Colored Error Messages

```bash
# Color codes
RED='\033[0;31m'
YELLOW='\033[1;33m'
GREEN='\033[0;32m'
NC='\033[0m'  # No Color

error() {
    echo -e "${RED}ERROR${NC}: $*" >&2
}

warning() {
    echo -e "${YELLOW}WARNING${NC}: $*" >&2
}

success() {
    echo -e "${GREEN}SUCCESS${NC}: $*"
}

# Usage
error "Failed to connect"
warning "Deprecated function"
success "Operation completed"
```

### Logging Errors

```bash
LOG_FILE="/var/log/myapp.log"

log_error() {
    local timestamp=$(date '+%Y-%m-%d %H:%M:%S')
    echo "[$timestamp] ERROR: $*" | tee -a "$LOG_FILE" >&2
}

log_warning() {
    local timestamp=$(date '+%Y-%m-%d %H:%M:%S')
    echo "[$timestamp] WARNING: $*" | tee -a "$LOG_FILE" >&2
}

log_info() {
    local timestamp=$(date '+%Y-%m-%d %H:%M:%S')
    echo "[$timestamp] INFO: $*" | tee -a "$LOG_FILE"
}

# Usage
log_error "Database connection failed"
log_warning "Retry attempt 3 of 5"
log_info "Application started"
```

## Retry Logic

### Simple Retry

```bash
retry() {
    local max_attempts=$1
    shift
    local command="$@"
    local attempt=1

    until $command; do
        if [ $attempt -eq $max_attempts ]; then
            echo "Failed after $max_attempts attempts" >&2
            return 1
        fi
        echo "Attempt $attempt failed. Retrying..." >&2
        ((attempt++))
        sleep 1
    done
}

# Usage
retry 5 curl https://api.example.com
```

### Retry with Backoff

```bash
retry_with_backoff() {
    local max_attempts=$1
    shift
    local command="$@"
    local attempt=1
    local delay=1

    until $command; do
        if [ $attempt -eq $max_attempts ]; then
            echo "Failed after $max_attempts attempts" >&2
            return 1
        fi

        echo "Attempt $attempt failed. Waiting ${delay}s..." >&2
        sleep $delay

        ((attempt++))
        ((delay *= 2))  # Exponential backoff
    done
}

# Usage
retry_with_backoff 5 wget https://example.com/file.zip
```

## Error Recovery

### Fallback Commands

```bash
# Try primary, fallback to secondary
command1 || command2 || command3

# With error handling
if ! primary_command; then
    echo "Primary failed, trying fallback..." >&2
    if ! fallback_command; then
        echo "All attempts failed" >&2
        exit 1
    fi
fi
```

### Safe Command Execution

```bash
safe_execute() {
    local cmd="$@"

    echo "Executing: $cmd"

    if $cmd; then
        echo "Success"
        return 0
    else
        local exit_code=$?
        echo "Failed with exit code: $exit_code" >&2
        return $exit_code
    fi
}

# Usage
safe_execute rm -f /tmp/file.txt
```

## Good to Know

- Exit code `0` means **success**, non-zero means **failure** (opposite of many programming languages)
- Always redirect error messages to stderr using `>&2`
- Use `set -e` cautiously - it can hide errors in pipes and conditionals
- `set -o pipefail` is essential for catching errors in pipelines
- The `trap` command cleanup runs even if script is killed (except SIGKILL)
- Use `set -u` to catch typos in variable names
- The `$?` variable contains the exit code of the last command
- Functions return exit codes with `return`, scripts use `exit`
- `trap` with `EXIT` is more reliable than `trap` with specific signals
- Error handlers can use `${LINENO}`, `${BASH_LINENO}`, and `${BASH_COMMAND}` for debugging
- Always validate user input and command availability
- Use colored output sparingly - check if stdout is a terminal first

## References

- [Bash Manual - Exit Status](https://www.gnu.org/software/bash/manual/html_node/Exit-Status.html)
- [Bash Manual - Trap](https://www.gnu.org/software/bash/manual/html_node/Bourne-Shell-Builtins.html#index-trap)
- [Advanced Bash-Scripting Guide - Exit and Exit Status](https://tldp.org/LDP/abs/html/exit-status.html)
- [Bash Strict Mode](http://redsymbol.net/articles/unofficial-bash-strict-mode/)
- [Google Shell Style Guide - Error Handling](https://google.github.io/styleguide/shellguide.html#s6-error-handling)

---

**Next Section**: [Best Practices](017-best-practices.md)

---

**Generated by AI**: Claude Sonnet 4.5  
**Created at**: 2026-01-23 00:00
