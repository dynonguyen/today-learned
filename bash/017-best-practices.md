# Best Practices & Conventions

## Script Structure

### Shebang and Header

```bash
#!/bin/bash
#
# Script Name: backup.sh
# Description: Automated backup script for web applications
# Author: Your Name
# Date: 2026-01-23
# Version: 1.0.0
#
# Usage: ./backup.sh [options]
# Options:
#   -s, --source DIR    Source directory to backup
#   -d, --dest DIR      Destination directory
#   -h, --help          Show this help message
#

# Strict mode
set -euo pipefail
IFS=$'\n\t'
```

### Script Organization

```bash
#!/bin/bash
set -euo pipefail

###################
# Configuration
###################

readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly SCRIPT_NAME="$(basename "$0")"
readonly VERSION="1.0.0"

###################
# Constants
###################

readonly DEFAULT_TIMEOUT=30
readonly MAX_RETRIES=3
readonly LOG_FILE="/var/log/myapp.log"

###################
# Global Variables
###################

verbose=false
dry_run=false

###################
# Functions
###################

usage() {
    cat << EOF
Usage: $SCRIPT_NAME [OPTIONS]

Options:
    -v, --verbose       Enable verbose output
    -n, --dry-run       Run without making changes
    -h, --help          Show this help message

Examples:
    $SCRIPT_NAME --verbose
    $SCRIPT_NAME --dry-run
EOF
}

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"
}

main() {
    # Main logic here
    log "Starting..."
}

###################
# Main Execution
###################

main "$@"
```

## Naming Conventions

### Variables

```bash
# Constants: UPPERCASE with underscores
readonly MAX_COUNT=100
readonly DEFAULT_PATH="/usr/local"
readonly API_KEY="secret"

# Global variables: lowercase with underscores
user_name="john"
file_count=0
is_active=true

# Local variables: lowercase with underscores
function process_data() {
    local input_file="$1"
    local line_count=0
    local temp_dir=""
}

# Environment variables: UPPERCASE (existing convention)
export PATH="/usr/local/bin:$PATH"
export EDITOR=vim
```

### Functions

```bash
# Use lowercase with underscores
function process_file() {
    # ...
}

# Be descriptive
function validate_email_address() {
    # ...
}

# Use verbs
function get_user_input() {
    # ...
}

function check_file_exists() {
    # ...
}

function create_backup() {
    # ...
}
```

### Files and Scripts

```bash
# Scripts: lowercase with hyphens
backup-database.sh
deploy-application.sh
process-logs.sh

# Configuration files: lowercase with dots
.bashrc
app.config
database.env

# Avoid spaces in filenames
# Bad: my script.sh
# Good: my-script.sh or my_script.sh
```

## Code Style

### Quoting

```bash
# Always quote variables
echo "$variable"
echo "${variable}"

# Always quote strings with variables
message="Hello, $name"
path="/home/$user/documents"

# Quote command substitution
result="$(command)"

# Array expansion: quote
for item in "${array[@]}"; do
    echo "$item"
done

# Don't quote integers in arithmetic
count=5
total=$((count + 10))
```

### Indentation and Spacing

```bash
# Use 4 spaces (or 2 spaces consistently)
if [ condition ]; then
    command1
    command2
fi

# Space around operators
if [ "$a" = "$b" ]; then
    # ...
fi

if [[ $a == $b ]]; then
    # ...
fi

# No space in assignment
variable="value"
count=0

# Space after keywords
if [ condition ]; then
for item in "${array[@]}"; do
while [ condition ]; do
```

### Line Length

```bash
# Keep lines under 80-100 characters
# Break long commands with backslash
docker run \
    --name mycontainer \
    --volume /data:/data \
    --env API_KEY="secret" \
    myimage:latest

# Break long pipelines
cat file.txt \
    | grep "pattern" \
    | sort \
    | uniq \
    > output.txt
```

## Error Handling

### Always Handle Errors

```bash
# Enable strict mode
set -euo pipefail

# Check command success
if ! command; then
    echo "Command failed" >&2
    exit 1
fi

# Validate input
if [ $# -lt 1 ]; then
    echo "Usage: $0 <filename>" >&2
    exit 1
fi

# Check file exists
if [ ! -f "$file" ]; then
    echo "Error: File not found: $file" >&2
    exit 1
fi

# Trap errors
trap 'echo "Error on line $LINENO" >&2' ERR
```

### Cleanup Resources

```bash
# Use trap for cleanup
cleanup() {
    rm -f /tmp/tempfile.$$
    [ -d /tmp/tempdir.$$ ] && rm -rf /tmp/tempdir.$$
}

trap cleanup EXIT

# Create temp resources
temp_file=$(mktemp)
temp_dir=$(mktemp -d)
```

## Function Best Practices

### Function Documentation

```bash
#######################################
# Validates an email address format
# Globals:
#   None
# Arguments:
#   $1 - Email address to validate
# Outputs:
#   None
# Returns:
#   0 if valid email, 1 otherwise
#######################################
validate_email() {
    local email="$1"
    local regex="^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"

    if [[ $email =~ $regex ]]; then
        return 0
    else
        return 1
    fi
}
```

### Small, Focused Functions

```bash
# Good: Single responsibility
get_timestamp() {
    date '+%Y-%m-%d %H:%M:%S'
}

log_message() {
    echo "[$(get_timestamp)] $*"
}

# Bad: Too much in one function
do_everything() {
    # 100 lines of code doing many things
}
```

### Use Local Variables

