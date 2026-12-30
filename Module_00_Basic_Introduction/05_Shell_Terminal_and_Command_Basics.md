# The Shell, Terminal & Command Basics — Complete Study Notes

> Phase 1 Foundation | Lesson 5  
> Written in simple, detailed language for absolute beginners.  
> RHCSA Exam Objective: "Access a shell prompt and issue commands with correct syntax"  
> RHCSA Exam Objective: "Locate, read, and use system documentation including man, info, and files in /usr/share/doc"

---

## Table of Contents

### Part A: Understanding the Core Components
1. [The Big Picture — How You Talk to Linux](#1-the-big-picture--how-you-talk-to-linux)
2. [What is a Console?](#2-what-is-a-console)
3. [What is a Terminal?](#3-what-is-a-terminal)
4. [What is a Terminal Emulator?](#4-what-is-a-terminal-emulator)
5. [What is a Shell?](#5-what-is-a-shell)
6. [What is a Command Prompt?](#6-what-is-a-command-prompt)
7. [What is a Command Line Interface (CLI)?](#7-what-is-a-command-line-interface-cli)
8. [Console vs Terminal vs Shell vs Command Prompt — Clear Differences](#8-console-vs-terminal-vs-shell-vs-command-prompt--clear-differences)
9. [Visual Diagram — How They All Connect](#9-visual-diagram--how-they-all-connect)

### Part B: The Shell — Deep Dive
10. [The Shell — What Exactly Does It Do?](#10-the-shell--what-exactly-does-it-do)
11. [Types of Shells in Linux](#11-types-of-shells-in-linux)
12. [Bash — The Default Shell in RHEL](#12-bash--the-default-shell-in-rhel)
13. [Login Shell vs Non-Login Shell](#13-login-shell-vs-non-login-shell)
14. [Interactive Shell vs Non-Interactive Shell](#14-interactive-shell-vs-non-interactive-shell)
15. [Shell Configuration Files — Which File Runs When?](#15-shell-configuration-files--which-file-runs-when)
16. [How to Check and Change Your Shell](#16-how-to-check-and-change-your-shell)

### Part C: Command Format & Syntax
17. [Anatomy of a Linux Command](#17-anatomy-of-a-linux-command)
18. [Options — Short and Long](#18-options--short-and-long)
19. [Arguments — What the Command Works On](#19-arguments--what-the-command-works-on)
20. [Command Types — Internal vs External](#20-command-types--internal-vs-external)
21. [Running Multiple Commands](#21-running-multiple-commands)
22. [Command History & Shortcuts](#22-command-history--shortcuts)
23. [Tab Completion — Your Best Friend](#23-tab-completion--your-best-friend)
24. [Quoting & Escaping](#24-quoting--escaping)

### Part D: Getting Help — man, info & Documentation
25. [Why Documentation Matters on the RHCSA Exam](#25-why-documentation-matters-on-the-rhcsa-exam)
26. [The man Command — Manual Pages](#26-the-man-command--manual-pages)
27. [man Page Sections (1-9) — Explained](#27-man-page-sections-19--explained)
28. [Navigating Inside a man Page](#28-navigating-inside-a-man-page)
29. [The info Command](#29-the-info-command)
30. [The --help Option](#30-the---help-option)
31. [whatis and apropos — Finding Commands](#31-whatis-and-apropos--finding-commands)
32. [type, which, whereis — Locating Commands](#32-type-which-whereis--locating-commands)
33. [/usr/share/doc — Package Documentation](#33-usrsharedoc--package-documentation)

### Part E: Shell Scripting — First Look
34. [What is Shell Scripting?](#34-what-is-shell-scripting)
35. [Why Shell Scripting Matters for RHCSA](#35-why-shell-scripting-matters-for-rhcsa)
36. [Anatomy of a Shell Script](#36-anatomy-of-a-shell-script)
37. [Your First Shell Script](#37-your-first-shell-script)
38. [Shell Scripting Roadmap — What We Will Cover Later](#38-shell-scripting-roadmap--what-we-will-cover-later)

### Revision
39. [Visual Summary Diagrams](#39-visual-summary-diagrams)
40. [Common Confusions — Clear Answers](#40-common-confusions--clear-answers)
41. [Key Takeaways](#41-key-takeaways)
42. [Self-Check Questions](#42-self-check-questions)

---

# PART A: UNDERSTANDING THE CORE COMPONENTS

---

## 1. The Big Picture — How You Talk to Linux

Before we dive into individual terms, let's understand the **problem** these things solve.

**The Problem:**
- A computer only understands **binary** (0s and 1s).
- The CPU doesn't understand English commands like "show me my files."
- We need **layers** between us (humans) and the hardware (CPU, RAM, disk).

**The Solution — Layers:**

```
YOU (Human)
    ↓  You type commands
TERMINAL / CONSOLE (The window/screen)
    ↓  Passes your text to...
SHELL (The interpreter program)
    ↓  Translates your command into...
KERNEL (Core of the OS)
    ↓  Talks to...
HARDWARE (CPU, RAM, Disk, Network)
```

**In simple words:**
- The **terminal** is the **window** where you type.
- The **shell** is the **program** that understands what you typed.
- The **kernel** is the **core** that actually does the work on hardware.
- The **command prompt** is the **blinking cursor line** waiting for your input.

Now let's understand each one deeply.

---

## 2. What is a Console?

### The Original Meaning (Historical)

In the early days of computing (1960s-1980s), a **console** was the **physical hardware device** — a keyboard + screen combination — that was **directly attached** to the computer (mainframe).

```
┌─────────────────────────────────────────┐
│  MAINFRAME COMPUTER (Big Room)          │
│                                         │
│   ┌─────────┐                           │
│   │  CPU    │                           │
│   │  RAM    │ ◄── Connected by cables   │
│   │  Disk   │         │                 │
│   └─────────┘         │                 │
│                        │                 │
│              ┌─────────▼──────────┐     │
│              │   CONSOLE          │     │
│              │  (Keyboard+Screen) │     │
│              │  The MAIN terminal │     │
│              └────────────────────┘     │
└─────────────────────────────────────────┘
```

**Key points about the console:**
- It was the **primary** (main) device to interact with the computer.
- There was usually **only one** console per computer.
- The system administrator used it to manage the machine.
- It had **direct, physical access** to the machine — no network involved.

### Console in Modern Linux

In modern Linux, the term "console" refers to the **virtual consoles** (also called **virtual terminals** or **TTYs**) that you can access even without a graphical desktop.

- On a RHEL server, you typically have **6 virtual consoles** available.
- You can switch between them using **Ctrl + Alt + F1** through **Ctrl + Alt + F6**.
- One of them (usually F1 or F2) runs the graphical desktop (if installed).
- The rest are **text-based** consoles — pure command-line screens.

**When is the console useful?**
- When the GUI crashes and you need to fix something.
- When you're managing a server that has no GUI at all.
- During system recovery and troubleshooting.
- On the RHCSA exam — you work entirely in the console/terminal.

### The System Console

There's also a special term: **system console** (`/dev/console`). This is the device where the **kernel sends its boot messages**. When you see text scrolling during system startup, that's the system console.

---

## 3. What is a Terminal?

### The Original Meaning (Historical)

A **terminal** (also called a **dumb terminal**) was a **physical device** with a keyboard and a screen that was connected to a **remote** mainframe computer through a cable or network.

```
┌──────────────┐         Cable/Network        ┌──────────────────┐
│  TERMINAL    │ ──────────────────────────►   │  MAINFRAME       │
│  (Device)    │                               │  (Big Computer)  │
│              │                               │                  │
│  Keyboard    │   Terminal sends keystrokes   │  CPU processes   │
│  + Screen    │   Mainframe sends text back   │  and responds    │
└──────────────┘                               └──────────────────┘
```

**Why was it called "dumb"?**
- The terminal itself had **no processing power** — no CPU, no storage.
- It could only **send keystrokes** to the mainframe and **display text** that came back.
- All the actual computation happened on the mainframe.
- It was just an input/output device — nothing more.

### Console vs Terminal — The Historical Difference

| Feature | Console | Terminal |
|---------|---------|----------|
| Location | **Directly attached** to the computer | Could be **remote** (in another room/building) |
| Quantity | Usually **one** per computer | **Many** terminals could connect to one mainframe |
| Purpose | System administration by the main operator | Used by regular users to access the system |
| Access level | Full system access | Limited to user's permissions |

**Think of it like this:**
- The **console** is the **captain's chair** on the bridge of a ship — direct control.
- A **terminal** is a **phone** anywhere on the ship — you can call the bridge, but you're not sitting in the captain's chair.

### Terminal in Modern Linux

Today, when people say "terminal" in Linux, they almost always mean a **terminal emulator** — a software program that simulates the old physical terminal inside a window on your desktop.

---

## 4. What is a Terminal Emulator?

A **terminal emulator** is a **software application** that provides a text-based interface (like the old physical terminals), but runs as a **window** inside your graphical desktop environment.

### Why "Emulator"?

It **emulates** (imitates) the behavior of the old physical terminals. Instead of a physical device, you get a **software window** that:
- Accepts your keyboard input
- Passes it to a shell program
- Displays the output from the shell

### Common Terminal Emulators

| Terminal Emulator | Found In | Notes |
|-------------------|----------|-------|
| **GNOME Terminal** | RHEL, Fedora, CentOS (GNOME desktop) | Default in RHEL — **this is what you'll use most** |
| **Konsole** | KDE-based distributions | Feature-rich, highly customizable |
| **xterm** | Almost all Linux systems | One of the oldest, very lightweight |
| **Terminator** | Available on most distros | Can split into multiple panels |
| **Alacritty** | Cross-platform | GPU-accelerated, very fast |
| **PuTTY** | Windows | Used to SSH into Linux from Windows |
| **Windows Terminal** | Windows 10/11 | Microsoft's modern terminal |

### What Happens When You Open a Terminal Emulator?

```
Step 1: You click on "Terminal" icon in your desktop
            ↓
Step 2: The terminal emulator program starts
            ↓
Step 3: It automatically launches a SHELL program inside it (usually bash)
            ↓
Step 4: The shell displays a COMMAND PROMPT and waits for you to type
            ↓
Step 5: You see something like:  [student@server ~]$  █
                                                       ↑
                                            blinking cursor — ready for input
```

**Key insight:** The terminal emulator is just the **window**. The actual **intelligence** — understanding your commands — belongs to the **shell** running inside that window.

---

## 5. What is a Shell?

The **shell** is the most important concept you need to understand. It is the **heart** of your interaction with Linux.

### Definition

A **shell** is a **command-line interpreter program** that:
1. **Reads** commands that you type
2. **Interprets** (understands) what the commands mean
3. **Executes** them by asking the kernel to do the actual work
4. **Displays** the results back to you

### The Name "Shell" — Why?

The name comes from the idea of **layers around the kernel**:

```
┌─────────────────────────────────────────────────────────┐
│                      SHELL                              │
│  (The outer layer — what you interact with)             │
│                                                         │
│    ┌─────────────────────────────────────────────┐      │
│    │               KERNEL                        │      │
│    │  (The inner core — manages hardware)        │      │
│    │                                             │      │
│    │    ┌─────────────────────────────────┐      │      │
│    │    │          HARDWARE               │      │      │
│    │    │  (CPU, RAM, Disk, Network)      │      │      │
│    │    └─────────────────────────────────┘      │      │
│    │                                             │      │
│    └─────────────────────────────────────────────┘      │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

Just like a **nutshell** is the outer covering of a nut, the **shell** is the outer covering of the kernel. You interact with the shell, the shell communicates with the kernel, and the kernel talks to the hardware.

### What Does the Shell Actually Do? (Step by Step)

Let's say you type `ls -l /home` and press Enter. Here's exactly what happens:

```
Step 1: READING
    You type: ls -l /home
    The shell reads this entire line of text.

Step 2: PARSING (Breaking Apart)
    The shell breaks your input into pieces:
    ├── Command:   ls
    ├── Option:    -l
    └── Argument:  /home

Step 3: SEARCHING
    The shell searches for the 'ls' program.
    It looks through directories listed in the PATH variable:
    /usr/bin/ls  ← Found it!

Step 4: EXPANSION (if needed)
    If you used wildcards (*.txt) or variables ($HOME),
    the shell expands them before executing.

Step 5: EXECUTING
    The shell asks the KERNEL to run /usr/bin/ls with the
    option -l and argument /home.
    The kernel creates a new process and runs the program.

Step 6: OUTPUT
    The ls program produces output (list of files).
    The kernel passes this output back to the shell.
    The shell displays it on your terminal screen.

Step 7: PROMPT AGAIN
    The shell displays the command prompt again,
    waiting for your next command.
    [student@server ~]$  █
```

### The Shell is a Program, Not Hardware

This is crucial to understand:
- The shell is a **software program** stored on disk (e.g., `/bin/bash`).
- It is **not** the terminal, not the screen, not the keyboard.
- Multiple different shell programs exist — you can choose which one to use.
- Different users on the same system can use different shells.

---

## 6. What is a Command Prompt?

The **command prompt** (or simply **prompt**) is the **text that the shell displays** to tell you it's ready for your input.

### Anatomy of the Default RHEL Prompt

```
[student@server ~]$
 │        │      │ │
 │        │      │ └─ $ = regular user  (# = root user)
 │        │      └─── ~ = current directory (~ means home directory)
 │        └────────── server = hostname of the machine
 └─────────────────── student = username you're logged in as
```

### The Two Prompt Symbols

| Symbol | Meaning | Example |
|--------|---------|---------|
| `$` | You are a **regular user** (limited permissions) | `[student@server ~]$` |
| `#` | You are the **root user** (superuser — full control) | `[root@server ~]#` |

**Why does this matter?**
- When you see `$`, you're a normal user — some commands will be denied.
- When you see `#`, you're root — you have **unlimited power** (and can break things!).
- On the RHCSA exam, you'll need to switch between them using `su` and `sudo`.

### The Prompt is Customizable

The prompt is controlled by a **shell variable** called `PS1` (Prompt String 1).

```
Default value in RHEL:
PS1='[\u@\h \W]\$ '

Where:
  \u = username
  \h = hostname (short)
  \W = current directory (basename only)
  \$ = $ for regular users, # for root
```

There is also `PS2` — the **continuation prompt**. You see it when your command spans multiple lines:

```bash
[student@server ~]$ echo "this is a very \
> long command"
```

That `>` is the PS2 prompt — it means "I'm still waiting for you to finish your command."

---

## 7. What is a Command Line Interface (CLI)?

The **CLI (Command Line Interface)** is a general term for the **method** of interacting with the computer by **typing text commands**.

It is **not** a specific program or device. It is a **concept** — a way of working.

### CLI vs GUI

| Feature | CLI (Command Line Interface) | GUI (Graphical User Interface) |
|---------|-----|-----|
| **How you interact** | Type text commands | Click icons, menus, buttons |
| **Speed** | Fast for experienced users | Slower for repetitive tasks |
| **Precision** | Exact — you say exactly what you want | Approximate — limited by available buttons |
| **Automation** | Easy — write scripts | Difficult — need special tools |
| **Remote access** | Works great over SSH (low bandwidth) | Needs more bandwidth (VNC, RDP) |
| **Learning curve** | Steep at first | Gentle at first |
| **Server management** | **This is the standard** | Rarely used on servers |
| **RHCSA exam** | **100% CLI** — no GUI available | Not tested |

### Why CLI is Essential for Linux Administration

1. **Servers usually have no GUI** — most Linux servers run without a graphical desktop to save resources.
2. **Remote management** — you connect via SSH, which gives you a CLI.
3. **Automation** — shell scripts let you automate repetitive tasks.
4. **Speed** — once you know the commands, CLI is much faster than clicking through menus.
5. **The RHCSA exam is entirely CLI-based** — you must be comfortable with it.

---

## 8. Console vs Terminal vs Shell vs Command Prompt — Clear Differences

This is the section that clears up all the confusion. Read it carefully.

### Quick Comparison Table

| Term | What Is It? | Physical or Software? | Analogy |
|------|------------|----------------------|---------|
| **Console** | The physical screen+keyboard directly attached to the machine (or virtual TTYs in modern Linux) | Originally physical, now also virtual | The **TV set** |
| **Terminal** | Originally a physical device; now a software window (terminal emulator) | Originally physical, now software | The **TV screen** — where you see things |
| **Shell** | A program that interprets your commands | Software (a program running inside the terminal) | The **TV channel** — the content/intelligence |
| **Command Prompt** | The text displayed by the shell showing it's ready for input | Just text displayed by the shell | The **"Please enter your selection"** text on screen |
| **CLI** | The method/concept of interacting by typing commands | A concept, not a specific thing | The **act of using a remote control** |

### The Relationships

```
┌───────────────────────────────────────────────────┐
│            TERMINAL EMULATOR (Window)             │
│  (Example: GNOME Terminal, Konsole, xterm)        │
│                                                   │
│  ┌─────────────────────────────────────────────┐  │
│  │              SHELL (Program)                │  │
│  │  (Example: bash, zsh, sh, fish)             │  │
│  │                                             │  │
│  │  ┌───────────────────────────────────────┐  │  │
│  │  │  COMMAND PROMPT (Text)               │  │  │
│  │  │  [student@server ~]$ █               │  │  │
│  │  │                                      │  │  │
│  │  │  You type your commands HERE         │  │  │
│  │  └───────────────────────────────────────┘  │  │
│  │                                             │  │
│  └─────────────────────────────────────────────┘  │
│                                                   │
└───────────────────────────────────────────────────┘
```

**The hierarchy:**
1. You open a **terminal** (the window).
2. Inside the terminal, a **shell** starts automatically.
3. The shell shows a **command prompt** and waits.
4. You type commands at the prompt.
5. The shell interprets and executes them.

### The Confusion — Why People Mix These Up

In everyday conversation, people often use these terms interchangeably:
- "Open a terminal" = "Open a shell" = "Open the command line"
- They all mean: **start a text-based interface to type commands.**

But technically, they're different things. On the RHCSA exam, this distinction matters.

---

## 9. Visual Diagram — How They All Connect

### The Complete Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│   YOU (Human User)                                                      │
│    │                                                                    │
│    │ Type commands using keyboard                                       │
│    ▼                                                                    │
│   ┌──────────────────────────────────────────────────────────┐          │
│   │  TERMINAL EMULATOR  (or Virtual Console)                 │          │
│   │  - Provides the window/screen                            │          │
│   │  - Captures your keyboard input                          │          │
│   │  - Displays output on screen                             │          │
│   │                                                          │          │
│   │   ┌──────────────────────────────────────────────┐       │          │
│   │   │  SHELL  (bash, zsh, sh, etc.)                │       │          │
│   │   │  - Shows command prompt: [user@host ~]$      │       │          │
│   │   │  - Reads your command                        │       │          │
│   │   │  - Parses options and arguments              │       │          │
│   │   │  - Expands wildcards and variables           │       │          │
│   │   │  - Finds the program to run                  │       │          │
│   │   │  - Asks the kernel to execute it             │       │          │
│   │   └───────────────────┬──────────────────────────┘       │          │
│   │                       │                                  │          │
│   └───────────────────────┼──────────────────────────────────┘          │
│                           │ System calls                                │
│                           ▼                                             │
│   ┌──────────────────────────────────────────────────────────┐          │
│   │  KERNEL                                                  │          │
│   │  - Manages processes, memory, devices                    │          │
│   │  - Executes the actual program                           │          │
│   │  - Returns results back to the shell                     │          │
│   │                                                          │          │
│   │   ┌──────────────────────────────────────────────┐       │          │
│   │   │  HARDWARE                                    │       │          │
│   │   │  CPU  |  RAM  |  Disk  |  Network  |  I/O   │       │          │
│   │   └──────────────────────────────────────────────┘       │          │
│   └──────────────────────────────────────────────────────────┘          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Real-World Analogy

Think of ordering food at a restaurant:

| Restaurant | Linux |
|-----------|-------|
| **The restaurant building** (where you sit) | **Terminal** (the window/environment) |
| **The waiter** (takes your order, brings food) | **Shell** (takes your command, returns results) |
| **The menu card** showing "Ready to order?" | **Command Prompt** (showing it's ready) |
| **The kitchen** (where food is actually prepared) | **Kernel** (where the actual work happens) |
| **The chef and equipment** | **Hardware** (CPU, RAM, Disk) |
| **Your voice** (how you communicate) | **CLI** (the method of interaction) |

You don't go into the kitchen yourself. You tell the **waiter** (shell) what you want, the waiter goes to the **kitchen** (kernel), and the kitchen uses its **equipment** (hardware) to prepare your food.

---

# PART B: THE SHELL — DEEP DIVE

---

## 10. The Shell — What Exactly Does It Do?

The shell performs many jobs. Let's list them all clearly.

### Job 1: Command Interpretation
The shell reads your text input and figures out what you want to do.

```bash
ls -la /home/student
```
The shell understands: "Run the `ls` program with options `-la` on the directory `/home/student`."

### Job 2: Program Execution
The shell finds the program on disk and asks the kernel to run it.

```
You type: date
Shell finds: /usr/bin/date
Shell tells kernel: "Please create a new process and run /usr/bin/date"
Kernel: Creates process, runs the program, returns output
Shell: Displays "Tue Aug 11 20:15:30 IST 2026"
```

### Job 3: Variable Management
The shell can store and recall values using **variables**.

```bash
NAME="Shrishgo"
echo "Hello, $NAME"
# Output: Hello, Shrishgo
```

### Job 4: Wildcard Expansion (Globbing)
When you use patterns like `*` or `?`, the shell expands them **before** running the command.

```bash
ls *.txt
# YOU typed: ls *.txt
# The shell ACTUALLY runs: ls file1.txt file2.txt notes.txt
# (The shell expanded *.txt into matching filenames)
```

### Job 5: I/O Redirection
The shell handles redirecting input and output to/from files.

```bash
ls /home > filelist.txt    # Shell redirects output to file
sort < data.txt            # Shell redirects file as input
```

### Job 6: Pipe Management
The shell connects the output of one command to the input of another.

```bash
cat /etc/passwd | grep student | cut -d: -f1
# Shell creates a pipeline: cat → grep → cut
```

### Job 7: Environment Management
The shell maintains a set of **environment variables** that affect how programs behave.

```bash
echo $HOME     # /home/student
echo $PATH     # /usr/local/bin:/usr/bin:/bin:...
echo $SHELL    # /bin/bash
echo $USER     # student
```

### Job 8: Scripting
The shell can read commands from a **file** (script) and execute them automatically — this is **shell scripting**.

---

## 11. Types of Shells in Linux

Multiple shell programs exist in Linux. Each has different features, syntax, and capabilities.

### Major Shells — Comparison Table

| Shell | Full Name | Binary Path | Creator / Year | Key Features |
|-------|-----------|-------------|----------------|--------------|
| **sh** | Bourne Shell | `/bin/sh` | Stephen Bourne, 1977 | The original Unix shell. Simple, minimal. No command history, no tab completion. |
| **bash** | Bourne Again Shell | `/bin/bash` | Brian Fox, 1989 | **Default in RHEL.** Improved version of sh. Has history, tab completion, scripting features. **This is what you use for RHCSA.** |
| **csh** | C Shell | `/bin/csh` | Bill Joy, 1978 | Syntax resembles the C programming language. Popular in BSD Unix. |
| **tcsh** | TENEX C Shell | `/bin/tcsh` | Ken Greer, 1981 | Improved csh with command-line editing and completion. |
| **ksh** | Korn Shell | `/bin/ksh` | David Korn, 1983 | Combined best of sh and csh. Popular in commercial Unix (AIX, HP-UX, Solaris). |
| **zsh** | Z Shell | `/bin/zsh` | Paul Falstad, 1990 | Very powerful. Excellent tab completion, plugins, themes. Default on macOS. |
| **fish** | Friendly Interactive Shell | `/usr/bin/fish` | Axel Liljencrantz, 2005 | User-friendly, auto-suggestions, syntax highlighting. Not POSIX-compatible. |
| **dash** | Debian Almquist Shell | `/bin/dash` | Herbert Xu | Very fast, lightweight. Used as default `/bin/sh` in Debian/Ubuntu. |

### Shell Evolution Timeline

```
1971    Thompson Shell (first Unix shell — very basic)
  │
  ▼
1977    Bourne Shell (sh) — Stephen Bourne at AT&T Bell Labs
  │         The foundation of modern shells.
  │         All later shells borrowed from it.
  │
  ├────► 1978    C Shell (csh) — Bill Joy at UC Berkeley
  │                  │
  │                  └──► 1981    tcsh (improved csh)
  │
  ├────► 1983    Korn Shell (ksh) — David Korn at AT&T
  │
  └────► 1989    Bash (Bourne Again Shell) — GNU Project
           │         Became the Linux standard.
           │         RHCSA exam uses this.
           │
           └──► 1990    Z Shell (zsh) — Combined best of all
```

### Which Shell Matters for RHCSA?

**Answer: bash — and ONLY bash.**

- RHEL 10 uses **bash** as the default shell for all users.
- The RHCSA exam expects you to work in **bash**.
- All commands, scripts, and configurations in the exam are **bash-based**.
- You don't need to learn other shells for the RHCSA.

However, knowing that other shells exist helps you understand Linux as a whole.

### How Are Shells Listed on the System?

All available shells are listed in the file `/etc/shells`:

```bash
cat /etc/shells
# Output:
/bin/sh
/bin/bash
/usr/bin/sh
/usr/bin/bash
```

---

## 12. Bash — The Default Shell in RHEL

Since bash is what you'll use for RHCSA, let's understand it specifically.

### What Makes Bash Special?

Bash stands for **"Bourne Again Shell"** — it's a pun on "born again" because it was created as a free, improved replacement for the original Bourne Shell (sh).

### Features of Bash

| Feature | Description |
|---------|-------------|
| **Command history** | Remembers previous commands (up/down arrows, `history` command) |
| **Tab completion** | Press Tab to auto-complete commands, filenames, paths |
| **Aliases** | Create shortcuts: `alias ll='ls -la'` |
| **Command-line editing** | Move cursor with arrow keys, Ctrl+A (start), Ctrl+E (end) |
| **Job control** | Run commands in background (`&`), bring to foreground (`fg`) |
| **Scripting** | Write multi-line programs (shell scripts) with variables, loops, conditions |
| **Brace expansion** | `echo {1..5}` → `1 2 3 4 5` |
| **Wildcard globbing** | `ls *.txt` — matches filenames |
| **I/O redirection** | `>`, `>>`, `<`, `2>`, `|` |
| **Variable expansion** | `$HOME`, `$USER`, `${variable}` |
| **Command substitution** | `$(command)` or `` `command` `` |
| **Arithmetic** | `$((2 + 3))` → `5` |

### Bash is POSIX-Compatible

**POSIX** (Portable Operating System Interface) is a standard that defines how shells should behave. Bash follows the POSIX standard, which means:
- Scripts written for `sh` will mostly work in `bash`.
- Skills learned in bash transfer to other POSIX-compatible shells.

---

## 13. Login Shell vs Non-Login Shell

This distinction is important because **different configuration files** run depending on the shell type.

### Login Shell

A **login shell** is started when you:
- Log in at the **console** (text mode, virtual terminal)
- Log in via **SSH** from a remote machine
- Use `su - username` (note the dash `-`)
- Use `sudo -i`

**How to tell:** A login shell process has a `-` prefix in its name:

```bash
echo $0
# Output: -bash    ← the dash means it's a login shell
```

### Non-Login Shell

A **non-login shell** is started when you:
- Open a **terminal emulator** (GNOME Terminal) inside the desktop
- Run `bash` from within an existing shell
- Use `su username` (without the dash)
- Run a shell script

**How to tell:**

```bash
echo $0
# Output: bash    ← no dash = non-login shell
```

### Why Does This Matter?

Because different **startup files** are read:

| Shell Type | Files Read (in order) |
|-----------|----------------------|
| **Login shell** | `/etc/profile` → `/etc/profile.d/*.sh` → `~/.bash_profile` → `~/.bashrc` → `/etc/bashrc` |
| **Non-login shell** | `~/.bashrc` → `/etc/bashrc` |

**If you put a setting in `~/.bash_profile`**, it will only apply to login shells.
**If you put a setting in `~/.bashrc`**, it applies to both (because `.bash_profile` usually sources `.bashrc`).

### Quick Memory Rule

```
Login Shell = You PROVED WHO YOU ARE (typed username + password)
              Reads: .bash_profile → .bashrc

Non-Login Shell = You're ALREADY logged in, just opened another shell
                  Reads: .bashrc only
```

---

## 14. Interactive Shell vs Non-Interactive Shell

This is a **different** classification from login/non-login.

### Interactive Shell

An **interactive shell** is one that:
- Is connected to a terminal (keyboard + screen)
- Shows a command prompt
- Waits for you to type commands
- You interact with it in real-time

**Examples:**
- Any shell where you see `[student@server ~]$` and can type
- SSH sessions
- Terminal emulator windows

### Non-Interactive Shell

A **non-interactive shell** is one that:
- Reads commands from a **file** (script), not from you
- Does NOT show a prompt
- Does NOT wait for your input (unless the script uses `read`)
- Runs commands automatically and exits

**Examples:**
- When you run `bash script.sh`, the shell that runs the script is non-interactive
- Cron jobs — they run scripts without any human interaction

### The Four Combinations

| Type | Example | Config Files Read |
|------|---------|-------------------|
| Interactive + Login | SSH session, `su -` | `/etc/profile`, `~/.bash_profile`, `~/.bashrc` |
| Interactive + Non-Login | Opening GNOME Terminal | `~/.bashrc` |
| Non-Interactive + Login | Rare (some edge cases) | `/etc/profile`, `~/.bash_profile` |
| Non-Interactive + Non-Login | Running a script: `bash myscript.sh` | Only `$BASH_ENV` if set |

**For RHCSA:** Focus on the first two. You'll mostly work with **interactive login** (SSH, console) and **interactive non-login** (terminal emulator) shells.

---

## 15. Shell Configuration Files — Which File Runs When?

Understanding these files is important because you'll need to set persistent configurations on the RHCSA exam.

### System-Wide Configuration (Affects ALL Users)

| File | Type | Purpose |
|------|------|---------|
| `/etc/profile` | Login shells | System-wide environment and startup settings |
| `/etc/profile.d/*.sh` | Login shells | Drop-in scripts (modular configuration) |
| `/etc/bashrc` | All interactive shells | System-wide bash settings (prompt, aliases) |

### Per-User Configuration (Affects ONE User)

| File | Type | Purpose |
|------|------|---------|
| `~/.bash_profile` | Login shells | User's personal environment settings. Usually sources `~/.bashrc`. |
| `~/.bashrc` | All interactive shells | User's personal aliases, functions, prompt customization |
| `~/.bash_logout` | Login shells | Commands to run when logging out (e.g., `clear`) |
| `~/.bash_history` | All interactive shells | Stores command history |

### The Login Shell Flow

```
User logs in via SSH or console
        │
        ▼
/etc/profile                    ← System-wide (runs for ALL users)
        │
        ▼
/etc/profile.d/*.sh             ← Additional system scripts
        │
        ▼
~/.bash_profile                 ← User-specific (runs for THIS user only)
        │
        │   (Inside ~/.bash_profile, there is usually this line:)
        │   if [ -f ~/.bashrc ]; then . ~/.bashrc; fi
        │
        ▼
~/.bashrc                       ← User's aliases, prompt settings, etc.
        │
        │   (Inside ~/.bashrc, there is usually this line:)
        │   if [ -f /etc/bashrc ]; then . /etc/bashrc; fi
        │
        ▼
/etc/bashrc                     ← System-wide bash-specific settings
        │
        ▼
Shell is ready — prompt appears
[student@server ~]$
```

### The Non-Login Shell Flow

```
User opens GNOME Terminal (already logged into desktop)
        │
        ▼
~/.bashrc                       ← User settings
        │
        ▼
/etc/bashrc                     ← System-wide settings
        │
        ▼
Shell is ready — prompt appears
[student@server ~]$
```

### Practical RHCSA Tip

If the exam says "make this setting persistent for all users," put it in:
- `/etc/profile` or `/etc/profile.d/custom.sh` (for login shells)
- `/etc/bashrc` (for all interactive shells)

If the exam says "make this setting persistent for user student," put it in:
- `~/.bashrc` (safest — works for both login and non-login)

---

## 16. How to Check and Change Your Shell

### Check Your Current Shell

```bash
# Method 1: echo the SHELL variable
echo $SHELL
# Output: /bin/bash

# Method 2: Check what process is running
echo $0
# Output: -bash (login) or bash (non-login)

# Method 3: Check /etc/passwd for your user
grep student /etc/passwd
# Output: student:x:1000:1000:Student User:/home/student:/bin/bash
#                                                          ^^^^^^^^
#                                                    default shell
```

### List All Available Shells

```bash
cat /etc/shells
# /bin/sh
# /bin/bash
# /usr/bin/sh
# /usr/bin/bash
```

### Change Your Default Shell

```bash
# For current user
chsh -s /bin/zsh

# As root, change for another user
chsh -s /bin/bash student

# Or edit /etc/passwd directly (NOT recommended — use the commands above)
```

### Temporarily Switch to Another Shell

```bash
# Just type the shell name
bash          # Opens a new bash shell
sh            # Opens sh
exit          # Returns to previous shell
```

---

# PART C: COMMAND FORMAT & SYNTAX

---

## 17. Anatomy of a Linux Command

Every Linux command follows a general structure:

```
command  [options]  [arguments]
  │         │          │
  │         │          └── WHAT to act on (files, directories, text, etc.)
  │         └──────────── HOW to do it (modify behavior)
  └────────────────────── WHAT to do (the action/program)
```

### Examples Broken Down

```
ls
│
└── Command only. No options, no arguments.
    Shows files in the current directory with default behavior.

ls -l
│   │
│   └── Option: -l (long format — show details)
└────── Command: ls (list files)

ls -l /home
│   │   │
│   │   └── Argument: /home (the directory to list)
│   └────── Option: -l (long format)
└────────── Command: ls

cp -rv /etc/hosts /tmp/
│  ││   │           │
│  ││   │           └── Argument 2: destination
│  ││   └────────────── Argument 1: source file
│  │└────────────────── Option: v (verbose — show what's happening)
│  └─────────────────── Option: r (recursive — include subdirectories)
└────────────────────── Command: cp (copy)
```

### Rules of Command Syntax

1. **Commands are case-sensitive:** `ls` works, `LS` does not.
2. **Spaces matter:** `ls -l` has a space between `ls` and `-l`. Without the space, it would try to find a command called `ls-l`.
3. **Options come before arguments** (usually): `ls -l /home` not `ls /home -l` (although bash is often forgiving about this).
4. **Order of options usually doesn't matter:** `ls -la` and `ls -al` do the same thing.

---

## 18. Options — Short and Long

Options modify how a command behaves. They come in two formats.

### Short Options (Single Dash, Single Letter)

```bash
ls -l          # One option
ls -a          # One option
ls -la         # Two options combined: -l and -a
ls -l -a       # Same as above, written separately
ls -l -a -h    # Three separate options
ls -lah        # Same three options combined
```

**Rules:**
- Start with a single dash: `-`
- Each option is one letter: `-l`, `-a`, `-h`
- Can be combined: `-lah` = `-l` + `-a` + `-h`
- Some short options take a value: `-n 5` (5 is the value for -n)

### Long Options (Double Dash, Full Word)

```bash
ls --all              # Same as -a
ls --human-readable   # Same as -h
ls --reverse          # Same as -r
grep --ignore-case    # Same as -i
grep --count          # Same as -c
```

**Rules:**
- Start with double dash: `--`
- Full descriptive words: `--all`, `--verbose`, `--recursive`
- **Cannot** be combined: `--all --recursive` (not `--allrecursive`)
- Some long options take a value: `--lines=5` or `--lines 5`
- Easier to read and remember than short options

### Mixing Short and Long Options

You can use both in the same command:

```bash
grep -i --count "error" /var/log/messages
#     │     │
#     │     └── Long option (same as -c)
#     └──────── Short option (case-insensitive)
```

---

## 19. Arguments — What the Command Works On

Arguments tell the command **what** to act on — files, directories, text, usernames, etc.

### Different Types of Arguments

```bash
# File as argument
cat /etc/hostname

# Directory as argument
ls /var/log

# Text/pattern as argument
grep "error" /var/log/messages
#     ^^^^^^ pattern argument
#            ^^^^^^^^^^^^^^^^^^^^^ file argument

# Username as argument
passwd student
#      ^^^^^^^ username argument

# Multiple arguments
cp file1.txt file2.txt /tmp/
#  ^^^^^^^^^ ^^^^^^^^^ ^^^^
#  source1   source2   destination
```

### Commands That Need No Arguments

Some commands work without arguments — they have sensible defaults:

```bash
pwd        # Prints current directory (no argument needed)
date       # Shows current date/time
whoami     # Shows your username
hostname   # Shows the machine name
uptime     # Shows how long system has been running
```

### Commands That Require Arguments

Some commands will give an error if you don't provide an argument:

```bash
cd           # No error, but goes to home directory (default)
cp           # Error: missing file operand
mv           # Error: missing file operand
rm           # Error: missing operand
mkdir        # Error: missing operand
```

---

## 20. Command Types — Internal vs External

Not all commands work the same way. There are two main types.

### Internal (Built-in) Commands

These are **built into the shell itself**. They are part of the bash program — no separate file exists on disk.

```bash
type cd
# cd is a shell builtin

type echo
# echo is a shell builtin

type exit
# exit is a shell builtin
```

**Common built-in commands:**
| Command | Purpose |
|---------|---------|
| `cd` | Change directory |
| `echo` | Print text |
| `pwd` | Print working directory |
| `exit` | Exit the shell |
| `export` | Set environment variables |
| `alias` | Create command shortcuts |
| `history` | Show command history |
| `type` | Show command type |
| `source` (or `.`) | Run a script in current shell |
| `read` | Read user input |
| `set` / `unset` | Set/unset shell options and variables |

**Why are these built-in?**
- They need to modify the **shell's own state** (e.g., `cd` changes the shell's current directory — an external program can't do that).
- They run **faster** because no new process needs to be created.

### External Commands

These are **separate programs** stored as files on the disk. The shell finds them using the **PATH** variable.

```bash
type ls
# ls is /usr/bin/ls

type grep
# grep is /usr/bin/grep

type cat
# cat is /usr/bin/cat

type vim
# vim is /usr/bin/vim
```

**How does the shell find external commands?**

The shell searches through directories listed in the **PATH** variable:

```bash
echo $PATH
# /usr/local/bin:/usr/bin:/bin:/usr/local/sbin:/usr/sbin:/sbin

# When you type 'ls', the shell searches:
# 1. /usr/local/bin/ls  — not found
# 2. /usr/bin/ls        — FOUND! Run this.
```

### The `type` Command — Identify Any Command

```bash
type cd         # cd is a shell builtin
type ls         # ls is /usr/bin/ls
type ll         # ll is aliased to 'ls -l --color=auto'
type if         # if is a shell keyword
type grep       # grep is /usr/bin/grep
```

---

## 21. Running Multiple Commands

### Semicolon `;` — Run One After Another (Regardless of Success/Failure)

```bash
date ; whoami ; hostname
# Runs all three commands, one after another.
# Even if 'date' fails, 'whoami' and 'hostname' still run.
```

### Double Ampersand `&&` — Run Next Only If Previous Succeeded

```bash
mkdir /tmp/test && cd /tmp/test && echo "Success!"
# mkdir runs first.
# cd runs ONLY if mkdir succeeded.
# echo runs ONLY if cd succeeded.
# If mkdir fails, nothing else runs.
```

**This is very useful for safe operations:** "Do this, and if it works, then do that."

### Double Pipe `||` — Run Next Only If Previous Failed

```bash
cd /nonexistent || echo "Directory not found!"
# cd tries to change to /nonexistent.
# If cd FAILS, then echo runs.
# If cd succeeds, echo does NOT run.
```

**This is like a fallback:** "Try this, but if it fails, do that instead."

### Combining && and ||

```bash
ping -c1 google.com && echo "Network is up" || echo "Network is down"
# If ping succeeds → "Network is up"
# If ping fails → "Network is down"
```

### Backslash `\` — Continue Command on Next Line

```bash
ls -l \
  /etc/passwd \
  /etc/hostname \
  /etc/hosts
# This is ONE command, split across multiple lines for readability.
```

---

## 22. Command History & Shortcuts

### Command History

Bash remembers every command you type. This is incredibly useful.

```bash
history            # Show all remembered commands (numbered)
history 20         # Show last 20 commands
!!                 # Re-run the LAST command
!5                 # Re-run command number 5 from history
!ls                # Re-run the most recent command starting with "ls"
!?error            # Re-run the most recent command containing "error"
```

**History file:** Commands are saved in `~/.bash_history`.

**History size:** Controlled by two variables:
```bash
echo $HISTSIZE      # Number of commands kept in memory (default: 1000)
echo $HISTFILESIZE  # Number of commands saved to file (default: 1000)
```

### Keyboard Shortcuts (Essential for Speed)

| Shortcut | Action |
|----------|--------|
| **Ctrl + A** | Move cursor to **beginning** of line |
| **Ctrl + E** | Move cursor to **end** of line |
| **Ctrl + U** | Delete from cursor to **beginning** of line |
| **Ctrl + K** | Delete from cursor to **end** of line |
| **Ctrl + W** | Delete the **word** before cursor |
| **Ctrl + L** | **Clear** the screen (same as `clear`) |
| **Ctrl + R** | **Reverse search** — search through history |
| **Ctrl + C** | **Cancel** / interrupt the running command |
| **Ctrl + D** | **Exit** the shell (same as typing `exit`) |
| **Ctrl + Z** | **Suspend** (pause) the running command |
| **Up Arrow** | Previous command in history |
| **Down Arrow** | Next command in history |
| **Alt + .** | Insert the **last argument** of the previous command |

### Ctrl + R — Reverse Search (Very Powerful)

```
Press Ctrl+R, then start typing part of a previous command:

(reverse-i-search)`gre': grep "error" /var/log/messages

Press Enter to run it, or Ctrl+R again to find an older match.
Press Ctrl+C or Ctrl+G to cancel the search.
```

---

## 23. Tab Completion — Your Best Friend

Tab completion is the single most useful feature for working fast in the terminal.

### How It Works

```bash
# Type part of a command and press Tab:
sys[Tab]
# Completes to: systemctl (if it's the only match)

# Type part of a path and press Tab:
ls /etc/hos[Tab]
# Completes to: ls /etc/hostname (if it's the only match)

# If multiple matches exist, press Tab TWICE:
ls /etc/ho[Tab][Tab]
# Shows all matches:
# host.conf  hostname  hosts  hosts.allow  hosts.deny
```

### What Can Be Tab-Completed?

| What you're typing | Tab completes... |
|--------------------|------------------|
| Command name | Binary names from PATH |
| File/directory path | Files and directories |
| Option (with bash-completion package) | Command options |
| Variable name (after `$`) | Variable names |
| Username (after `~`) | Usernames |
| Hostname (for SSH) | Known hosts |
| Service name (for systemctl) | Unit names |

### Install Enhanced Tab Completion

```bash
# RHEL/CentOS — install bash-completion package for better completion
sudo dnf install bash-completion
```

---

## 24. Quoting & Escaping

Quoting controls how the shell interprets special characters. This topic is critical for RHCSA scripting.

### Special Characters in Bash

These characters have special meaning to the shell:

```
$  — variable expansion
`  — command substitution (backticks)
!  — history expansion
*  — wildcard (match any characters)
?  — wildcard (match one character)
~  — home directory
#  — comment
&  — run in background
|  — pipe
;  — command separator
>  — output redirection
<  — input redirection
\  — escape character
"  — double quote
'  — single quote
( ) — subshell
{ } — brace expansion
[ ] — test / character class
```

### Three Types of Quoting

#### 1. Double Quotes `" "` — Partial Quoting

**Preserves spaces but ALLOWS variable expansion and command substitution.**

```bash
NAME="Shrishgo"
echo "Hello, $NAME"
# Output: Hello, Shrishgo          ← $NAME was expanded

echo "Today is $(date)"
# Output: Today is Tue Aug 11 ...  ← $(date) was executed

echo "File: my document.txt"
# Output: File: my document.txt    ← Spaces preserved as one string
```

#### 2. Single Quotes `' '` — Full Quoting

**Everything is treated as LITERAL text. No expansion of any kind.**

```bash
NAME="Shrishgo"
echo 'Hello, $NAME'
# Output: Hello, $NAME             ← $NAME was NOT expanded (literal text)

echo 'Today is $(date)'
# Output: Today is $(date)         ← $(date) was NOT executed

echo 'Price: $5.00'
# Output: Price: $5.00             ← $ is treated as literal character
```

#### 3. Backslash `\` — Escape Single Character

**Removes the special meaning of ONE character immediately after it.**

```bash
echo "Price: \$5.00"
# Output: Price: $5.00             ← \$ means literal $

echo "He said \"hello\""
# Output: He said "hello"          ← \" means literal "

echo "Line 1\nLine 2"
# Output: Line 1\nLine 2           ← \n is NOT special in double quotes (use echo -e)
```

### Quick Reference

| Quoting | Variables `$VAR` | Commands `$(cmd)` | Spaces | Special chars |
|---------|:-:|:-:|:-:|:-:|
| `"double"` | Expanded | Executed | Preserved | Most lose special meaning |
| `'single'` | NOT expanded | NOT executed | Preserved | ALL lose special meaning |
| `\backslash` | Escapes next char | Escapes next char | N/A | Escapes one character |
| No quotes | Expanded | Executed | WORD SPLITTING occurs | All have special meaning |

---

# PART D: GETTING HELP — man, info & DOCUMENTATION

---

## 25. Why Documentation Matters on the RHCSA Exam

This is absolutely critical:

> **On the RHCSA exam, you have NO internet access. No notes. No books. Nothing.**
> The ONLY reference available to you is the built-in documentation on the system:
> `man` pages, `info` pages, and `/usr/share/doc`.

If you forget the exact syntax of a command, **man pages are your lifeline**. Learning to use them quickly and effectively can be the difference between passing and failing.

---

## 26. The man Command — Manual Pages

The `man` (manual) command is the most important help tool in Linux.

### Basic Usage

```bash
man ls          # Open the manual page for the 'ls' command
man cp          # Open the manual page for 'cp'
man passwd      # Open the manual page for 'passwd'
man bash        # Open the manual page for bash (very long and detailed!)
```

### What a man Page Looks Like

When you run `man ls`, you see something like:

```
LS(1)                        User Commands                       LS(1)

NAME
       ls - list directory contents

SYNOPSIS
       ls [OPTION]... [FILE]...

DESCRIPTION
       List information about the FILEs (the current directory by default).
       Sort entries alphabetically if none of -cftuvSUX nor --sort is
       specified.

       -a, --all
              do not ignore entries starting with .

       -l     use a long listing format

       -h, --human-readable
              with -l, print sizes like 1K 234M 2G

       ...

SEE ALSO
       Full documentation at: ...

LS(1)                        User Commands                       LS(1)
```

### Sections of a man Page

Every man page follows a standard structure:

| Section | What It Contains |
|---------|------------------|
| **NAME** | Command name and a one-line description |
| **SYNOPSIS** | How to use the command (syntax pattern) |
| **DESCRIPTION** | Detailed explanation of what the command does |
| **OPTIONS** | All available options with explanations |
| **EXAMPLES** | Usage examples (not all man pages have this) |
| **FILES** | Related configuration files |
| **SEE ALSO** | Related commands and man pages |
| **BUGS** | Known issues |
| **AUTHOR** | Who wrote the program |

### Reading the SYNOPSIS

The SYNOPSIS section uses conventions:

```
ls [OPTION]... [FILE]...

[ ]     = optional (you don't HAVE to provide it)
...     = can be repeated (you can give multiple)
CAPS    = placeholder (replace with actual value)
|       = choose one or the other
{ }     = required group
```

So `ls [OPTION]... [FILE]...` means:
- `ls` is the command (required)
- `[OPTION]...` = you CAN provide zero or more options (optional)
- `[FILE]...` = you CAN provide zero or more filenames (optional)

---

## 27. man Page Sections (1-9) — Explained

The Linux manual is divided into **9 numbered sections**. This is because the **same name** can exist for different things (a command AND a configuration file, for example).

### The 9 Sections

| Section | Category | Example |
|---------|----------|---------|
| **1** | **User commands** (programs you can run) | `man 1 ls`, `man 1 grep` |
| **2** | System calls (kernel functions — for programmers) | `man 2 open`, `man 2 read` |
| **3** | Library functions (C library — for programmers) | `man 3 printf`, `man 3 malloc` |
| **4** | Special files (devices in `/dev/`) | `man 4 null`, `man 4 tty` |
| **5** | **File formats and configuration files** | `man 5 passwd`, `man 5 fstab` |
| **6** | Games | `man 6 fortune` |
| **7** | Miscellaneous (conventions, protocols, etc.) | `man 7 signal`, `man 7 ip` |
| **8** | **System administration commands** (root commands) | `man 8 fdisk`, `man 8 mount` |
| **9** | Kernel routines (internal kernel documentation) | Rarely used |

### Why Sections Matter — The passwd Example

The word `passwd` exists in **two different sections**:

```bash
man passwd        # Opens section 1 by default: the passwd COMMAND
                  # (how to change your password)

man 5 passwd      # Opens section 5: the passwd FILE FORMAT
                  # (explains /etc/passwd file structure)
```

**For RHCSA, the most important sections are:**
- **Section 1** — User commands (ls, cp, mv, grep, etc.)
- **Section 5** — Configuration file formats (fstab, passwd, chrony.conf, etc.)
- **Section 8** — Admin commands (fdisk, mount, systemctl, firewall-cmd, etc.)

### How to Find Which Sections a Topic Exists In

```bash
man -k passwd
# Output:
# passwd (1)           - update user's authentication tokens
# passwd (5)           - password file

whatis passwd
# Output:
# passwd (1)           - update user's authentication tokens
# passwd (5)           - password file
```

---

## 28. Navigating Inside a man Page

man pages use the `less` pager to display content. These navigation keys work inside any man page:

### Movement

| Key | Action |
|-----|--------|
| **Space** or **Page Down** | Scroll **down** one full page |
| **b** or **Page Up** | Scroll **up** one full page |
| **Enter** or **Down Arrow** | Scroll down **one line** |
| **Up Arrow** | Scroll up one line |
| **g** | Go to the **beginning** of the page |
| **G** | Go to the **end** of the page |
| **q** | **Quit** the man page |

### Searching

| Key | Action |
|-----|--------|
| **/pattern** | Search **forward** for "pattern" |
| **?pattern** | Search **backward** for "pattern" |
| **n** | Go to **next** match |
| **N** | Go to **previous** match |

### Practical Example

```
You're reading man ls and want to find the -h option:

1. Open:  man ls
2. Search: Type  /-h  then press Enter
3. First match might be wrong. Press  n  to go to next match.
4. Keep pressing  n  until you find the right one.
5. Press  q  to quit when done.
```

**RHCSA Exam Tip:** Practice searching man pages FAST. On the exam, you'll need to quickly look up syntax. Always search with `/` rather than scrolling through the entire page.

---

## 29. The info Command

The `info` command provides more detailed, hyperlinked documentation for some programs (especially GNU tools).

### Basic Usage

```bash
info ls          # Open info page for ls
info coreutils   # Comprehensive guide to GNU core utilities
info bash        # Detailed bash documentation
```

### info vs man

| Feature | man | info |
|---------|-----|------|
| Format | Single page, linear | Multi-page, linked nodes |
| Navigation | Scroll up/down | Navigate between nodes (like web links) |
| Detail level | Concise reference | More detailed, tutorial-like |
| Available for | Almost every command | Mainly GNU tools |

### Navigating info Pages

| Key | Action |
|-----|--------|
| **Space** | Scroll down / next page |
| **Backspace** | Scroll up / previous page |
| **n** | Go to next node |
| **p** | Go to previous node |
| **u** | Go up one level |
| **Enter** | Follow a link (when cursor is on `* Menu item::`) |
| **q** | Quit |
| **/** | Search forward |
| **h** | Show help |

### When to Use info vs man

- **Use `man` first** — it's faster and more common.
- **Use `info`** only when `man` doesn't have enough detail or when you need examples.
- **On the RHCSA exam**, `man` is usually sufficient. But `info` is available if you need more.

---

## 30. The --help Option

Almost every command supports `--help` to show a quick summary of usage.

```bash
ls --help
# Shows brief usage, list of options, and examples

cp --help
grep --help
systemctl --help
```

### --help vs man

| Feature | `--help` | `man` |
|---------|----------|-------|
| Speed | **Faster** — instant output | Slower — opens full page |
| Detail | Brief summary | Full documentation |
| Navigation | Scrolls in terminal | Uses less pager |
| When to use | Quick reminder of options | Need detailed explanation |

### Practical Usage

```bash
# "What options does tar have? I just need a quick reminder."
tar --help

# "I need to understand tar in detail — what's the difference between -c and -x?"
man tar
```

**RHCSA Tip:** Use `--help` for a quick refresher when you roughly know the command but forgot exact options. Use `man` when you need to learn something you don't know.

---

## 31. whatis and apropos — Finding Commands

### whatis — What Does This Command Do?

`whatis` gives a **one-line description** of a command.

```bash
whatis ls
# ls (1)               - list directory contents

whatis cp
# cp (1)               - copy files and directories

whatis passwd
# passwd (1)           - update user's authentication tokens
# passwd (5)           - password file

whatis fdisk
# fdisk (8)            - manipulate disk partition table
```

`whatis` is the same as `man -f`:

```bash
man -f ls
# ls (1)               - list directory contents
```

### apropos — Find a Command by Description

**You don't remember the command name, but you know what you want to do.**

`apropos` searches man page descriptions for a keyword.

```bash
apropos partition
# Output shows every command related to "partition":
# fdisk (8)            - manipulate disk partition table
# gdisk (8)            - Interactive GUID partition table (GPT) manipulator
# parted (8)           - a partition manipulation program
# partprobe (8)        - inform the OS of partition table changes
# ...

apropos "copy files"
# cp (1)               - copy files and directories
# install (1)          - copy files and set attributes

apropos "network interface"
# Shows commands related to network interfaces
```

`apropos` is the same as `man -k`:

```bash
man -k partition
# Same output as apropos partition
```

### Updating the whatis Database

If `whatis` or `apropos` return "nothing appropriate," the database needs updating:

```bash
sudo mandb
# Rebuilds the whatis/apropos database
```

---

## 32. type, which, whereis — Locating Commands

These commands help you find **where** a command lives and **what kind** of command it is.

### type — What Kind of Command Is This?

```bash
type cd
# cd is a shell builtin

type ls
# ls is aliased to 'ls --color=auto'

type grep
# grep is /usr/bin/grep

type if
# if is a shell keyword

type -a ls
# ls is aliased to 'ls --color=auto'    ← alias
# ls is /usr/bin/ls                      ← actual binary
```

The `-a` option shows **all** forms (alias AND binary).

### which — Where Is the Executable?

```bash
which ls
# /usr/bin/ls

which grep
# /usr/bin/grep

which cd
# (no output — cd is built-in, not a file on disk)

which python3
# /usr/bin/python3
```

`which` only finds **external commands** (files in PATH). It does NOT find built-in commands.

### whereis — Find Binary, Source, and Man Page

```bash
whereis ls
# ls: /usr/bin/ls /usr/share/man/man1/ls.1.gz

whereis bash
# bash: /usr/bin/bash /usr/share/man/man1/bash.1.gz

whereis passwd
# passwd: /usr/bin/passwd /etc/passwd /usr/share/man/man1/passwd.1.gz /usr/share/man/man5/passwd.5.gz
```

`whereis` shows three things:
1. Where the **binary** (program) is
2. Where the **source code** is (if installed)
3. Where the **man page** is

### Quick Comparison

| Command | Finds | Shows |
|---------|-------|-------|
| `type` | What a command is | Built-in? Alias? External? Keyword? |
| `which` | External command location | Path to the binary file |
| `whereis` | Everything related | Binary + source + man page locations |

---

## 33. /usr/share/doc — Package Documentation

Many software packages install their documentation in `/usr/share/doc/`.

### What's in There?

```bash
ls /usr/share/doc/
# bash/
# chrony/
# firewalld/
# openssh/
# systemd/
# ...hundreds of directories...
```

Each directory contains documentation for that package:

```bash
ls /usr/share/doc/bash/
# CHANGES
# COMPAT
# FAQ
# INTRO
# POSIX
# RBASH
# README

ls /usr/share/doc/openssh/
# HOWTO
# README
# README.platform
```

### When to Use /usr/share/doc

- When `man` and `info` don't have enough information
- When you need **configuration examples** or **sample files**
- When you need to understand a package's **features or changes**

### RHCSA Exam Note

The exam objective specifically says: **"Locate, read, and use system documentation including man, info, and files in /usr/share/doc."**

This means you COULD be asked to find specific information in `/usr/share/doc` during the exam. Practice browsing it.

---

# PART E: SHELL SCRIPTING — FIRST LOOK

---

## 34. What is Shell Scripting?

A **shell script** is a **text file** containing a **sequence of commands** that the shell can execute automatically.

Instead of typing commands one by one, you write them in a file and run the file. The shell reads each line and executes it as if you had typed it yourself.

### Analogy

Think of it like a **recipe**:
- **Interactive shell** = You're cooking by deciding each step as you go.
- **Shell script** = You've written down the recipe. Now you (or anyone) can follow it automatically.

### Why Write Scripts Instead of Typing Commands?

| Reason | Explanation |
|--------|-------------|
| **Automation** | Run the same tasks automatically without retyping |
| **Consistency** | The script does exactly the same thing every time |
| **Speed** | 100 commands in a script run faster than typing them one by one |
| **Scheduling** | Combine with `cron` or `at` to run scripts at specific times |
| **Documentation** | The script itself documents what needs to be done |
| **Sharing** | Give the script to others — they can run your workflow |

---

## 35. Why Shell Scripting Matters for RHCSA

The RHCSA exam has a dedicated scripting section. You must be able to:

```
RHCSA Scripting Objectives:
├── Conditionally execute code (if, test, [], etc.)
├── Use looping constructs (for, etc.) to process files and input
├── Process script inputs ($1, $2, etc.)
└── Process output of shell commands within a script
```

We will cover each of these in depth in a **separate, dedicated lesson**. For now, let's just understand the **basics** — what a script looks like and how to run one.

---

## 36. Anatomy of a Shell Script

Every shell script has these basic components:

```bash
#!/bin/bash
# This is a comment — the shell ignores it

# Component 1: SHEBANG (line 1)
# #!/bin/bash tells the system to use bash to run this script

# Component 2: COMMENTS
# Lines starting with # are comments (except the shebang)
# Use them to explain what the script does

# Component 3: COMMANDS
echo "Hello, World!"
date
whoami
hostname

# Component 4: EXIT STATUS
exit 0
# 0 means success, any other number means failure
```

### The Shebang `#!/bin/bash` — Explained

The **very first line** of every script must be the **shebang** (also called hashbang):

```
#!/bin/bash
││ │
│└─┘
│  └── Path to the shell that should run this script
└───── #! = the shebang characters (tells the kernel "this is a script")
```

**Why is it needed?**
- Without it, the system doesn't know WHICH shell to use.
- Different scripts might need different shells (`bash`, `sh`, `python3`, etc.).
- The shebang tells the kernel: "Please use `/bin/bash` to interpret this file."

**Common shebangs:**
```bash
#!/bin/bash        # Run with bash (most common for RHCSA)
#!/bin/sh          # Run with POSIX sh
#!/usr/bin/python3 # Run with Python 3
#!/usr/bin/env bash # Find bash wherever it is (more portable)
```

---

## 37. Your First Shell Script

Let's create and run a simple script step by step.

### Step 1: Create the Script File

```bash
vim myfirst.sh
```

### Step 2: Write the Script Content

```bash
#!/bin/bash
# My first shell script
# This script displays basic system information

echo "===== System Information ====="
echo "Date and Time: $(date)"
echo "Logged in as:  $(whoami)"
echo "Hostname:      $(hostname)"
echo "Uptime:        $(uptime -p)"
echo "Kernel:        $(uname -r)"
echo "==============================="
```

### Step 3: Save and Exit vim

```
Press Esc, then type :wq and press Enter
```

### Step 4: Make It Executable

```bash
chmod +x myfirst.sh
```

### Step 5: Run the Script

```bash
./myfirst.sh
```

### Expected Output

```
===== System Information =====
Date and Time: Tue Aug 11 20:30:00 IST 2026
Logged in as:  student
Hostname:      server
Uptime:        up 3 hours, 45 minutes
Kernel:        5.14.0-362.el9.x86_64
===============================
```

### Understanding `./` — Why You Need It

```bash
myfirst.sh         # ERROR: command not found
./myfirst.sh       # WORKS: tells the shell to look in the current directory

# Why? Because the current directory (.) is NOT in PATH.
# The shell only searches directories listed in PATH.
# ./ explicitly says "look in THIS directory."
```

### Alternative: Run Without Making Executable

```bash
bash myfirst.sh    # Explicitly tell bash to run the file
# No chmod +x needed because you're telling bash directly.
```

---

## 38. Shell Scripting Roadmap — What We Will Cover Later

Shell scripting is a major topic. Here's a preview of what's coming in future lessons (aligned with RHCSA objectives):

```
UPCOMING SCRIPTING LESSONS:
│
├── Lesson: Variables and User Input
│   ├── Defining and using variables
│   ├── Environment vs local variables
│   ├── Reading user input with 'read'
│   └── Positional parameters ($1, $2, $#, $@, $*)
│
├── Lesson: Conditional Execution
│   ├── if / elif / else / fi
│   ├── test command and [ ] brackets
│   ├── [[ ]] extended test
│   ├── File tests (-f, -d, -e, -r, -w, -x)
│   ├── String tests (-z, -n, =, !=)
│   ├── Numeric tests (-eq, -ne, -lt, -gt)
│   └── case statement
│
├── Lesson: Loops
│   ├── for loop (iterating lists, files, command output)
│   ├── while loop
│   ├── until loop
│   ├── break and continue
│   └── Reading files line by line
│
├── Lesson: Command Output Processing
│   ├── Command substitution: $(command)
│   ├── Piping inside scripts
│   ├── Processing with awk, cut, sed
│   └── Capturing and using exit status
│
└── Lesson: Practical RHCSA Scripts
    ├── User management scripts
    ├── System monitoring scripts
    ├── Backup scripts
    └── RHCSA exam-style scripting tasks
```

**For now**, just make sure you understand:
1. What a shell script IS (a text file with commands).
2. The shebang (`#!/bin/bash`).
3. How to make it executable (`chmod +x`).
4. How to run it (`./script.sh` or `bash script.sh`).

---

# REVISION

---

## 39. Visual Summary Diagrams

### Diagram 1: The Complete Terminology Map

```
┌─────────────────────────────────────────────────────────────────┐
│                    HOW YOU INTERACT WITH LINUX                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  CONSOLE ──► The physical/virtual text screen (TTY)            │
│              Access: Ctrl+Alt+F1 to F6                         │
│                                                                 │
│  TERMINAL ──► Software window that emulates a console          │
│               Examples: GNOME Terminal, Konsole, xterm          │
│                                                                 │
│  SHELL ──► The PROGRAM running inside terminal/console          │
│            It INTERPRETS your commands                          │
│            Examples: bash, sh, zsh, ksh, fish                  │
│                                                                 │
│  PROMPT ──► The text the shell displays:  [user@host dir]$     │
│             $ = regular user,  # = root user                   │
│                                                                 │
│  CLI ──► The METHOD of typing text commands (vs GUI)            │
│                                                                 │
│  SCRIPT ──► A FILE containing shell commands                    │
│             Executed automatically by the shell                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Diagram 2: Shell Types at a Glance

```
                          SHELLS
                            │
            ┌───────────────┼───────────────┐
            │               │               │
        Bourne Family    C Family      Modern/Other
            │               │               │
        ┌───┴───┐       ┌───┴───┐       ┌───┴───┐
        │       │       │       │       │       │
       sh     bash     csh    tcsh    zsh    fish
    (1977)  (1989)   (1978)  (1981)  (1990)  (2005)
              │
              └── DEFAULT IN RHEL ← RHCSA EXAM
```

### Diagram 3: Login vs Non-Login Shell

```
┌──────────────────────────┐     ┌──────────────────────────────┐
│      LOGIN SHELL         │     │     NON-LOGIN SHELL          │
├──────────────────────────┤     ├──────────────────────────────┤
│                          │     │                              │
│ HOW:                     │     │ HOW:                         │
│  - SSH login             │     │  - Open terminal emulator    │
│  - Console login         │     │  - Type 'bash' in shell      │
│  - su - username         │     │  - su username (no dash)     │
│  - sudo -i               │     │  - Run a script              │
│                          │     │                              │
│ FILES READ:              │     │ FILES READ:                  │
│  /etc/profile            │     │  ~/.bashrc                   │
│  /etc/profile.d/*.sh     │     │  /etc/bashrc                 │
│  ~/.bash_profile         │     │                              │
│  ~/.bashrc               │     │                              │
│  /etc/bashrc             │     │                              │
│                          │     │                              │
│ DETECT: echo $0          │     │ DETECT: echo $0              │
│ Output: -bash (has dash) │     │ Output: bash (no dash)       │
└──────────────────────────┘     └──────────────────────────────┘
```

### Diagram 4: Command Format

```
┌──────────────────────────────────────────────────────────┐
│                  COMMAND STRUCTURE                        │
│                                                          │
│    command     [options]          [arguments]             │
│      │            │                   │                   │
│    WHAT         HOW               WHAT ON                │
│    to do      to do it         to do it on               │
│      │            │                   │                   │
│   Example:    ┌───┴────┐         ┌───┴───┐              │
│    ls         -l  -a   --human   /home  /etc             │
│               │   │       │        │      │              │
│             short short  long    arg1   arg2             │
│                                                          │
│   TYPES:                                                 │
│   ├── Internal (built-in): cd, echo, pwd, exit           │
│   └── External (on disk):  ls, grep, cat, vim            │
│       Check with: type command_name                      │
└──────────────────────────────────────────────────────────┘
```

### Diagram 5: Getting Help — Decision Flowchart

```
I need help with a command
         │
         ├── "I roughly know the command, just need a quick option reminder"
         │         └──► command --help
         │
         ├── "I need detailed documentation about a command"
         │         └──► man command
         │              └── Need to know the config file format?
         │                   └──► man 5 filename
         │
         ├── "I don't know the command name, but I know what I want to do"
         │         └──► apropos keyword  (or  man -k keyword)
         │
         ├── "I want a one-line description of a command"
         │         └──► whatis command  (or  man -f command)
         │
         ├── "Where is this command's binary/man page?"
         │         └──► whereis command
         │
         ├── "Is this command built-in or external?"
         │         └──► type command
         │
         ├── "I need examples and detailed guides"
         │         └──► info command
         │
         └── "I need package-specific docs or config examples"
                   └──► ls /usr/share/doc/packagename/
```

---

## 40. Common Confusions — Clear Answers

### Q: "Is the terminal the same as the shell?"
**No.** The terminal is the **window** (display). The shell is the **program** running inside it. You can have the same terminal running different shells. Think: TV (terminal) vs Channel (shell).

### Q: "Is the console the same as the terminal?"
**Historically, no.** The console was directly attached to the machine; terminals could be remote. **In modern Linux,** people often use the terms interchangeably, but technically the console refers to the virtual TTY screens (Ctrl+Alt+F1-F6) and the terminal refers to the emulator window in the GUI.

### Q: "Is the command prompt the same as the shell?"
**No.** The command prompt is just **text displayed by the shell** — it's the `[user@host ~]$` part. The shell is the entire program that displays the prompt, reads your input, and executes commands.

### Q: "If I change my shell from bash to zsh, do I need a different terminal?"
**No.** The terminal stays the same. Only the shell program running inside it changes. It's like changing the channel on the same TV.

### Q: "Why does `su - username` behave differently from `su username`?"
With the dash (`su -`), you get a **login shell** — it reads all profile files and gives you the target user's full environment. Without the dash (`su`), you get a **non-login shell** — you become that user but keep some of your original environment.

### Q: "Do I need to memorize all man page sections?"
**For RHCSA,** memorize sections **1** (commands), **5** (config files), and **8** (admin commands). These are the ones you'll use on the exam. Know that sections exist, but don't stress about memorizing all nine.

### Q: "What's the difference between `type` and `which`?"
`type` tells you what KIND of command it is (built-in, alias, external) and works for everything. `which` ONLY finds external command binaries in PATH — it won't find built-in commands or aliases.

---

## 41. Key Takeaways

1. **The terminal is the window; the shell is the brain inside it.** Never confuse the two.

2. **Bash is the only shell you need for RHCSA.** It's the default in RHEL and the exam expects bash knowledge.

3. **Login shells read more config files** than non-login shells. When you need to make settings persistent, put them in `~/.bashrc` (safest choice).

4. **Every command has: `command [options] [arguments]`.** Options modify behavior; arguments specify targets.

5. **Internal commands are built into bash** (cd, echo, exit). **External commands are programs on disk** (ls, grep, cat). Use `type` to check.

6. **Tab completion and Ctrl+R (reverse search) will save you massive time** on the exam. Practice them until they're instinct.

7. **man pages are your lifeline on the RHCSA exam.** No internet, no notes — only `man`. Practice searching with `/` inside man pages.

8. **Use `apropos` when you don't know the command name** but know what you want to do.

9. **Single quotes `' '` prevent ALL expansion.** Double quotes `" "` allow variable expansion. Learn the difference — it's critical for scripting.

10. **Shell scripting = commands in a file.** Start every script with `#!/bin/bash`, make it executable with `chmod +x`, and run it with `./script.sh`.

---

## 42. Self-Check Questions

Test yourself. Try to answer these WITHOUT looking at the notes above.

### Fundamentals
1. What is the difference between a terminal and a shell?
2. What is the difference between a console and a terminal?
3. What does the command prompt `[student@server ~]$` tell you?
4. What does the `#` symbol in the prompt mean?
5. Name three terminal emulators.

### Shell Knowledge
6. What does bash stand for? Who created it?
7. Name three other shells besides bash.
8. What file lists all available shells on the system?
9. How do you check what shell you are currently using?
10. What is the difference between a login shell and a non-login shell?
11. Which config file is read by BOTH login and non-login shells?
12. What does `echo $0` show you?

### Commands & Syntax
13. In the command `cp -rv /etc/hosts /tmp/`, identify the command, options, and arguments.
14. What is the difference between `-l` and `--all` in terms of option format?
15. What is the difference between internal and external commands? Give two examples of each.
16. What does `type ls` show?
17. What does `;` do between two commands? How is `&&` different?
18. What does `||` do?

### Getting Help
19. How do you open the manual page for the `ls` command?
20. What is the difference between `man passwd` and `man 5 passwd`?
21. Name the three most important man page sections for RHCSA.
22. How do you search for text inside an open man page?
23. What command helps you find a command when you only know what it should do?
24. What is the difference between `which`, `type`, and `whereis`?
25. Where is package documentation stored on the filesystem?

### Quoting & Scripting Basics
26. What is the difference between single quotes and double quotes?
27. What does `echo "Hello $USER"` output vs `echo 'Hello $USER'`?
28. What is a shebang? Why is it needed?
29. What are the two ways to run a shell script?
30. Why do you need `./` before a script name to run it?

---

# PART F: HANDS-ON PRACTICE LABS & PROBLEMS

> **Instructions:**
> - Do these on a **real Linux VM** (RHEL, CentOS Stream, AlmaLinux, or Rocky Linux).
> - Do NOT skip any problem. Type every command yourself — no copy-pasting.
> - After attempting each problem, check the **solution** below it.
> - Problems are organized: **Basic → Moderate → RHCSA Exam-Style**
> - Each problem states what RHCSA objective it covers.

---

## LAB 1: Shell & Terminal Identification (Basic)

> **RHCSA Objective:** Access a shell prompt and issue commands with correct syntax

### Problem 1.1: Identify Your Environment

**Task:** Run the appropriate commands to find out:
1. What shell you are currently using
2. What user you are logged in as
3. What hostname your machine has
4. What is the current date and time
5. How long has the system been running

**Try it yourself first, then check below.**

<details>
<summary><strong>Solution 1.1</strong></summary>

```bash
# 1. Current shell
echo $SHELL
# Expected output: /bin/bash

# Alternative: shows login vs non-login
echo $0
# Expected output: -bash (login) or bash (non-login)

# 2. Current user
whoami
# Expected output: student (or your username)

# Alternative
echo $USER

# 3. Hostname
hostname
# Expected output: server.example.com (or your hostname)

# Alternative
hostnamectl | grep "Static hostname"

# 4. Current date and time
date
# Expected output: Wed Aug 12 00:20:00 IST 2026

# 5. System uptime
uptime
# Expected output: 00:20:00 up 5:30, 2 users, load average: 0.01, 0.02, 0.00

# Shorter format
uptime -p
# Expected output: up 5 hours, 30 minutes
```

</details>

---

### Problem 1.2: Virtual Consoles

**Task:**
1. Switch to virtual console 3 (tty3)
2. Log in with your username and password
3. Verify which tty you are on
4. Switch back to your graphical desktop (or tty1)

<details>
<summary><strong>Solution 1.2</strong></summary>

```bash
# 1. Switch to tty3
# Press: Ctrl + Alt + F3
# (This takes you to a text-based console)

# 2. Log in with your username and password
# You'll see: server login: _
# Type your username, press Enter, then type password

# 3. Verify which tty you're on
tty
# Expected output: /dev/tty3

# Alternative
who am i
# Shows your terminal (pts/0, tty3, etc.)

# 4. Switch back to graphical desktop
# Press: Ctrl + Alt + F1 (or F2, depending on your distro)
# On RHEL, the graphical session is usually on tty1
```

**Key Learning:** Virtual consoles are always available, even when the GUI crashes. This is critical for system recovery.

</details>

---

### Problem 1.3: Shell Types — Login vs Non-Login

**Task:**
1. Open a terminal emulator (GNOME Terminal) — check if it's a login or non-login shell
2. Start a new login shell using the `su` command — verify it's a login shell
3. Start a non-login shell by just typing `bash` — verify it's non-login
4. Exit back to your original shell

<details>
<summary><strong>Solution 1.3</strong></summary>

```bash
# 1. In GNOME Terminal (already open):
echo $0
# Expected output: bash
# (No dash = NON-LOGIN shell — this is because you're already logged into the desktop)

# 2. Start a login shell:
su - $(whoami)
# Enter your password
echo $0
# Expected output: -bash
# (Dash prefix = LOGIN shell)

# Exit back
exit

# 3. Start a non-login shell:
bash
echo $0
# Expected output: bash
# (No dash = NON-LOGIN shell)

# 4. Exit back to original
exit
```

**Key Learning:**
- Terminal emulator = non-login shell (you already proved your identity to the desktop)
- `su -` or SSH = login shell (you're proving your identity again)
- Just typing `bash` = non-login shell (you're just spawning a child shell)

</details>

---

### Problem 1.4: Available Shells

**Task:**
1. List all available shells on your system
2. Find out which shell is the default for your user by checking `/etc/passwd`
3. Count how many shells are available on your system

<details>
<summary><strong>Solution 1.4</strong></summary>

```bash
# 1. List all available shells
cat /etc/shells
# Expected output:
# /bin/sh
# /bin/bash
# /usr/bin/sh
# /usr/bin/bash

# 2. Check your default shell from /etc/passwd
grep $(whoami) /etc/passwd
# Expected output: student:x:1000:1000:Student:/home/student:/bin/bash
#                                                              ^^^^^^^^
#                                                         Your default shell

# 3. Count available shells
cat /etc/shells | wc -l
# Expected output: 4 (or however many are listed)

# Alternative (exclude comments and blank lines):
grep -v "^#" /etc/shells | grep -v "^$" | wc -l
```

</details>

---

## LAB 2: Command Syntax & Structure (Basic)

> **RHCSA Objective:** Issue commands with correct syntax

### Problem 2.1: Dissect Commands

**Task:** For each command below, identify the **command**, **options**, and **arguments**. Write them down on paper BEFORE checking the answer.

```bash
a) ls -la /home
b) cp -rv /etc/hosts /tmp/backup_hosts
c) grep -in "error" /var/log/messages
d) tar -czvf backup.tar.gz /etc/
e) chmod -R 755 /opt/myapp
f) find / -name "*.conf" -type f
g) useradd -m -s /bin/bash -G wheel newuser
```

<details>
<summary><strong>Solution 2.1</strong></summary>

```
a) ls -la /home
   Command:   ls
   Options:   -l (long format), -a (all, including hidden)
   Argument:  /home (directory to list)

b) cp -rv /etc/hosts /tmp/backup_hosts
   Command:   cp
   Options:   -r (recursive), -v (verbose)
   Arguments: /etc/hosts (source), /tmp/backup_hosts (destination)

c) grep -in "error" /var/log/messages
   Command:   grep
   Options:   -i (case-insensitive), -n (show line numbers)
   Arguments: "error" (pattern to search), /var/log/messages (file to search in)

d) tar -czvf backup.tar.gz /etc/
   Command:   tar
   Options:   -c (create), -z (gzip compress), -v (verbose), -f (filename follows)
   Arguments: backup.tar.gz (archive name — value of -f), /etc/ (what to archive)

e) chmod -R 755 /opt/myapp
   Command:   chmod
   Options:   -R (recursive)
   Arguments: 755 (permission value), /opt/myapp (target directory)

f) find / -name "*.conf" -type f
   Command:   find
   Options:   -name (filter by name), -type (filter by type)
   Arguments: / (where to search), "*.conf" (value for -name), f (value for -type)

g) useradd -m -s /bin/bash -G wheel newuser
   Command:   useradd
   Options:   -m (create home dir), -s (set shell), -G (supplementary group)
   Arguments: /bin/bash (value for -s), wheel (value for -G), newuser (username)
```

</details>

---

### Problem 2.2: Fix the Broken Commands

**Task:** Each command below has an error. Find the error and write the correct version.

```bash
a) LS -l /home
b) ls -l/home
c) cp /etc/hosts
d) cd --help /tmp
e) mkdir new folder
f) rm-rf /tmp/test
```

<details>
<summary><strong>Solution 2.2</strong></summary>

```bash
# a) LS -l /home
#    ERROR: Commands are case-sensitive. LS doesn't exist.
#    CORRECT:
ls -l /home

# b) ls -l/home
#    ERROR: No space between option (-l) and argument (/home)
#    CORRECT:
ls -l /home

# c) cp /etc/hosts
#    ERROR: cp requires at least TWO arguments (source AND destination)
#    CORRECT:
cp /etc/hosts /tmp/hosts

# d) cd --help /tmp
#    ERROR: cd is a built-in command; it doesn't support --help the usual way.
#    Also, cd only takes ONE directory as argument.
#    CORRECT (to get help):
help cd
#    CORRECT (to change directory):
cd /tmp

# e) mkdir new folder
#    ERROR: This creates TWO directories: "new" and "folder" (space separates arguments)
#    CORRECT (for a directory named "new folder"):
mkdir "new folder"
#    OR:
mkdir new\ folder

# f) rm-rf /tmp/test
#    ERROR: No space between command (rm) and options (-rf)
#    CORRECT:
rm -rf /tmp/test
```

**Key Learning:** Spaces are critical in Linux commands. Every space separates a different part of the command. Use quotes or backslash to handle spaces in filenames.

</details>

---

### Problem 2.3: Internal vs External Commands

**Task:**
1. Use the `type` command to check whether each of these is internal (built-in) or external:
   `cd`, `ls`, `echo`, `cat`, `pwd`, `grep`, `exit`, `history`, `mkdir`, `alias`
2. For the external commands, find their exact location on disk using `which`
3. For one external command, use `whereis` to find its binary AND man page location

<details>
<summary><strong>Solution 2.3</strong></summary>

```bash
# 1. Check each command type:
type cd
# cd is a shell builtin

type ls
# ls is aliased to 'ls --color=auto'

type echo
# echo is a shell builtin

type cat
# cat is /usr/bin/cat

type pwd
# pwd is a shell builtin

type grep
# grep is /usr/bin/grep

type exit
# exit is a shell builtin

type history
# history is a shell builtin

type mkdir
# mkdir is /usr/bin/mkdir

type alias
# alias is a shell builtin

# SUMMARY:
# Built-in:  cd, echo, pwd, exit, history, alias
# External:  cat, grep, mkdir
# Alias:     ls (aliased to 'ls --color=auto', but the real binary is external)

# 2. Find external command locations:
which cat
# /usr/bin/cat

which grep
# /usr/bin/grep

which mkdir
# /usr/bin/mkdir

# To see the real ls binary (behind the alias):
type -a ls
# ls is aliased to 'ls --color=auto'
# ls is /usr/bin/ls

which ls
# /usr/bin/ls  (which ignores aliases and finds the binary)

# 3. Use whereis for detailed info:
whereis grep
# grep: /usr/bin/grep /usr/share/man/man1/grep.1.gz

# This shows:
# Binary: /usr/bin/grep
# Man page: /usr/share/man/man1/grep.1.gz
```

</details>

---

## LAB 3: Multiple Commands & History (Basic to Moderate)

> **RHCSA Objective:** Access a shell prompt and issue commands with correct syntax

### Problem 3.1: Command Chaining

**Task:** Write ONE single line for each scenario:

1. Display the date, then display who you are, then display the hostname (all three should always run)
2. Create a directory `/tmp/rhcsa_lab` AND only if successful, create a file inside it called `test.txt`
3. Try to change directory to `/nonexistent`. If that fails, print "Directory does not exist!"
4. Try to ping google.com once. If successful, print "Network OK". If it fails, print "Network DOWN"

<details>
<summary><strong>Solution 3.1</strong></summary>

```bash
# 1. All three always run (use semicolons):
date ; whoami ; hostname

# 2. Only create file if directory creation succeeds (use &&):
mkdir /tmp/rhcsa_lab && touch /tmp/rhcsa_lab/test.txt

# 3. Print error message if cd fails (use ||):
cd /nonexistent || echo "Directory does not exist!"

# 4. Conditional success/failure message (use && and ||):
ping -c1 google.com &>/dev/null && echo "Network OK" || echo "Network DOWN"
```

**Key Learning:**
- `;` = always run next command regardless
- `&&` = run next command ONLY if previous SUCCEEDED (exit code 0)
- `||` = run next command ONLY if previous FAILED (exit code non-zero)

</details>

---

### Problem 3.2: Command History

**Task:**
1. Show your last 15 commands from history
2. Re-run command number 5 from your history (without retyping it)
3. Re-run the most recent command that started with "echo"
4. Use reverse search (Ctrl+R) to find a previous command containing "tmp"
5. Find out how many commands are stored in your history file
6. Find where your history file is located and how large it is

<details>
<summary><strong>Solution 3.2</strong></summary>

```bash
# 1. Show last 15 commands:
history 15

# 2. Re-run command number 5:
!5
# (This reruns whatever command has number 5 in your history)

# 3. Re-run most recent command starting with "echo":
!echo
# (Finds the most recent command that begins with "echo" and runs it)

# 4. Reverse search:
# Press Ctrl+R
# Start typing: tmp
# You'll see: (reverse-i-search)`tmp': mkdir /tmp/rhcsa_lab
# Press Enter to execute it, or Ctrl+C to cancel

# 5. Count commands in history file:
wc -l ~/.bash_history
# Expected output: 1000 /home/student/.bash_history (or similar)

# Check the configured limits:
echo $HISTSIZE
# Expected output: 1000 (commands kept in memory)

echo $HISTFILESIZE
# Expected output: 1000 (commands saved to file)

# 6. Locate and check history file:
ls -la ~/.bash_history
# Shows the file location, size, and permissions
```

</details>

---

### Problem 3.3: Keyboard Shortcuts Speed Drill

**Task:** Practice these scenarios (no "solution" — just do them repeatedly until they're muscle memory):

1. Type a long command: `echo "this is a very long command that I will practice editing"`
   - **Before pressing Enter:** Move to the beginning of the line (Ctrl+A)
   - Move to the end (Ctrl+E)
   - Delete from cursor to end (Ctrl+K)
   - Undo with (Ctrl+Y — yanks back what you deleted)

2. Type: `ls -la /etc/sysconfig/network-scripts/`
   - Clear the entire line (Ctrl+U)

3. Type: `echo "hello world"` and run it
   - Now press Up Arrow to bring it back
   - Press Ctrl+W to delete "world"" — observe what happens

4. Run 5-6 different commands, then use Ctrl+R to search through them

5. Type a command and press Ctrl+C to cancel it (NOT execute)

6. Press Ctrl+L to clear the screen (same as typing `clear`)

**Practice this for 10 minutes. Speed on the command line comes from shortcuts, not typing speed.**

---

## LAB 4: Tab Completion Mastery (Basic)

> **RHCSA Objective:** Access a shell prompt and issue commands with correct syntax

### Problem 4.1: Tab Completion Exercises

**Task:** Use tab completion for each scenario. Count how many keystrokes you save.

1. Type `sys` then press Tab — what happens?
2. Type `systemc` then press Tab — what happens?
3. Type `ls /etc/sys` then press Tab Tab — what appears?
4. Type `cat /etc/host` then press Tab — what happens?
5. Type `cat /etc/hos` then press Tab Tab — what options appear?

<details>
<summary><strong>Solution 4.1</strong></summary>

```bash
# 1. Type: sys[Tab]
# Nothing happens (or a beep) — multiple commands start with "sys"
# Press Tab again to see all matches:
# sysctl, systemctl, systemd-analyze, etc.

# 2. Type: systemc[Tab]
# Auto-completes to: systemctl
# (Only one command starts with "systemc")

# 3. Type: ls /etc/sys[Tab][Tab]
# Shows all files/dirs in /etc/ starting with "sys":
# sysconfig/  sysctl.conf  sysctl.d/  systemd/

# 4. Type: cat /etc/host[Tab]
# If only one match: completes to "cat /etc/hostname"
# If multiple matches: beeps, press Tab again to see options

# 5. Type: cat /etc/hos[Tab][Tab]
# Shows:
# host.conf  hostname  hosts  hosts.allow  hosts.deny
# (All files in /etc/ starting with "hos")
```

**Key Learning:** Tab completion prevents typos, saves time, and helps you explore the filesystem. Use it CONSTANTLY.

</details>

---

## LAB 5: Quoting & Special Characters (Moderate)

> **RHCSA Objective:** Issue commands with correct syntax (essential for scripting)

### Problem 5.1: Predict the Output

**Task:** WITHOUT running the commands, predict what each will output. Then run them to verify.

```bash
a) echo Hello World
b) echo "Hello World"
c) echo 'Hello World'
d) echo "My home is $HOME"
e) echo 'My home is $HOME'
f) echo "Today is $(date)"
g) echo 'Today is $(date)'
h) echo "Price: $5"
i) echo "Price: \$5"
j) echo "She said \"hello\""
k) NAME=Linux ; echo "I love $NAME"
l) NAME=Linux ; echo 'I love $NAME'
```

<details>
<summary><strong>Solution 5.1</strong></summary>

```bash
a) echo Hello World
# Output: Hello World
# (Works fine — shell treats Hello and World as two arguments to echo)

b) echo "Hello World"
# Output: Hello World
# (Double quotes preserve the space as ONE argument)

c) echo 'Hello World'
# Output: Hello World
# (Single quotes also preserve the space — same visible result here)

d) echo "My home is $HOME"
# Output: My home is /home/student
# (Double quotes ALLOW variable expansion — $HOME becomes its value)

e) echo 'My home is $HOME'
# Output: My home is $HOME
# (Single quotes PREVENT expansion — $HOME is literal text)

f) echo "Today is $(date)"
# Output: Today is Wed Aug 12 00:30:00 IST 2026
# (Double quotes ALLOW command substitution — $(date) executes)

g) echo 'Today is $(date)'
# Output: Today is $(date)
# (Single quotes PREVENT command substitution — literal text)

h) echo "Price: $5"
# Output: Price:
# (The shell tries to expand $5 as a variable — it's empty/undefined)
# (So you get "Price: " followed by nothing)

i) echo "Price: \$5"
# Output: Price: $5
# (The backslash escapes the $ — treated as literal)

j) echo "She said \"hello\""
# Output: She said "hello"
# (Backslash escapes the inner double quotes)

k) NAME=Linux ; echo "I love $NAME"
# Output: I love Linux
# (Variable set, then expanded in double quotes)

l) NAME=Linux ; echo 'I love $NAME'
# Output: I love $NAME
# (Single quotes prevent expansion)
```

**Rule to Remember:**
- Double quotes `" "`: Variables and commands ARE expanded
- Single quotes `' '`: NOTHING is expanded — everything is literal
- Backslash `\`: Escapes the next single character

</details>

---

### Problem 5.2: Working with Filenames Containing Spaces

**Task:**
1. Create a file named `my report.txt` (with a space in the name)
2. Create a directory named `project files` (with a space)
3. List the contents of the `project files` directory
4. Copy `my report.txt` into `project files`
5. Remove both the file and directory

<details>
<summary><strong>Solution 5.2</strong></summary>

```bash
# First, let's work in /tmp to keep things clean:
cd /tmp

# 1. Create file with space in name:
touch "my report.txt"
# OR:
touch my\ report.txt

# 2. Create directory with space:
mkdir "project files"
# OR:
mkdir project\ files

# 3. List the directory:
ls "project files"
# OR:
ls project\ files

# Verify both exist:
ls -la
# You should see: my report.txt  and  project files/

# 4. Copy file into directory:
cp "my report.txt" "project files/"
# OR:
cp my\ report.txt project\ files/

# Verify:
ls "project files/"
# Output: my report.txt

# 5. Remove both:
rm "my report.txt"
rm -r "project files"

# Verify cleanup:
ls my*
# Should show: No such file or directory
```

**Key Learning:** ALWAYS quote filenames with spaces. Without quotes, the shell splits them into separate arguments. This is a common source of errors.

</details>

---

## LAB 6: man Pages & Documentation (Moderate)

> **RHCSA Objective:** Locate, read, and use system documentation including man, info, and files in /usr/share/doc

### Problem 6.1: man Page Navigation Challenge

**Task:** Use man pages to answer these questions. Time yourself — try to find each answer in under 60 seconds.

1. Open `man ls`. Find the option that sorts files by modification time (newest first).
2. Open `man cp`. Find the option that preserves file permissions, ownership, and timestamps during copy.
3. Open `man grep`. Find what the `-c` option does.
4. Open `man tar`. Find the option for extracting an archive to a specific directory.
5. Open `man chmod`. Find what "sticky bit" means.

<details>
<summary><strong>Solution 6.1</strong></summary>

```bash
# 1. man ls → sort by modification time
man ls
# Inside, type: /-t
# Press Enter, then n to find the right match
# ANSWER: -t (sort by modification time, newest first)
# Press q to quit

# 2. man cp → preserve permissions/ownership/timestamps
man cp
# Inside, type: /preserve
# ANSWER: -p (same as --preserve=mode,ownership,timestamps)
# OR: -a (archive mode — preserves everything, same as -dR --preserve=all)
# Press q to quit

# 3. man grep → what does -c do
man grep
# Inside, type: /^\s*-c
# ANSWER: -c, --count — Suppress normal output; instead print a count of matching lines
# Press q to quit

# 4. man tar → extract to specific directory
man tar
# Inside, type: /directory
# OR type: /-C
# ANSWER: -C, --directory=DIR — change to directory DIR before performing operations
# Usage: tar -xvf archive.tar -C /target/directory/
# Press q to quit

# 5. man chmod → sticky bit
man chmod
# Inside, type: /sticky
# ANSWER: The restricted deletion flag (sticky bit) — when set on a directory,
# files in that directory can only be deleted by the file's owner, directory's owner, or root.
# Commonly set on /tmp (chmod 1777 or chmod +t)
# Press q to quit
```

**Exam Tip:** The fastest way to find information in man pages is to use `/search_term` and press `n` to cycle through matches. Never scroll through the entire page.

</details>

---

### Problem 6.2: man Page Sections

**Task:**
1. Find out which sections the word "passwd" exists in
2. Read the man page for the `passwd` **command** (section 1)
3. Read the man page for the `passwd` **file format** (section 5)
4. What is the difference between the two?
5. Find the man page section for `fstab` — what section is it in?
6. Find the man page section for `systemctl` — what section is it in?

<details>
<summary><strong>Solution 6.2</strong></summary>

```bash
# 1. Find all sections for "passwd":
man -k passwd
# OR:
whatis passwd
# Output:
# passwd (1)       - update user's authentication tokens
# passwd (5)       - password file
# (Shows it exists in sections 1 AND 5)

# 2. Read passwd command (section 1):
man 1 passwd
# OR just:
man passwd
# (Section 1 is the default)
# This explains HOW TO USE the passwd COMMAND to change passwords.

# 3. Read passwd file format (section 5):
man 5 passwd
# This explains the STRUCTURE of the /etc/passwd FILE.
# Format: username:password:UID:GID:comment:home:shell

# 4. Difference:
# man 1 passwd = the COMMAND (how to change a password)
# man 5 passwd = the FILE (how /etc/passwd is structured)
# Same name, completely different content!

# 5. Find fstab section:
man -k fstab
# OR:
whatis fstab
# Output: fstab (5) - static information about the filesystems
man 5 fstab
# It's in section 5 (file formats) — because fstab IS a file, not a command

# 6. Find systemctl section:
whatis systemctl
# Output: systemctl (1) - Control the systemd system and service manager
# It's in section 1 (user commands)
man 1 systemctl
```

**Key Learning for RHCSA:**
- Section 1: Commands you run (ls, cp, passwd, systemctl)
- Section 5: Config files you edit (fstab, passwd, chrony.conf)
- Section 8: Admin commands (fdisk, mount, firewall-cmd)

</details>

---

### Problem 6.3: Finding Commands with apropos

**Task:** You don't know the command name. Use `apropos` to find it.

1. You want to find a command that "changes directory" — what command is it?
2. You want to find commands related to "partition" — list them
3. You want to find commands related to "password" — list them
4. You want to find commands related to "firewall" — list them
5. You want to find a command to "display calendar" — what is it?

<details>
<summary><strong>Solution 6.3</strong></summary>

```bash
# 1. Change directory:
apropos "change directory"
# Might not find anything specific (apropos is literal)
# Try:
apropos "change.*directory"
# OR:
apropos chdir
# ANSWER: The command is 'cd' (but it's a built-in, so it might not show in apropos)
# You'd find it with: help cd

# 2. Partition commands:
apropos partition
# Output includes:
# fdisk (8)       - manipulate disk partition table
# gdisk (8)       - Interactive GUID partition table manipulator
# parted (8)      - a partition manipulation program
# partprobe (8)   - inform the OS of partition table changes
# sfdisk (8)      - display or manipulate a disk partition table

# 3. Password commands:
apropos password
# Output includes:
# chage (1)       - change user password expiry information
# passwd (1)      - update user's authentication tokens
# chpasswd (8)    - update passwords in batch mode
# grub2-setpassword (8) - set the GRUB bootloader password

# 4. Firewall commands:
apropos firewall
# Output includes:
# firewall-cmd (1) - firewalld command line client
# firewalld (1)    - Dynamic Firewall Manager
# firewall-offline-cmd (1) - firewalld offline command line client

# 5. Display calendar:
apropos calendar
# Output: cal (1) - display a calendar
# ANSWER: cal
cal
# Shows current month's calendar
```

**Note:** If `apropos` returns "nothing appropriate", run `sudo mandb` to rebuild the database.

</details>

---

### Problem 6.4: Using /usr/share/doc

**Task:**
1. List all package documentation directories available on your system
2. Find the documentation for the `bash` package
3. Read the README file for bash
4. Find the documentation for `chrony` (NTP client)
5. Check if there are any example configuration files in chrony's documentation

<details>
<summary><strong>Solution 6.4</strong></summary>

```bash
# 1. List all documentation:
ls /usr/share/doc/ | head -30
# Shows a long list of directories (one per package)

# Count how many:
ls /usr/share/doc/ | wc -l
# Could be 100+ directories

# 2. Find bash documentation:
ls /usr/share/doc/bash/
# Output: CHANGES  COMPAT  FAQ  INTRO  POSIX  RBASH  README

# 3. Read bash README:
less /usr/share/doc/bash/README
# (Use space to scroll, q to quit)
# This explains what bash is, its features, and build information

# 4. Find chrony documentation:
ls /usr/share/doc/chrony/
# Output might include: FAQ  NEWS  README

# If chrony is not installed:
sudo dnf install chrony
ls /usr/share/doc/chrony/

# 5. Check for example config files:
ls /usr/share/doc/chrony/
# Look for files like: chrony.conf.example or examples/
# Also check:
find /usr/share/doc/chrony/ -name "*.example" -o -name "*.conf" -o -name "*.sample"

# The actual config file (not in /usr/share/doc but useful):
cat /etc/chrony.conf
# This IS the working config with comments that serve as documentation
```

</details>

---

## LAB 7: Shell Configuration Practice (Moderate)

> **RHCSA Objective:** Understanding shell startup files is critical for persistent configurations

### Problem 7.1: Trace Which Files Load

**Task:**
1. Add a line `echo "PROFILE LOADED"` at the end of `~/.bash_profile`
2. Add a line `echo "BASHRC LOADED"` at the end of `~/.bashrc`
3. Open a new terminal emulator window — which messages appear?
4. Log in via a new virtual console (Ctrl+Alt+F3) — which messages appear?
5. Run `su - $(whoami)` — which messages appear?
6. Run `bash` — which messages appear?
7. **IMPORTANT:** Remove the echo lines when done (don't leave test code in config files!)

<details>
<summary><strong>Solution 7.1</strong></summary>

```bash
# 1. Add to ~/.bash_profile:
echo 'echo "PROFILE LOADED"' >> ~/.bash_profile

# 2. Add to ~/.bashrc:
echo 'echo "BASHRC LOADED"' >> ~/.bashrc

# 3. Open new terminal emulator (GNOME Terminal):
# You'll see: BASHRC LOADED
# (Non-login shell — only reads ~/.bashrc)

# 4. Log in via virtual console (Ctrl+Alt+F3):
# You'll see: PROFILE LOADED
#             BASHRC LOADED
# (Login shell — reads ~/.bash_profile, which sources ~/.bashrc)

# 5. Run su - $(whoami):
su - $(whoami)
# You'll see: PROFILE LOADED
#             BASHRC LOADED
# (Login shell — same as console login)
exit

# 6. Run bash:
bash
# You'll see: BASHRC LOADED
# (Non-login shell — only reads ~/.bashrc)
exit

# 7. CLEAN UP (IMPORTANT!):
# Remove the echo lines:
# Edit ~/.bash_profile and remove the echo line:
sed -i '/PROFILE LOADED/d' ~/.bash_profile
# Edit ~/.bashrc and remove the echo line:
sed -i '/BASHRC LOADED/d' ~/.bashrc

# Verify cleanup:
tail -3 ~/.bash_profile
tail -3 ~/.bashrc
```

**Key Learning:**
| Scenario | .bash_profile | .bashrc |
|----------|:---:|:---:|
| New terminal emulator | NO | YES |
| Console login (tty) | YES | YES |
| SSH login | YES | YES |
| `su - user` | YES | YES |
| `su user` (no dash) | NO | YES |
| `bash` (new child shell) | NO | YES |

</details>

---

### Problem 7.2: Create a Custom Alias (Persistent)

**Task:**
1. Create an alias `myip` that shows your IP address(es)
2. Test it works in the current session
3. Make it **persistent** so it survives reboot (put it in the right config file!)
4. Open a new terminal to verify it persists

<details>
<summary><strong>Solution 7.2</strong></summary>

```bash
# 1. Create the alias in current session (temporary):
alias myip='ip -4 addr show | grep inet | grep -v 127.0.0.1'

# 2. Test it:
myip
# Output shows your IP addresses (e.g., 192.168.1.100/24)

# 3. Make it persistent — add to ~/.bashrc:
echo "alias myip='ip -4 addr show | grep inet | grep -v 127.0.0.1'" >> ~/.bashrc

# 4. Open a new terminal or source the file:
source ~/.bashrc
# OR open a new terminal window

# Test again:
myip
# Should still work!

# Bonus: Create more useful aliases:
echo "alias ll='ls -la'" >> ~/.bashrc
echo "alias cls='clear'" >> ~/.bashrc
echo "alias h='history 20'" >> ~/.bashrc

# Apply changes:
source ~/.bashrc
```

**Key Learning:** For RHCSA, when they say "make a setting persistent," always put it in `~/.bashrc` (for one user) or `/etc/bashrc` (for all users). This ensures it works in both login and non-login shells.

</details>

---

## LAB 8: Shell Scripting Basics (Moderate)

> **RHCSA Objective:** Create simple shell scripts

### Problem 8.1: System Info Script

**Task:** Create a shell script called `sysinfo.sh` that displays:
- Current date and time
- Hostname
- Currently logged-in user
- Current working directory
- Default shell
- System uptime
- IP address(es)

Requirements:
- Must have proper shebang line
- Must be executable
- Must have at least 2 comments explaining what it does

<details>
<summary><strong>Solution 8.1</strong></summary>

```bash
# Create the script:
cat > ~/sysinfo.sh << 'EOF'
#!/bin/bash
# Script: sysinfo.sh
# Purpose: Display basic system information for quick reference

echo "========== SYSTEM INFORMATION =========="
echo "Date & Time : $(date)"
echo "Hostname    : $(hostname)"
echo "User        : $(whoami)"
echo "Working Dir : $(pwd)"
echo "Shell       : $SHELL"
echo "Uptime      : $(uptime -p)"
echo "IP Address  : $(hostname -I)"
echo "Kernel      : $(uname -r)"
echo "========================================="
EOF

# Make it executable:
chmod +x ~/sysinfo.sh

# Run it:
~/sysinfo.sh
```

**Expected output:**
```
========== SYSTEM INFORMATION ==========
Date & Time : Wed Aug 12 00:45:00 IST 2026
Hostname    : server
User        : student
Working Dir : /home/student
Shell       : /bin/bash
Uptime      : up 6 hours, 15 minutes
IP Address  : 192.168.1.100
Kernel      : 5.14.0-362.el9.x86_64
=========================================
```

</details>

---

### Problem 8.2: Greeting Script with Arguments

**Task:** Create a script called `greet.sh` that:
- Takes a name as the first argument ($1)
- Takes a time of day as the second argument ($2) — "morning", "afternoon", or "evening"
- Prints a greeting message like: "Good morning, Shrishgo! Welcome to server."
- If no arguments are given, print a usage message

<details>
<summary><strong>Solution 8.2</strong></summary>

```bash
cat > ~/greet.sh << 'EOF'
#!/bin/bash
# Script: greet.sh
# Usage: ./greet.sh <name> <morning|afternoon|evening>

if [ $# -lt 2 ]; then
    echo "Usage: $0 <name> <time_of_day>"
    echo "Example: $0 Shrishgo morning"
    exit 1
fi

NAME=$1
TIME=$2

echo "Good $TIME, $NAME! Welcome to $(hostname)."
echo "Today is $(date '+%A, %B %d, %Y')."
echo "You are logged in as $(whoami)."
EOF

chmod +x ~/greet.sh

# Test with arguments:
~/greet.sh Shrishgo morning
# Output: Good morning, Shrishgo! Welcome to server.
#         Today is Wednesday, August 12, 2026.
#         You are logged in as student.

# Test without arguments:
~/greet.sh
# Output: Usage: /home/student/greet.sh <name> <time_of_day>
#         Example: /home/student/greet.sh Shrishgo morning
```

**Key concepts demonstrated:**
- `$1`, `$2` — positional parameters
- `$#` — number of arguments
- `$0` — script name
- `[ $# -lt 2 ]` — test condition (less than 2 arguments)
- `exit 1` — exit with error status
- `$(command)` — command substitution

</details>

---

### Problem 8.3: Script Execution Methods

**Task:**
1. Create a simple script called `test_exec.sh` that prints "Script executed successfully"
2. Try running it WITHOUT making it executable — what happens?
3. Run it using `bash test_exec.sh` (without chmod +x) — does it work?
4. Now make it executable with `chmod +x` and run with `./test_exec.sh`
5. Try running it without `./` — just type `test_exec.sh` — what happens and why?
6. Copy the script to `/usr/local/bin/` and try running it by just typing `test_exec.sh` — what happens now?

<details>
<summary><strong>Solution 8.3</strong></summary>

```bash
# 1. Create the script:
echo '#!/bin/bash' > ~/test_exec.sh
echo 'echo "Script executed successfully"' >> ~/test_exec.sh

# 2. Try running without execute permission:
./test_exec.sh
# ERROR: Permission denied
# (The file exists but doesn't have execute (x) permission)

# Check permissions:
ls -l test_exec.sh
# -rw-r--r-- 1 student student ... test_exec.sh
# (No 'x' in permissions)

# 3. Run with bash explicitly:
bash test_exec.sh
# Output: Script executed successfully
# WORKS! Because you're telling bash to read the file — bash has execute permission.
# The file itself doesn't need to be executable when you specify the interpreter.

# 4. Make executable and run with ./:
chmod +x test_exec.sh
ls -l test_exec.sh
# -rwxr-xr-x 1 student student ... test_exec.sh
# (Now has 'x' permission)

./test_exec.sh
# Output: Script executed successfully

# 5. Run without ./ :
test_exec.sh
# ERROR: command not found
# WHY? The shell only searches directories in $PATH.
# Current directory (.) is NOT in PATH for security reasons.
# You must specify ./ to say "look in the current directory"

# 6. Copy to a PATH directory:
sudo cp ~/test_exec.sh /usr/local/bin/
test_exec.sh
# Output: Script executed successfully
# WORKS! Because /usr/local/bin IS in PATH.

# Clean up:
sudo rm /usr/local/bin/test_exec.sh
```

**Key Learning:**
- Without `chmod +x`: use `bash script.sh`
- With `chmod +x`: use `./script.sh`
- Without `./`: shell searches PATH only — won't find scripts in current directory
- To run scripts by name alone: put them in a PATH directory (e.g., `/usr/local/bin/`)

</details>

---

## LAB 9: RHCSA Exam-Style Practice Tasks (Moderate)

> These simulate the kind of tasks you'll face on the actual exam. Time yourself — aim for 5 minutes per task.

### Problem 9.1: Documentation Task

**Scenario:** You are a system administrator. You need to find specific information using ONLY the system documentation (no internet).

**Tasks:**
1. Using the man page, find the `tar` option that lets you exclude files matching a pattern
2. Using the man page, find how to list only directories with the `ls` command
3. Using `apropos`, find the command used to display the routing table
4. Find documentation for the `sshd` (SSH daemon) — which man page section is it in?
5. Using the man page for `useradd`, find the default location where home directories are created

**Time limit: 5 minutes for all 5**

<details>
<summary><strong>Solution 9.1</strong></summary>

```bash
# 1. tar exclude option:
man tar
# Search: /exclude
# ANSWER: --exclude=PATTERN
# Example: tar -czvf backup.tar.gz /etc --exclude="*.tmp"

# 2. ls — list only directories:
man ls
# Search: /directory
# ANSWER: -d (list directories themselves, not contents)
# Usage: ls -ld */  (shows only directories in current location)

# 3. Find routing table command:
apropos "routing table"
# OR:
apropos route
# ANSWER: route (8) or ip-route (8)
# Modern command: ip route show

# 4. sshd man page section:
whatis sshd
# sshd (8)     - OpenSSH SSH daemon
# ANSWER: Section 8 (system administration commands)
man 8 sshd

# 5. useradd home directory location:
man useradd
# Search: /HOME
# OR search: /home
# ANSWER: -d, --home-dir HOME_DIR
# Default base directory: /home (defined in /etc/default/useradd)
# Check: grep HOME /etc/default/useradd
# Output: HOME=/home
```

</details>

---

### Problem 9.2: Shell Environment Task

**Scenario:** Configure the shell environment for user `student` with these requirements:

**Tasks:**
1. Set an environment variable `EDITOR=vim` that persists for user `student` across all sessions
2. Create an alias `lh` that runs `ls -lh` — make it persistent
3. Set the command history size to 5000 commands — make it persistent
4. Set the prompt (PS1) to show the full path instead of just the directory name — make it persistent
5. Verify all changes persist by opening a new terminal

**Time limit: 5 minutes**

<details>
<summary><strong>Solution 9.2</strong></summary>

```bash
# All persistent settings go in ~/.bashrc (read by both login and non-login shells)

# 1. Set EDITOR variable:
echo 'export EDITOR=vim' >> ~/.bashrc

# 2. Create persistent alias:
echo "alias lh='ls -lh'" >> ~/.bashrc

# 3. Set history size to 5000:
echo 'export HISTSIZE=5000' >> ~/.bashrc
echo 'export HISTFILESIZE=5000' >> ~/.bashrc

# 4. Set prompt to show full path:
# Default PS1 uses \W (basename only). Change to \w (full path):
echo "export PS1='[\u@\h \w]\$ '" >> ~/.bashrc

# 5. Apply and verify:
source ~/.bashrc

# Test each:
echo $EDITOR
# Output: vim

lh /tmp
# Output: (detailed listing with human-readable sizes)

echo $HISTSIZE
# Output: 5000

echo $PS1
# Output: [\u@\h \w]\$

# Open a NEW terminal window to fully verify persistence.
# If all values are correct in the new terminal, you've done it right.
```

**Exam Note:** On the RHCSA, "persistent" means it must survive a reboot. `~/.bashrc` is loaded on every interactive shell start, so these settings WILL persist.

</details>

---

### Problem 9.3: Quick Fire — Command Type Challenge

**Task:** As fast as you can, determine the type and location of each command. Write your answers before checking.

| Command | Built-in or External? | Location (if external) |
|---------|----------------------|----------------------|
| `cd` | ? | ? |
| `ls` | ? | ? |
| `echo` | ? | ? |
| `cat` | ? | ? |
| `export` | ? | ? |
| `grep` | ? | ? |
| `alias` | ? | ? |
| `systemctl` | ? | ? |
| `source` | ? | ? |
| `find` | ? | ? |

<details>
<summary><strong>Solution 9.3</strong></summary>

```bash
type cd        # shell builtin
type ls        # aliased to 'ls --color=auto' (external: /usr/bin/ls)
type echo      # shell builtin (also exists as /usr/bin/echo)
type cat       # external: /usr/bin/cat
type export    # shell builtin
type grep      # external: /usr/bin/grep
type alias     # shell builtin
type systemctl # external: /usr/bin/systemctl
type source    # shell builtin
type find      # external: /usr/bin/find
```

| Command | Type | Location |
|---------|------|----------|
| `cd` | Built-in | (part of bash) |
| `ls` | External (aliased) | /usr/bin/ls |
| `echo` | Built-in | (part of bash, also /usr/bin/echo) |
| `cat` | External | /usr/bin/cat |
| `export` | Built-in | (part of bash) |
| `grep` | External | /usr/bin/grep |
| `alias` | Built-in | (part of bash) |
| `systemctl` | External | /usr/bin/systemctl |
| `source` | Built-in | (part of bash) |
| `find` | External | /usr/bin/find |

</details>

---

## LAB 10: Comprehensive Review Challenge (Moderate-Hard)

> **This simulates an exam scenario. Do this WITHOUT looking at any notes.**

### Problem 10.1: The 10-Minute Challenge

**Setup:** Set a timer for 10 minutes. Complete as many tasks as you can.

**Tasks:**
1. Find what shell you're using and verify it's bash
2. Check if your current session is a login or non-login shell
3. List all available shells on the system
4. Create a directory `/tmp/exam_practice`
5. Inside it, create files: `file1.txt`, `file 2.txt` (with space), `report.log`
6. Create a script `/tmp/exam_practice/info.sh` that:
   - Has a proper shebang
   - Displays the current user, date, and hostname
   - Takes one argument and greets that argument by name
7. Make the script executable and run it with your name as argument
8. Use `man` to find what the `-i` option does in the `rm` command
9. Create an alias `cleanup` that removes all `.log` files in the current directory
10. Use `history` to find and re-run a previous command

<details>
<summary><strong>Solution 10.1</strong></summary>

```bash
# 1. Check shell:
echo $SHELL         # /bin/bash
echo $0             # bash or -bash

# 2. Login or non-login:
echo $0
# -bash = login shell
# bash = non-login shell

# 3. Available shells:
cat /etc/shells

# 4. Create directory:
mkdir /tmp/exam_practice

# 5. Create files:
cd /tmp/exam_practice
touch file1.txt "file 2.txt" report.log
ls -la
# Verify all three exist (note "file 2.txt" with space)

# 6. Create the script:
cat > /tmp/exam_practice/info.sh << 'EOF'
#!/bin/bash
# Displays system info and greets the user provided as argument

echo "Date: $(date)"
echo "User: $(whoami)"
echo "Host: $(hostname)"

if [ -n "$1" ]; then
    echo "Hello, $1! Welcome to the system."
else
    echo "Usage: $0 <your_name>"
fi
EOF

# 7. Make executable and run:
chmod +x /tmp/exam_practice/info.sh
/tmp/exam_practice/info.sh Shrishgo
# Output:
# Date: Wed Aug 12 01:00:00 IST 2026
# User: student
# Host: server
# Hello, Shrishgo! Welcome to the system.

# 8. Find -i option in rm:
man rm
# Type: /-i
# ANSWER: -i = prompt before every removal (interactive)
# Press q to quit

# 9. Create cleanup alias:
alias cleanup='rm -f *.log'
# Test it:
ls *.log            # report.log exists
cleanup
ls *.log            # No .log files remain

# 10. History re-run:
history 10          # Find a command number
!<number>           # Re-run it (e.g., !45)
# OR use Ctrl+R and search for a keyword
```

</details>

---

## REVISION: Quick-Fire Q&A (Theory + Practical)

> Read each question, answer it mentally (or on paper), then check the answer.
> These cover everything from this lesson.

### Set 1: Terminology (Theory)

**Q1.** A user says "open the terminal." What exactly are they doing?  
**A1.** They're opening a **terminal emulator** (like GNOME Terminal) — a software window that provides a text interface. Inside it, a **shell** (bash) starts automatically and shows a **command prompt** waiting for input.

**Q2.** What's the difference between "the shell crashed" and "the terminal crashed"?  
**A2.** If the **shell crashed**, the terminal window might still be open but the prompt is gone (no program is running inside). If the **terminal crashed**, the window itself closed — and the shell inside it was killed along with it.

**Q3.** Why is the default shell in RHEL called "Bourne Again Shell"?  
**A3.** It's a pun. The original shell was the "Bourne Shell" (created by Stephen Bourne). Bash is the GNU project's free, improved replacement — "born again" as "Bourne Again." It was created in 1989 by Brian Fox.

**Q4.** You type `su student` vs `su - student`. What happens differently?  
**A4.** `su student` gives you a **non-login** shell — you become student but keep some of your original environment. `su - student` gives you a **login** shell — fully switches to student's environment as if they freshly logged in (reads all profile files).

**Q5.** Where should you put a setting that must work for ALL users on the system?  
**A5.** In `/etc/bashrc` (for all interactive shells) or `/etc/profile.d/custom.sh` (for login shells). Never edit `/etc/profile` directly — use the drop-in directory `/etc/profile.d/`.

---

### Set 2: Commands & Syntax (Practical)

**Q6.** What does this command do: `ls -lahS /var/log`?  
**A6.** Lists all files (`-a`) in /var/log, in long format (`-l`), with human-readable sizes (`-h`), sorted by size largest first (`-S`).

**Q7.** What's the difference between `cat file1 file2` and `cat file1 ; cat file2`?  
**A7.** Functionally similar output, but `cat file1 file2` is ONE command with two arguments (cat reads both files sequentially). `cat file1 ; cat file2` is TWO separate commands. If file1 doesn't exist, the first version still tries file2; the second version also tries both (`;` always runs the next command).

**Q8.** You type `echo $HOME` and get `/root`. Then you type `echo '$HOME'` and get `$HOME`. Why?  
**A8.** Double quotes allow variable expansion — `$HOME` is replaced with its value. Single quotes prevent ALL expansion — `$HOME` is treated as literal text.

**Q9.** You type `rm important_file` and realize you made a mistake. What keyboard shortcut could have saved you?  
**A9.** You should have used `rm -i important_file` (prompts before deletion). But at the command line, **Ctrl+C** cancels the current command before it runs (if you haven't pressed Enter yet). After pressing Enter, it's too late for the shortcut.

**Q10.** What's the output of: `echo "Files: $(ls /etc/host* | wc -l)"`?  
**A10.** Something like: `Files: 4` — it counts the number of files in /etc/ starting with "host" (hostname, hosts, hosts.allow, hosts.deny, host.conf).

---

### Set 3: Documentation (RHCSA Critical)

**Q11.** On the RHCSA exam, you forget the exact syntax for creating a partition with `fdisk`. How do you find it?  
**A11.** Run `man fdisk` — search for the section about creating partitions with `/create` or `/new`. You can also run `fdisk --help` for a quick overview, or start `fdisk /dev/sdb` and type `m` for an interactive help menu inside fdisk.

**Q12.** You need to know the format of `/etc/fstab` for the exam. Which man command gives you this?  
**A12.** `man 5 fstab` — section 5 is for file formats. This shows you exactly what each column means.

**Q13.** You know you need a command related to "SELinux boolean" but can't remember the exact name.  
**A13.** Use `apropos boolean` or `man -k selinux` to search. This reveals commands like `getsebool`, `setsebool`, `semanage-boolean`.

**Q14.** What's the fastest way to find the `-Z` option in `man ls`?  
**A14.** Open `man ls`, then type `/-Z` and press Enter. Press `n` to jump between matches until you find the right one.

**Q15.** A man page shows: `cp [OPTION]... [-T] SOURCE DEST`. What do the `...` and `[]` mean?  
**A15.** `[OPTION]` — options are optional (square brackets = optional). `...` — can be repeated (multiple options allowed). `[-T]` — the -T flag is optional. `SOURCE` — required (no brackets). `DEST` — required.

---

### Set 4: Scripting Basics (Practical)

**Q16.** What's wrong with this script?

```bash
# My script
echo "Hello"
date
```

**A16.** Missing the **shebang** (`#!/bin/bash`) on line 1. Without it, the system doesn't know which interpreter to use. The `#` comment on line 1 is NOT a shebang because it doesn't have `!` after `#`.

**Q17.** You created `myscript.sh` and try `./myscript.sh` but get "Permission denied." What do you do?  
**A17.** The file doesn't have execute permission. Fix with: `chmod +x myscript.sh`. Then `./myscript.sh` will work.

**Q18.** What does `$0` contain inside a script?  
**A18.** The **name of the script** itself (or the path used to call it). Example: if you ran `./myscript.sh`, then `$0` is `./myscript.sh`. If you ran `/home/student/myscript.sh`, then `$0` is `/home/student/myscript.sh`.

**Q19.** What's the difference between `exit 0` and `exit 1` in a script?  
**A19.** `exit 0` means **success** (the script completed without errors). `exit 1` (or any non-zero number) means **failure** (something went wrong). This is important because `&&` and `||` check exit codes.

**Q20.** How do you run a script without making it executable?  
**A20.** Specify the interpreter explicitly: `bash myscript.sh`. This tells bash to read and execute the file, regardless of its execute permission.

---

## Bonus: Daily Practice Routine (5-10 minutes)

Do this every day to build muscle memory:

```
DAILY SHELL DRILL (5 min):

1. Open terminal → verify shell type (echo $0)
2. Navigate to /tmp → create a practice directory with today's date
3. Create 3 files (at least one with spaces in the name)
4. Use tab completion for everything
5. Practice 3 keyboard shortcuts (Ctrl+A, Ctrl+E, Ctrl+R)
6. Look up ONE new command in man pages (pick randomly from: nmcli, journalctl, semanage, chronyc, tuned-adm)
7. Write ONE line of output to a file using echo and redirection
8. Delete your practice directory
9. Check history for today's commands
10. Exit cleanly
```

---

> **Completion Checklist:**
> - [ ] Completed Lab 1-4 (Basic)
> - [ ] Completed Lab 5-7 (Moderate)
> - [ ] Completed Lab 8 (Scripting Basics)
> - [ ] Completed Lab 9 (RHCSA Exam-Style)
> - [ ] Completed Lab 10 (Challenge)
> - [ ] Reviewed all Q&A sets
> - [ ] Can answer all 20 revision questions without notes
> - [ ] Practiced daily drill for at least 3 days

---

> **Next Lesson:** We will cover **I/O Redirection** (stdin, stdout, stderr, pipes) and **File Management Commands** — the hands-on command-line skills you'll use every day on the RHCSA exam.
