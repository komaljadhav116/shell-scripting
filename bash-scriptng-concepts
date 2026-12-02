# Bash Shell Scripting – DevOps Learning Notes

## 1. What is Bash Shell Scripting?

Bash scripting is a way to automate multiple Linux tasks by writing commands inside a script file.

**Why do DevOps engineers use Bash scripting?**

- Automate repetitive tasks.
- Monitor server health.
- Check disk, CPU and memory usage.
- Monitor application logs.
- Automate deployments and backups.

**Basic script structure:**

```bash
#!/bin/bash

echo "Hello DevOps"
```

- `#!/bin/bash` – Specifies Bash as the interpreter.
- `echo` – Displays output.

Execute a script:

```bash
bash script.sh
```

---

## 2. Variables

A variable stores information that can be reused in a script.

**Syntax:**

```bash
variable_name="value"
```

**Example:**

```bash
name="Komal"
role="DevOps Engineer"

echo "$name"
echo "$role"
```

**Output:**

```text
Komal
DevOps Engineer
```

**Important points:**

- Do not use spaces around `=` when assigning values.
- Use `$` to access a variable.
- Variable names are case-sensitive.

**DevOps example:**

```bash
server="webserver"
environment="production"

echo "Server: $server"
echo "Environment: $environment"
```

---

## 3. User Input – `read`

The `read` command accepts input from the user and stores it in a variable.

**Example:**

```bash
echo "Enter your name:"
read name

echo "Welcome $name"
```

**Explanation:**

- `read name` accepts user input.
- The entered value is stored in `name`.
- `$name` displays the stored value.

**DevOps example:**

```bash
echo "Enter server name:"
read server

echo "Checking server: $server"
```

---

## 4. Conditional Statements

Conditional statements execute commands based on whether a condition is true or false.

### 4.1 if statement

Used when you want to execute commands only if a condition is true.

**Syntax:**

```bash
if [ condition ]
then
    commands
fi
```

**Example:**

```bash
number=20

if [ "$number" -gt 10 ]
then
    echo "Number is greater than 10"
fi
```

### 4.2 if-else statement

Used when you want to perform one action if the condition is true and another if it is false.

**Example:**

```bash
number=5

if [ "$number" -gt 10 ]
then
    echo "Number is greater than 10"
else
    echo "Number is less than or equal to 10"
fi
```

### 4.3 if-elif-else statement

Used when you need to check multiple conditions.

**Example:**

```bash
number=10

if [ "$number" -gt 10 ]
then
    echo "Greater than 10"
elif [ "$number" -eq 10 ]
then
    echo "Equal to 10"
else
    echo "Less than 10"
fi
```

---

## 5. Comparison Operators

Comparison operators are used inside conditions to compare numbers or strings.

### Numeric operators

| Operator | Meaning | Example |
|---|---|---|
| `-eq` | Equal | `[ "$a" -eq "$b" ]` |
| `-ne` | Not equal | `[ "$a" -ne "$b" ]` |
| `-gt` | Greater than | `[ "$a" -gt "$b" ]` |
| `-lt` | Less than | `[ "$a" -lt "$b" ]` |
| `-ge` | Greater than or equal | `[ "$a" -ge "$b" ]` |
| `-le` | Less than or equal | `[ "$a" -le "$b" ]` |

### String operators

| Operator | Meaning |
|---|---|
| `=` | Strings are equal |
| `!=` | Strings are not equal |
| `-z` | String is empty |
| `-n` | String is not empty |

**Example:**

```bash
password="admin123"

if [ "$password" = "admin123" ]
then
    echo "Login successful"
else
    echo "Invalid password"
fi
```

---

## 6. File Test Operators

File test operators check whether files and directories exist and whether they have particular properties.

| Operator | Meaning |
|---|---|
| `-f` | Checks whether a regular file exists |
| `-d` | Checks whether a directory exists |
| `-e` | Checks whether a file or directory exists |
| `-s` | Checks whether a file exists and contains data |
| `! -s` | Checks whether a file is empty |
| `-r` | Checks read permission |
| `-w` | Checks write permission |
| `-x` | Checks execute permission |

