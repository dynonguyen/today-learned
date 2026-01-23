# Tips & Tricks

## Shortcuts and Time-Savers

### Command Line Shortcuts

```bash
# Navigation
Ctrl+A          # Move to beginning of line
Ctrl+E          # Move to end of line
Ctrl+U          # Delete from cursor to beginning
Ctrl+K          # Delete from cursor to end
Ctrl+W          # Delete word before cursor
Ctrl+L          # Clear screen
Ctrl+R          # Reverse search history
Ctrl+C          # Cancel current command
Ctrl+Z          # Suspend current process
Ctrl+D          # Exit shell (EOF)

# History
!!              # Repeat last command
!$              # Last argument of previous command
!*              # All arguments of previous command
!n              # Run command number n from history
!string         # Run most recent command starting with string
^old^new        # Replace old with new in previous command

# Example
mkdir /tmp/test
cd !$  # cd /tmp/test
```

### Useful Aliases

```bash
# Add to ~/.bashrc or ~/.bash_profile

# Navigation
alias ..='cd ..'
alias ...='cd ../..'
alias ....='cd ../../..'
alias ~='cd ~'
alias -- -='cd -'

# Listing
alias ll='ls -lah'
alias la='ls -A'
alias l='ls -CF'
alias lt='ls -lhtr'  # Sort by time

# Safety
alias rm='rm -i'
alias cp='cp -i'
alias mv='mv -i'
alias mkdir='mkdir -p'

# Git shortcuts
alias gs='git status'
alias ga='git add'
alias gc='git commit'
alias gp='git push'
alias gl='git log --oneline --graph'
alias gd='git diff'

# System
alias df='df -h'
alias du='du -h'
alias free='free -h'
alias ps='ps auxf'

# Network
alias ports='netstat -tulanp'
alias myip='curl ifconfig.me'

# Utilities
alias h='history'
alias j='jobs -l'
alias please='sudo'
alias path='echo $PATH | tr ":" "\n"'
```

### One-Liners

```bash
# Find and replace in files
find . -type f -name "*.txt" -exec sed -i 's/old/new/g' {} +

# Kill all processes matching pattern
pkill -f pattern
# or
ps aux | grep pattern | awk '{print $2}' | xargs kill

# Disk usage of current directory (top 10)
du -sh * | sort -hr | head -10

# Find large files (>100MB)
find / -type f -size +100M -exec ls -lh {} \;

# Monitor file for changes
watch -n 1 cat file.txt

# Quick HTTP server
python3 -m http.server 8000
# or
python -m SimpleHTTPServer 8000

# Generate random password
openssl rand -base64 32
# or
tr -dc A-Za-z0-9 </dev/urandom | head -c 32

# Archive and compress current directory
tar -czf ../backup-$(date +%Y%m%d).tar.gz .

# Find duplicate files
find . -type f -exec md5sum {} + | sort | uniq -d -w 32

# Countdown timer
countdown() { for ((i=$1; i>0; i--)); do echo "$i..."; sleep 1; done; echo "Done!"; }
countdown 10

# Quick backup of a file
cp file.txt{,.bak}

# Create directory and cd into it
mkcd() { mkdir -p "$1" && cd "$1"; }
```

## String Manipulation Tricks

### String Operations

```bash
# Get string length
str="hello world"
echo ${#str}  # 11

# Substring extraction
echo ${str:0:5}   # hello
echo ${str:6}     # world
echo ${str: -5}   # world (last 5 chars)

# Find and replace
echo ${str/world/universe}    # Replace first
echo ${str//o/0}              # Replace all

# Remove prefix/suffix
file="document.tar.gz"
echo ${file%.gz}      # document.tar
echo ${file%.*}       # document.tar
echo ${file%%.*}      # document
echo ${file#*.}       # tar.gz
echo ${file##*.}      # gz

# Case conversion (Bash 4+)
str="Hello World"
echo ${str^^}     # HELLO WORLD
echo ${str,,}     # hello world
echo ${str^}      # Hello World
echo ${str,}      # hello World

# Default values
echo ${undefined:-"default"}     # Use default if unset
echo ${undefined:="default"}     # Assign default if unset
echo ${undefined:?"error msg"}   # Error if unset
```

