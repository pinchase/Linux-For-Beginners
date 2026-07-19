# The Linux Directory Hierarchy

> **Chapter:** 3 – The Linux File System
> **Module:** 02 – The Linux File System
> **Lesson:** 02
> **Difficulty:** 🟢 Beginner
> **Estimated Reading Time:** 55–65 Minutes

## Introduction

When you first open the Linux root directory, it can look overwhelming.

```text
/
├── bin
├── boot
├── dev
├── etc
├── home
├── lib
├── media
├── mnt
├── opt
├── proc
├── root
├── run
├── sbin
├── srv
├── sys
├── tmp
├── usr
└── var
```

To a beginner, these names may seem random.

They're not.

Each directory has a specific purpose, and nearly every Linux distribution follows a similar layout. This consistency allows administrators and developers to work comfortably across different systems.

By the end of this lesson, you'll know what each major directory is used for and why it belongs where it does.

> [!NOTE]
> You don't need to memorize every directory today. Focus on understanding the role each one plays in the operating system.

---

# 1. Learning Objectives

After completing this lesson, you should be able to:

1. Identify the major directories under `/`.
2. Explain the purpose of each directory.
3. Distinguish between user data and system data.
4. Understand where Linux stores programs, configuration files, and logs.
5. Navigate the Linux directory hierarchy with confidence.

---

# 2. Quick Reference

| Directory | Primary Purpose |
|-----------|-----------------|
| `/` | Root of the entire file system |
| `/home` | User home directories |
| `/etc` | System configuration files |
| `/var` | Variable data such as logs |
| `/usr` | User applications and libraries |
| `/tmp` | Temporary files |
| `/boot` | Boot loader and kernel files |
| `/dev` | Device files |
| `/proc` | Process and kernel information |
| `/bin` | Essential user commands |
| `/sbin` | Essential system administration commands |

---

# 3. Understanding the Root Directory (`/`)

Everything in Linux begins at the root directory.

```text
/
```

Think of it as the trunk of a tree.

Every directory, file, mounted drive, and device branches from this single location.

Unlike some operating systems, Linux does not separate storage into multiple root locations. Everything belongs somewhere beneath `/`.

---

# 4. `/home` – User Files

The `/home` directory contains personal files for each user.

Example:

```text
/home
├── alice
├── bob
└── pinchase
```

Inside your home directory, you'll typically find:

- Documents
- Downloads
- Pictures
- Music
- Videos
- Desktop
- Projects

As a regular user, this is where you'll spend most of your time.

Example:

```bash
cd /home/pinchase
```

or simply:

```bash
cd ~
```

The tilde (`~`) is a shortcut to your current user's home directory.

> [!TIP]
> Store your personal projects inside your home directory instead of system directories.

---

# 5. `/etc` – Configuration Files

The `/etc` directory stores configuration files used by the operating system and installed applications.

Examples include:

- Network settings
- User account information
- Service configurations
- Application settings

Examples:

```text
/etc/hosts
/etc/passwd
/etc/fstab
```

Changing files in `/etc` can affect how the system behaves, so edits should be made carefully.

---

# 6. `/var` – Variable Data

The word **var** stands for **variable**.

This directory contains data that changes frequently.

Examples include:

- System logs
- Application logs
- Print queues
- Cache files
- Temporary databases

Common locations:

```text
/var/log
/var/cache
/var/spool
```

When troubleshooting Linux, `/var/log` is often one of the first places administrators check.

---

# 7. `/usr` – User Programs and Libraries

Despite its name, `/usr` is not where user documents are stored.

Instead, it contains:

- Installed applications
- Shared libraries
- Documentation
- Executable programs

Example structure:

```text
/usr
├── bin
├── lib
├── share
└── local
```

Most software installed through your package manager is placed somewhere within `/usr`.

---

# 8. `/tmp` – Temporary Files

Applications often need short-term storage while they're running.

That's the purpose of `/tmp`.

Examples include:

- Temporary downloads
- Installation files
- Intermediate processing data

Many Linux systems automatically clear this directory during reboot.

Never store important files in `/tmp`.

