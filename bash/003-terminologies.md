# Terminologies & Concepts

## Core Concepts

### Shell

A `shell` is a command-line interpreter that provides a user interface for the Unix operating system. It processes commands and returns output.

**Types of Shells:**

- `sh` - Bourne Shell (original Unix shell)
- `bash` - Bourne Again Shell (enhanced sh)
- `zsh` - Z Shell (extended bash with more features)
- `fish` - Friendly Interactive Shell
- `ksh` - Korn Shell
- `csh/tcsh` - C Shell

### Script

A `script` is a file containing a series of commands that are executed sequentially. Bash scripts typically have a `.sh` extension.

```bash
#!/bin/bash
# This is a bash script
echo "Hello from script"
```

### Shebang (#!)

The `shebang` is the first line of a script that tells the system which interpreter to use.

```bash
#!/bin/bash          # Use bash
#!/usr/bin/env bash  # Use bash from PATH (more portable)
#!/bin/sh            # Use POSIX shell
#!/usr/bin/env python3  # Use Python
```

### Command

A `command` is an instruction to perform a specific task. Commands can be:

- **Built-in commands**: Part of the shell itself (`cd`, `echo`, `read`)
- **External programs**: Separate executables (`ls`, `grep`, `sed`)
- **Functions**: User-defined command sequences
- **Aliases**: Shortcuts for commands

```bash
# Built-in
cd /home

# External
ls -la

# Function
myfunction() { echo "Hello"; }

# Alias
alias ll='ls -la'
```

### Process

A `process` is a running instance of a program. Each command executed creates a new process.

```bash
# View processes
ps aux
top
htop

# Process ID (PID)
echo $$  # Current shell's PID
echo $!  # Last background process PID
```

## Important Terminology

### Standard Streams

Three standard I/O streams:

- `stdin` (Standard Input) - File descriptor 0
- `stdout` (Standard Output) - File descriptor 1
- `stderr` (Standard Error) - File descriptor 2

```bash
# Redirect stdout to file
ls > output.txt

# Redirect stderr to file
command 2> errors.txt

# Redirect both stdout and stderr
command > output.txt 2>&1
command &> output.txt  # Bash 4+
```

### Exit Status (Exit Code)

An `exit status` is a number returned by a command indicating success (0) or failure (non-zero).

```bash
# Check exit status
ls /existing/path
echo $?  # Output: 0 (success)

ls /nonexistent/path
echo $?  # Output: 2 (error)

# Use in conditions
if command; then
    echo "Success"
fi
```

### Environment Variables

`Environment variables` are dynamic values that affect running processes and programs.

```bash
# Common environment variables
echo $HOME      # User's home directory
echo $PATH      # Executable search path
echo $USER      # Current username
echo $SHELL     # Current shell
echo $PWD       # Present working directory

# Set environment variable
export MY_VAR="value"

# View all environment variables
env
printenv
```

### Shell Variables

`Shell variables` are variables that exist only in the current shell session.

```bash
# Set shell variable
MY_VAR="value"

# Make it an environment variable
export MY_VAR

# Difference: shell variables don't pass to child processes
```

### Expansion

`Expansion` is the process where the shell interprets and replaces special characters before executing a command.

**Types of Expansion:**

```bash
# 1. Brace Expansion
echo {1..5}           # 1 2 3 4 5
echo {a,b,c}         # a b c
mkdir dir{1,2,3}     # Creates dir1 dir2 dir3

# 2. Tilde Expansion
cd ~                 # Home directory
cd ~username         # Another user's home

# 3. Parameter Expansion
name="John"
echo $name           # John
echo ${name}         # John (preferred)
echo ${name:-"Guest"}  # Default value if unset

# 4. Command Substitution
today=$(date)
files=`ls`          # Deprecated syntax

# 5. Arithmetic Expansion
echo $((2 + 3))     # 5
count=$((count + 1))

# 6. Pathname Expansion (Globbing)
ls *.txt            # All .txt files
ls file[12].txt     # file1.txt or file2.txt
ls file?.txt        # file1.txt, filea.txt, etc.
```

### Quoting

`Quoting` controls how the shell interprets special characters.

