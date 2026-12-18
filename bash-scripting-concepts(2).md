# Bash Shell Scripting – DevOps Learning Notes (Part 2)

These notes continue from **Section 14: DevOps Practical Shell Scripting** in Part 1.

---

## 15. Case Statement

The `case` statement is used when we need to choose one action from several options. It is useful for creating menus.

**Syntax:**

```bash
case "$variable" in
    option1)
        commands
        ;;
    option2)
        commands
        ;;
    *)
        commands
        ;;
esac
```

**Example – Server monitoring menu:**

```bash
#!/bin/bash

echo "Choose an option:"
echo "1. Disk"
echo "2. Memory"
echo "3. Uptime"

read choice

case "$choice" in
    1)
        df -h
        ;;
    2)
        free -h
        ;;
    3)
        uptime
        ;;
    *)
        echo "Invalid option"
        ;;
esac
```

**Important points:**

- `case` checks a value against different options.
- `;;` ends the commands for one option.
- `*)` is the default option when no other pattern matches.
- `esac` closes the case statement.

**DevOps use case:** Create a menu to check disk, memory, uptime, or application status.

---

## 16. Exit Status – `$?`

Every command returns an exit status after it runs.

- `0` means the command completed successfully.
- A non-zero value means the command failed.

`$?` stores the exit status of the most recently executed command.

**Example:**

```bash
mkdir backup
status=$?

if [ "$status" -eq 0 ]
then
    echo "Directory created successfully"
else
    echo "Directory creation failed"
fi
```

**Explanation:**

- `mkdir backup` tries to create the directory.
- `status=$?` saves the result of that command.
- The `if` statement checks whether the saved status is `0`.

**Important:** Capture `$?` immediately after the command whose result you want to check.

**DevOps use case:** Check whether a deployment, backup, or other command completed successfully.

---

## 17. Input Validation

Input validation means checking the value entered by a user before using it.

We practised `-z`, which checks whether a string is empty.

**Example:**

```bash
#!/bin/bash

echo "Enter your name:"
read name

if [ -z "$name" ]
then
    echo "Please enter your name"
else
    echo "Hello $name"
fi
```

**Explanation:**

- `read name` accepts input.
- `-z "$name"` checks whether the value is empty.
- If the value is empty, the first message is displayed.
- Otherwise, the script displays the entered name.

**DevOps use case:** Check that a required value, such as a server name, was entered before continuing a script.

---

## 18. Arrays

An array stores multiple values under one variable name.

**Example:**

```bash
tools=("git" "docker" "jenkins" "mysql")
```

### 18.1 Access Array Elements

Array indexing starts at `0`.

```bash
echo "${tools[0]}"
echo "${tools[1]}"
```

Output:

```text
git
docker
```

### 18.2 Display All Elements

```bash
echo "${tools[@]}"
```

### 18.3 Count Array Elements

```bash
echo "${#tools[@]}"
```

### 18.4 Add an Element

```bash
tools+=("terraform")
```

### 18.5 Update an Element

```bash
tools[1]="podman"
```

### 18.6 Delete an Element

```bash
unset 'tools[2]'
```

Deleting an element does not automatically re-number the remaining array indexes.

### 18.7 Delete the Complete Array

```bash
unset tools
```

### 18.8 Loop Through an Array

```bash
tools=("git" "docker" "jenkins")

for tool in "${tools[@]}"
do
    echo "$tool"
done
```

**DevOps use case:** Store a list of server names, services, or tools and process each value in a loop.

---

## 19. Backup Script

A backup is an extra copy of a file. If the original file is lost or damaged, the backup copy can be used.

### 19.1 Create a Simple Backup

```bash
#!/bin/bash

source="app.log"
destination="backup"

if [ -f "$source" ]
then
    cp "$source" "$destination/"
    echo "Backup created successfully"
else
    echo "Source file not found"
fi
```

**Explanation:**

- `source` contains the file that we want to copy.
- `destination` is the directory where the copy will be stored.
- `-f` checks whether the source file exists.
- `cp` copies the file into the backup directory.

Make sure the destination directory exists before running this example.

### 19.2 Create a Backup with a Timestamp

A timestamp adds the date and time to the backup filename. This helps us identify different backup copies.