---

# 9. `/boot` – Boot Files

This directory contains the files required to start Linux.

Examples include:

- The Linux kernel
- Boot loader files
- Initial RAM disk (initramfs)

Without these files, the operating system cannot boot correctly.

---

# 10. `/dev` – Devices as Files

Linux represents hardware devices as files.

Examples:

```text
/dev/sda
/dev/null
/dev/tty
```

This reflects the Linux philosophy introduced in the previous lesson:

> Everything is a file.

Programs interact with hardware through these device files.

---

# 11. `/proc` – Process Information

The `/proc` directory is a virtual file system.

It doesn't store regular files on disk.

Instead, it provides live information about:

- Running processes
- Memory usage
- CPU information
- Kernel settings

For example:

```text
/proc/cpuinfo
/proc/meminfo
```

These files are generated dynamically by the kernel.

---

# 12. `/bin` and `/sbin`

These directories contain essential programs.

### `/bin`

Commands available to all users.

Examples:

- `ls`
- `cp`
- `mv`
- `cat`

### `/sbin`

Commands mainly intended for system administration.

Examples:

- `fsck`
- `mount`
- `reboot`

> [!NOTE]
> On many modern Linux distributions, `/bin` and `/sbin` are symbolic links to locations under `/usr`. You'll learn about symbolic links later in this chapter.

---

# 13. Other Important Directories

### `/media`

Automatically mounted removable devices such as USB drives.

### `/mnt`

A temporary mount point often used by administrators.

### `/opt`

Optional third-party software.

### `/run`

Runtime information created after the system boots.

### `/srv`

Data served by network services such as web or FTP servers.

### `/root`

The home directory of the root (administrator) user.

Do not confuse `/root` with the root directory (`/`).

---

# 14. Think Like an Engineer

Imagine a large hospital.

There are separate departments for surgery, radiology, pharmacy, and emergency care.

Although they're all part of the same hospital, each department has a clearly defined purpose.

The Linux file system follows the same principle.

Instead of placing every file into one enormous folder, Linux organizes information into specialized directories.

This organization improves consistency, security, and maintainability.

---

# 15. Common Beginner Mistakes

### Mistake 1

Confusing `/` with `/root`.

Remember:

- `/` is the root of the file system.
- `/root` is the administrator's home directory.

---

### Mistake 2

Saving personal files inside `/etc` or `/usr`.

Personal work belongs in your home directory.

---

### Mistake 3

Deleting files inside system directories without understanding their purpose.

Always verify what a directory contains before making changes.

---

# 16. Summary

In this lesson, you learned the purpose of the most important directories in Linux.

Understanding the directory hierarchy makes navigation, troubleshooting, and system administration much easier.

Rather than memorizing paths, focus on understanding the role each directory plays within the operating system.

---

# 17. Hands-On Lab

Explore the Linux directory hierarchy.

### Exercise 1

Move to the root directory.

```bash
cd /
```

---

### Exercise 2

List its contents.

```bash
ls
```

---

### Exercise 3

Visit each of the following directories:

```bash
cd /home
cd /etc
cd /var
cd /usr
cd /tmp
```

Use:

```bash
pwd
ls
```

to observe their contents.

Do not modify any system files.

---

# 18. Challenge Project

Create a Markdown file named:

```text
linux-directories.md
```

Create a table with the following columns:

- Directory
- Purpose
- Example Contents
- Should a Regular User Modify It? (Yes/No)

Fill it in using what you've learned in this lesson.

---

# 19. Interview Corner

1. What is the purpose of `/etc`?
2. Why is `/var/log` important?
3. What is stored inside `/home`?
4. What is the difference between `/` and `/root`?
5. Why does Linux use a standardized directory hierarchy?

---

# 20. Knowledge Check

1. Which directory stores user home folders?
2. Where are most system configuration files located?
3. Which directory is used for temporary files?
4. What does `/proc` contain?
5. Which directory usually stores system logs?

---

# 21. Related Lessons

- Lesson 01 – Understanding the Linux File System
- Lesson 03 – Understanding Paths
- Lesson 04 – File Permissions

