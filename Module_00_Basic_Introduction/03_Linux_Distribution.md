# Linux Distribution — Complete Study Notes

> Phase 1 Foundation | Lesson 3  
> Written in simple, detailed language for absolute beginners.  
> Use this file to revise distribution concepts anytime.

---

## Table of Contents

1. [What is a Linux Distribution?](#1-what-is-a-linux-distribution)
2. [The Complete Formula](#2-the-complete-formula)
3. [All Components — Layer by Layer (Detailed)](#3-all-components--layer-by-layer-detailed)
   - [Layer 0: Hardware](#layer-0-hardware)
   - [Layer 1: Linux Kernel](#layer-1-linux-kernel)
   - [Layer 2: Bootloader (GRUB)](#layer-2-bootloader-grub)
   - [Layer 3: Init System (systemd)](#layer-3-init-system-systemd)
   - [Layer 4: Shell](#layer-4-shell)
   - [Layer 5: Core Utilities / System Tools](#layer-5-core-utilities--system-tools)
   - [Layer 6: System Libraries](#layer-6-system-libraries)
   - [Layer 7: Package Manager + Repositories](#layer-7-package-manager--repositories)
   - [Layer 8: Desktop Environment (Optional GUI)](#layer-8-desktop-environment-optional-gui)
   - [Layer 9: Default Applications & System Policies](#layer-9-default-applications--system-policies)
   - [Layer 10: Installer + Support + Release Model](#layer-10-installer--support--release-model)
4. [Which Components Vary Between Distributions?](#4-which-components-vary-between-distributions)
5. [Practical Examples — Same Task, Different Distro](#5-practical-examples--same-task-different-distro)
6. [Types of Linux Distributions](#6-types-of-linux-distributions)
7. [Real-World Story: Installing CentOS Stream 9](#7-real-world-story-installing-centos-stream-9)
8. [Visual Diagrams](#8-visual-diagrams)
9. [Quick Memory Sheet](#9-quick-memory-sheet)
10. [Key Takeaways](#10-key-takeaways)
11. [Self-Check Questions](#11-self-check-questions)

---

## 1. What is a Linux Distribution?

A **Linux distribution (distro)** is a **complete, ready-to-install operating system** made by combining many software pieces into one package.

When you download **CentOS Stream**, **Ubuntu**, or **RHEL**, you are **not** downloading only the Linux kernel. You are downloading a **full system** that someone has already assembled, tested, and configured for you.

### Simple mental model

Think of a **distribution** as a **finished product**:

| Part | Linux equivalent |
|------|------------------|
| Processor chip | **Linux kernel** |
| System apps | **System tools + libraries** |
| App Store | **Package manager** |
| Home screen look | **Desktop environment (GUI)** |
| Brand (Samsung/Apple) | **Distribution (Ubuntu/RHEL/Kali)** |

Samsung and Apple both have processors and apps, but the full experience differs. Same with Linux distros.

### One sentence to remember

> **Linux kernel + system tools + package manager + configuration + (optional GUI) = Linux distribution = full OS you install**

### What a distro vendor does

Companies and communities (Red Hat, Canonical, Debian project, etc.) decide:

- Which kernel version to use
- Which tools to include
- Which package manager to ship
- Whether to include a GUI
- What default security policies to apply
- How long to support the release

---

## 2. The Complete Formula

```text
Complete Linux Operating System (Distribution)
=
  Hardware
+ Linux Kernel
+ Bootloader (GRUB)
+ Init System (systemd)
+ Shell (bash)
+ Core Utilities (ls, cp, grep, ps, etc.)
+ System Libraries (glibc)
+ Package Manager + Repositories (dnf/apt/pacman)
+ (Optional) Desktop Environment (GNOME/KDE/XFCE)
+ Default Applications & Policies
+ Installer + Support/Release Model
```

If any major piece is missing, the system is incomplete or very hard to use.

---

## 3. All Components — Layer by Layer (Detailed)

We build from bottom to top: **Hardware → Kernel → Boot → Services → User tools → Apps**.

---

### Layer 0: Hardware

**What it is:**  
The physical or virtual machine: CPU, RAM, storage disk, network card, keyboard, mouse, monitor.

**What it does:**  
Provides the actual computing resources that software needs to run.

**Why it matters:**  
Linux must work with your hardware. The kernel uses **drivers** to talk to these devices.

**Examples:**
- Real laptop with 16 GB RAM and SSD
- Virtual machine in VirtualBox with 2 GB RAM and 20 GB virtual disk

**Do distros differ here?**  
Usually **no**. All major distros support similar hardware. Differences appear in **driver support** and **kernel version**, not in the hardware itself.

**Analogy:** The land and building where everything runs.

---

### Layer 1: Linux Kernel

**What it is:**  
The **core program** of the operating system. It is always running from boot until shutdown.

**What it does (in detail):**

#### A) Process management
Every running program is a **process**. The kernel:
- starts processes when you run a command
- assigns each process a **PID** (Process ID)
- shares CPU time among many processes
- stops processes when they finish or are killed

Example: when you run `ls`, kernel creates a process for `ls`, runs it, then ends it.

#### B) Memory management
The kernel decides:
- how much RAM each process gets
- what happens when RAM is full (may use **swap** on disk)
- protects one process from reading another process's memory

#### C) File system management
The kernel handles reading/writing files and folders on disk.

Supported file system types include:
- **XFS** (common on RHEL)
- **ext4** (common on many distros)
- **vfat** (USB drives)

#### D) Device management
Hardware devices are represented in Linux (often as files under `/dev`).

The kernel uses **drivers** to communicate with disks, network cards, USB devices, and graphics hardware.

#### E) Security and access control
Kernel enforces basic rules:
- which user can access which file
- which process can perform privileged actions

On RHEL, **SELinux** adds extra kernel-level security policy.

**Analogy:** Kernel = **brain + nervous system + traffic police** of the computer.

**Do distros differ here?**  
All distros use a **Linux kernel**, but:
- **version** may differ (older stable vs newer)
- **patches/features** may differ (enterprise tuning vs latest features)

Examples:
- RHEL 9 → stable, tested kernel for servers
- Fedora → newer kernel with latest hardware support

---

### Layer 2: Bootloader (GRUB)

**What it is:**  
A small program that runs **immediately after BIOS/UEFI** when you power on the machine.

**What it does:**
1. Finds where Linux is installed on disk
2. Loads the **kernel** into memory
3. Passes boot parameters to kernel
4. Starts the boot process

**Why it exists:**  
Computer firmware (BIOS/UEFI) doesn't know how to start Linux directly. Bootloader is the bridge.

**Common example:** **GRUB** (GRand Unified Bootloader)

When you see a boot menu (CentOS Stream, Windows in dual boot, Advanced options), that menu is usually GRUB.

**Analogy:** Bootloader = **ignition system** that starts the engine (kernel).

**Do distros differ here?**  
Mostly **similar** (GRUB is very common). Some distros use alternatives like **systemd-boot**, but the concept is the same.

---

### Layer 3: Init System (systemd)

**What it is:**  
The **first major process** started by kernel after boot. On modern distros, this is usually **systemd** (PID 1).

**What it does:**  
After kernel starts, someone must start everything else:
- network service
- logging service
- SSH service
- firewall
- cron jobs
- graphical login (if GUI installed)

Init system manages:
- **starting** services in correct order
- **stopping** services
- **restarting** failed services
- **boot targets** (text mode vs graphical mode)

**Example commands (you will use later):**

```bash
systemctl start sshd
systemctl enable sshd
systemctl status sshd
```

**Why it exists:**  
Without init system, kernel alone cannot automatically bring up a usable multi-service environment.

**Analogy:** Init system = **factory manager** who switches on departments (network, security, logging) in proper sequence.

**Do distros differ here?**  
Today most major distros use **systemd** (RHEL, Ubuntu, Fedora). For RHCSA, focus on **systemd**.

---

### Layer 4: Shell

**What it is:**  
A **command-line interpreter** — a program that lets you type text commands and interact with the OS.

**What it does:**
1. Displays prompt: `[student@linux ~]$`
2. Reads what you type
3. Parses command and arguments
4. Finds and executes the program
5. Shows output or errors

**Example:**

```bash
ls -l /home
```

Shell finds `ls`, runs it, prints file list.

**Common shell:** **bash** (Bourne Again Shell) — default on RHEL/CentOS/Ubuntu for admin work.

**Why it exists:**  
Kernel is too low-level for daily human use. Shell gives admins a practical control interface.

**Analogy:** Shell = **steering wheel + control panel** for the admin.

**Do distros differ here?**  
Most use **bash** by default. Some users install zsh/fish, but bash is the standard for learning and RHCSA.

---

### Layer 5: Core Utilities / System Tools

**What they are:**  
Essential everyday command programs and basic system tools that make Linux usable.

**What they do:**

| Category | Examples | Purpose |
|----------|----------|---------|
| File operations | `ls`, `cp`, `mv`, `rm`, `mkdir` | Manage files/folders |
| Text viewing | `cat`, `less`, `head`, `tail` | Read file content |
| Searching | `grep`, `find` | Find text/files |
| User/process info | `whoami`, `id`, `ps`, `top` | See users/processes |
| Permissions | `chmod`, `chown` | Control access |
| Networking basics | `ping`, `ip`, `ss` | Check network |

**Important:** These are **separate programs**, not built into kernel. Example path: `/usr/bin/ls`

**Why they exist:**  
Kernel provides low-level capability; utilities provide practical daily operations.

**Analogy:** Core utilities = **basic home tools**: hammer, screwdriver, wrench, torch.

**Do distros differ here?**
- Most mainstream distros include similar GNU/coreutils-style tools
- Minimal distros (like Alpine) may use lighter tool sets (BusyBox)
- Security distros (Kali) include many extra security tools by default

---

### Layer 6: System Libraries

**What they are:**  
Shared code libraries that many applications use instead of rewriting common functions.

**What they do:**  
Provide reusable functions for:
- opening files
- memory handling
- string operations
- network communication
- math/time operations

**Most important on mainstream Linux:** **glibc** (GNU C Library)

**Why they exist:**  
Efficiency and consistency. One library update can benefit thousands of programs.

**Flow example:**

```text
Your app  →  calls glibc function  →  glibc makes system call  →  kernel  →  hardware
```

You usually don't see libraries directly, but without them, commands/apps fail to run.

**Analogy:** Libraries = **shared city infrastructure** (electricity, water pipes) used by all buildings (programs).

**Do distros differ here?**
- Most use **glibc**
- Alpine uses **musl** (lighter, different compatibility behavior)
- For RHCSA/RHEL learning, think **glibc**

---

### Layer 7: Package Manager + Repositories

**What it is:**  
The system used to **install, update, remove, and manage software packages** and their dependencies.

**Two parts:**

#### A) Package manager (tool)

| Family | Tool | Distros |
|--------|------|---------|
| Red Hat | `dnf` / `rpm` | RHEL, CentOS Stream, Fedora, Rocky, Alma |
| Debian | `apt` / `dpkg` | Debian, Ubuntu, Mint, Kali |
| Arch | `pacman` | Arch Linux |
| SUSE | `zypper` | openSUSE, SUSE |

#### B) Repositories (online software stores)
Official servers containing packaged software and updates.

**Example on RHEL/CentOS:**

```bash
sudo dnf install vim
sudo dnf update
sudo dnf remove package-name
```

**What happens:**
1. dnf checks repositories
2. downloads package + dependencies
3. installs files in correct locations
4. updates package database

**Why it exists:**  
Manual software install is hard (dependencies, versions, conflicts). Package manager automates this safely.

**Analogy:** Package manager = **App Store + dependency resolver + update manager** for system software.

**Do distros differ here?**  
**YES — this is one of the biggest differences between distributions.**

---

### Layer 8: Desktop Environment (Optional GUI)

**What it is:**  
The graphical user interface layer: windows, icons, panels, mouse interaction, settings UI.

**What it does:**  
Lets users interact visually instead of only typing commands.

**Examples:**
- **GNOME**
- **KDE Plasma**
- **XFCE**
- **Cinnamon**

Includes window manager, file manager GUI, settings panels, and desktop icons/panels.

**Why it exists:**  
Makes Linux friendly for desktop users. **Not required for servers.**

**Analogy:** Desktop environment = **interior design + dashboard UI** of the car cabin.

**Do distros differ here?**  
**YES — major difference.**

| Distro style | GUI typical setup |
|--------------|-------------------|
| Ubuntu Desktop | GNOME by default |
| Linux Mint | Cinnamon |
| Kali | Often Xfce |
| RHEL Server install | Usually **no GUI** (CLI only) |

For admin/RHCSA: **CLI is mandatory**, GUI is optional.

---

### Layer 9: Default Applications & System Policies

**What it includes:**  
Preinstalled software and default behavior rules chosen by distro makers.

**Examples:**
- Browser, terminal, text editor preinstalled or not
- Firewall default enabled/disabled
- SELinux enforcing/permissive/disabled
- SSH enabled on boot or not
- Default users/groups and security hardening
- Logging and audit defaults

**Why it exists:**  
Different users need different "out-of-box" experiences.

**Examples by purpose:**
- **Ubuntu Desktop:** ease-of-use apps for home users
- **Kali Linux:** security testing tools preinstalled
- **RHEL/CentOS:** enterprise server defaults, SELinux, stability focus

**Analogy:** Default apps/policies = **factory settings + preloaded apps** on a new phone.

**Do distros differ here?**  
**YES — very important difference.** This is why Kali feels totally different from Ubuntu even though both are Linux.

---

### Layer 10: Installer + Support + Release Model

**What it is:**  
How the distro is installed, maintained, updated, and supported over time.

**Includes:**
- OS installer (e.g., **Anaconda** on RHEL/CentOS)
- documentation
- community forums / paid support
- update frequency
- lifecycle (how long version is supported)

**Why it exists:**  
A distro is not only software; it is also a **maintenance and support model**.

**Examples:**
- **RHEL:** enterprise support, long lifecycle, subscription model
- **Ubuntu LTS:** long-term support release every 2 years
- **Arch:** rolling release, frequent updates, DIY community support

**Analogy:** Support/release model = **warranty + service center + update policy** for your OS product.

**Do distros differ here?**  
**YES — strongly.**

| Model | Meaning | Example |
|-------|---------|---------|
| Fixed release | Versioned releases (9, 10, 22.04) | RHEL, Ubuntu LTS |
| Rolling release | Continuous updates | Arch, openSUSE Tumbleweed |
| Enterprise support | Paid official support | RHEL |
| Community support | Forums/docs/community | Fedora, Debian |

---

## 4. Which Components Vary Between Distributions?

| Component | Changes a lot? | What typically differs |
|-----------|----------------|------------------------|
| Kernel | Medium | Version/newness, patches |
| Bootloader | Low | Usually GRUB, minor config |
| Init system | Low | Mostly systemd now |
| Shell | Low | Mostly bash |
| Core utilities | Low–Medium | Extra tools in specialized distros |
| Libraries | Medium | glibc vs musl (Alpine) |
| **Package manager** | **High** | dnf vs apt vs pacman |
| **Desktop environment** | **High** | GNOME/KDE/none |
| **Default apps/policies** | **Very high** | Kali vs Ubuntu vs RHEL |
| **Support/release model** | **Very high** | enterprise vs rolling vs desktop |

**Key insight:** Two distros can share the same kernel family but feel very different because of **packaging + defaults + purpose**.

---

## 5. Practical Examples — Same Task, Different Distro

### Example A: Installing nginx (web server)

| Distro family | Command |
|---------------|---------|
| RHEL/CentOS | `sudo dnf install nginx` |
| Ubuntu/Debian | `sudo apt install nginx` |
| Arch | `sudo pacman -S nginx` |

Same goal, different package tool.

### Example B: Server vs Desktop

| Install type | Typical setup |
|--------------|---------------|
| RHEL Server | No GUI, optimized for services |
| Ubuntu Desktop | GNOME GUI, office/browser apps preinstalled |

Same kernel family idea, different user experience.

### Example C: Purpose-built distros

| Distro | Main focus |
|--------|------------|
| Kali Linux | Security testing tools preinstalled |
| Fedora | Newer packages for developers |
| CentOS Stream / RHEL | Enterprise server/admin stability |

They vary mostly in **default apps + policies + package ecosystem**, not just kernel name.

---

## 6. Types of Linux Distributions

### Type 1: By Family (Package Ecosystem)

#### Red Hat family
- **Distros:** RHEL, CentOS Stream, Rocky, Alma, Fedora
- **Package tool:** `dnf` / `rpm`
- **Your RHCSA path**

#### Debian family
- **Distros:** Debian, Ubuntu, Mint, Kali
- **Package tool:** `apt` / `dpkg`

#### Others
- **Arch** → `pacman`
- **SUSE** → `zypper`
- **Alpine** → `apk` (minimal/containers)

---

### Type 2: By Purpose

| Type | Goal | Examples |
|------|------|----------|
| **General Desktop** | Daily personal use | Ubuntu, Mint |
| **Enterprise Server** | Stable production servers | RHEL, Rocky, Alma |
| **Security / Pentest** | Testing and auditing | Kali, Parrot |
| **Developer / Cutting-edge** | Latest features | Fedora, Arch |
| **Minimal / Container** | Small footprint | Alpine |

---

### Type 3: By Release Model

#### Fixed release
- Versioned releases (9, 10, 22.04 LTS)
- Predictable updates
- Examples: RHEL, Ubuntu LTS

#### Rolling release
- Continuous updates, no big version jump
- Always latest packages
- Examples: Arch, openSUSE Tumbleweed

---

### Popularity context (approximate, for learning)

| Distro | Approx. users (learning context) |
|--------|----------------------------------|
| Ubuntu | ~50 million |
| Debian | ~20 million |
| Kali | ~15 million |
| Linux Mint | ~10 million |
| Arch | ~5 million |
| Fedora | ~1 million+ |
| CentOS | ~1 million+ |

**Important:** Popularity ≠ best for every task. For RHCSA, prioritize **Red Hat family**, not highest desktop popularity.

---

## 7. Real-World Story: Installing CentOS Stream 9

You download **CentOS Stream 9 ISO** and install it. What you actually get:

1. Machine powers on → **GRUB** (bootloader) starts
2. **Kernel** loads and takes control
3. **systemd** (init) starts network, logging, ssh, etc.
4. You login and get **bash** (shell) prompt
5. You run commands like `ls`, `cp`, `dnf` (utilities + package manager)
6. Commands use **glibc** (libraries) internally
7. Kernel performs actual disk/network work
8. No GUI needed (server style)
9. Defaults include enterprise policies (SELinux enabled)
10. All of this together = **one Linux distribution**

If tomorrow you install Ubuntu Desktop, most layers are similar, but package manager, desktop defaults, and policies differ.

---

## 8. Visual Diagrams

### Diagram 1: Layer Stack (Bottom to Top)

```text
┌────────────────────────────────────────────────────────────┐
│  LAYER 10: Installer + Support + Release Model             │
│  (Anaconda, docs, updates, enterprise/community support)   │
├────────────────────────────────────────────────────────────┤
│  LAYER 9 : Default Apps + Policies                         │
│  (preinstalled software, SELinux, firewall defaults)       │
├────────────────────────────────────────────────────────────┤
│  LAYER 8 : Desktop Environment (Optional GUI)              │
│  (GNOME / KDE / XFCE / none on servers)                    │
├────────────────────────────────────────────────────────────┤
│  LAYER 7 : Package Manager + Repositories                  │
│  (dnf/rpm, apt/dpkg, pacman + online software repos)       │
├────────────────────────────────────────────────────────────┤
│  LAYER 6 : System Libraries                                │
│  (glibc and other shared libraries)                        │
├────────────────────────────────────────────────────────────┤
│  LAYER 5 : Core Utilities + System Tools                   │
│  (ls, cp, mv, grep, ps, ip, chmod, etc.)                   │
├────────────────────────────────────────────────────────────┤
│  LAYER 4 : Shell                                           │
│  (bash command-line interface)                             │
├────────────────────────────────────────────────────────────┤
│  LAYER 3 : Init System                                     │
│  (systemd starts services at boot)                         │
├────────────────────────────────────────────────────────────┤
│  LAYER 2 : Bootloader                                      │
│  (GRUB loads kernel at startup)                            │
├────────────────────────────────────────────────────────────┤
│  LAYER 1 : Linux Kernel                                    │
│  (process, memory, filesystem, devices, security)         │
├────────────────────────────────────────────────────────────┤
│  LAYER 0 : Hardware                                        │
│  (CPU, RAM, Disk, Network, Keyboard, Monitor)              │
└────────────────────────────────────────────────────────────┘
```

---

### Diagram 2: How You Interact With the System

```text
        YOU (Admin/User)
              │
              ▼
      ┌───────────────┐
      │  Shell (bash) │  ← you type commands here
      └───────┬───────┘
              │
              ▼
      ┌───────────────┐
      │ Core Utilities│  ← ls, cp, systemctl, dnf, etc.
      │ + Libraries   │
      └───────┬───────┘
              │ system calls
              ▼
      ┌───────────────┐
      │ Linux Kernel  │  ← core control layer
      └───────┬───────┘
              │
              ▼
      ┌───────────────┐
      │   Hardware    │
      └───────────────┘
```

---

### Diagram 3: What a Distribution Vendor Packages

```text
                 ┌───────────────────────────────┐
                 │   Linux Distribution Vendor   │
                 │ (Red Hat, Canonical, Debian…) │
                 └───────────────┬───────────────┘
                                 │ packages & configures
                                 ▼
┌──────────────────────────────────────────────────────────────┐
│                     FINAL DISTRO PRODUCT                      │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐ │
│  │ Kernel     │ │ Boot/init  │ │ Shell/tools│ │ Libraries  │ │
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘ │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐ │
│  │ Package mgr│ │ GUI (opt.) │ │ Defaults   │ │ Installer  │ │
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘ │
└──────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
                         You install ISO
                    (CentOS / Ubuntu / RHEL)
```

---

### Diagram 4: Same Components, Different Distro Choices

```text
Component           RHEL/CentOS Stream         Ubuntu Desktop           Kali Linux
─────────────────────────────────────────────────────────────────────────────────
Kernel              Linux (stable enterprise)  Linux (general purpose)  Linux (security focus)
Init                systemd                    systemd                  systemd
Shell               bash                       bash                     bash
Package Manager     dnf / rpm                  apt / dpkg               apt / dpkg
Desktop GUI         usually none (server)      GNOME                    often Xfce
Default Apps        server/admin tools         desktop apps             security tools
Security Policy     SELinux (strong focus)     AppArmor (varies)        security tooling defaults
Release Model       enterprise fixed release   LTS/desktop releases     rolling/security updates
Best For            enterprise servers/RHCSA   desktop learning         penetration testing
```

---

### Diagram 5: Mermaid Layer View

```mermaid
flowchart TB
    A[Hardware] --> B[Linux Kernel]
    B --> C[Bootloader GRUB]
    C --> D[Init System systemd]
    D --> E[Shell bash]
    E --> F[Core Utilities]
    F --> G[System Libraries glibc]
    G --> H[Package Manager + Repos]
    H --> I[Desktop Environment optional]
    I --> J[Default Apps and Policies]
    J --> K[Installer Support Release Model]
    K --> L[Complete Linux Distribution]
```

---

### Diagram 6: Distribution Family Tree

```text
                    Linux Kernel
                          |
        +-----------------+-----------------+
        |                 |                 |
   Red Hat family    Debian family     Others
   (RHEL, CentOS,    (Debian, Ubuntu,  (SUSE, Arch,
    Fedora, Rocky)    Mint, Kali)       Alpine, etc.)
        |                 |
   dnf / rpm           apt / dpkg
   RHCSA path          Desktop/popular
```

---

## 9. Quick Memory Sheet

| # | Component | One-line memory |
|---|-----------|-----------------|
| 0 | Hardware | Physical/virtual machine resources |
| 1 | Kernel | Core engine — processes, memory, files, devices |
| 2 | Bootloader | Starts kernel at power-on (GRUB) |
| 3 | Init (systemd) | Starts all services at boot |
| 4 | Shell | Your command interface (bash) |
| 5 | Utilities | Daily tools (`ls`, `cp`, `grep`, etc.) |
| 6 | Libraries | Shared helper code (glibc) |
| 7 | Package manager | Install/update software (dnf/apt) |
| 8 | Desktop GUI | Optional windows/icons layer |
| 9 | Defaults/policies | What makes Kali ≠ Ubuntu ≠ RHEL |
| 10 | Support/release | How updates and support work |

---

## 10. Key Takeaways

1. **Distro = full OS package**, not just kernel.
2. Main building blocks: kernel, bootloader, init, shell, utilities, libraries, package manager, optional GUI, defaults/policies, support model.
3. Biggest practical differences between distros: **package manager**, **default software**, **GUI/no GUI**, **release/support model**.
4. For RHCSA: learn **RHEL/CentOS Stream family** (`dnf`, systemd, SELinux, server mindset).
5. Popularity helps context, but choose distro by **purpose**, not only user count.
6. When you "install Linux," you install a **distribution** — a complete bundled product.

---

## 11. Self-Check Questions

Answer these in your own words when revising:

1. What is a Linux distribution in one sentence?
2. Name **7 components** that make a complete Linux OS.
3. Which component is the **engine** of the OS?
4. Which component is like an **App Store**?
5. What does the **init system (systemd)** do?
6. Why can two distros feel very different even with the same kernel family?
7. Which package manager is used in RHEL/CentOS?
8. Is GUI mandatory for a Linux server?
9. What is the difference between **fixed release** and **rolling release**?
10. Which distro family should you focus on for RHCSA?

---

> **Related notes:**  
> - `README_01_Introduction_to_Linux.md` — Linux basics and architecture  
> - `README_02_Linux_vs_Unix_and_Kernel_Concepts.md` — Unix vs Linux, kernel vs OS  
> - `START_HERE.md` — Set up your lab and run first commands
