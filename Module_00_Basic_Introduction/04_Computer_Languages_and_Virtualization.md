# Computer Languages & Virtualization — Complete Study Notes

> Phase 1 Foundation | Lesson 4  
> Written in simple, detailed language for absolute beginners.  
> Use this file to revise computer languages and virtualization anytime.

---

## Table of Contents

### Part A: Computer Languages
1. [What is a Computer Language?](#1-what-is-a-computer-language)
2. [Why Do We Need Different Languages?](#2-why-do-we-need-different-languages)
3. [How a Computer Understands Your Code](#3-how-a-computer-understands-your-code)
4. [Three Levels of Languages (Low, Middle, High)](#4-three-levels-of-languages-low-middle-high)
5. [Low-Level vs High-Level Comparison](#5-low-level-vs-high-level-comparison)
6. [Compiled vs Interpreted vs Hybrid](#6-compiled-vs-interpreted-vs-hybrid)
7. [Types by Programming Style (Paradigm)](#7-types-by-programming-style-paradigm)
8. [Fourth and Fifth Generation Languages](#8-fourth-and-fifth-generation-languages)
9. [Computer Languages and Linux](#9-computer-languages-and-linux)
10. [Computer Languages — Visual Diagrams](#10-computer-languages--visual-diagrams)
11. [Computer Languages — Exam-Ready Answers](#11-computer-languages--exam-ready-answers)

### Part B: Virtualization & Hypervisor
12. [What is Virtualization?](#12-what-is-virtualization)
13. [What is a Hypervisor?](#13-what-is-a-hypervisor)
14. [Type 1 vs Type 2 Hypervisor](#14-type-1-vs-type-2-hypervisor)
15. [Hardware Virtualization vs Software Virtualization](#15-hardware-virtualization-vs-software-virtualization)
16. [Full vs Para Virtualization (Brief)](#16-full-vs-para-virtualization-brief)
17. [Real Scenarios and How to Achieve Them](#17-real-scenarios-and-how-to-achieve-them)
18. [Virtualization — Visual Diagrams](#18-virtualization--visual-diagrams)
19. [Common Confusions — Clear Answers](#19-common-confusions--clear-answers)
20. [Virtualization — Exam-Ready Answers](#20-virtualization--exam-ready-answers)

### Revision
21. [Quick Memory Sheets](#21-quick-memory-sheets)
22. [Key Takeaways](#22-key-takeaways)
23. [Self-Check Questions](#23-self-check-questions)

---

# PART A: COMPUTER LANGUAGES

---

## 1. What is a Computer Language?

A **computer language** is a **set of rules and symbols** used to give instructions to a computer.

Just like humans use languages (English, Hindi, etc.) to communicate, computers need languages so we can tell them:

- what to calculate
- what to store
- what to display
- when to repeat something
- how to make decisions

### Simple definition

> **Computer language = formal language used to write instructions (programs) that a computer can understand and execute.**

### Analogy

| Real life | Computer world |
|-----------|------------------|
| You speak to a person | You write code for a computer |
| Grammar rules | Syntax rules of programming language |
| Sentence | Program / script |
| Meaning | Output / result |

Without a computer language, you cannot create software like browsers, games, Linux tools, or mobile apps.

---

## 2. Why Do We Need Different Languages?

Computers only understand **binary** (0 and 1) at the hardware level. Humans cannot easily write large programs in only 0s and 1s.

So we created languages at different levels:

```text
Human-friendly  ←────────────────────────────→  Machine-friendly
(high-level)                                      (low-level)

Python, Java, C++                                 Binary (0/1)
     ↑
  easier for humans
     ↓
  harder for humans but faster/closer to hardware
```

Different languages exist because each has a different purpose:

| Need | Example language |
|------|------------------|
| Fast system control (OS/kernel) | C, C++ |
| Easy learning / automation | Python |
| Web pages behavior | JavaScript |
| Database queries | SQL |
| Linux admin automation | Bash (shell scripting) |
| Mobile apps | Java, Kotlin, Swift |

---

## 3. How a Computer Understands Your Code

When you write a program, it goes through steps before running:

```text
YOU WRITE CODE
     ↓
TRANSLATOR (Compiler / Interpreter / Assembler)
     ↓
MACHINE CODE (0s and 1s)
     ↓
CPU EXECUTES INSTRUCTIONS
     ↓
OUTPUT (result on screen, file saved, etc.)
```

### Key terms

| Term | Meaning |
|------|---------|
| **Source code** | Code written by programmer |
| **Object code / machine code** | Binary instructions for CPU |
| **Translator** | Converts source code to executable form |
| **Program** | Set of instructions written in a language |

---

## 4. Three Levels of Languages (Low, Middle, High)

This is the most important classification for exams.

```text
HIGH LEVEL LANGUAGE
(similar to human language)
        ↑
        |  easier for humans
        |
MIDDLE LEVEL LANGUAGE
(assembly language)
        ↑
        |
LOW LEVEL LANGUAGE
(machine language - 0s and 1s)
        ↑
        |  closer to computer hardware
        |
     HARDWARE
```

---

### Level 1: Low-Level Language — Machine Language

**What it is:**  
Instructions written directly in **binary** (0 and 1) that the CPU can execute.

**Example (concept):**

```text
10110000 01100001
10110100 00000001
```

**Characteristics:**
- Fastest for computer
- Hardest for humans
- Different for different processors (not portable)
- No translator needed (CPU runs it directly)

**Analogy:** Raw electrical signals inside CPU.

**Exam answer:**  
> Machine language is the lowest level language written in binary (0s and 1s) and directly understood by the computer processor.

---

### Level 2: Middle-Level Language — Assembly Language

**What it is:**  
A language between machine code and high-level languages. It uses **short symbolic words (mnemonics)** instead of binary.

**Example:**

```text
MOV A, 5
ADD A, 3
HLT
```

Each assembly instruction usually maps to one machine instruction.

**Needs:** **Assembler** to convert assembly → machine language.

**Characteristics:**
- Easier than machine language
- Still very close to hardware
- Faster and more control than high-level languages
- Not portable (depends on CPU architecture)

**Analogy:** Coded shorthand for hardware technicians.

**Exam answer:**  
> Assembly language is a middle level language that uses symbolic instructions (mnemonics) and is converted to machine language by an assembler.

---

### Level 3: High-Level Language — Human-Like Language

**What it is:**  
Languages with syntax closer to English/math, far from hardware details.

**Examples:** Python, Java, C++, JavaScript, C

**Example (Python):**

```python
a = 5
b = 3
print(a + b)
```

You focus on logic, not CPU registers.

**Needs:** **Compiler** or **Interpreter** to convert/run code.

**Characteristics:**
- Easy to read, write, and maintain
- Portable across systems (mostly)
- Slower than low/middle level (generally)
- Best for applications, web, automation

**Analogy:** Normal instructions: "Add these numbers and show result."

**Exam answer:**  
> High level languages are human-friendly programming languages that use English-like syntax and require translators (compiler/interpreter) to run on a computer.

---

### Important Note: C as "Middle Level"

**C** is sometimes also called middle-level because:
- it is high-level in readability,
- but gives low-level memory/hardware control.

For basic exams, stick to:
- **Machine** = low
- **Assembly** = middle
- **Python/Java** = high

---

## 5. Low-Level vs High-Level Comparison

| Feature | Low (Machine) | Middle (Assembly) | High (Python/Java etc.) |
|---------|---------------|-------------------|-------------------------|
| Form | 0s and 1s | Mnemonics (MOV, ADD) | English-like syntax |
| Human friendly | No | Medium | Yes |
| Machine friendly | Yes | Yes | Needs translation |
| Speed | Fastest | Very fast | Usually slower |
| Memory control | Full | High | Limited |
| Portability | No | No | Yes |
| Translator | None | Assembler | Compiler/Interpreter |
| Used for | CPU execution | Drivers, embedded | Apps, web, automation |

---

## 6. Compiled vs Interpreted vs Hybrid

Languages are also classified by **how code runs**.

---

### A) Compiled Languages

**Process:** Source code → compiler → machine code executable → run

**Examples:** C, C++, Go, Rust

**Pros:** Usually faster execution  
**Cons:** Need compilation step; platform-specific binaries sometimes

```text
source.c  --compiler-->  a.out (executable)  --> run
```

---

### B) Interpreted Languages

**Process:** Source code read and executed line-by-line by interpreter

**Examples:** Python, Bash, PHP (commonly interpreted)

**Pros:** Easy to test/run quickly  
**Cons:** Usually slower than compiled

```text
script.py  --interpreter-->  runs directly
```

---

### C) Hybrid (Bytecode Model)

**Process:** Compile to intermediate form, then run on virtual machine

**Examples:** Java, C#

```text
Source.java -> Bytecode (.class) -> JVM executes
```

---

### Comparison Table

| Feature | Compiled | Interpreted | Hybrid |
|---------|----------|-------------|--------|
| Translation | Whole program at once | Line by line | To bytecode, then VM |
| Speed | Fast | Slower | Medium |
| Examples | C, C++, Go | Python, Bash | Java, C# |
| Output | Executable file | No separate exe | Bytecode + VM |

---

## 7. Types by Programming Style (Paradigm)

| Type | Idea | Examples |
|------|------|----------|
| **Procedural** | Step-by-step instructions | C, Bash |
| **Object-Oriented (OOP)** | Data + behavior in objects | Java, C++, Python |
| **Functional** | Functions and immutability | Haskell, parts of Python/JS |
| **Scripting** | Automate tasks quickly | Bash, Python, JavaScript |
| **Markup** *(not programming)* | Structure/format content | HTML, XML, Markdown |
| **Query** | Fetch/update data | SQL |
| **Shell/Command languages** | Control OS via commands | Bash, PowerShell |

### Important clarifications

- **HTML is NOT a programming language.** It is a **markup language** (defines structure of web pages).
- **SQL is NOT a general programming language.** It is a **query language** for databases.

---

## 8. Fourth and Fifth Generation Languages

### Fourth Generation Languages (4GL)

**What it is:** Very high-level languages focused on specific tasks, often closer to human intent.

**Examples:** SQL, MATLAB, report generators

**Example (SQL):**

```sql
SELECT name FROM students WHERE marks > 80;
```

You describe **what** you want, not every low-level step.

**Analogy:** Asking librarian "give me top students" instead of manually searching each book.

---

### Fifth Generation Languages (5GL) *(intro level)*

**What it is:** Languages/systems focused on AI, logic, constraints, expert systems.

**Examples:** Prolog (logic programming), some AI rule engines

**Note:** This category is less strictly defined today; often discussed in academic context.

---

## 9. Computer Languages and Linux

On Linux systems, you will see many language types:

| Language type | Linux example |
|---------------|---------------|
| C | Linux kernel written mostly in C |
| Bash | Admin automation scripts |
| Python | Ansible, many admin tools |
| SQL | Database management |
| Assembly | Low-level boot/performance parts |
| Config languages | YAML (Ansible/Kubernetes), JSON |

When you manage Linux, you are managing software built in many language types.

---

## 10. Computer Languages — Visual Diagrams

### Diagram A: Three Levels (Main Exam Diagram)

```text
┌──────────────────────────────────────────────────────────────┐
│                 LEVELS OF COMPUTER LANGUAGES                  │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│ HIGH LEVEL LANGUAGE                                           │
│ (Similar to human language)                                   │
│ Examples: Python, Java, C++, JavaScript                       │
│ Needs: Compiler / Interpreter                                 │
│ Pros: Easy, portable, fast development                        │
└──────────────────────────────────────────────────────────────┘
                          │
                          │ translated by compiler/interpreter
                          ▼
┌──────────────────────────────────────────────────────────────┐
│ MIDDLE LEVEL LANGUAGE                                         │
│ (Assembly language)                                           │
│ Examples: MOV, ADD, SUB, JMP                                   │
│ Needs: Assembler                                              │
│ Pros: Hardware control, faster than high-level (in many cases)  │
└──────────────────────────────────────────────────────────────┘
                          │
                          │ translated by assembler
                          ▼
┌──────────────────────────────────────────────────────────────┐
│ LOW LEVEL LANGUAGE                                            │
│ (Machine language - Binary 0/1)                               │
│ Example: 10110000 01100001                                     │
│ Needs: No translator (CPU executes directly)                  │
│ Pros: Fastest execution                                       │
└──────────────────────────────────────────────────────────────┘
                          │
                          ▼
                     CPU / HARDWARE
```

---

### Diagram B: From Code to Execution

```text
Programmer
   │
   │ writes
   ▼
Source Code  (Python/Java/C/Bash)
   │
   │ translated by
   ▼
Compiler / Interpreter / Assembler
   │
   │ produces or executes
   ▼
Machine Instructions (Binary)
   │
   │ processed by
   ▼
CPU + Memory + I/O
   │
   ▼
Output (file, screen, network action)
```

---

### Diagram C: Compiled vs Interpreted

```text
COMPILED LANGUAGE                 INTERPRETED LANGUAGE
(C, C++, Go)                      (Python, Bash)

Source Code                       Source Code
    │                                 │
    ▼                                 ▼
 Compiler                         Interpreter
    │                                 │
    ▼                                 ▼
Executable file                   Runs line-by-line
(.exe / binary)                   (no separate exe needed)
    │                                 │
    ▼                                 ▼
Run on OS                           Output
```

---

### Diagram D: Language Classification Overview

```text
                 COMPUTER LANGUAGES
                         │
     ┌───────────────────┼────────────────────┐
     │                   │                    │
By Level             By Execution         By Purpose
     │                   │                    │
Machine/Asm/HL         Compiled/            Web, System,
                       Interpreted/         Database,
                       Hybrid               Scripting,
                                            Markup, Query
```

---

### Diagram E: Mermaid — Computer Languages

```mermaid
flowchart TB
    A[Computer Languages] --> B[By Level]
    A --> C[By Execution]
    A --> D[By Purpose]

    B --> B1[Low: Machine Language]
    B --> B2[Middle: Assembly Language]
    B --> B3[High: Python Java C++]

    C --> C1[Compiled C C++ Go]
    C --> C2[Interpreted Python Bash]
    C --> C3[Hybrid Java C#]

    D --> D1[Procedural]
    D --> D2[Object-Oriented]
    D --> D3[Functional]
    D --> D4[Scripting]
    D --> D5[Markup HTML]
    D --> D6[Query SQL]
```

---

## 11. Computer Languages — Exam-Ready Answers

| Question | Answer |
|----------|--------|
| What is a computer language? | A formal set of rules used to write instructions for a computer to perform tasks. |
| What is low-level language? | Machine language written in binary (0 and 1), directly executed by computer hardware. |
| What is middle-level language? | Assembly language using symbolic instructions, converted to machine code by an assembler. |
| What is high-level language? | Human-friendly language similar to natural language, translated by compiler or interpreter. |
| Difference between compiler and interpreter? | Compiler converts entire program to machine code before execution; interpreter executes program line by line. |
| Is HTML a programming language? | No. HTML is a markup language used to structure web content. |
| Why many languages exist? | Different tasks need different balance of speed, ease, hardware control, and domain specialization. |

---

# PART B: VIRTUALIZATION & HYPERVISOR

---

## 12. What is Virtualization?

### Simple definition

> **Virtualization** is the technology that lets you create **virtual (software-based) computers** inside one physical computer.

### Analogy

Imagine one big apartment building (physical server/laptop):

- **Without virtualization:** one family uses the whole building
- **With virtualization:** building is divided into many flats (VMs), each with its own kitchen, rooms, and keys

Each flat (VM) feels like a separate house, but all flats share the same building structure (CPU, RAM, disk).

### What gets virtualized?

| Physical resource | Virtual version |
|-------------------|-----------------|
| CPU | Virtual CPU (vCPU) |
| RAM | Virtual RAM |
| Disk | Virtual disk file (`.vdi`, `.vmdk`) |
| Network | Virtual NIC |
| GPU (optional) | Virtual/Shared GPU |

### Why virtualization is used

- Run **Linux on Windows** without dual boot
- Run many servers on one physical machine
- Safe testing (break VM, host stays safe)
- Snapshots and easy restore
- Cloud computing (AWS/Azure VMs are virtual machines)

For RHCSA practice: you virtualize CentOS/RHEL on your laptop.

---

## 13. What is a Hypervisor?

### Simple definition

> A **hypervisor** (also called **Virtual Machine Monitor / VMM**) is the software that creates and manages virtual machines.

It sits between:
- physical hardware
- and guest operating systems (Linux VM, Windows VM, etc.)

### What hypervisor does

1. Creates VMs
2. Allocates CPU/RAM/disk/network to each VM
3. Isolates VMs from each other
4. Allows host and guest communication when needed
5. Starts/stops/pauses VMs

### Analogy

Hypervisor = **building manager** who:
- assigns flats to tenants (VMs),
- ensures one tenant cannot enter another flat,
- manages shared electricity/water (hardware resources).

---

## 14. Type 1 vs Type 2 Hypervisor

There are **two main types** of hypervisor.

---

### Type 1 Hypervisor — Bare-Metal Hypervisor

**What it is:** Hypervisor runs **directly on hardware**, without a normal host OS underneath.

```text
[ Guest VM 1 ] [ Guest VM 2 ] [ Guest VM 3 ]
                 Hypervisor (Type 1)
                 Physical Hardware
```

**Characteristics:**
- Runs directly on server hardware
- Very efficient and stable
- Used in data centers/cloud
- Host machine is mainly for virtualization

**Examples:** VMware ESXi, KVM, Xen, Proxmox

**Best for:** Enterprise servers, cloud infrastructure, production virtualization.

---

### Type 2 Hypervisor — Hosted Hypervisor

**What it is:** Hypervisor runs **as an application inside a host OS** (like Windows/macOS).

```text
[ Linux VM ] [ Windows VM ]
      Type 2 Hypervisor (VirtualBox)
           Host OS (Windows)
         Physical Hardware
```

**Characteristics:**
- Easy to install on laptop/desktop
- Good for learning/testing
- Adds one extra layer (host OS), slightly less efficient than Type 1
- Perfect for beginners

**Examples:** **VirtualBox**, VMware Workstation, Parallels Desktop

**Best for:** Learning Linux, lab practice, personal testing, RHCSA home lab.

---

### Type 1 vs Type 2 — Comparison Table

| Point | Type 1 (Bare-metal) | Type 2 (Hosted) |
|------|----------------------|-----------------|
| Runs on | Hardware directly | Inside host OS |
| Performance | Higher | Good, but extra layer |
| Use case | Data center/production | Desktop learning/testing |
| Example | ESXi, KVM | VirtualBox, VMware Workstation |
| Your RHCSA lab | Possible (KVM on Linux host) | **VirtualBox on Windows (recommended start)** |

---

## 15. Hardware Virtualization vs Software Virtualization

These terms describe **how CPU virtualization is implemented**, not Type 1 vs Type 2.

---

### A) Hardware Virtualization (Hardware-Assisted Virtualization)

**What it is:** CPU provides special features to help hypervisor virtualize efficiently.

- Intel: **VT-x**
- AMD: **AMD-V**

With this, guest OS runs almost natively on CPU with hypervisor control.

**Simple definition:**  
> **Hardware virtualization** uses CPU support to run VMs faster and more reliably.

**How it works:**

```text
Guest OS instructions
        ↓
CPU virtualization extensions (VT-x/AMD-V)
        ↓
Hypervisor manages safely
        ↓
Hardware executes efficiently
```

**Pros:** Much faster, better stability, industry standard today  
**Cons:** Must be enabled in BIOS/UEFI

---

### B) Software Virtualization (Software-Based / Binary Translation)

**What it is:** When CPU hardware assist is unavailable, hypervisor uses **software techniques** (binary translation/emulation) to run guest instructions.

**Simple definition:**  
> **Software virtualization** emulates/virtualizes CPU behavior in software when hardware assistance is not used.

**How it works:**

```text
Guest instruction
      ↓
Hypervisor intercepts and translates in software
      ↓
Host CPU executes translated code
```

**Pros:** Can work on older systems without VT-x  
**Cons:** Much slower, higher CPU overhead, not ideal for modern 64-bit production VMs

**Note:** Modern practice — almost always enable hardware virtualization.

---

### Hardware vs Software Virtualization — Comparison

| Feature | Hardware Virtualization | Software Virtualization |
|--------|--------------------------|--------------------------|
| Depends on | CPU features (VT-x/AMD-V) | Hypervisor software translation |
| Speed | Fast | Slow |
| CPU usage | Lower overhead | High overhead |
| Modern usage | Standard/default | Legacy/rare |
| Enable method | BIOS setting + hypervisor setting | Fallback mode |
| Best for | Real labs, servers, RHCSA VMs | Old hardware only |

### Important clarification

| Term | What it means |
|------|---------------|
| Type 1 / Type 2 | **Where** hypervisor runs (hardware vs host OS) |
| Hardware / Software virtualization | **How** CPU instructions are virtualized |

These are **different classifications**. Do not mix them up.

---

## 16. Full vs Para Virtualization (Brief)

### Full Virtualization
Guest OS runs unmodified; hypervisor simulates full hardware.  
Example: typical VirtualBox/VMware VM.

### Para-Virtualization
Guest OS is modified to talk efficiently with hypervisor.  
Mostly older/enterprise niche now.

For your level: focus on **Type 1/2** and **hardware-assisted virtualization**.

---

## 17. Real Scenarios and How to Achieve Them

---

### Scenario 1: Learn Linux on Windows Laptop (Your RHCSA Lab)

**Goal:** Run CentOS/RHEL VM on Windows using VirtualBox.

**Architecture:**

```text
CentOS VM  (Guest OS)
VirtualBox (Type 2 Hypervisor)
Windows    (Host OS)
Laptop HW
```

**Virtualization type used:**
- Hypervisor type: **Type 2 (hosted)**
- CPU mode: **Hardware virtualization (VT-x/AMD-V)**

**How to achieve:**

1. Install VirtualBox
2. Download CentOS Stream/RHEL ISO
3. Create VM (2 GB RAM, 20 GB disk minimum)
4. Enable in BIOS:
   - Intel: **Intel VT-x**
   - AMD: **SVM Mode / AMD-V**
5. In VirtualBox VM settings → System → Acceleration:
   - Enable VT-x/AMD-V
   - Enable Nested Paging
6. Install guest OS from ISO
7. Take snapshot after install

**Why this is best for you:** Easy, safe, reversible, perfect for RHCSA practice.

---

### Scenario 2: Production Server Virtualization (Data Center)

**Goal:** Run many server VMs on one physical server.

**Architecture:**

```text
VM1 VM2 VM3 ... VMN
ESXi / KVM (Type 1 Hypervisor)
Physical Server Hardware
```

**Virtualization type used:**
- Hypervisor: **Type 1 bare-metal**
- CPU mode: **Hardware-assisted virtualization**

**How to achieve:**

1. Install ESXi or Linux + KVM on bare metal
2. Configure virtual switches/storage
3. Create VMs from templates
4. Manage with vCenter/Proxmox/virsh
5. Monitor CPU/RAM usage

**Use case:** Company runs 50 VMs on 5 physical servers instead of 50 physical boxes.

---

### Scenario 3: KVM on Linux Host (Admin Path)

**Goal:** Use native Linux virtualization (common in enterprise Linux environments).

**Architecture:**

```text
Guest VMs
KVM (kernel module) + QEMU + libvirt
Linux Host OS (RHEL/CentOS)
Hardware
```

**Type classification note:** KVM is often called **Type 1-like** because it runs in kernel, but technically host Linux is still there.

**How to achieve (basic):**

```bash
# On RHEL/CentOS host
sudo dnf install qemu-kvm libvirt virt-install virt-manager
sudo systemctl enable --now libvirtd
virt-manager   # GUI to create/manage VMs
```

**Why important:** Very common in RHCSA/RHCE and real Linux admin jobs.

---

### Scenario 4: Software Virtualization Fallback (Old/Unsupported Hardware)

**Goal:** Run VM when VT-x/AMD-V is disabled or unsupported.

**Architecture:**

```text
Guest VM
Hypervisor using binary translation (software mode)
Host OS
Hardware (no VT-x)
```

**How it happens:**
- BIOS virtualization disabled
- Corporate policy blocks VT-x
- Very old CPU

**Result:** VM may boot but performance is poor; some 64-bit guests may fail.

**How to fix (recommended):** Enable hardware virtualization in BIOS and hypervisor settings.

---

### Scenario 5: Cloud VM (AWS/Azure/GCP)

**Goal:** Run Linux server in cloud.

**Architecture:**

```text
Your Cloud VM (Guest)
Cloud Hypervisor layer (Type 1 infrastructure)
Physical data center hardware
```

You don't manage hypervisor directly; provider does.

**How to achieve:**

1. Create EC2/Azure VM from portal/CLI
2. Choose RHEL/Ubuntu/CentOS image
3. SSH into VM
4. Use it like a normal Linux server

This is virtualization at massive scale.

---

## 18. Virtualization — Visual Diagrams

### Diagram F: All Virtualization Concepts Together

```text
                         VIRTUALIZATION
                               |
                 Creates virtual machines (VMs)
                               |
                               v
                          HYPERVISOR
                     (VM Manager / VMM)
                               |
              +----------------+----------------+
              |                                 |
        TYPE 1 (Bare-metal)                TYPE 2 (Hosted)
     Runs on hardware directly          Runs on host OS
   ESXi, KVM (enterprise)             VirtualBox, VMware Workstation
              |                                 |
              +----------------+----------------+
                               |
                    Uses CPU Virtualization Mode
                               |
              +----------------+----------------+
              |                                 |
     HARDWARE VIRTUALIZATION              SOFTWARE VIRTUALIZATION
   (VT-x / AMD-V assisted)               (Binary translation)
        Fast, modern default                 Slow, legacy fallback
```

---

### Diagram G: Type 1 vs Type 2 Side by Side

```text
TYPE 1 (Bare-Metal)                    TYPE 2 (Hosted)

┌──── VM ────┐ ┌──── VM ────┐          ┌──── VM ────┐ ┌──── VM ────┐
│  Guest OS  │ │  Guest OS  │          │  Guest OS  │ │  Guest OS  │
└────────────┘ └────────────┘          └────────────┘ └────────────┘
       Hypervisor (Type 1)                    Hypervisor (Type 2)
              │                                      │
       Physical Hardware                      Host OS (Windows)
                                                     │
                                              Physical Hardware
```

---

### Diagram H: Your RHCSA Lab Setup

```text
┌─────────────────────────────────────┐
│         CentOS / RHEL VM            │  ← Guest OS (Linux you practice on)
│         (Guest Operating System)    │
├─────────────────────────────────────┤
│         VirtualBox                  │  ← Type 2 Hypervisor
│         (Hardware VT-x enabled)     │
├─────────────────────────────────────┤
│         Windows 10/11                 │  ← Host OS
├─────────────────────────────────────┤
│         Laptop Hardware             │  ← CPU, RAM, Disk
└─────────────────────────────────────┘
```

---

### Diagram I: How Virtualization is Achieved (Generic Process)

```text
1. Physical machine (CPU/RAM/disk/network)
        ↓
2. Hypervisor installed (Type 1 directly, Type 2 on host OS)
        ↓
3. Virtual hardware created (vCPU, vRAM, virtual disk, virtual NIC)
        ↓
4. Guest OS installed on virtual disk (Linux, Windows, etc.)
        ↓
5. Guest thinks it has its own computer
        ↓
6. Hypervisor schedules guest requests on real hardware
        ↓
7. Admin manages VMs: start/stop/snapshot/clone/migrate
```

---

### Diagram J: Mermaid — Virtualization

```mermaid
flowchart TB
    A[Virtualization] --> B[Hypervisor]
    B --> C[Type 1 Bare-Metal]
    B --> D[Type 2 Hosted]

    C --> C1[ESXi]
    C --> C2[KVM]
    D --> D1[VirtualBox]
    D --> D2[VMware Workstation]

    B --> E[Execution Mode]
    E --> F[Hardware Virtualization VT-x AMD-V]
    E --> G[Software Virtualization Binary Translation]

    F --> H[Fast Recommended]
    G --> I[Slow Legacy]
```

---

## 19. Common Confusions — Clear Answers

| Question | Answer |
|----------|--------|
| Is VirtualBox Type 1 or Type 2? | **Type 2** (hosted hypervisor), because it runs on Windows/macOS/Linux host OS. |
| Is hardware virtualization same as Type 1 hypervisor? | **No.** Type 1/2 = where hypervisor runs. Hardware/software virtualization = how CPU instructions are virtualized. |
| Do I need virtualization enabled in BIOS for VirtualBox? | **Yes, strongly recommended** for good performance and 64-bit guest support. |
| Is Docker same as virtualization? | **Not exactly.** Docker uses **containerization** (OS-level isolation), lighter than full VM. VMs virtualize hardware; containers share host kernel. |
| Why use VM for RHCSA instead of WSL? | VM gives full OS control (services, boot, storage, SELinux, systemd) like real exam environment. |

---

## 20. Virtualization — Exam-Ready Answers

| Question | Answer |
|----------|--------|
| What is virtualization? | Technology to create multiple virtual machines on one physical machine by sharing hardware resources. |
| What is hypervisor? | Software that creates, runs, and manages virtual machines. |
| Type 1 hypervisor? | Runs directly on hardware without host OS; used in servers/data centers. |
| Type 2 hypervisor? | Runs on top of host OS; used for desktop testing and learning. |
| Hardware virtualization? | Uses CPU features (Intel VT-x/AMD-V) to run VMs efficiently. |
| Software virtualization? | Uses software translation/emulation when hardware assist is unavailable; slower. |
| Example of Type 2 hypervisor? | VirtualBox, VMware Workstation. |
| Example of Type 1 hypervisor? | VMware ESXi, KVM. |

---

# REVISION

---

## 21. Quick Memory Sheets

### Computer Languages

| Level | Language | Example | Translator |
|-------|----------|---------|------------|
| Low | Machine | 0/1 binary | None (direct CPU) |
| Middle | Assembly | MOV, ADD | Assembler |
| High | General programming | Python, Java, C | Compiler/Interpreter |
| 4GL | Domain-specific | SQL | DB engine |
| Scripting | Automation | Bash, Python | Interpreter |
| Markup | Not programming | HTML, XML | Browser/parser |

### Virtualization

| Term | One-line memory |
|------|-----------------|
| Virtualization | Create multiple VMs on one physical machine |
| Hypervisor | Software that manages VMs |
| Type 1 | Bare-metal — runs on hardware directly |
| Type 2 | Hosted — runs on host OS (VirtualBox) |
| Hardware virtualization | CPU VT-x/AMD-V — fast, recommended |
| Software virtualization | Binary translation — slow, legacy |
| Guest OS | OS running inside VM (CentOS/RHEL) |
| Host OS | OS on physical machine (Windows) |

---

## 22. Key Takeaways

### Computer Languages
1. Computer language = formal rules to write programs for computers.
2. Three levels: **Low (machine) → Middle (assembly) → High (Python/Java)**.
3. High-level languages need **compiler or interpreter**.
4. **HTML is markup**, **SQL is query language** — not general programming languages.
5. Linux kernel is mostly **C**; admin automation uses **Bash/Python**.

### Virtualization
1. Virtualization creates **virtual computers** on one physical machine.
2. **Hypervisor** creates and manages VMs.
3. **Type 1** = bare-metal (servers); **Type 2** = hosted (VirtualBox on laptop).
4. **Hardware virtualization (VT-x/AMD-V)** is fast and recommended.
5. **Software virtualization** is slow fallback when hardware assist unavailable.
6. Your RHCSA lab = **Windows + VirtualBox (Type 2) + CentOS/RHEL VM**.

---

## 23. Self-Check Questions

### Computer Languages
1. What is a computer language in one sentence?
2. What is the difference between low, middle, and high level languages?
3. Give one example of each level.
4. What is the difference between compiler and interpreter?
5. Is HTML a programming language? Why or why not?
6. Which language is the Linux kernel mostly written in?

### Virtualization
1. What is virtualization in one sentence?
2. What is a hypervisor?
3. Difference between Type 1 and Type 2 hypervisor?
4. Difference between hardware and software virtualization?
5. Which type is VirtualBox?
6. Which CPU features enable hardware virtualization (Intel/AMD)?
7. Why enable VT-x in BIOS for your Linux VM?
8. Draw or describe your RHCSA lab setup (host, hypervisor, guest).

---

> **Related notes:**  
> - `README_01_Introduction_to_Linux.md` — Linux basics and architecture  
> - `README_02_Linux_vs_Unix_and_Kernel_Concepts.md` — Unix vs Linux, kernel vs OS  
> - `Linux_Distribution.md` — Linux distribution components  
> - `START_HERE.md` — Set up VirtualBox lab and run first commands
