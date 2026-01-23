# Printing & Logging

## Basic Printing

### echo Command

The `echo` command prints text to standard output.

```bash
# Simple output
echo "Hello, World!"

# Without newline
echo -n "No newline"
echo " continues here"

# Enable escape sequences
echo -e "Line 1\nLine 2"
echo -e "Tab\there"
echo -e "\033[31mRed text\033[0m"

# Print variables
name="John"
echo "Hello, $name"
echo "Hello, ${name}!"
```

### printf Command

`printf` provides formatted output with more control than `echo`.

```bash
# Basic usage
printf "Hello, World!\n"

# Format specifiers
printf "Name: %s, Age: %d\n" "John" 30
printf "Price: $%.2f\n" 19.99
printf "Hex: %x, Octal: %o\n" 255 255

# Width and alignment
printf "%-10s %5d\n" "John" 30
printf "%10s %5d\n" "Jane" 25

# Multiple lines
printf "%s\n" "Line 1" "Line 2" "Line 3"

# Print to variable
output=$(printf "Formatted: %s" "text")
```

**Common Format Specifiers:**

- `%s` - String
- `%d` - Decimal integer
- `%f` - Floating point
- `%x` - Hexadecimal
- `%o` - Octal
- `%%` - Literal %

## Output Formatting

### Colors and Styles

```bash
# ANSI color codes
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'  # No Color

# Usage
echo -e "${RED}Error message${NC}"
echo -e "${GREEN}Success message${NC}"
echo -e "${YELLOW}Warning message${NC}"

# Bold and underline
BOLD='\033[1m'
UNDERLINE='\033[4m'
echo -e "${BOLD}Bold text${NC}"
echo -e "${UNDERLINE}Underlined${NC}"

# Combined
echo -e "${BOLD}${RED}Bold Red${NC}"
```

### Boxes and Borders

```bash
# Simple box
echo "┌────────────────┐"
echo "│  Hello, World! │"
echo "└────────────────┘"

# Function to create boxes
box() {
    local text="$1"
    local len=${#text}
    printf "┌%*s┐\n" $((len+2)) | tr ' ' '─'
    printf "│ %s │\n" "$text"
    printf "└%*s┘\n" $((len+2)) | tr ' ' '─'
}

box "Hello, World!"
```

### Progress Indicators

```bash
# Simple spinner
spinner() {
    local pid=$1
    local delay=0.1
    local spinstr='|/-\'
    while [ "$(ps a | awk '{print $1}' | grep $pid)" ]; do
        local temp=${spinstr#?}
        printf " [%c]  " "$spinstr"
        local spinstr=$temp${spinstr%"$temp"}
        sleep $delay
        printf "\b\b\b\b\b\b"
    done
    printf "    \b\b\b\b"
}

# Progress bar
progress_bar() {
    local current=$1
    local total=$2
    local width=50
    local percent=$((current * 100 / total))
    local filled=$((width * current / total))
    local empty=$((width - filled))

    printf "\rProgress: ["
    printf "%${filled}s" | tr ' ' '='
    printf "%${empty}s" | tr ' ' ' '
    printf "] %3d%%" $percent
}

# Example usage
for i in {1..100}; do
    progress_bar $i 100
    sleep 0.05
done
echo ""
```

## Logging

### Basic Logging

```bash
# Simple logging function
log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"
}

log "Application started"
log "Processing data..."
log "Application finished"

# Output:
# [2026-01-23 14:30:45] Application started
# [2026-01-23 14:30:45] Processing data...
# [2026-01-23 14:30:46] Application finished
```

### Log Levels

```bash
# Log levels with colors
LOG_LEVEL_DEBUG=0
LOG_LEVEL_INFO=1
LOG_LEVEL_WARN=2
LOG_LEVEL_ERROR=3

CURRENT_LOG_LEVEL=$LOG_LEVEL_INFO

log_debug() {
    if [ $CURRENT_LOG_LEVEL -le $LOG_LEVEL_DEBUG ]; then
        echo -e "\033[0;36m[DEBUG]\033[0m [$(date '+%Y-%m-%d %H:%M:%S')] $*"
    fi
}

log_info() {
    if [ $CURRENT_LOG_LEVEL -le $LOG_LEVEL_INFO ]; then
        echo -e "\033[0;32m[INFO]\033[0m  [$(date '+%Y-%m-%d %H:%M:%S')] $*"
    fi
}

log_warn() {
    if [ $CURRENT_LOG_LEVEL -le $LOG_LEVEL_WARN ]; then
        echo -e "\033[1;33m[WARN]\033[0m  [$(date '+%Y-%m-%d %H:%M:%S')] $*" >&2
    fi
}

log_error() {
    if [ $CURRENT_LOG_LEVEL -le $LOG_LEVEL_ERROR ]; then
        echo -e "\033[0;31m[ERROR]\033[0m [$(date '+%Y-%m-%d %H:%M:%S')] $*" >&2
    fi
}

# Usage
log_debug "Debugging information"
log_info "Application started"
log_warn "Low disk space"
log_error "Failed to connect to database"
```

