# Understanding Paths

> **Chapter:** 3 – The Linux File System
> **Module:** 02 – The Linux File System
> **Lesson:** 03
> **Difficulty:** 🟢 Beginner
> **Estimated Reading Time:** 45–55 Minutes

## Introduction

Imagine giving someone directions to your house.

You could say:

> "Walk three blocks, turn left, then take the second right."

Or you could provide the complete address.

Both methods help someone reach the same destination.

Linux paths work in a similar way.

Sometimes you provide the complete location of a file.

Other times, you describe its location relative to where you currently are.

Understanding paths is one of the most important skills in Linux because almost every command works with files and directories.

> [!IMPORTANT]
> If you understand paths, you'll understand how Linux finds files.

---

# 1. Learning Objectives

After completing this lesson, you should be able to:

1. Explain what a path is.
2. Differentiate between absolute and relative paths.
3. Use the special symbols `.`, `..`, and `~`.
4. Predict how Linux resolves paths.
5. Write commands using paths confidently.

---

# 2. Quick Reference

| Symbol | Meaning |
|---------|---------|
| `/` | Root directory |
| `.` | Current directory |
| `..` | Parent directory |
| `~` | Home directory |
| `/home/user/file.txt` | Absolute path |
| `Documents/file.txt` | Relative path |

---

# 3. What Is a Path?

A **path** tells Linux where a file or directory is located.

Think of it as an address.

Without an address, Linux has no way of knowing which file you mean.

Example:

```text
/home/pinchase/Documents/linux-notes.md
```

This path tells Linux exactly where to find the file.

---

# 4. Absolute Paths

An **absolute path** always starts from the root directory.

Every absolute path begins with:

```text
/
```

Example:

```text
/home/pinchase/Documents/report.pdf
```

No matter where you are in the file system, this path always points to the same location.

### Characteristics

- Starts with `/`
- Always refers to the same location
- Unaffected by your current directory

Example:

```bash
cat /home/pinchase/Documents/notes.txt
```

---

# 5. Relative Paths

A **relative path** starts from your current location.

Suppose your current directory is:

```text
/home/pinchase
```

You can access:

```text
Documents/notes.txt
```

instead of writing:

```text
/home/pinchase/Documents/notes.txt
```

Linux automatically starts from your current directory.

### Characteristics

- Does not start with `/`
- Depends on where you currently are
- Often shorter and easier to type

---

# 6. The Current Directory (`.`)

The single dot (`.`) represents your current directory.

Suppose you're in:

```text
/home/pinchase/projects
```

Then:

```text
.
```

means:

```text
/home/pinchase/projects
```

Example:

```bash
find . -name "*.md"
```

This tells Linux to search from the current directory.

---

# 7. The Parent Directory (`..`)

The double dot (`..`) represents the parent of your current directory.

If you're here:

```text
/home/pinchase/projects
```

Then:

```text
..
```

refers to:

```text
/home/pinchase
```

Example:

```bash
cd ..
```

This moves you up one level.

You can combine parent references:

```bash
cd ../..
```

This moves up two levels.

---

# 8. The Home Directory (`~`)

The tilde (`~`) is a shortcut to your home directory.

For example:

```text
~
```

may represent:

```text
/home/pinchase
```

depending on your username.

Example:

```bash
cd ~
```

This returns you to your home directory from almost anywhere.

You can also combine it with other paths:

```bash
cd ~/Documents
```

---

# 9. Visualizing Paths

Suppose the file system looks like this:

```text
/
└── home
    └── pinchase
        ├── Documents
        │   └── notes.txt
        ├── Downloads
        └── Projects
```

If you're currently in:

```text
/home/pinchase
```

Then:

| Path | Type |
|------|------|
| `/home/pinchase/Documents/notes.txt` | Absolute |
| `Documents/notes.txt` | Relative |
| `~/Documents/notes.txt` | Home shortcut |

All three point to the same file.

---

# 10. Path Resolution

When Linux receives a path, it determines where to begin.

If the path starts with:

```text
/
```

Linux starts from the root.

If it starts with:

```text
~
```

Linux starts from your home directory.

If it starts with anything else, Linux assumes it's relative to your current directory.

Understanding this process helps explain why some commands work while others return:

```text
No such file or directory
```

---

# 11. Think Like an Engineer

Suppose you're writing a shell script.

Using absolute paths ensures the script behaves consistently no matter where it's run.

Using relative paths makes a project easier to move between computers because it doesn't depend on a fixed location.

Choosing the right type of path depends on the situation.

---

# 12. Common Beginner Mistakes

### Mistake 1

Forgetting the leading `/` in an absolute path.

Example:

```text
home/pinchase/Documents
```

This is **not** an absolute path.

Correct:

```text
/home/pinchase/Documents
```

---

### Mistake 2

Using a relative path from the wrong directory.

Before running commands, check your location:

```bash
pwd
```

---

### Mistake 3

Confusing `/root` with the root directory (`/`).

Remember:

- `/` is the top of the file system.
- `/root` is the administrator's home directory.

---

# 13. Summary

You learned how Linux identifies file locations using paths.

Specifically, you learned:

- What a path is.
- The difference between absolute and relative paths.
- The meaning of `.`, `..`, and `~`.
- How Linux resolves paths.

These concepts are used in nearly every Linux command.

---

# 14. Hands-On Lab

Practice navigating with paths.

### Exercise 1

Display your current directory.

```bash
pwd
```

---

### Exercise 2

Move to your home directory.

```bash
cd ~
```

---

### Exercise 3

Move into the Documents directory (if it exists).

```bash
cd ~/Documents
```

---

### Exercise 4

Return to the parent directory.

```bash
cd ..
```

---

### Exercise 5

Return to the root directory.

```bash
cd /
```

---

### Exercise 6

Return to your home directory using only the tilde shortcut.

```bash
cd ~
```

---

# 15. Challenge Project

Create the following structure inside your home directory:

```text
practice-paths
├── projects
│   ├── python
│   ├── web
│   └── linux
└── notes
```

Complete these tasks:

1. Navigate using absolute paths.
2. Navigate using relative paths.
3. Return to your home directory with `~`.
4. Move up two directory levels using `..`.
5. Confirm your location with `pwd` after each step.

---

# 16. Interview Corner

1. What is the difference between an absolute and a relative path?
2. What does `.` represent?
3. What does `..` represent?
4. What does `~` represent?
5. Why are absolute paths useful in scripts?

---

# 17. Knowledge Check

1. Which symbol represents the root directory?
2. Which symbol represents your current directory?
3. Which symbol takes you to your home directory?
4. Does an absolute path depend on your current location?
5. Why is `pwd` useful when working with relative paths?

---

# 18. Related Lessons

- Lesson 02 – The Linux Directory Hierarchy
- Lesson 04 – File Permissions
- Lesson 05 – File Ownership