```bash
#!/bin/bash

source="app.log"
timestamp=$(date +%y%m%d_%I%M%S%p)
destination="app_$timestamp.log"

if [ -f "$source" ]
then
    cp "$source" "$destination"
    echo "Backup created: $destination"
else
    echo "Source file not found"
fi
```

**Explanation:**

- `date` gets the current date and time.
- `$(...)` stores the command output in the variable.
- `%y%m%d` represents the date.
- `%I%M%S%p` represents 12-hour time, minutes, seconds, and AM/PM.
- The timestamp makes each backup filename different.

**DevOps use case:** Create dated copies of application logs or configuration files before making changes.

---

## 20. Cron Jobs

Cron is used to schedule commands or scripts to run automatically at specific times. A crontab is used to define those scheduled jobs.

**Cron timing format:**

```text
minute hour day-of-month month day-of-week command
```

| Field | Meaning |
|---|---|
| 1 | Minute (0–59) |
| 2 | Hour (0–23) |
| 3 | Day of month (1–31) |
| 4 | Month (1–12) |
| 5 | Day of week (0–7; Sunday can be 0 or 7) |
| 6 | Command or script |

**Examples:**

| Cron expression | Meaning |
|---|---|
| `30 20 * * *` | Every day at 8:30 PM |
| `45 23 * * *` | Every day at 11:45 PM |
| `0 6 * * 7` | Every Sunday at 6:00 AM |
| `30 9 * * 1` | Every Monday at 9:30 AM |
| `*/5 * * * *` | Every 5 minutes |

### Useful Crontab Commands

```bash
crontab -e
```
Edit scheduled jobs.

```bash
crontab -l
```
List scheduled jobs.

```bash
crontab -r
```
Remove the current user's crontab. Use this carefully.

### Redirecting Output

```bash
*/30 * * * * /path/to/script.sh >> /path/to/disk.log
```

- `>` overwrites the file.
- `>>` appends output to the file.

**Important difference:**

- Cron is the scheduling service.
- Crontab is where a user's scheduled jobs are configured.

**DevOps use case:** Schedule regular backups, log cleanup, or server checks.

---

## 21. Select Statement

The `select` statement creates a numbered menu automatically. The selected option is stored in a variable, and we can use `case` to decide what action to perform.

**Example:**

```bash
#!/bin/bash

select choice in disk memory server-uptime exit
do
    case "$choice" in
        disk)
            df -h
            ;;
        memory)
            free -h
            ;;
        server-uptime)
            uptime
            ;;
        exit)
            echo "Exiting menu"
            break
            ;;
        *)
            echo "Invalid option"
            ;;
    esac
done
```

**Explanation:**

- `select` displays the menu with numbered options.
- The selected option is stored in `choice`.
- `case` runs the matching commands.
- `break` stops the menu loop when the user chooses `exit`.
- `*)` handles an invalid selection.

**Important:** Without `break`, the menu continues to appear after an option is selected. That is useful when the user should be able to perform multiple checks.

**DevOps use case:** Build an interactive menu for common server checks.

---

### 21.1 PS3 – Special Bash Variable

`PS3` is a special Bash variable used with the `select` statement.

It defines the prompt message displayed below the numbered menu, asking the user to select an option.

**Example:**

```bash
#!/bin/bash

PS3="Select your server: "

select server in nginx docker jenkins exit
do
    case "$server" in
        nginx)
            echo "Checking Nginx"
            ;;
        docker)
            echo "Checking Docker"
            ;;
        jenkins)
            echo "Checking Jenkins"
            ;;
        exit)
            echo "Exiting..."
            break
            ;;
        *)
            echo "Invalid option"
            ;;
    esac
done
```

**Output:**

```text
1) nginx
2) docker
3) jenkins
4) exit
Select your server:
```

**Explanation:**

- `select` displays the numbered menu.
- `PS3` changes the prompt message displayed below the menu.
- Without defining `PS3`, Bash displays its default prompt: `#?`.

**Remember:**

- `select` = Displays the numbered menu.
- `PS3` = Changes the message asking the user to select an option.

**DevOps use case:** Customize interactive menus used for checking server status or managing services.

--- 

## 22. Read a File Line by Line

A `while` loop with `read` can process a text file one line at a time.

**Example:**

Assume `servers.txt` contains:

