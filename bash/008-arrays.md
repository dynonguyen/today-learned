# Arrays

## Indexed Arrays

### Array Declaration

```bash
# Method 1: List assignment
fruits=("apple" "banana" "cherry")

# Method 2: Explicit indexing
fruits[0]="apple"
fruits[1]="banana"
fruits[2]="cherry"

# Method 3: Empty array
declare -a fruits

# Method 4: From command output
files=($(ls))
lines=($(cat file.txt))

# Method 5: Read into array
mapfile -t lines < file.txt
# or
readarray -t lines < file.txt
```

### Accessing Array Elements

```bash
fruits=("apple" "banana" "cherry" "date")

# Access single element
echo ${fruits[0]}      # apple
echo ${fruits[2]}      # cherry

# Last element
echo ${fruits[-1]}     # date (Bash 4.3+)
echo ${fruits[@]: -1}  # date (Bash 4.2 and earlier)

# All elements
echo ${fruits[@]}      # apple banana cherry date
echo ${fruits[*]}      # apple banana cherry date

# Array length
echo ${#fruits[@]}     # 4

# Element length
echo ${#fruits[0]}     # 5 (length of "apple")
```

### Array Iteration

```bash
fruits=("apple" "banana" "cherry")

# Iterate over elements
for fruit in "${fruits[@]}"; do
    echo $fruit
done

# Iterate with index
for i in "${!fruits[@]}"; do
    echo "Index $i: ${fruits[$i]}"
done

# C-style for loop
for ((i=0; i<${#fruits[@]}; i++)); do
    echo "fruits[$i] = ${fruits[$i]}"
done

# While loop
i=0
while [ $i -lt ${#fruits[@]} ]; do
    echo ${fruits[$i]}
    ((i++))
done
```

### Array Manipulation

```bash
fruits=("apple" "banana" "cherry")

# Append elements
fruits+=("date")
fruits+=("elderberry" "fig")

# Insert at specific index
fruits[10]="grape"  # Creates sparse array

# Remove element (doesn't reindex)
unset fruits[1]
echo ${fruits[@]}   # apple cherry (banana removed)

# Remove by pattern
fruits=("apple" "banana" "cherry" "avocado")
fruits=("${fruits[@]/a*/}")  # Remove elements starting with 'a'

# Clear entire array
unset fruits
# or
fruits=()
```

### Array Slicing

```bash
numbers=(0 1 2 3 4 5 6 7 8 9)

# Slice: ${array[@]:start:length}
echo ${numbers[@]:2:4}    # 2 3 4 5
echo ${numbers[@]:5}      # 5 6 7 8 9
echo ${numbers[@]: -3}    # 7 8 9 (last 3)

# Copy array
numbers_copy=("${numbers[@]}")

# Subset matching pattern
fruits=("apple" "apricot" "banana" "avocado")
echo ${fruits[@]/a*/}     # Remove 'a*' pattern
echo ${fruits[@]#a}       # Remove leading 'a'
```

### Array Operations

```bash
# Concatenate arrays
arr1=(1 2 3)
arr2=(4 5 6)
combined=("${arr1[@]}" "${arr2[@]}")
echo ${combined[@]}  # 1 2 3 4 5 6

# Reverse array
arr=(1 2 3 4 5)
reversed=()
for ((i=${#arr[@]}-1; i>=0; i--)); do
    reversed+=("${arr[$i]}")
done
echo ${reversed[@]}  # 5 4 3 2 1

# Sort array
arr=("cherry" "apple" "banana")
IFS=$'\n' sorted=($(sort <<<"${arr[*]}"))
echo ${sorted[@]}  # apple banana cherry

# Unique elements
arr=(1 2 2 3 3 3 4)
unique=($(echo "${arr[@]}" | tr ' ' '\n' | sort -u))
echo ${unique[@]}  # 1 2 3 4

# Check if element exists
arr=("apple" "banana" "cherry")
if [[ " ${arr[@]} " =~ " banana " ]]; then
    echo "Found banana"
fi
```

### Array as Function Arguments

```bash
# Pass array to function
print_array() {
    local arr=("$@")
    for item in "${arr[@]}"; do
        echo $item
    done
}

fruits=("apple" "banana" "cherry")
print_array "${fruits[@]}"

# Return array from function (via stdout)
create_array() {
    local arr=("one" "two" "three")
    echo "${arr[@]}"
}

result=($(create_array))
echo ${result[@]}
```

## Associative Arrays (Bash 4+)

### Declaration and Assignment

```bash
# Declare associative array
declare -A person

# Assign values
person[name]="John"
person[age]=30
person[city]="New York"

# Declare and initialize
declare -A config=(
    [host]="localhost"
    [port]="8080"
    [debug]="true"
)

# From key-value pairs
declare -A colors
while IFS='=' read -r key value; do
    colors[$key]=$value
done < colors.conf
```

### Accessing Associative Arrays

```bash
declare -A person=(
    [name]="John"
    [age]="30"
    [city]="New York"
)

# Access by key
echo ${person[name]}     # John
echo ${person[age]}      # 30

# All keys
echo ${!person[@]}       # name age city

# All values
echo ${person[@]}        # John 30 New York

# Array length
echo ${#person[@]}       # 3

# Check if key exists
if [[ -v person[name] ]]; then
    echo "Key 'name' exists"
fi
```

### Iterate Over Associative Arrays

```bash
declare -A person=(
    [name]="John"
    [age]="30"
    [city]="New York"
)

# Iterate over keys and values
for key in "${!person[@]}"; do
    echo "$key: ${person[$key]}"
done

# Sorted keys
for key in $(echo "${!person[@]}" | tr ' ' '\n' | sort); do
    echo "$key: ${person[$key]}"
done
```

