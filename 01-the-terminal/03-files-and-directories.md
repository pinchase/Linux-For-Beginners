# Navigating the Linux File System

> **Chapter:** 2 – The Terminal
> **Module:** 01 – The Terminal
> **Lesson:** 03
> **Difficulty:** 🟢 Beginner
> **Estimated Reading Time:** 35–40 Minutes

## Introduction

Imagine walking into a city you've never visited.

Before you can reach a restaurant, a hotel, or a shopping mall, you need answers to three questions:

1. Where am I?
2. What places are around me?
3. How do I move to another location?

Navigating Linux works exactly the same way.

In the previous lesson, you learned how to answer the first question using the `pwd` command.

In this lesson, you'll learn how to:

- See what's inside a directory.
- Move between directories.
- Return to previous locations.
- Navigate quickly using shortcuts.

These skills form the foundation of everything you'll do in Linux.

> [!IMPORTANT]
> Navigation is one of the most frequently used skills in Linux. Every other command becomes easier once you're comfortable moving around the file system.

---

# 1. Learning Objectives

After completing this lesson, you should be able to:

1. List files and directories using `ls`.
2. Change directories using `cd`.
3. Understand absolute and relative paths.
4. Navigate using common shortcuts.
5. Move confidently around the Linux file system.

---

# 2. Command Reference

| Command | Category | Safe | Requires `sudo` |
|----------|----------|------|-----------------|
| `ls` | Navigation | ✅ Yes | ❌ No |
| `cd` | Navigation | ✅ Yes | ❌ No |

---

# 3. Listing Files with `ls`

## What Does `ls` Do?

The `ls` command displays the contents of the current directory.

Think of it as opening a drawer to see what's inside.

### Syntax

```bash
ls
```

Example:

```bash
ls
```

Example output:

```text
Desktop
Documents
Downloads
Music
Pictures
Videos
```

These are the files and folders located in your current directory.

---

## 3.1 Useful Options

### Show detailed information

```bash
ls -l
```

Example output:

```text
drwxr-xr-x 2 pinchase pinchase 4096 Jul 18 Documents
-rw-r--r-- 1 pinchase pinchase  812 Jul 18 notes.txt
```

The additional information includes:

- File permissions
- Owner
- File size
- Date modified
- File name

We'll learn how to interpret permissions in a later chapter.

---

### Show hidden files

Some files are hidden because they begin with a period (`.`).

To display them:

```bash
ls -a
```

Example output:

```text
.
..
.bashrc
.profile
Documents
Downloads
```

> [!NOTE]
> Hidden files usually store configuration settings rather than personal documents.

---

### Combine Options

You can combine compatible options.

Example:

```bash
ls -la
```

This displays hidden files in the long listing format.

---

# 4. Changing Directories with `cd`

## What Does `cd` Do?

The `cd` command changes your current working directory.

Think of it as walking into another room inside a building.

### Syntax

```bash
cd directory_name
```

Example:

```bash
cd Documents
```

You are now inside the `Documents` directory.

To confirm your location:

```bash
pwd
```

Example output:

```text
/home/pinchase/Documents
```

---

# 5. Understanding Paths

A **path** tells Linux where something is located.

There are two types of paths.

## 5.1 Absolute Path

An absolute path starts from the root directory (`/`).

Example:

```text
/home/pinchase/Documents
```

No matter where you currently are, this path always points to the same location.

---

## 5.2 Relative Path

A relative path starts from your current location.

Example:

```bash
cd Documents
```

This only works if `Documents` exists inside your current directory.

> [!TIP]
> Beginners often find absolute paths easier because they always describe the complete location.

---

# 6. Navigation Shortcuts

Linux provides several shortcuts that make navigation much faster.

## Go to your home directory

```bash
cd
```

or

```bash
cd ~
```

---

## Go up one directory

```bash
cd ..
```

Example:

```text
Current:
/home/pinchase/Documents

After:

cd ..

You are now in:

/home/pinchase
```

---

## Return to the previous directory

```bash
cd -
```

This toggles between your current and previous directory.

---

## Stay in the current directory

```bash
cd .
```

The single period (`.`) represents the current directory.

Although this command doesn't change your location, you'll often see `.` used with other commands later in the handbook.

---

# 7. Visualizing Navigation

```text
                /
                │
              home
                │
            pinchase
        ┌───────┼────────┐
        │       │        │
 Documents Downloads Pictures
```

Examples:

```bash
cd Documents
```

Moves into **Documents**.

```bash
cd ..
```

Moves back to **pinchase**.

```bash
cd /
```

Moves directly to the root directory.

---

# 8. Think Like an Engineer

Imagine a delivery driver trying to deliver a package.

The driver needs two things:

1. A map.
2. The destination.

Linux works the same way.

Commands such as `cp`, `mv`, `rm`, and `cat` all depend on knowing **where** a file is located.

That's why experienced Linux users always pay attention to their current directory before performing important operations.

Navigation isn't just about moving around—it's about understanding location.

---

# 9. Common Beginner Mistakes

### Mistake 1

Typing a directory name incorrectly.

Linux is case-sensitive.

```bash
cd documents
```

may fail if the directory is actually named:

```text
Documents
```

---

### Mistake 2

Forgetting where you are.

Before changing or deleting files, verify your location with:

```bash
pwd
```

---

### Mistake 3

Confusing `.` with `..`

```text
.
```

Current directory.

```text
..
```

Parent directory.

These symbols look similar but have completely different meanings.

---

# 10. Summary

In this lesson, you learned how to move confidently around the Linux file system.

You now know how to:

- View directory contents using `ls`.
- Change directories using `cd`.
- Understand absolute and relative paths.
- Use navigation shortcuts such as `~`, `.`, `..`, and `-`.

These commands will become part of your daily Linux workflow.

---

# 11. Hands-On Lab

Complete the following exercises in your terminal.

### Exercise 1

Display your current location.

```bash
pwd
```

---

### Exercise 2

List everything in your current directory.

```bash
ls
```

---

### Exercise 3

View hidden files.

```bash
ls -a
```

---

### Exercise 4

Move into your Documents folder.

```bash
cd Documents
```

---

### Exercise 5

Return to your home directory.

```bash
cd ..
```

---

### Exercise 6

Return home using the shortcut.

```bash
cd ~
```

---

### Exercise 7

Switch back to your previous directory.

```bash
cd -
```

---

# 12. Interview Corner

### Question 1

What is the difference between an absolute path and a relative path?

### Question 2

What does `cd ..` do?

### Question 3

What is the purpose of `ls -la`?

### Question 4

Why is `pwd` useful before running commands like `rm`?

---

# 13. Knowledge Check

1. What command lists files?
2. What command changes directories?
3. What does `~` represent?
4. What does `.` represent?
5. What does `..` represent?
6. What does `cd -` do?
7. What is the difference between `ls` and `ls -l`?

---

# 14. Related Lessons

- Lesson 01 – What Is the Terminal?
- Lesson 02 – Your First Linux Commands
- Lesson 04 – Creating Files and Directories

