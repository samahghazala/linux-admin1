# Senior Academy — Bash Control Flow & Linux Archiving Lab

This lab combines non-interactive Bash control flow with essential Linux archiving workflows. You will write practical scripts using `for` loops, `while` loops, and `if` conditions to automate service monitoring, file polling, and log backups, then practice creating, comparing, inspecting, and extracting compressed `tar` archives across different compression algorithms.

## Suggested Repository Structure

```text
.
├── README.md
└── scripts/
    ├── check_service.sh
    ├── wait_for_file.sh
    └── backup_logs.sh
```

---

## Task 1: Conditions & Loops

### 1. Service Status Sweep
Create a script named `check_service.sh` (or `check_services.sh`) that loops through a fixed list of service names (`sshd`, `firewalld`, `chronyd`) using a `for` loop. Inside the loop, use an `if` condition with `systemctl is-active --quiet` to print the service status.

```bash
#!/bin/bash

for service in sshd firewalld chronyd; do
    if systemctl is-active --quiet "$service"; then
        echo " $service is active"
    else
        echo " $service is not active"
    fi
done
```

**Execution & Output:**
```text
~$ bash check_service.sh
 sshd is active
 firewalld is active
 chronyd is active
```

### 2. File Wait Check
Create a script named `wait_for_file.sh` that checks for `/tmp/ready.flag` every 1 second up to 5 times using a `while` loop. Use an `if` condition to print `"File detected"` and exit immediately if the file exists (`-f`), or print `"Attempt <n>: still waiting"` otherwise.

```bash
#!/bin/bash

file="/tmp/ready.flag"
i=1

while [ "$i" -le 5 ]; do
    if [ -f "$file" ]; then
        echo "File Detected"
        exit 0
    else
        echo "Attempt $i : Still Waiting"
    fi

    if [ "$i" -lt 5 ]; then
        sleep 1
    fi
    i=$((i + 1))
done
```

**Execution & Output:**
```text
$ bash wait_for_file.sh
Attempt 1 : Still Waiting
Attempt 2 : Still Waiting
Attempt 3 : Still Waiting
Attempt 4 : Still Waiting
Attempt 5 : Still Waiting
```

### 3. Log File Backup
Create a script named `backup_logs.sh` that loops over all `.log` files inside `/var/log` (`for file in /var/log/*.log`) using a `for` loop. Inside the loop, check if the file is non-empty (`-s`): if so, copy it into `/tmp/log_backup` and print `"Backed up: <file>"`; otherwise, print `"Skipped empty: <file>"`. Create `/tmp/log_backup` at the start of the script using `mkdir -p`.

```bash
#!/bin/bash

mkdir -p /tmp/log_backup

for file in /var/log/*.log; do
    if [ -s "$file" ]; then
        cp "$file" /tmp/log_backup
        echo "Backed up: $file"
    else
        echo "skipped empty: $file"
    fi
done
```

**Execution & Output:**
```text
samah@localhost:~$ bash backup_logs.sh
skipped empty: /var/log/boot.log
Backed up: /var/log/dnf.librepo.log
Backed up: /var/log/dnf.log
Backed up: /var/log/dnf.rpm.log
Backed up: /var/log/hawkey.log

~$ ls -l /tmp/log_backup
total 528
-rw-r--r--. 1 samah samah 131540 Dec 18 20:48 dnf.librepo.log
-rw-r--r--. 1 samah samah 393011 Dec 18 20:48 dnf.log
-rw-r--r--. 1 samah samah   5114 Dec 18 20:48 dnf.rpm.log
-rw-r--r--. 1 samah samah    180 Dec 18 20:48 hawkey.log
```

---

## Task 2: Archive, Inspect & Extract

### 1. Create & Compare Archives
Compress `/tmp/log_backup` into three separate archive files using `gzip` (`/tmp/backup.tar.gz`), `bzip2` (`/tmp/backup.tar.bz2`), and `xz` (`/tmp/backup.tar.xz`), then inspect their sizes using `ls -lh`.

```bash
tar -cJvf /tmp/backup.tar.xz /tmp/log_backup/
tar -cjvf /tmp/backup.tar.bz2 /tmp/log_backup/
tar -czvf /tmp/backup.tar.gz /tmp/log_backup/
```

**Output:**
```text
~$ ls -lh /tmp/
-rw-r--r--. 1 samah samah 33K Dec 18 21:05 backup.tar.bz2
-rw-r--r--. 1 samah samah 53K Dec 18 21:00 backup.tar.gz
-rw-r--r--. 1 samah samah 37K Dec 18 21:05 backup.tar.xz
```

### 2. Inspect Archive Contents
List the contents of `/tmp/backup.tar.gz` without extracting it.

```bash
tar -tzf /tmp/backup.tar.gz
```

**Output:**
```text
tmp/log_backup/
tmp/log_backup/dnf.librepo.log
tmp/log_backup/dnf.log
tmp/log_backup/dnf.rpm.log
tmp/log_backup/hawkey.log
```

### 3. Extract to Another Path
Create `/tmp/restored_logs`, extract `/tmp/backup.tar.gz` into it using `-C`, and verify the extracted files.

```bash
mkdir -p /tmp/restored_logs
tar -xzf /tmp/backup.tar.gz -C /tmp/restored_logs
ls -la /tmp/restored_logs
```

**Output:**
```text
~$ ls -l /tmp/restored_logs/tmp/log_backup/
total 528
-rw-r--r--. 1 samah samah 131540 Dec 18 20:49 dnf.librepo.log
-rw-r--r--. 1 samah samah 393011 Dec 18 20:49 dnf.log
-rw-r--r--. 1 samah samah   5114 Dec 18 20:49 dnf.rpm.log
-rw-r--r--. 1 samah samah    180 Dec 18 20:49 hawkey.log
```