**Example: Check a log file**

```bash
echo "Enter log file name:"
read file

if [ -f "$file" ] && [ -s "$file" ]
then
    echo "File exists and contains data"
else
    echo "File is missing or empty"
fi
```

**DevOps use case:** Check application log files before processing them.

---

## 7. Logical Operators

Logical operators combine multiple conditions.

| Operator | Meaning |
|---|---|
| `&&` | AND – Both conditions must be true |
| `||` | OR – At least one condition must be true |
| `!` | NOT – Reverses a condition |

**Example – AND:**

```bash
if [ -f app.log ] && [ -s app.log ]
then
    echo "Log file exists and contains data"
else
    echo "Log file missing or empty"
fi
```

Both conditions must be true.

---

## 8. Loops

Loops execute a block of code repeatedly.

### 8.1 for loop

Used when you want to repeat commands for a list of values.

**Syntax:**

```bash
for variable in values
do
    commands
done
```

**Example:**

```bash
for i in 1 2 3
do
    echo "$i"
done
```

**Output:**

```text
1
2
3
```

**DevOps example:**

```bash
for server in web app database
do
    echo "Checking $server server"
done
```

### 8.2 while loop

Used to repeat commands while a condition remains true.

**Example:**

```bash
i=1

while [ "$i" -le 5 ]
do
    echo "$i"
    i=$((i+1))
done
```

Here, the loop runs while `i` is less than or equal to 5.

### 8.3 break

`break` stops a loop immediately.

**Example:**

```bash
for i in 1 2 3 4 5
do
    if [ "$i" -eq 3 ]
    then
        break
    fi

    echo "$i"
done
```

**Output:**

```text
1
2
```

---

## 9. Command-Line Arguments

Arguments allow us to pass values to a shell script when executing it.

**Example script:**

```bash
#!/bin/bash

echo "Student: $1"
echo "Technology: $2"
```

Execute:

```bash
bash student.sh Komal DevOps
```

**Output:**

```text
Student: Komal
Technology: DevOps
```

### Important argument variables

| Variable | Explanation |
|---|---|
| `$1` | First argument |
| `$2` | Second argument |
| `$3` | Third argument |
| `$8` | Eighth argument |
| `${10}` | Tenth argument |
| `$#` | Total number of arguments |
| `$@` | All arguments |

**Why `${10}` instead of `$10`?**

Bash interprets `$10` as `$1` followed by `0`. Braces tell Bash to read the complete positional parameter number.

Example:

```bash
show_args() {
    echo "${10}"
}

show_args A B C D E F G H I J
```

Output:

```text
J
```

---

## 10. Functions

A function is a block of code that we define once and call whenever required.

**Why use functions?**

Functions help us reuse code instead of writing the same commands repeatedly.

### 10.1 Basic function

```bash
welcome() {
    echo "Welcome to DevOps"
}

welcome
```

- `welcome()` – Defines the function.
- Commands inside `{ }` – Function body.
- `welcome` – Calls the function.

### 10.2 Function with arguments

Arguments pass values to functions.

```bash
student_info() {
    echo "Student: $1"
    echo "Technology: $2"
}

student_info Komal DevOps
```

Here:
- `$1` = Komal
- `$2` = DevOps

### 10.3 Multiple functions

```bash
check_disk() {
    echo "Disk Usage:"
    df -h /
}

check_memory() {
    echo "Memory Usage:"
    free -h
}

check_cpu() {
    echo "CPU and uptime:"
    uptime
}

check_disk
check_memory
check_cpu
```

### 10.4 Function with if-else

```bash
check_disk() {
    disk_usage=$1

    if [ "$disk_usage" -ge 80 ]
    then
        echo "Disk usage is high"
    else
        echo "Disk usage is normal"
    fi
}

check_disk 85
check_disk 45
```

