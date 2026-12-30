
---
title: Bash Scripting & Command Cheat Sheet
description: A quick reference for Bash scripting, shell commands, text processing, and regular expressions.
keywords: Bash, Shell, Linux, Unix, CLI, Terminal, LeetCode, Regex
author: Derek Dreblow
version: 2026-12-29
machine: mixed
categories:
  - Linux
  - macOS
tags:
  - Bash
  - Shell
  - Linux
  - Unix
  - Cheat Sheet
---

# Bash Scripting & Command Cheat Sheet

A growing collection of Bash fundamentals, shell commands,
and practical examples. This reference is intended to provide
quick definitions and introductory examples without unnecessary
complexity.

---

## Bash Fundamentals

Bash (Bourne Again Shell) is a command-line shell and scripting
language used to execute commands, automate tasks, and process data.

### Variables

Variables store values for later use.

```bash
name="Derek"
echo "$name"
```

### Command Substitution

Executes a command and captures its output.

```bash
currentDirectory=$(pwd)
echo "$currentDirectory"
```

### Pipes

A pipe (`|`) redirects the standard output of one command
into the standard input of another.

```bash
cat file.txt | sort
```

### Redirection

Redirection controls where command input and output are directed.

| Operator | Definition |
| --- | --- |
| `>` | Write output to a file, overwriting its contents |
| `>>` | Append output to a file |
| `<` | Read input from a file |
| `2>` | Redirect standard error |
| `2>&1` | Redirect standard error to standard output |

```bash
echo "Hello World" > file.txt
echo "New line" >> file.txt
```

### Command Operators

| Operator | Definition |
| --- | --- |
| `;` | Execute commands sequentially |
| `&&` | Execute the next command if the previous succeeds |
| `\|\|` | Execute the next command if the previous fails |

```bash
mkdir example && cd example
```

---

## Control Flow

### Conditional Statements

Executes commands when a condition is satisfied.

```bash
if [[ -f "file.txt" ]]; then
    echo "File exists"
else
    echo "File does not exist"
fi
```

### For Loops

Iterates over a collection of values.

```bash
for number in 1 2 3; do
    echo "$number"
done
```

### While Loops

Repeats commands while a condition is true.

```bash
count=1

while [[ $count -le 5 ]]; do
    echo "$count"
    ((count++))
done
```

---

## Text Processing

### grep

Searches input for lines matching a specified pattern.

```bash
grep "error" file.txt
```

| Option | Definition |
| --- | --- |
| `-i` | Ignore case |
| `-v` | Invert matching |
| `-n` | Display line numbers |
| `-c` | Count matching lines |
| `-E` | Use extended regular expressions |
| `-x` | Match the entire line |

### sed

A stream editor used to filter and transform text.

```bash
# Print the fifth line
sed -n '5p' file.txt

# Replace every occurrence on each line
sed 's/apple/orange/g' file.txt
```

| Option | Definition |
| --- | --- |
| `-n` | Suppress automatic output |
| `-e` | Specify an editing expression |
| `-E` | Use extended regular expressions |

### awk

A text processing language commonly used to extract and
manipulate structured data.

```bash
# Print the first column
awk '{print $1}' file.txt

# Print the number of each line
awk '{print NR}' file.txt
```

| Expression | Definition |
| --- | --- |
| `$0` | Entire line |
| `$1` | First field |
| `$2` | Second field |
| `NR` | Current record number |
| `NF` | Number of fields in the current record |

### sort

Sorts lines of text.

```bash
sort file.txt
```

### uniq

Filters adjacent duplicate lines.

```bash
sort file.txt | uniq
```

### wc

Counts lines, words, or bytes.

```bash
wc -l file.txt
```

### cut

Extracts selected portions of each line.

```bash
cut -d ',' -f 1 file.csv
```

---

## Regular Expressions

Regular expressions define patterns used to search,
validate, and manipulate text.

The following examples use extended regular expressions (ERE).

| Expression | Definition |
| --- | --- |
| `^` | Beginning of a line |
| `$` | End of a line |
| `.` | Any single character |
| `*` | Zero or more occurrences |
| `+` | One or more occurrences |
| `?` | Zero or one occurrence |
| `[abc]` | Any character within the set |
| `[0-9]` | Any digit from 0 through 9 |
| `[^abc]` | Any character outside the set |
| `{n}` | Exactly n occurrences |
| `{n,m}` | Between n and m occurrences |
| `()` | Capture group |
| `\|` | Alternation (OR) |
| `\` | Escape character |

```bash
# Find lines containing exactly five digits
grep -E '^[0-9]{5}$' file.txt
```

---
---

## LeetCode Solutions

A collection of practical Bash examples encountered while
solving LeetCode problems.

---
### 193. Valid Phone Numbers

[LeetCode – Valid Phone Numbers](https://leetcode.com/problems/valid-phone-numbers/)

**Intuition**

Use a regular expression to identify phone numbers that match either of the two accepted formats:

- `(xxx) xxx-xxxx`
- `xxx-xxx-xxxx`

**Approach**

1. Use `grep` to search each line of `file.txt`.
2. Use `-E` to enable extended regular expressions.
3. Use `-x` to require the entire line to match the pattern.
4. Use alternation (`|`) to support both accepted area code formats.
5. Match the remaining seven digits with the required hyphen separator.

```bash
# Read from the file file.txt and output all valid phone numbers to stdout.
grep -xE '(\([0-9]{3}\) |[0-9]{3}-)[0-9]{3}-[0-9]{4}' file.txt
```

**Regular Expression Breakdown**

| Expression | Definition |
| --- | --- |
| `\(` | Literal opening parenthesis |
| `\)` | Literal closing parenthesis |
| `[0-9]` | Any digit from 0 through 9 |
| `{3}` | Exactly three occurrences |
| `{4}` | Exactly four occurrences |
| `-` | Literal hyphen |
| `\|` | Alternation (OR) |
| `()` | Groups expressions together |

**Complexity**

- Time: O(n) — where n is the total number of characters in the input file.
- Space: O(1) — the pattern requires constant auxiliary space, excluding input/output buffering.

**Takeaway**

Combining extended regular expressions with `grep` allows us to validate and filter structured text directly from the command line without implementing manual parsing logic.

---

### 195. Tenth Line

[LeetCode – Tenth Line](https://leetcode.com/problems/tenth-line/)

**Intuition**

Use the stream editor (`sed`) to extract a specific line from a text file without manually counting lines.

**Approach**

1. Use `sed` to process the input file line by line.
2. Use `-n` to suppress automatic output.
3. The `q` command tells `sed` to quit immediately after processing the tenth line rather than continuing through the remainder of the file.
4. Use `10p` to print only the tenth line.

```bash
# Read from the file file.txt and output the tenth line to stdout.
sed -n '10p;10q' file.txt
```

**Command Breakdown**

| Expression | Definition |
| --- | --- |
| `sed` | Stream editor for filtering and transforming text |
| `-n` | Suppress automatic output |
| `10` | Address of the tenth line |
| `p` | Print the selected line |

**Complexity**

- Time: O(n) — where n is the total size of the input file.
- Space: O(m) — where m is the maximum line length.

**Takeaway**

The `sed` utility provides a straightforward way to extract specific lines from a file without implementing manual iteration or pattern matching.