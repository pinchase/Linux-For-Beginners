# File Permissions

> **Chapter:** 3 – The Linux File System
> **Module:** 02 – The Linux File System
> **Lesson:** 04
> **Difficulty:** 🟡 Beginner–Intermediate
> **Estimated Reading Time:** 60–75 Minutes

## Introduction

Imagine leaving your house unlocked.

Anyone could walk in, take your belongings, or change things without your permission.

Computers face a similar challenge.

If every user could read, modify, or delete every file on a Linux system, the operating system would quickly become insecure and unstable.

Linux solves this problem using **file permissions**.

Every file and directory has rules that determine:

- Who can read it.
- Who can modify it.
- Who can execute it.

These rules protect your data, your applications, and the operating system itself.

Understanding permissions is one of the biggest steps toward becoming a confident Linux user or system administrator.

> [!IMPORTANT]
> Many "Permission denied" errors are caused by incorrect permissions, not broken commands.

---

# 1. Learning Objectives

After completing this lesson, you should be able to:

1. Explain why file permissions exist.
2. Read Linux permission strings.
3. Identify file owners, groups, and others.
4. Understand the meaning of read, write, and execute permissions.
5. Modify permissions using `chmod`.
6. Apply permissions responsibly.

---

# 2. Quick Reference

| Command | Purpose | Example |
|---------|---------|---------|
| `ls -l` | View file permissions | `ls -l notes.txt` |
| `chmod` | Change permissions | `chmod u+x script.sh` |
| `chmod 755` | Numeric permissions | `chmod 755 app.sh` |
| `chmod 644` | Common file permissions | `chmod 644 notes.txt` |

---

# 3. Viewing Permissions

The easiest way to view permissions is:

```bash
ls -l
```

Example output:

```text
-rw-r--r-- 1 pinchase developers 2048 Jul 19 10:45 notes.txt
```

This line contains much more information than it first appears.

Let's break it down.

---

# 4. Understanding the Permission String

Focus on the first section:

```text
-rw-r--r--
```

It consists of **10 characters**.

```text
-rw-r--r--
││ │ │
││ │ └── Others
││ └──── Group
│└────── Owner
└──────── File Type
```

---

## File Type

The first character indicates what kind of object it is.

| Symbol | Meaning |
|--------|---------|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |

Example:

```text
drwxr-xr-x
```

The leading `d` means it's a directory.

---

# 5. Permission Groups

Linux divides permissions into three categories.

### Owner (`u`)

The user who owns the file.

### Group (`g`)

Users belonging to the assigned group.

### Others (`o`)

Everyone else on the system.

Together, these groups determine who can interact with a file.

---

# 6. Permission Types

Each permission group contains three positions.

```text
rwx
```

| Symbol | Meaning |
|--------|---------|
| `r` | Read |
| `w` | Write |
| `x` | Execute |

---

## Read (`r`)

Allows viewing the contents of a file.

For directories, it allows listing the contents.

---

## Write (`w`)

Allows modifying a file.

For directories, it allows creating, renaming, or deleting files within that directory (subject to other permissions).

---

## Execute (`x`)

For files:

Allows the file to be run as a program or script.

For directories:

Allows entering the directory using `cd`.

---

# 7. Reading an Example

Consider:

```text
-rwxr-xr--
```

Break it into sections.

```text
- rwx r-x r--
```

| Group | Permissions |
|--------|-------------|
| Owner | Read, Write, Execute |
| Group | Read, Execute |
| Others | Read |

Reading permission strings becomes much easier with practice.

---

# 8. Changing Permissions with `chmod`

The `chmod` command changes permissions.

## Symbolic Mode

Grant execute permission to the owner:

```bash
chmod u+x script.sh
```

Remove write permission from the group:

```bash
chmod g-w report.txt
```

Grant read permission to others:

```bash
chmod o+r notes.txt
```

---

# 9. Numeric Permissions

Linux also supports numeric notation.

Each permission has a value:

| Permission | Value |
|-----------|------:|
| Read | 4 |
| Write | 2 |
| Execute | 1 |

