# Lab: Foundational Bash Scripting

## Lab Objectives
This lab builds foundational Bash scripting skills through hands-on system tasks. You will start by writing simple sequential scripts, progress to controlling command execution with `&&` and `||` conditional operators, and finish by organizing reusable logic using variables, positional arguments, and functions.

---

## Task 1: Basic Shell Scripts
> **Constraint:** Use standard commands and redirection only — no variables or functions.

### 1. System Snapshot
Create a script named `sys_snapshot.sh` that prints the current date and time, the current logged-in user, and the system uptime on separate lines.

* **Script (`sys_snapshot.sh`)**
  ```bash
  #!/bin/bash
  echo "================================================"
  echo "The current date is : "
  date
  echo "================================================"
  echo "The current user is : "
  whoami
  echo "================================================"
  echo "The system up time is :"
  uptime
  echo "================================================"
  ```

* **Execution & Output**
  ```console
  $ bash sys_snapshot.sh
  ================================================
  The current date is : 
  Thu Dec  3 12:23:53 AM EET 2026
  ================================================
  The current user is : 
  samah
  ================================================
  The system up time is :
   00:23:53 up 13:35,  2 users,  load average: 0.67, 0.71, 0.53
  ================================================
  ```

---

### 2. Disk & Memory Check
Create a script named `resources.sh` that displays human-readable disk usage for `/` and current memory usage.

* **Script (`resources.sh`)**
  ```bash
  #!/bin/bash

  echo "================================================"
  echo "The disk usage for / is "
  df -h /
  echo "================================================"
  echo "The free memory is "
  free -h
  echo "================================================"
  ```

* **Execution & Output**
  ```console
  $ bash resources.sh
  ================================================
  The disk usage for / is 
  Filesystem             Size  Used Avail Use% Mounted on
  /dev/mapper/rhel-root   27G  5.9G   21G  23% /
  ================================================
  The free memory is 
                 total        used        free      shared  buff/cache   available
  Mem:           1.6Gi       1.0Gi       320Mi        13Mi       508Mi       662Mi
  Swap:          2.0Gi       967Mi       1.1Gi
  ================================================
  ```

---

### 3. Log File Setup
Create a script named `init_lab.sh` that creates a directory named `lab_output` in the current path and writes `"Lab started"` into `lab_output/status.txt`.

* **Script (`init_lab.sh`)**
  ```bash
  #!/bin/bash

  mkdir -p lab_output
  echo "Lab started" > lab_output/status.txt
  ```

* **Execution & Output**
  ```console
  $ bash init_lab.sh
  $ cat lab_output/status.txt
  Lab started
  ```

---

## Task 2: Conditional Execution (`&&` and `||`)
> **Constraint:** Use `&&` and `||` only — do not use `if` statements.

### 1. Directory Creation Check
Write a command or short script that tries to create a directory called `/tmp/test_dir`, prints `"Directory ready"` if it succeeds, or prints `"Failed to create directory"` if it fails.

* **Script (`creating_dir.sh`)**
  ```bash
  #!/bin/bash

  mkdir /tmp/test_dir && echo "Directory is ready" || echo "Failed to create directory"
  ```

* **Execution & Output**
  ```console
  $ bash creating_dir.sh
  Directory is ready

  $ ls -ld /tmp/test_dir
  drwxr-xr-x. 2 samah samah 6 Dec  3 00:45 /tmp/test_dir

  $ bash creating_dir.sh
  mkdir: cannot create directory ‘/tmp/test_dir’: File exists
  Failed to create directory
  ```

---

### 2. File Access Test
Write a one-line command sequence that checks if `/etc/hosts` can be listed with `ls -l /etc/hosts`, prints `"Hosts file is accessible"` on success, and prints `"Hosts file is missing or inaccessible"` on failure.

* **Script (`access.sh`)**
  ```bash
  #!/bin/bash

  # Check if /etc/hosts is accessible
  ls -l /etc/hosts && echo "Hosts file is accessible" || echo "Hosts file is missing or inaccessible"
  ```

* **Execution & Output**
  ```console
  $ bash access.sh
  -rw-r--r--. 1 root root 384 Nov 29  2023 /etc/hosts
  Hosts file is accessible
  ```

---

### 3. Command Availability Check
Write a command sequence that checks if `systemctl` is available (`which systemctl`), prints `"systemd is present"` if found, or prints `"systemd not found"` if not found.

* **Script (`sys_check.sh`)**
  ```bash
  #!/bin/bash

  which systemctl && echo "systemd is present" || echo "systemd not found"
  ```

* **Execution & Output**
  ```console
  $ bash sys_check.sh
  /usr/bin/systemctl
  systemd is present
  ```