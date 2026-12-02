# Bash Shell Scripting – Practical Scripts

## Script-1: Check Number Greater Than, Equal To or Less Than 10

```bash
#!/bin/bash

echo "Enter a number:"
read number

if [ "$number" -gt 10 ]
then
    echo "Number is greater than 10"
elif [ "$number" -eq 10 ]
then
    echo "Number is equal to 10"
else
    echo "Number is less than 10"
fi
```

---

## Script-2: Check Positive, Negative or Zero

```bash
#!/bin/bash

echo "Enter a number:"
read number

if [ "$number" -gt 0 ]
then
    echo "Number is positive"
elif [ "$number" -lt 0 ]
then
    echo "Number is negative"
else
    echo "Number is zero"
fi
```

---

## Script-3: Password Validation – 3 Attempts

```bash
#!/bin/bash

password=linux
login_success=0

for attempt in 1 2 3
do
    echo "Enter a password:"
    read pass

    if [ "$pass" = "$password" ]
    then
        echo "Login success"
        login_success=1
        break
    else
        echo "Login failed"
    fi
done

if [ "$login_success" -eq 0 ]
then
    echo "Account locked"
fi
```

---

## Script-4: Check File Exists and Contains Data

```bash
#!/bin/bash

echo "Enter a file name:"
read filename

if [ -f "$filename" ] && [ -s "$filename" ]
then
    echo "File exists and contains data"
elif [ -f "$filename" ] && [ ! -s "$filename" ]
then
    echo "File exists but is empty"
else
    echo "File does not exist"
fi
```

---

## Script-5: Check Directory Exists

```bash
#!/bin/bash

echo "Enter a directory name:"
read dirname

if [ -d "$dirname" ]
then
    echo "Directory exists"
else
    echo "Directory does not exist"
fi
```

---

## Script-6: Check File Using Command-Line Argument

```bash
#!/bin/bash

file=$1

if [ -f "$file" ]
then
    echo "File exists"
else
    echo "File does not exist"
fi
```

Execution:

```bash
bash script.sh app.log
```

---

## Script-7: Check Multiple Files Using Arguments

```bash
#!/bin/bash

for file in "$@"
do
    if [ -f "$file" ]
    then
        echo "$file exists"
    else
        echo "$file does not exist"
    fi
done
```

Execution:

```bash
bash script.sh app.log docker.log nginx.log
```

---

## Script-8: Check File and Directory Permissions

```bash
#!/bin/bash

echo "Enter file name:"
read file

if [ -r "$file" ]
then
    echo "File has read permission"
fi

if [ -w "$file" ]
then
    echo "File has write permission"
fi

if [ -x "$file" ]
then
    echo "File has execute permission"
fi
```

---

## Script-9: Print Numbers Using For Loop

```bash
#!/bin/bash

for i in 1 2 3 4 5
do
    echo "$i"
done
```

---

## Script-10: Print Numbers Using While Loop

```bash
#!/bin/bash

i=1

while [ "$i" -le 10 ]
do
    echo "$i"
    i=$((i+1))
done
```

---

## Script-11: Check Multiple Files Using Function

```bash
#!/bin/bash

check_log() {

    for file in "$@"
    do
        if [ -f "$file" ] && [ -s "$file" ]
        then
            echo "$file exists and contains data"
        else
            echo "$file does not exist or is empty"
        fi
    done
}

check_log app.log docker.log
```

---

## Script-12: Check Disk Usage Using Function

```bash
#!/bin/bash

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
check_disk 60
```

---

## Script-13: Server Health Check Using Functions

```bash
#!/bin/bash

server_health() {
    echo "----- Server Health -----"
}

check_disk() {
    echo "Disk Usage:"
    df -h /
}

check_memory() {
    echo "Memory Usage:"
    free -h
}

check_cpu() {
    echo "CPU and Uptime:"
    uptime
}

server_health
check_disk
check_memory
check_cpu
```

---

## Script-14: Actual Disk Usage Monitoring

```bash
#!/bin/bash

check_disk() {

    disk_usage=$(df -h / | awk 'NR==2 {print $5}' | tr -d '%')

    if [ "$disk_usage" -ge 80 ]
    then
        echo "Disk usage is HIGH"
    else
        echo "Disk usage is NORMAL"
    fi
}

check_disk
```

---

## Script-15: CPU Usage Monitoring

```bash
#!/bin/bash

cpu_idle=$(top -bn1 | grep "%Cpu" | awk '{print $8}')
cpu_usage=$((100 - ${cpu_idle%.*}))

echo "CPU Usage: $cpu_usage%"

if [ "$cpu_usage" -ge 80 ]
then
    echo "CPU usage is high"
else
    echo "CPU usage is normal"
fi
```

---

## Script-16: Memory Usage Monitoring

```bash
#!/bin/bash

memory_check() {
    echo "Memory Usage:"
    free -h
}

memory_check
```

---

## Script-17: Check Application Log Files

```bash
#!/bin/bash

check_log() {

    file=$1

    if [ -f "$file" ] && [ -s "$file" ]
    then
        echo "$file exists and contains data"
    else
        echo "$file does not exist or is empty"
    fi
}

check_log app.log
```

---

## Script-18: Search Errors in Multiple Log Files

```bash
#!/bin/bash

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

## Script-19: Check Running Process

```bash
#!/bin/bash

check_service() {

    process=$1

    if pgrep -x "$process" >/dev/null
    then
        echo "$process is running"
    else
        echo "$process is not running"
    fi
}

check_service nginx
```

---

## Script-20: Website Health Check

```bash
#!/bin/bash

check_website() {

    url=$1

    status=$(curl -s -o /dev/null -w "%{http_code}" "$url")

    if [ "$status" -eq 200 ]
    then
        echo "Website is UP"
    else
        echo "Website is DOWN"
    fi
}

check_website https://google.com
```

---

## Script-21: Server Health Report

```bash
#!/bin/bash

echo "----- Server Health Report -----"

echo "Disk Usage:"
df -h /

echo "Memory Usage:"
free -h

echo "Server Uptime:"
uptime
```

---

## Script-22: Function With One Argument

```bash
#!/bin/bash

check_server() {

    echo "Checking server: $1"

}

check_server webserver
check_server database
```

---

## Script-23: Function With Two Arguments

```bash
#!/bin/bash

server_info() {

    echo "Environment: $1"
    echo "Server Name: $2"

}

server_info dev webserver
server_info production database
```

---

## Script-24: Create Application Log Using Heredoc

```bash
#!/bin/bash

cat > app.log <<EOF
Application started
Application running
Application completed
EOF

echo "Log file created successfully"
```

---

## Script-25: Append Error Message to Log File

```bash
#!/bin/bash

echo "Error: Application failed to connect" >> app.log

echo "Error message added to log file"
```

---
