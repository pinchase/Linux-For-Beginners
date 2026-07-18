# Copying, Moving, and Renaming Files

> **Chapter:** 2 – The Terminal
> **Module:** 01 – The Terminal
> **Lesson:** 05
> **Difficulty:** 🟢 Beginner
> **Estimated Reading Time:** 35–40 Minutes

## Introduction

Creating files is only the beginning.

As projects grow, you'll constantly reorganize your work.

You might:

- Make a backup before editing a file.
- Move a document into another folder.
- Rename a file to make it more descriptive.
- Reorganize an entire project structure.

Linux provides two powerful commands for these tasks:

1. `cp` — Copy files and directories.
2. `mv` — Move or rename files and directories.

These commands are used daily by developers, system administrators, and DevOps engineers.

> [!NOTE]
> Before using `cp` or `mv`, always confirm your current location with `pwd` and inspect the destination with `ls`.

---

# 1. Learning Objectives

After completing this lesson, you should be able to:

1. Copy files using `cp`.
2. Copy directories recursively.
3. Move files between directories.
4. Rename files and folders.
5. Understand when to copy versus when to move.

---

# 2. Command Reference

| Command | Category | Safe | Requires `sudo` |
|----------|----------|------|-----------------|
| `cp` | File Management | ✅ Yes | ❌ No |
| `mv` | File Management | ✅ Yes | ❌ No |

---

# 3. Copying Files with `cp`

The `cp` command creates a duplicate of a file or directory.

The original remains unchanged.

## Syntax

```bash
cp source destination
```

---

## Example 1 — Copy a File

Suppose you have:

```text
notes.txt
```

Run:

```bash
cp notes.txt backup.txt
```

Result:

```text
notes.txt
backup.txt
```

You now have two separate files.

---

## Example 2 — Copy into Another Directory

```bash
cp notes.txt Documents/
```

The file remains in its original location and is also placed inside the `Documents` directory.

---

## Example 3 — Copy an Entire Directory

Directories require the recursive (`-r`) option.

```bash
cp -r Projects Backup
```

Result:

```text
Projects/
Backup/
```

> [!IMPORTANT]
> Forgetting `-r` when copying directories will cause the command to fail because Linux protects you from accidentally copying incomplete directory structures.

---

# 4. Moving Files with `mv`

The `mv` command moves files or directories from one location to another.

Unlike `cp`, the original no longer remains in its previous location.

## Syntax

```bash
mv source destination
```

---

## Example

```bash
mv notes.txt Documents/
```

Result:

```text
Documents/
└── notes.txt
```

The file has been relocated.

---

# 5. Renaming Files with `mv`

A lesser-known but extremely useful feature of `mv` is that it also renames files.

## Example

Current file:

```text
notes.txt
```

Rename it:

```bash
mv notes.txt linux-notes.txt
```

Result:

```text
linux-notes.txt
```

Nothing was copied.

Nothing was duplicated.

Only the name changed.

---

# 6. Renaming Directories

Directories can also be renamed.

Before:

```text
Projects/
```

Command:

```bash
mv Projects LinuxProjects
```

After:

```text
LinuxProjects/
```

This is especially useful when reorganizing project folders.

---

# 7. Visual Workflow

```text
Copy

notes.txt
      │
      ├────────► backup.txt

Original remains.


Move

notes.txt
      │
      ▼
Documents/
      └── notes.txt

Original location becomes empty.


Rename

notes.txt
      │
      ▼
linux-notes.txt
```

---

# 8. Think Like an Engineer

Imagine you're working on a software release.

Before changing important files, would you edit the only copy?

Probably not.

Professional developers often create backups before making significant changes.

The `cp` command gives you a safety net.

Once you're certain everything works correctly, `mv` helps organize your project by relocating or renaming files.

Good engineers rarely work without backups.

---

# 9. Common Beginner Mistakes

### Mistake 1

Using `mv` when you intended to create a copy.

Remember:

- `cp` duplicates.
- `mv` relocates or renames.

---

### Mistake 2

Forgetting the `-r` option when copying directories.

Incorrect:

```bash
cp Projects Backup
```

Correct:

```bash
cp -r Projects Backup
```

---

### Mistake 3

Overwriting existing files accidentally.

If the destination already contains a file with the same name, it may be replaced.

Always check the destination before copying or moving files.

---

# 10. Summary

You learned how to:

- Copy files with `cp`.
- Copy directories using `cp -r`.
- Move files using `mv`.
- Rename files and directories with `mv`.

These commands are essential for organizing and maintaining Linux projects.

---

# 11. Hands-On Lab

Complete the following tasks.

### Exercise 1

Create a practice directory.

```bash
mkdir FilePractice
cd FilePractice
```

---

### Exercise 2

Create two files.

```bash
touch report.txt notes.txt
```

---

### Exercise 3

Create a copy of `report.txt`.

Name it:

```text
report-backup.txt
```

---

### Exercise 4

Create a directory named:

```text
Archive
```

Move `notes.txt` into it.

---

### Exercise 5

Rename:

```text
report.txt
```

to

```text
final-report.txt
```

---

### Exercise 6

Copy the `Archive` directory to a new directory named:

```text
Archive-Backup
```

Remember to use the correct option when copying directories.

---

# 12. Challenge Project

Build the following project structure.

```text
linux-practice
├── backups
├── documents
│   ├── notes.txt
│   ├── report.txt
│   └── report-backup.txt
├── images
└── README.md
```

Requirements:

1. Create every directory.
2. Create every file.
3. Copy `report.txt` to `report-backup.txt`.
4. Move `notes.txt` into the `documents` directory if needed.
5. Verify the final structure with `ls`.

---

# 13. Interview Corner

### Question 1

What is the difference between `cp` and `mv`?

### Question 2

Why does copying a directory require the `-r` option?

### Question 3

How can you rename a file without creating a duplicate?

### Question 4

Why is creating backups considered good engineering practice?

---

# 14. Knowledge Check

1. Which command copies files?
2. Which command moves files?
3. Which command renames files?
4. What does `cp -r` do?
5. What happens to the original file after using `mv`?

---

# 15. Related Lessons

- Lesson 04 – Creating Files and Directories
- Lesson 06 – Deleting Files and Directories Safely