Add the values together.

Examples:

| Number | Permissions |
|--------:|-------------|
| 7 | Read + Write + Execute |
| 6 | Read + Write |
| 5 | Read + Execute |
| 4 | Read only |
| 0 | No permissions |

---

## Example: `755`

```text
755
││└── Others = 5 (r-x)
│└─── Group  = 5 (r-x)
└──── Owner  = 7 (rwx)
```

Command:

```bash
chmod 755 script.sh
```

---

## Example: `644`

```text
644
││└── Others = 4 (r--)
│└─── Group  = 4 (r--)
└──── Owner  = 6 (rw-)
```

Command:

```bash
chmod 644 notes.txt
```

These are among the most commonly used permission settings in Linux.

---

# 10. In the Real World

Imagine you're deploying a website.

Your HTML, CSS, and JavaScript files should usually be readable by the web server but not writable by everyone.

A common mistake is setting permissions too broadly, such as:

```bash
chmod 777 website/
```

This gives everyone full access.

While it might seem like a quick fix, it creates serious security risks on multi-user systems.

Good administrators follow the **principle of least privilege**: give only the permissions that are actually needed.

---

# 11. Think Like an Engineer

Permissions are not obstacles—they're safeguards.

When Linux responds with:

```text
Permission denied
```

it's often protecting the system from an unintended or unauthorized action.

Instead of immediately reaching for `sudo` or granting wide-open permissions, ask:

- Am I the owner of this file?
- Does my group have the required access?
- Is there a safer permission change that solves the problem?

Understanding the cause is better than bypassing the protection.

---

# 12. Common Beginner Mistakes

### Mistake 1

Using `chmod 777` on every problem.

This may make something work temporarily, but it often weakens security.

---

### Mistake 2

Giving execute permission to ordinary text files.

Only executable programs and scripts generally need the execute bit.

---

### Mistake 3

Confusing file permissions with ownership.

Permissions define **what** someone can do.

Ownership defines **who** those permissions apply to.

The next lesson will focus on ownership.

---

### Mistake 4

Ignoring the output of `ls -l`.

Learning to read permission strings is an essential troubleshooting skill.

---

# 13. Summary

In this lesson, you learned:

- Why Linux uses file permissions.
- How to interpret permission strings.
- The roles of owner, group, and others.
- The meaning of read, write, and execute permissions.
- How to change permissions using symbolic and numeric modes.

Permissions are one of Linux's strongest security features.

---

# 14. Hands-On Lab

Create a practice file.

```bash
touch practice.txt
```

---

### Exercise 1

View its permissions.

```bash
ls -l practice.txt
```

---

### Exercise 2

Grant execute permission to the owner.

```bash
chmod u+x practice.txt
```

Check the result.

```bash
ls -l practice.txt
```

---

### Exercise 3

Change the permissions to:

```text
644
```

```bash
chmod 644 practice.txt
```

---

### Exercise 4

Change the permissions to:

```text
755
```

```bash
chmod 755 practice.txt
```

Observe how the permission string changes after each command.

---

# 15. Challenge Project

Create the following files:

```text
notes.txt
backup.sh
report.md
```

Apply appropriate permissions:

| File | Permissions |
|------|-------------|
| `notes.txt` | 644 |
| `backup.sh` | 755 |
| `report.md` | 640 |

Verify your work using:

```bash
ls -l
```

Write a short explanation for why each permission set makes sense.

---

# 16. Interview Corner

1. What do the letters `r`, `w`, and `x` represent?
2. What is the difference between symbolic and numeric permissions?
3. What does `755` mean?
4. Why is `chmod 777` generally discouraged?
5. What does the first character in a permission string indicate?

---

# 17. Knowledge Check

1. Which command displays file permissions?
2. Which command changes file permissions?
3. What numeric value represents read permission?
4. What numeric value represents execute permission?
5. Which permission allows a file to be run as a program?

---

# 18. Related Lessons

- Lesson 03 – Understanding Paths
- Lesson 05 – File Ownership
- Lesson 06 – Hard Links vs Symbolic Links

