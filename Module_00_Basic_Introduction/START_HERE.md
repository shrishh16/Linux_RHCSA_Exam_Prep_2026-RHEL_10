# Phase 1: Foundation — START HERE

> Welcome! This is your first step. Don't rush. Take your time to build a strong foundation.

---

## Step 1: Set Up Your Lab (Day 1-2)

### Option A: VirtualBox + CentOS Stream 9 (Recommended for beginners)
1. Download VirtualBox: https://www.virtualbox.org/
2. Download CentOS Stream 9 ISO: https://www.centos.org/centos-stream/
3. Create a VM with these specs:
   - RAM: 2 GB (minimum)
   - Disk: 20 GB (minimum)
   - Network: NAT + Host-Only Adapter
4. Install CentOS Stream 9 with "Server with GUI" or "Minimal Install"
5. Take a snapshot after installation (so you can always restore!)

### Option B: RHEL 9 Free Developer Subscription
1. Create a Red Hat account: https://developers.redhat.com/
2. Download RHEL 9 ISO (free for development)
3. Install in VirtualBox (same specs as above)
4. Register with: `sudo subscription-manager register`

### Option C: WSL2 on Windows (Quick start — but not for RHCSA practice)
1. Open PowerShell as Admin
2. Run: `wsl --install -d Ubuntu`
3. Good for learning basic commands, NOT for RHCSA-specific topics

> **For RHCSA exam preparation, you MUST use Option A or B.**

---

## Step 2: Your First Linux Session (Day 2-3)

Once your VM is running, open a terminal and try these commands one by one:

```bash
# Who am I?
whoami

# What is my hostname?
hostname

# What is today's date?
date

# How long has the system been running?
uptime

# Show a calendar
cal

# Where am I in the filesystem?
pwd

# What's in this directory?
ls

# What's in the root directory?
ls /

# Show detailed listing
ls -la

# Show help for any command
man ls
```

**Don't just read these — TYPE THEM. Every. Single. One.**

---

## Step 3: Explore the Filesystem (Day 3-4)

Try navigating around:

```bash
# Go to root
cd /

# List everything
ls -la

# Explore important directories
ls /etc      # Configuration files
ls /var      # Variable data (logs, etc.)
ls /home     # User home directories
ls /tmp      # Temporary files
ls /boot     # Boot files
ls /usr      # User programs
ls /dev      # Device files
ls /proc     # Process information (virtual)

# Always come back home
cd ~
pwd
```

---

## Step 4: Learn to Get Help (Day 4-5)

The `man` (manual) command is your best friend — especially during the RHCSA exam!

```bash
# Read the manual for 'ls'
man ls

# Inside man pages:
# - Press 'q' to quit
# - Press '/' to search
# - Press 'n' for next match
# - Press 'Space' for next page

# Quick description of a command
whatis ls
whatis pwd
whatis cat

# Search for commands related to a keyword
apropos password
apropos network
apropos file

# Short help
ls --help
```

---

## When You're Done With Phase 1

You should be able to answer YES to all of these:
- [ ] I have a working CentOS/RHEL 9 VM
- [ ] I can open a terminal and run basic commands
- [ ] I understand what `/etc`, `/var`, `/home`, `/tmp` are for
- [ ] I know the difference between absolute and relative paths
- [ ] I can use `man` to look up any command
- [ ] I've written my Phase 1 mini-project (filesystem summary)

**Then move on to Phase 2! Open `ROADMAP.md` and continue with Section 2.1.**

---

> **Tip:** Save your notes in this folder! Create files like `my-notes.md` to write
> what you learned in your own words. Teaching yourself = best learning.