### Logging to File

```bash
LOG_FILE="app.log"

# Append to log file
log_to_file() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" >> "$LOG_FILE"
}

# Log to both console and file
log_both() {
    local message="[$(date '+%Y-%m-%d %H:%M:%S')] $*"
    echo "$message"
    echo "$message" >> "$LOG_FILE"
}

# Usage
log_to_file "Event logged to file"
log_both "Event logged to both console and file"
```

### Rotating Logs

```bash
LOG_FILE="app.log"
MAX_LOG_SIZE=1048576  # 1MB in bytes

rotate_log() {
    if [ -f "$LOG_FILE" ]; then
        local size=$(stat -f%z "$LOG_FILE" 2>/dev/null || stat -c%s "$LOG_FILE" 2>/dev/null)
        if [ "$size" -gt "$MAX_LOG_SIZE" ]; then
            local timestamp=$(date '+%Y%m%d_%H%M%S')
            mv "$LOG_FILE" "${LOG_FILE}.${timestamp}"
            echo "Log rotated to ${LOG_FILE}.${timestamp}"
        fi
    fi
}

log_with_rotation() {
    rotate_log
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" >> "$LOG_FILE"
}
```

## Output Redirection

### Standard Streams

```bash
# Redirect stdout to file
echo "Hello" > output.txt

# Redirect stderr to file
command 2> error.txt

# Redirect both stdout and stderr
command > output.txt 2>&1
command &> output.txt  # Bash 4+

# Append instead of overwrite
echo "More text" >> output.txt

# Discard output
command > /dev/null
command 2> /dev/null
command &> /dev/null
```

### Tee Command

`tee` writes to both stdout and a file simultaneously.

```bash
# Write to file and display
echo "Hello" | tee output.txt

# Append to file
echo "World" | tee -a output.txt

# Multiple files
echo "Hello" | tee file1.txt file2.txt file3.txt

# Combine with sudo for privileged files
echo "config" | sudo tee /etc/config.conf > /dev/null
```

## User Interaction

### Read User Input

```bash
# Simple read
read -p "Enter your name: " name
echo "Hello, $name"

# Read with timeout
read -t 5 -p "Enter (5 seconds): " input
echo "You entered: $input"

# Read password (no echo)
read -s -p "Enter password: " password
echo ""
echo "Password set"

# Read single character
read -n 1 -p "Press any key to continue..."
echo ""

# Read array
read -a words <<< "one two three"
echo "${words[0]}"  # one
```

### Yes/No Prompts

```bash
# Simple yes/no
read -p "Continue? (y/n): " answer
if [[ $answer == [Yy]* ]]; then
    echo "Continuing..."
fi

# Function for confirmation
confirm() {
    read -p "$1 [y/N]: " response
    case "$response" in
        [yY][eE][sS]|[yY])
            return 0
            ;;
        *)
            return 1
            ;;
    esac
}

# Usage
if confirm "Delete file?"; then
    rm file.txt
    echo "File deleted"
else
    echo "Cancelled"
fi
```

### Select Menus

```bash
# Simple menu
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

## Debugging Output

```bash
# Enable debug mode
set -x  # Print commands before execution
set -v  # Print shell input lines

# Disable debug mode
set +x
set +v

# Debug specific section
set -x
command1
command2
set +x

# Show only specific variables
debug() {
    if [ "${DEBUG:-0}" = "1" ]; then
        echo "DEBUG: $*" >&2
    fi
}

# Usage
DEBUG=1 ./script.sh
```

## Good to Know

- Use `printf` instead of `echo` for portable scripts, as `echo` behavior varies between shells
- Always use `echo -e` to enable escape sequences like `\n` and `\t`
- `>&2` redirects output to stderr, useful for error messages
- The `tee` command is named after T-splitter used in plumbing
- ANSI color codes may not work in all terminals; check `$TERM` variable
- For production scripts, consider using `logger` command to write to system logs (syslog)
- The `read` command reads from stdin, not from keyboard when input is piped
- When logging to files, consider log rotation to prevent files from growing indefinitely
- The `-u` flag with `read` allows reading from a specific file descriptor
- `printf` is generally safer than `echo` because it doesn't interpret escape sequences by default

## References

- [Bash Manual - echo builtin](https://www.gnu.org/software/bash/manual/html_node/Bash-Builtins.html#index-echo)
- [Bash Manual - printf builtin](https://www.gnu.org/software/bash/manual/html_node/Bash-Builtins.html#index-printf)
- [ANSI Escape Codes](https://en.wikipedia.org/wiki/ANSI_escape_code)
- [Advanced Bash-Scripting Guide - I/O Redirection](https://tldp.org/LDP/abs/html/io-redirection.html)
- [Linux Documentation Project - Bash Guide](https://tldp.org/LDP/Bash-Beginners-Guide/html/)

---

**Next Section**: [Variables & Constants](006-variables-constants.md)

---

**Generated by AI**: Claude Sonnet 4.5  
**Created at**: 2026-01-23 00:00