```bash
# Always use local in functions
process_file() {
    local filename="$1"
    local line_count=0
    local result=""

    # Process file...

    echo "$result"
}
```

## Command Usage

### Prefer Built-ins

```bash
# Good: Use bash built-ins
[[ -f file ]]     # instead of: test -f file
(( i++ ))         # instead of: i=$((i + 1))
echo "$string"    # instead of: cat <<< "$string"

# Good: Use parameter expansion
${var#prefix}     # instead of: echo $var | sed 's/^prefix//'
${var%suffix}     # instead of: echo $var | sed 's/suffix$//'
${var/old/new}    # instead of: echo $var | sed 's/old/new/'
```

### Check Command Availability

```bash
# Check before using
if ! command -v docker &> /dev/null; then
    echo "Docker not found. Please install docker." >&2
    exit 1
fi

# Function to check multiple commands
require_commands() {
    for cmd in "$@"; do
        if ! command -v "$cmd" &> /dev/null; then
            echo "Error: Required command '$cmd' not found" >&2
            exit 1
        fi
    done
}

require_commands git docker npm
```

## Security Best Practices

### Avoid Command Injection

```bash
# Bad: Command injection risk
user_input="$1"
eval "echo $user_input"  # DANGEROUS!

# Good: Use variables safely
user_input="$1"
echo "$user_input"

# Bad: Unsafe with user input
find /path -name $pattern  # If pattern contains: * ; rm -rf /

# Good: Quote everything
find /path -name "$pattern"
```

### Secure File Operations

```bash
# Use temp files securely
temp_file=$(mktemp)  # Creates secure temp file

# Bad: Predictable temp file
temp_file="/tmp/myfile.txt"

# Check file permissions
if [ -w "$file" ]; then
    echo "File is writable"
fi

# Set proper permissions
chmod 600 sensitive_file.txt
chmod 700 script.sh
```

### Handle Sensitive Data

```bash
# Don't hardcode secrets
# Bad
password="secret123"

# Good: Use environment variables
password="${DB_PASSWORD:-}"

# Good: Read from secure file
if [ -f ~/.credentials ]; then
    source ~/.credentials
fi

# Don't echo passwords
read -s -p "Enter password: " password
echo  # New line after password
```

## Portability

### POSIX Compatibility

```bash
# For maximum portability, use /bin/sh
#!/bin/sh

# Avoid bash-specific features
# Bad (bash-only):
[[ $a == $b ]]
array=()
${var^^}

# Good (POSIX):
[ "$a" = "$b" ]
# Use strings instead of arrays
var=$(echo "$var" | tr '[:lower:]' '[:upper:]')
```

### Check Bash Version

```bash
# Require minimum bash version
if [ "${BASH_VERSINFO[0]}" -lt 4 ]; then
    echo "This script requires Bash 4 or higher" >&2
    exit 1
fi
```

## Performance Tips

### Avoid Unnecessary Subprocess

```bash
# Bad: Creates subprocess
date=$(date)
basename=$(basename "$file")

# Good: Use built-ins when possible
# (date still needs subprocess)
date=$(date)
basename="${file##*/}"

# Bad: Multiple subprocesses
count=$(cat file | wc -l)

# Good: Direct input
count=$(wc -l < file)
```

### Use Built-in String Operations

```bash
# Replace substring
${var/old/new}      # instead of: sed
${var#prefix}       # instead of: cut/awk
${var%suffix}       # instead of: rev|cut|rev

# Case conversion (Bash 4+)
${var^^}            # instead of: tr
${var,,}            # instead of: tr
```

## Testing and Debugging

### Add Debug Mode

```bash
# Enable debug mode with flag
DEBUG=${DEBUG:-0}

debug() {
    if [ "$DEBUG" = "1" ]; then
        echo "DEBUG: $*" >&2
    fi
}

# Usage
DEBUG=1 ./script.sh
```

### Add Verbose Mode

```bash
verbose=false

# Parse options
while [[ $# -gt 0 ]]; do
    case $1 in
        -v|--verbose)
            verbose=true
            shift
            ;;
    esac
done

# Use in script
if [ "$verbose" = true ]; then
    echo "Processing file: $file"
fi
```

### Use ShellCheck

```bash
# Install ShellCheck
brew install shellcheck  # macOS
apt install shellcheck   # Linux

# Check script
shellcheck script.sh

# Disable specific warnings
# shellcheck disable=SC2034
unused_var="value"
```

## Good to Know

- Always use `#!/bin/bash` for bash scripts, not `#!/bin/sh`
- Use `set -euo pipefail` for robust error handling
- Quote all variables unless you have a specific reason not to
- Use `[[` instead of `[` in bash scripts
- Prefer `$()` over backticks for command substitution
- Use `readonly` for constants
- Always use `local` for function variables
- Check exit codes of important commands
- Use meaningful variable and function names
- Add comments for complex logic
- Keep functions small and focused
- Test scripts with ShellCheck before deployment

## References

- [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html)
- [Bash Hackers Wiki - Style Guide](https://wiki.bash-hackers.org/scripting/style)
- [ShellCheck](https://www.shellcheck.net/)
- [Defensive Bash Programming](https://www.kfirlavi.com/blog/2012/11/14/defensive-bash-programming/)
- [Bash Strict Mode](http://redsymbol.net/articles/unofficial-bash-strict-mode/)

---

**Next Section**: [Tips & Tricks](018-tips-tricks.md)

---

**Generated by AI**: Claude Sonnet 4.5  
**Created at**: 2026-01-23 00:00