### 10.5 Function with multiple arguments and for loop

```bash
check_log() {
    for file in "$@"
    do
        if [ -f "$file" ] && [ -s "$file" ]
        then
            echo "$file exists and contains data"
        else
            echo "$file is missing or empty"
        fi
    done
}

check_log app.log docker.log
```

**Explanation:**

- `"$@"` passes all arguments.
- `for` processes each filename separately.
- `$file` stores the current filename.
- The `if` condition checks that file.

---

## 11. Command Substitution

Command substitution captures the output of a command and stores it in a variable.

**Syntax:**

```bash
variable=$(command)
```

**Example:**

```bash
current_date=$(date)

echo "$current_date"
```

Here, the output of `date` is stored in `current_date`.

**DevOps example:**

```bash
disk_usage=$(df -h / | awk 'NR==2 {print $5}' | tr -d '%')

echo "Disk Usage: $disk_usage%"
```

---

## 12. Text Processing

### 12.1 grep

`grep` searches for specific text or patterns in files.

```bash
grep "ERROR" app.log
```

Quiet search:

```bash
grep -q "ERROR" app.log
```

`-q` searches without displaying matching lines. Its exit status indicates whether a match was found.

### 12.2 AWK

AWK extracts and processes fields from text.

**Syntax:**

```bash
awk 'pattern { action }' filename
```

Important AWK variables:

| Variable | Explanation |
|---|---|
| `$0` | Complete line |
| `$1` | First field |
| `$2` | Second field |
| `$3` | Third field |
| `NF` | Number of fields |
| `NR` | Current record number |
| `BEGIN` | Executes before input processing |
| `END` | Executes after input processing |

Example:

```bash
awk '{print $1}' employee.txt
```

Prints the first field from every line.

CSV example:

```bash
awk -F, '{print $1, $2}' employee.csv
```

`-F,` sets the field separator to a comma.

### 12.3 tr

`tr` translates or deletes characters.

Example:

```bash
echo "80%" | tr -d '%'
```

Output:

```text
80
```

Useful for removing `%` before numeric comparison.

---

## 13. Here Document (Heredoc)

A heredoc allows us to provide multiple lines of text to a command.

**Example:**

```bash
cat > app.log <<EOF
Application started
Application running
Application completed
EOF
```

- `<<EOF` starts the input.
- `EOF` on a new line ends the input.
- `>` replaces existing content.
- `>>` appends new content.

---

## 14. DevOps Practical Shell Scripting

### 14.1 Server health monitoring

```bash
#!/bin/bash

echo "Server Health Report"

echo "Disk Usage:"
df -h /

echo "Memory Usage:"
free -h

echo "Server Uptime:"
uptime
```

### 14.2 Disk usage alert

```bash
disk_usage=$(df -h / | awk 'NR==2 {print $5}' | tr -d '%')

if [ "$disk_usage" -ge 80 ]
then
    echo "Disk usage is high"
else
    echo "Disk usage is normal"
fi
```

### 14.3 CPU monitoring

```bash
cpu_idle=$(top -bn1 | grep "%Cpu" | awk '{print $8}')
cpu_usage=$((100 - ${cpu_idle%.*}))

echo "CPU Usage: $cpu_usage%"
```

### 14.4 Memory monitoring

```bash
free -h
```

### 14.5 Process monitoring

```bash
if pgrep -x nginx >/dev/null
then
    echo "Nginx is running"
else
    echo "Nginx is not running"
fi
```

### 14.6 Website health check

```bash
status=$(curl -s -o /dev/null -w "%{http_code}" https://google.com)

if [ "$status" -eq 200 ]
then
    echo "Website is UP"
else
    echo "Website is DOWN"
fi
```

### 14.7 Application log monitoring

```bash
check_errors() {
    for file in "$@"
    do
        if grep -q "Error" "$file"
        then
            echo "Error found in $file"
        else
            echo "No Error found in $file"
        fi
    done
}

check_errors app.log dev.log
```

---
