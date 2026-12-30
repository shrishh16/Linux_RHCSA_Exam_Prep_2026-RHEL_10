# Introduction to Linux — Complete Study Notes

> Phase 1 Foundation | Lesson 1  
> Written in simple, detailed language for absolute beginners.

---

## Table of Contents

1. [What is an Operating System?](#1-what-is-an-operating-system)
2. [What is Linux?](#2-what-is-linux)
3. [A Short History of Linux](#3-a-short-history-of-linux)
4. [Linux Distributions (Distros)](#4-linux-distributions-distros)
5. [Linux Architecture — The Big Picture](#5-linux-architecture--the-big-picture)
6. [Components of Linux Architecture (Detailed)](#6-components-of-linux-architecture-detailed)
7. [How a Command Actually Runs](#7-how-a-command-actually-runs)
8. [Where Linux is Used (Applications)](#8-where-linux-is-used-applications)
9. [Core Linux Ideas: Multi-User & Multi-Tasking](#9-core-linux-ideas-multi-user--multi-tasking)
10. [Open Source — What It Means for You](#10-open-source--what-it-means-for-you)
11. [Key Takeaways](#11-key-takeaways)
12. [Self-Check Questions](#12-self-check-questions)

---

## 1. What is an Operating System?

Before understanding Linux, understand what an **Operating System (OS)** is.

An operating system is software that sits between you and the computer hardware. It makes the machine usable.

| Layer | Role | Simple Analogy |
|-------|------|----------------|
| **Hardware** | CPU, RAM, disk, network card | The body |
| **Operating System** | Manages hardware, runs programs, stores files | The brain + nervous system |
| **Applications** | Browser, editor, database, scripts | The work you do |

On Windows, the OS is Windows. On a Mac, it is macOS. On servers, cloud machines, and many other systems, it is often **Linux**.

---

## 2. What is Linux?

### Two meanings (beginners often mix these up)

| Term | Meaning |
|------|---------|
| **Linux kernel** | The core of the operating system — talks to hardware, manages memory, processes, and devices |
| **Linux distribution (distro)** | Kernel + tools + apps + installer packaged as a complete system (e.g. RHEL, Ubuntu, CentOS Stream) |

When people say **"I installed Linux,"** they almost always mean a **distribution**, not just the kernel alone.

### In simple words

> **Linux is an operating system family built around the Linux kernel. It is free, open source, and used everywhere — from servers and cloud to phones and supercomputers.**

### Why Linux matters (especially for RHCSA)

- Powers most **servers** and **cloud VMs**
- Free and open source — you can study and practice without buying the OS
- Stable, secure, and scriptable — ideal for system administrators
- **RHCSA exam** is based on **Red Hat Enterprise Linux (RHEL)** family

---

## 3. A Short History of Linux

You don't need dates for the exam, but the story helps everything click.

| Year / Era | What Happened |
|------------|---------------|
| **1970s** | **Unix** created at Bell Labs — powerful multi-user OS; ideas Linux still follows |
| **1980s** | **GNU project** started — free tools (compilers, shells, utilities) but no free kernel yet |
| **1991** | **Linus Torvalds** wrote the **Linux kernel** |
| **Today** | **GNU + Linux** combined into usable free OS, packaged as **distributions** |

**One-line summary:** Linux = Unix-like OS used everywhere for real work.

---

## 4. Linux Distributions (Distros)

A **distribution** is a complete "flavor" of Linux: kernel + package manager + default software + support model.

### Family tree (simplified)

```
                    Linux Kernel
                          |
        +-----------------+-----------------+
        |                 |                 |
   Red Hat family    Debian family     Others
   (RHEL, CentOS,    (Debian, Ubuntu,  (SUSE, Arch,
    Fedora, Rocky)    Mint, Kali)       Alpine, etc.)
```

### Common distributions

| Distro | Family | Best Known For | Package Tool |
|--------|--------|----------------|--------------|
| **RHEL** | Red Hat | Enterprise servers, RHCSA exam target | `dnf` / `rpm` |
| **CentOS Stream** | Red Hat | Free RHEL-like learning (great for practice) | `dnf` |
| **Rocky / AlmaLinux** | Red Hat | Free RHEL-compatible servers | `dnf` |
| **Fedora** | Red Hat | Newer features, upstream of RHEL | `dnf` |
| **Ubuntu** | Debian | Desktops, cloud, easy for beginners | `apt` |
| **Debian** | Debian | Stable servers | `apt` |
| **SUSE / openSUSE** | SUSE | Enterprise (Europe), YaST tool | `zypper` |
| **Arch** | Independent | Rolling updates, DIY | `pacman` |

### What makes distros different?

1. **Package manager** — how you install software (`dnf` vs `apt`)
2. **Release model** — fixed versions (RHEL) vs rolling updates (Arch)
3. **Support** — paid (RHEL) vs community (Ubuntu Desktop, Fedora)
4. **Default setup** — server vs desktop, with or without GUI
5. **Target users** — enterprise, desktop, security, containers

### For your learning path

Use **CentOS Stream 9** or **RHEL 9** in a VM (see `START_HERE.md`).

Commands and exam topics match that world. Ubuntu is fine for casual practice, but **RHCSA = Red Hat family**.

**Analogy:** The Linux kernel is like the same type of engine. Distros are different car brands built around similar engines — controls look slightly different, but driving concepts are shared.

---

## 5. Linux Architecture — The Big Picture

Linux is usually drawn as layers:

```
┌─────────────────────────────────────────────┐
│           USER APPLICATIONS                  │  ← browsers, vim, nginx, your scripts
├─────────────────────────────────────────────┤
│     SHELL / CLI  +  GUI (optional)           │  ← bash, GNOME, etc.
├─────────────────────────────────────────────┤
│     SYSTEM LIBRARIES & UTILITIES             │  ← glibc, coreutils (ls, cp, ...)
├─────────────────────────────────────────────┤
│              LINUX KERNEL                    │  ← process, memory, files, devices, net
├─────────────────────────────────────────────┤
│               HARDWARE                       │  ← CPU, RAM, disk, NIC, keyboard
└─────────────────────────────────────────────┘
```

### Two modes of the CPU (critical concept)

| Mode | Who Runs Here | Can Touch Hardware Directly? |
|------|---------------|------------------------------|
| **Kernel mode (privileged)** | Kernel | Yes |
| **User mode** | Apps, shell, most programs | No — must ask the kernel |

Applications do **not** talk to the disk or network card themselves. They call the kernel via **system calls** (`open`, `read`, `write`, `fork`, etc.). This keeps the system stable and secure.

---

## 6. Components of Linux Architecture (Detailed)

### 6.1 Hardware

Physical (or virtual) components:

- **CPU** — runs instructions
- **RAM** — working memory
- **Storage** — HDD/SSD
- **NIC** — network interface card
- **Peripherals** — keyboard, mouse, USB

In a VM (VirtualBox), this hardware is **emulated/virtual**, but Linux still treats it as real devices.

---

### 6.2 The Kernel — Heart of Linux

The kernel is always running. Main jobs:

#### A) Process management
- Starts and stops programs
- Gives each process a **PID** (Process ID)
- Schedules CPU time so many programs share one CPU fairly

#### B) Memory management
- Allocates RAM to processes
- Uses **virtual memory** (each process thinks it has its own memory)
- Can use **swap** on disk when RAM is short

#### C) File system management
- Reads and writes files and directories
- Supports types like **XFS**, **ext4**, **vfat**
- Everything is (mostly) a **file** — including many devices under `/dev`

#### D) Device drivers
- Code that teaches the kernel how to use a specific disk, NIC, GPU, etc.
- Without the right driver, hardware is "present but unusable"

#### E) Networking stack
- TCP/IP, routing, sockets
- Lets apps open connections without knowing NIC chip details

#### F) Security hooks
- Permissions, capabilities, and on RHEL: **SELinux** (kernel-enforced security policy)

**Analogy:** Kernel = air traffic control. Planes (apps) request landing; ATC (kernel) assigns runways (CPU/RAM/disk) so they don't crash into each other.

---

### 6.3 System Libraries

Libraries are shared code that applications link to so they don't reinvent basics.

Most important on Linux: **glibc** (GNU C Library) — file I/O, networking helpers, string functions, etc.

```
Your program  →  library (glibc)  →  system call  →  kernel  →  hardware
```

---

### 6.4 Shell (CLI) — How You Talk to Linux

The **shell** is a program that:

1. Shows a prompt
2. Reads your command
3. Runs it
4. Shows output

Common shells: **bash** (default on RHEL/CentOS), zsh, fish.

Example:

```text
[user@hostname ~]$ ls
```

- `ls` = command
- Shell finds it, asks the kernel to run it, prints the result

You will live in the shell for RHCSA. GUI is optional; **CLI is mandatory**.

---

### 6.5 GUI (Optional Layer)

Desktop environments (GNOME, KDE, etc.) draw windows and icons.

Servers often run **without GUI** ("headless") — only SSH + shell. That is normal and preferred for administrators.

---

### 6.6 System Utilities / Userland Tools

Small programs that do one job well (Unix philosophy):

| Tool | Job |
|------|-----|
| `ls` | list files |
| `cp`, `mv`, `rm` | copy, move, delete |
| `cat`, `less` | view text |
| `ps`, `top` | see processes |
| `systemctl` | manage services |

These are **not** the kernel. They are applications that *use* the kernel.

---

### 6.7 Applications

Anything you install for a purpose:

- Web: Apache, Nginx
- Database: PostgreSQL, MySQL
- Editors: vim, nano
- Languages: Python, Java

On RHEL/CentOS you install them with **`dnf`** from repositories.

---

## 7. How a Command Actually Runs

When you type `ls /home`:

1. **Shell** reads the line
2. Finds the `ls` program (usually `/usr/bin/ls`)
3. Asks the **kernel** to create a **process**
4. `ls` uses libraries + **system calls** to read directory info
5. Kernel talks to the **filesystem** on disk
6. Results return to `ls` → shell prints them
7. Process exits

Same pattern for almost everything:

> **User program → library → kernel → hardware**

---

## 8. Where Linux is Used (Applications)

| Area | Examples |
|------|----------|
| **Servers** | Web, mail, file, DNS, authentication |
| **Cloud** | AWS, Azure, GCP VMs (mostly Linux) |
| **Containers** | Docker / Podman images are usually Linux |
| **Supercomputers** | Vast majority run Linux |
| **Embedded / IoT** | Routers, TVs, appliances |
| **Mobile** | Android = Linux kernel + Google stack |
| **Dev / DevOps** | Build servers, CI/CD, Kubernetes nodes |

Your career track (sysadmin / RHCSA) focuses on **managing Linux servers**: users, files, services, network, storage, security.

---

## 9. Core Linux Ideas: Multi-User & Multi-Tasking

### Multi-user
Many accounts can use one machine (directly or over SSH). Each user has their own files and permissions.

### Multi-tasking
Many processes run "at once" by sharing CPU time.

### Permissions
Not every user can change system files. **`root`** is the superuser with full control.

This is why Linux is the default for shared servers.

---

## 10. Open Source — What It Means for You

- Source code is available to read and modify
- Community and companies improve it together
- You can install, learn, and practice without buying the OS
- Enterprise distros (RHEL) add **certified support + long life cycle** on top of open software

---

## 11. Key Takeaways

1. **Linux** is an operating system; usually you install a **distribution**.
2. The **kernel** manages hardware, processes, memory, files, and network.
3. The **shell** is your main interface as an admin.
4. Distros differ mainly by packaging, support, and defaults — **RHEL family** is your exam world.
5. Architecture is layered: **Hardware → Kernel → Libraries → Shell/Apps**.
6. Apps never touch hardware directly; they go through the kernel.

---

## 12. Self-Check Questions

Answer these in your own words:

1. What is the difference between the Linux **kernel** and a Linux **distribution**?
2. Why do we choose **CentOS Stream / RHEL** for RHCSA instead of only Ubuntu?
3. Name **four** jobs of the kernel.
4. What is a **shell**?
5. In one sentence: how does an app talk to the hard disk?
6. Name **three** layers of Linux architecture from bottom to top.

---

> **Next:** Read `README_02_Linux_vs_Unix_and_Kernel_Concepts.md` for Unix vs Linux and kernel vs OS explained in detail.