### String Patterns

```bash
# Check if string contains substring
if [[ $string == *"substring"* ]]; then
    echo "Found"
fi

# Check if string starts with
if [[ $string == "prefix"* ]]; then
    echo "Starts with prefix"
fi

# Check if string ends with
if [[ $string == *"suffix" ]]; then
    echo "Ends with suffix"
fi

# Pattern matching
if [[ $email =~ ^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$ ]]; then
    echo "Valid email"
fi
```

## Array Tricks

### Quick Array Operations

```bash
# Create array from string
arr=(${string})

# Array from command output
files=($(ls))

# Add to array
arr+=("new element")

# Remove duplicates
arr=($(echo "${arr[@]}" | tr ' ' '\n' | sort -u))

# Reverse array
reversed=($(printf '%s\n' "${arr[@]}" | tac))

# Join array elements
IFS=,; joined="${arr[*]}"; IFS=' '

# Check if element exists
if [[ " ${arr[@]} " =~ " ${element} " ]]; then
    echo "Found"
fi

# Get array indices
echo ${!arr[@]}

# Slice array
slice=("${arr[@]:2:3}")  # From index 2, length 3
```

## File Operation Tricks

### Quick File Operations

```bash
# Read file into variable
content=$(<file.txt)

# Read file into array
mapfile -t lines < file.txt

# Append to file
echo "text" >> file.txt

# Write to file (overwrite)
echo "text" > file.txt

# Read last n lines
tail -n 10 file.txt

# Read first n lines
head -n 10 file.txt

# Count lines
wc -l < file.txt

# Remove blank lines
grep -v '^$' file.txt

# Number lines
nl file.txt
# or
cat -n file.txt

# Compare files
diff file1.txt file2.txt

# Merge files
paste file1.txt file2.txt

# Split file into chunks
split -l 1000 large_file.txt chunk_

# Find and delete empty files
find . -type f -empty -delete

# Find and delete empty directories
find . -type d -empty -delete
```

### Process Substitution

```bash
# Compare output of two commands
diff <(ls dir1) <(ls dir2)

# Use as input file
while read line; do
    echo $line
done < <(grep pattern file.txt)

# Multiple inputs
paste <(cut -f1 file1) <(cut -f2 file2)
```

## Command Chaining

### Logical Operators

```bash
# Run command2 only if command1 succeeds
command1 && command2

# Run command2 only if command1 fails
command1 || command2

# Always run both
command1; command2

# Run in background
command &

# Pipe output
command1 | command2

# Examples
mkdir test && cd test && touch file.txt

# Try multiple commands until one succeeds
wget file.zip || curl -O file.zip || echo "Download failed"

# Backup with fallback
cp important.txt backup/ || cp important.txt /tmp/ || echo "Backup failed!"
```

## Performance Tips

### Optimize Loops

```bash
# Bad: Slow for large arrays
for item in "${arr[@]}"; do
    echo $item >> output.txt
done

# Good: Redirect once
for item in "${arr[@]}"; do
    echo $item
done > output.txt

# Bad: Multiple external commands
for file in *.txt; do
    basename $file
    dirname $file
done

# Good: Use parameter expansion
for file in *.txt; do
    echo "${file##*/}"   # basename
    echo "${file%/*}"    # dirname
done
```

### Avoid Unnecessary Subprocess

```bash
# Bad: External command
count=$(cat file.txt | wc -l)

# Good: Input redirection
count=$(wc -l < file.txt)

# Bad: Multiple pipes
result=$(echo "$string" | tr '[:upper:]' '[:lower:]')

# Good: Parameter expansion (Bash 4+)
result="${string,,}"
```

## Debugging Tricks

### Debug Output

```bash
# Enable debug mode
bash -x script.sh

# Debug specific section
set -x
# commands to debug
set +x

# Print variable names and values
declare -p variable

# Print all variables
declare -p

# Print all functions
declare -f

# Print function definition
declare -f function_name

# Trace function calls
set -o functrace
trap 'echo "TRACE: $BASH_COMMAND"' DEBUG
```