```bash
# Single Quotes: Preserve literal value of all characters
echo 'Value: $HOME'  # Output: Value: $HOME

# Double Quotes: Allow variable expansion but preserve most special characters
echo "Value: $HOME"  # Output: Value: /home/user

# Backslash: Escape single character
echo "Price: \$5"    # Output: Price: $5

# ANSI-C Quoting
echo $'Line 1\nLine 2'  # Interprets escape sequences
```

### Subshell

A `subshell` is a child shell process that runs in a separate environment.

```bash
# Create subshell with parentheses
(cd /tmp; pwd)  # Runs in subshell
pwd             # Original directory unchanged

# Background process runs in subshell
command &

# Command substitution creates subshell
output=$(command)
```

### Pipeline

A `pipeline` connects the output of one command to the input of another.

```bash
# Basic pipeline
ls -l | grep "\.txt"

# Multiple pipes
cat file.txt | grep "error" | wc -l

# Use with commands that don't read stdin
ls | xargs rm
```

### Job Control

`Job control` allows managing multiple processes from a single shell.

```bash
# Run in background
command &

# List jobs
jobs

# Bring to foreground
fg %1

# Send to background
bg %1

# Suspend current job
Ctrl+Z

# Kill job
kill %1
```

### Redirection

`Redirection` changes where input comes from and where output goes.

```bash
# Input redirection
command < input.txt

# Output redirection
command > output.txt   # Overwrite
command >> output.txt  # Append

# Here document
cat << EOF
Line 1
Line 2
EOF

# Here string
grep "pattern" <<< "string to search"
```

### Glob Patterns (Wildcards)

`Glob patterns` are used for filename matching.

```bash
*       # Matches any string
?       # Matches single character
[abc]   # Matches a, b, or c
[a-z]   # Matches any lowercase letter
[!abc]  # Matches any character except a, b, c

# Examples
ls *.txt        # All .txt files
ls file?.sh     # file1.sh, fileA.sh, etc.
ls [A-Z]*.txt   # Files starting with uppercase
```

### Test Operators

`Test operators` are used in conditional expressions.

```bash
# File tests
[ -f file ]    # File exists and is regular file
[ -d dir ]     # Directory exists
[ -r file ]    # File is readable
[ -w file ]    # File is writable
[ -x file ]    # File is executable

# String tests
[ -z "$str" ]  # String is empty
[ -n "$str" ]  # String is not empty
[ "$a" = "$b" ]  # Strings are equal

# Numeric tests
[ "$a" -eq "$b" ]  # Equal
[ "$a" -ne "$b" ]  # Not equal
[ "$a" -lt "$b" ]  # Less than
[ "$a" -gt "$b" ]  # Greater than

# Modern syntax (recommended)
[[ -f file ]]
[[ $a == $b ]]
[[ $a < $b ]]  # String comparison
```

## Good to Know

- The term `bash` stands for "Bourne Again Shell" - a pun on the original Bourne shell (`sh`)
- `Login shells` source different files than `interactive non-login shells` (~/.bash_profile vs ~/.bashrc)
- `Built-in commands` run in the current shell process, while `external commands` create new processes
- The `$?` variable holds the exit status of the last executed command
- Environment variables are conventionally written in `UPPERCASE`
- `[[` is a bash keyword, while `[` is a command; `[[` is more powerful and recommended for bash scripts
- `Command substitution` with `$()` is preferred over backticks because it's more readable and can nest
- The `IFS` (Internal Field Separator) variable controls word splitting (default: space, tab, newline)
- A `login shell` is started when you log in, while an `interactive shell` is what you use to type commands

## References

- [Bash Manual - Definitions](https://www.gnu.org/software/bash/manual/html_node/Definitions.html)
- [Bash Reference Manual - Shell Parameters](https://www.gnu.org/software/bash/manual/html_node/Shell-Parameters.html)
- [Linux Documentation Project - Bash Guide](https://tldp.org/LDP/Bash-Beginners-Guide/html/sect_01_01.html)
- [Bash Hackers Wiki - Terminology](https://wiki.bash-hackers.org/)
- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/)

---

**Next Section**: [Basic Syntax](004-basic-syntax.md)

---

**Generated by AI**: Claude Sonnet 4.5  
**Created at**: 2026-01-23 00:00