### Associative Array Operations

```bash
declare -A scores

# Add entries
scores[math]=90
scores[english]=85
scores[science]=92

# Update entry
scores[math]=95

# Remove entry
unset scores[english]

# Clear all
unset scores
# or
scores=()

# Merge arrays
declare -A arr1=([a]=1 [b]=2)
declare -A arr2=([c]=3 [d]=4)
for key in "${!arr2[@]}"; do
    arr1[$key]=${arr2[$key]}
done
```

## Multi-dimensional Arrays

Bash doesn't support true multi-dimensional arrays, but you can simulate them.

### Simulated 2D Arrays

```bash
# Method 1: Using naming convention
matrix_0_0=1
matrix_0_1=2
matrix_1_0=3
matrix_1_1=4

# Access
get_value() {
    local row=$1
    local col=$2
    local var_name="matrix_${row}_${col}"
    echo ${!var_name}
}

echo $(get_value 0 1)  # 2

# Method 2: Using associative array
declare -A matrix
matrix[0,0]=1
matrix[0,1]=2
matrix[1,0]=3
matrix[1,1]=4

echo ${matrix[0,1]}  # 2

# Method 3: Flattened array with index calculation
rows=3
cols=4
declare -a matrix=(
    1 2 3 4
    5 6 7 8
    9 10 11 12
)

get_element() {
    local row=$1
    local col=$2
    local index=$((row * cols + col))
    echo ${matrix[$index]}
}

echo $(get_element 1 2)  # 7
```

## Array Conversion

### String to Array

```bash
# Space-delimited
text="one two three"
IFS=' ' read -ra array <<< "$text"
echo ${array[0]}  # one

# Custom delimiter
csv="apple,banana,cherry"
IFS=',' read -ra fruits <<< "$csv"
echo ${fruits[1]}  # banana

# From lines
text=$'line1\nline2\nline3'
mapfile -t lines <<< "$text"
echo ${lines[1]}  # line2
```

### Array to String

```bash
arr=("one" "two" "three")

# Space-delimited
str="${arr[*]}"
echo $str  # one two three

# Custom delimiter
IFS=',' str="${arr[*]}"
echo $str  # one,two,three

# Restore IFS
IFS=' '

# Join with custom separator
join_by() {
    local separator="$1"
    shift
    local first="$1"
    shift
    printf "%s" "$first" "${@/#/$separator}"
}

result=$(join_by ", " "${arr[@]}")
echo $result  # one, two, three
```

## Common Patterns

### Read File into Array

```bash
# Method 1: mapfile/readarray (Bash 4+)
mapfile -t lines < file.txt

# Method 2: while read loop
lines=()
while IFS= read -r line; do
    lines+=("$line")
done < file.txt

# Method 3: from command output
files=($(ls))
```

### Split String into Array

```bash
# By whitespace
text="one two three"
arr=($text)

# By custom delimiter
text="apple,banana,cherry"
IFS=',' read -ra arr <<< "$text"

# Preserve whitespace
text="one  two   three"
IFS=' ' read -ra arr <<< "$text"
```

### Array to CSV

```bash
arr=("apple" "banana" "cherry")

# Simple CSV
csv=$(IFS=,; echo "${arr[*]}")
echo $csv  # apple,banana,cherry

# With quotes
csv=$(printf '"%s",' "${arr[@]}")
csv=${csv%,}  # Remove trailing comma
echo $csv  # "apple","banana","cherry"
```

### Filter Array

```bash
numbers=(1 2 3 4 5 6 7 8 9 10)

# Keep only even numbers
even=()
for num in "${numbers[@]}"; do
    if (( num % 2 == 0 )); then
        even+=("$num")
    fi
done
echo ${even[@]}  # 2 4 6 8 10

# Filter by pattern
fruits=("apple" "apricot" "banana" "avocado" "cherry")
a_fruits=()
for fruit in "${fruits[@]}"; do
    if [[ $fruit == a* ]]; then
        a_fruits+=("$fruit")
    fi
done
echo ${a_fruits[@]}  # apple apricot avocado
```

## Good to Know

- Arrays in bash are `zero-indexed`
- Use `"${array[@]}"` (with quotes) to preserve elements with spaces
- `${array[@]}` expands to separate words, while `${array[*]}` expands to a single word
- `declare -a` explicitly declares an indexed array
- `declare -A` declares an associative array (Bash 4+)
- Associative arrays are not supported in Bash 3.x (default on macOS)
- Arrays can be sparse - indices don't need to be contiguous
- `unset` removes an element but doesn't reindex the array
- Use `mapfile`/`readarray` (Bash 4+) to efficiently read files into arrays
- The `@` symbol is special - always quote it: `"${array[@]}"`
- Array length is obtained with `${#array[@]}`, element length with `${#array[index]}`
- Negative indices (e.g., `${array[-1]}`) work in Bash 4.3+

## References

- [Bash Manual - Arrays](https://www.gnu.org/software/bash/manual/html_node/Arrays.html)
- [Advanced Bash-Scripting Guide - Arrays](https://tldp.org/LDP/abs/html/arrays.html)
- [Bash Guide - Arrays](https://mywiki.wooledge.org/BashGuide/Arrays)
- [Bash Hackers Wiki - Arrays](https://wiki.bash-hackers.org/syntax/arrays)
- [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html)

---

**Next Section**: [Functions](009-functions.md)

---

**Generated by AI**: Claude Sonnet 4.5  
**Created at**: 2026-01-23 00:00
