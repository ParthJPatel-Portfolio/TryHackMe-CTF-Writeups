# 🏚️ TryHackMe Advent of Cyber 2026 – Day 4: /home Alone

![Platform](https://img.shields.io/badge/Platform-TryHackMe-212C42?logo=tryhackme&logoColor=white)
![Event](https://img.shields.io/badge/Event-Advent%20of%20Cyber%202026-red)
![Category](https://img.shields.io/badge/Category-Linux%20Fundamentals-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

| | |
|---|---|
| **Room** | [/home Alone – TryHackMe](https://tryhackme.com/room/linuxcli-aoc2026-h0bct7wopg) |
| **Category** | Linux Fundamentals |
| **Focus** | Linux CLI, filesystem navigation, system enumeration, Bash scripts |

---

## 📑 Table of Contents

1. [Overview](#1-overview)
2. [Linux CLI Commands](#2-linux-cli-commands)
3. [Practical Investigation](#3-practical-investigation)
4. [Key Concepts Learned](#4-key-concepts-learned)
5. [Key Takeaways](#5-key-takeaways)
6. [Conclusion](#6-conclusion)

---

## 1. Overview

This room introduced essential Linux command-line skills through an investigation of an abandoned web server discovered in Wareville.

The objective was to explore the Linux environment, identify system information, examine existing files, and investigate a web application and its associated Bash script.

### 🎯 Learning Objectives

- Navigate the Linux filesystem
- Read and inspect files using terminal commands
- Identify users, hostnames, and system uptime
- Understand Linux directory structures
- Inspect Bash scripts and running web services

---

## 2. Linux CLI Commands

| Command | Purpose |
|---|---|
| `pwd` | Displays the current working directory |
| `ls` | Lists files and directories |
| `ls -la` | Displays detailed file information, including hidden files |
| `whoami` | Identifies the currently logged-in user |
| `hostname` | Displays the system's hostname |
| `uptime -p` | Shows how long the system has been running |
| `cat` | Displays file contents |
| `cd` | Changes the current directory |
| `less` | Allows interactive viewing of file contents |
| `cat file \| less` | Pipes file contents into an interactive viewer |

---

## 3. Practical Investigation

<img width="590" height="702" alt="image" src="https://github.com/user-attachments/assets/dcf5d85a-e021-4ee0-88fb-3d1a4fab0e5e" />

<img width="850" height="177" alt="image" src="https://github.com/user-attachments/assets/07c25c52-063d-4cd7-a4ec-effc8290a849" />


### Step 1: Identify the Current Environment

Started by identifying the current user and working directory.

```bash
pwd
whoami
hostname
```

This revealed the logged-in account and the machine's hostname.

### Step 2: Examine System Uptime

```bash
uptime -p
```

The system had been running for over **397 days**, indicating the machine had been left operational for an extended period.

### Step 3: Inspect Existing Files

Examined a text file containing development notes:

```bash
cat notes.txt
```

The notes revealed information about an older software project, including development history, unfinished tasks, and references to a project named **ECTO1**.

### Step 4: Explore the Web Server Directory

Navigated to the Apache web server directory:

```bash
cd /var/www/
ls
cd ecto1
ls
```

Identified three important files:

- `call-ecto1.sh`
- `index.html`
- `quotes.txt`

This provided an overview of the application's directory structure.

### Step 5: Investigate the Bash Script

```bash
cat call-ecto1.sh | less
```

The script contained Bash functions and logic supporting both command-line and CGI execution. I also identified URL-decoding logic that handled encoded input.

This demonstrated how Bash scripts can automate tasks and support basic web application functionality.

---

## 4. Key Concepts Learned

| Concept | Description |
|---|---|
| **Filesystem Navigation** | Understanding directories, absolute and relative paths, and locating important files |
| **System Enumeration** | Using basic commands to identify the current user, hostname, and system uptime |
| **File Inspection** | Reading configuration files, notes, and scripts directly through the terminal |
| **Bash Scripting** | Understanding how shell scripts execute commands and implement functionality |
| **Pipes** | Using `\|` to pass the output of one command into another for further processing |

---

## 5. Key Takeaways

- Linux command-line fundamentals
- Filesystem navigation and directory structures
- Basic system enumeration
- File and script inspection
- Bash scripting fundamentals
- Command piping and output handling
- Web server directory investigation

---

## 6. Conclusion

This room reinforced the importance of Linux CLI fundamentals in cybersecurity. Being comfortable with terminal commands makes it easier to investigate systems, inspect files, understand running services, and troubleshoot potential security issues.

These skills are particularly valuable for **SOC analysts** and security professionals working with Linux servers, security tools, and incident investigations.

**Status:** ✅ Successfully completed TryHackMe Advent of Cyber 2026 – Day 4: /home Alone