### Error Detection

```bash
# Check syntax without running
bash -n script.sh

# Use ShellCheck
shellcheck script.sh

# Verbose mode
bash -v script.sh

# Show command before execution
set -x
```

## Advanced Parameter Expansion

```bash
# Default values
${var:-default}         # Use default if unset
${var:=default}         # Assign default if unset
${var:?error}          # Error if unset
${var:+value}          # Use value if set

# String manipulation
${var#pattern}         # Remove shortest match from beginning
${var##pattern}        # Remove longest match from beginning
${var%pattern}         # Remove shortest match from end
${var%%pattern}        # Remove longest match from end
${var/pattern/string}  # Replace first match
${var//pattern/string} # Replace all matches

# Substrings
${var:offset}          # From offset to end
${var:offset:length}   # Substring

# Length
${#var}               # String length
${#array[@]}          # Array length

# Case modification (Bash 4+)
${var^}               # Uppercase first char
${var^^}              # Uppercase all
${var,}               # Lowercase first char
${var,,}              # Lowercase all
```

## Process Management Tricks

```bash
# Run command in background
command &

# Bring to foreground
fg

# List background jobs
jobs

# Kill background job
kill %1

# Run command immune to hangups
nohup command &

# Run with nice level (lower priority)
nice -n 19 command

# Check if process is running
pgrep process_name

# Kill all matching processes
pkill process_name

# Monitor process
watch -n 1 'ps aux | grep process'
```

## Text Processing One-Liners

```bash
# Print line 10
sed -n '10p' file.txt

# Print lines 10-20
sed -n '10,20p' file.txt

# Delete empty lines
sed '/^$/d' file.txt

# Delete lines matching pattern
sed '/pattern/d' file.txt

# Replace in-place
sed -i 's/old/new/g' file.txt

# Extract column
awk '{print $1}' file.txt

# Sum column
awk '{sum+=$1} END {print sum}' file.txt

# Filter by condition
awk '$3 > 100' file.txt

# CSV processing
awk -F',' '{print $2}' file.csv

# Remove duplicates preserving order
awk '!seen[$0]++' file.txt
```

## Quick Script Templates

### Argument Parser

```bash
while [[ $# -gt 0 ]]; do
    case $1 in
        -f|--file)
            file="$2"
            shift 2
            ;;
        -v|--verbose)
            verbose=true
            shift
            ;;
        -h|--help)
            usage
            exit 0
            ;;
        *)
            echo "Unknown option: $1"
            usage
            exit 1
            ;;
    esac
done
```

### Progress Bar

```bash
progress_bar() {
    local current=$1
    local total=$2
    local width=50
    local percent=$((current * 100 / total))
    local completed=$((width * current / total))

    printf "\rProgress: ["
    printf "%${completed}s" | tr ' ' '='
    printf "%$((width - completed))s" | tr ' ' ' '
    printf "] %3d%%" $percent

    [ $current -eq $total ] && echo
}
```

## Good to Know

- Use `Ctrl+R` for reverse history search - much faster than typing
- The `fc` command opens last command in your editor for complex edits
- Use `!!` to repeat last command (useful with sudo: `sudo !!`)
- Process substitution `<()` treats command output as a file
- Use `{1..10}` for ranges instead of `seq` when possible
- The `$_` variable contains the last argument of the previous command
- Use `set -x` temporarily for debugging specific sections
- `bash -x` shows each command before execution (great for debugging)
- Command `history | awk '{print $2}' | sort | uniq -c | sort -rn | head` shows your most used commands
- Use `disown` to keep process running after logout

## References

- [Bash Hackers Wiki](https://wiki.bash-hackers.org/)
- [Command Line Fu](https://www.commandlinefu.com/)
- [Bash One-Liners](https://github.com/onceupon/Bash-Oneliner)
- [The Art of Command Line](https://github.com/jlevy/the-art-of-command-line)
- [Awesome Bash](https://github.com/awesome-lists/awesome-bash)

---

**Next Section**: [References](019-references.md)

---

**Generated by AI**: Claude Sonnet 4.5  
**Created at**: 2026-01-23 00:00