```text
web-server
app-server
db-server
```

Script:

```bash
#!/bin/bash

while read -r line
do
    echo "Checking server: $line"
done < servers.txt
```

**Explanation:**

- `while` repeats the commands for each line read.
- `read -r line` reads one line and stores it in the `line` variable.
- `-r` prevents backslashes from being treated as escape characters.
- `done < servers.txt` sends the file contents to the loop as input.

If the file contains 3 lines, the loop processes 3 lines.

**DevOps use case:** Read a list of server names from a file and run a check for each server.

---

## 23. String Manipulation – Basics Practised

String manipulation means changing or working with text stored in a variable.

### 23.1 Convert a String to Uppercase

Use `${variable^^}`.

```bash
name="komal"
echo "${name^^}"
```

Output:

```text
KOMAL
```

### 23.2 Convert a String to Lowercase

Use `${variable,,}`.

```bash
name="DEVOPS"
echo "${name,,}"
```

Output:

```text
devops
```
---
# 24. SED (Stream Editor)

## 24.1 What is sed?

`sed` stands for Stream Editor.

It is a Linux command used to search, replace, delete and print text from files.

**Why do we use sed in DevOps?**

- To update configuration files.
- To replace development values with production values.
- To modify Kubernetes YAML files.
- To delete unwanted lines from files.
- To automate text changes using shell scripts.

## 24.2 Basic Syntax

```bash
sed 'command' filename
```

Example:

```bash
sed 's/development/production/' server.txt
```

This replaces the first occurrence of `development` on each line with `production`.

**Important:** By default, sed displays modified output but does not change the original file.

## 24.3 Substitution (s)

The `s` command is used to replace text.

Syntax:

```bash
sed 's/old_text/new_text/' filename
```

Example:

```bash
sed 's/testing/production/' app.conf
```

This replaces the first matching occurrence on each line.

## 24.4 In-place Editing (-i)

The `-i` option modifies the original file directly.

Example:

```bash
sed -i 's/development/production/' deployment.yaml
```

Verify the changes:

```bash
cat deployment.yaml
```

**Difference:**

```bash
sed 's/dev/prod/' app.conf
```
Displays modified output only.

```bash
sed -i 's/dev/prod/' app.conf
```
Modifies the original file.

## 24.5 Global Replacement (g)

By default, `sed` replaces only the first matching occurrence on each line.

The `g` option replaces all matching occurrences on each line.

Example file:

```text
docker docker jenkins
docker nginx docker
```

Without `g`:

```bash
sed 's/docker/kubernetes/' server.txt
```

Output:

```text
kubernetes docker jenkins
kubernetes nginx docker
```

With `g`:

```bash
sed 's/docker/kubernetes/g' server.txt
```

Output:

```text
kubernetes kubernetes jenkins
kubernetes nginx kubernetes
```

**Remember:**
- `s` = first matching occurrence per line.
- `g` = all matching occurrences per line.

## 24.6 Delete Lines (d)

The `d` command deletes lines from the output.

**Delete a specific line:**

```bash
sed '3d' server.txt
```

This deletes line number 3 from the displayed output.

**Permanently delete a specific line:**

```bash
sed -i '3d' server.txt
```

This modifies the original file.

**Delete lines containing a specific word:**

```bash
sed '/docker/d' server.txt
```

This deletes entire lines containing `docker` from the displayed output.

**Permanently delete matching lines:**

```bash
sed -i '/testing/d' app.conf
```

This removes every line containing `testing` from the original file.

## 24.7 Print Specific Lines (p)

The `p` command is used to print selected lines.

Syntax:

```bash
sed -n 'line_numberp' filename
```

Example:

```bash
sed -n '2p' server.txt
```

This displays only line number 2.

**Remember:**
- `-n` suppresses normal output.
- `p` prints the selected line.

## 24.8 Practical DevOps Examples

**1. Change Kubernetes namespace:**

```bash
sed -i 's/namespace: development/namespace: production/' deployment.yaml
```

**2. Change application port:**

```bash
sed -i 's/8080/9090/' application.properties
```

**3. Replace all occurrences of an environment name:**

```bash
sed -i 's/testing/production/g' app.conf
```

**4. Delete unwanted configuration lines:**

```bash
sed -i '/debug=true/d' app.conf
```
