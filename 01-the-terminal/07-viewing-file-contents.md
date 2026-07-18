# Viewing File Contents

> **Chapter:** 2 – The Terminal
> **Module:** 01 – The Terminal
> **Lesson:** 07
> **Difficulty:** 🟢 Beginner
> **Estimated Reading Time:** 40–45 Minutes

## Introduction

Creating files is useful.

Moving files is useful.

Deleting files is useful.

But sooner or later, you'll need to answer a simple question:

> **"What's inside this file?"**

Linux provides several commands for viewing file contents.

At first glance they seem similar, but each command solves a different problem.

Some display an entire file.

Others are designed for large log files.

Some allow scrolling.

Others quickly show only the beginning or the end of a file.

By the end of this lesson, you'll know which tool to choose for different situations.

> [!NOTE]
> These commands only read files. They do not modify their contents.

---

# 1. Learning Objectives

After completing this lesson, you should be able to:

1. Display an entire file using `cat`.
2. Read large files using `less`.
3. View the beginning of a file using `head`.
4. View the end of a file using `tail`.
5. Choose the right command for different situations.

---

# 2. Quick Reference

| Command | Purpose | Example |
|---------|---------|---------|
| `cat` | Display entire file | `cat notes.txt` |
| `less` | Read large files | `less log.txt` |
| `head` | Show first lines | `head notes.txt` |
| `tail` | Show last lines | `tail log.txt` |

---

# 3. Command Reference

| Command | Category | Safe | Requires `sudo` |
|----------|----------|------|-----------------|
| `cat` | File Inspection | ✅ Yes | ❌ No |
| `less` | File Inspection | ✅ Yes | ❌ No |
| `head` | File Inspection | ✅ Yes | ❌ No |
| `tail` | File Inspection | ✅ Yes | ❌ No |

---

# 4. Viewing an Entire File with `cat`

The `cat` command displays the complete contents of a file in the terminal.

### Syntax

```bash
cat filename
```

Example:

```bash
cat notes.txt
```

Example output:

```text
Linux is an open-source operating system.

Learning the terminal takes practice.

Commands become easier with repetition.
```

---

## When Should You Use `cat`?

Use `cat` for:

- Small text files
- Configuration files
- README files
- Quick inspections

> [!TIP]
> Avoid using `cat` on very large files. The output may scroll past too quickly to read.

---

# 5. Reading Large Files with `less`

Large files require a different approach.

Instead of displaying everything at once, `less` allows you to scroll through a file.

### Syntax

```bash
less filename
```

Example:

```bash
less system.log
```

Inside `less`:

| Key | Action |
|-----|--------|
| ↑ ↓ | Move one line |
| Space | Next page |
| b | Previous page |
| / | Search |
| q | Quit |

This makes `less` one of the most useful Linux commands for reading documentation and log files.

---

# 6. Viewing the Beginning of a File with `head`

Sometimes you only need the first few lines.

The `head` command displays them.

### Syntax

```bash
head filename
```

Example:

```bash
head notes.txt
```

By default, it displays the first **10 lines**.

---

## Specify the Number of Lines

```bash
head -5 notes.txt
```

Output:

The first five lines of the file.

---

# 7. Viewing the End of a File with `tail`

The `tail` command displays the last part of a file.

### Syntax

```bash
tail filename
```

Example:

```bash
tail system.log
```

By default, it displays the last **10 lines**.

---

## Display a Specific Number of Lines

```bash
tail -20 system.log
```

Shows the last 20 lines.

---

## Monitoring a Growing File

One of the most powerful features of `tail` is the `-f` option.

```bash
tail -f system.log
```

As new lines are added to the file, they appear automatically in the terminal.

This is commonly used for:

- Monitoring server logs
- Watching application output
- Troubleshooting running services

Press **Ctrl + C** to stop following the file.

> [!IMPORTANT]
> `tail -f` is widely used by system administrators and DevOps engineers because it provides a live view of changing log files.

---

# 8. Choosing the Right Command

| Situation | Recommended Command |
|-----------|---------------------|
| Small file | `cat` |
| Large document | `less` |
| Beginning of file | `head` |
| End of file | `tail` |
| Live log monitoring | `tail -f` |

Choosing the right command saves time and improves efficiency.

---

# 9. Think Like an Engineer

Imagine you're investigating a problem on a web server.

A customer reports an error.

Would you read a 5 GB log file from the beginning?

Probably not.

Instead, you'd check the most recent entries.

That's why engineers often use:

```bash
tail -f application.log
```

Understanding the context helps you choose the right tool instead of relying on habit.

---

# 10. Common Beginner Mistakes

### Mistake 1

Using `cat` for extremely large files.

Use `less` instead.

---

### Mistake 2

Closing `less` by closing the terminal.

Simply press:

```text
q
```

---

### Mistake 3

Expecting `head` and `tail` to display the entire file.

They intentionally show only a portion.

---

### Mistake 4

Forgetting to stop `tail -f`.

Press:

```text
Ctrl + C
```

to return to the command prompt.

---

# 11. Summary

You learned four powerful commands for inspecting files.

| Command | Best Use |
|---------|----------|
| `cat` | Small files |
| `less` | Large files |
| `head` | Beginning of files |
| `tail` | End of files |
| `tail -f` | Live monitoring |

Knowing when to use each command is just as important as knowing how to use it.

---

# 12. Hands-On Lab

Create a practice file.

```bash
touch practice.txt
```

Open it in a text editor and add several lines of text.

Now complete these tasks.

### Exercise 1

Display the entire file.

```bash
cat practice.txt
```

---

### Exercise 2

Open it using:

```bash
less practice.txt
```

Practice scrolling and quitting.

---

### Exercise 3

Display only the first five lines.

```bash
head -5 practice.txt
```

---

### Exercise 4

Display only the last three lines.

```bash
tail -3 practice.txt
```

---

# 13. Challenge Project

Create a file named:

```text
linux-journal.txt
```

Add at least **20 lines** of text describing what you've learned so far.

Use the commands from this lesson to:

1. Display the whole file.
2. Read it with `less`.
3. View only the first five lines.
4. View only the last five lines.

Reflect on which command feels most useful for each task.

---

# 14. Interview Corner

### Question 1

What is the difference between `cat` and `less`?

### Question 2

Why would you use `head` instead of `cat`?

### Question 3

When is `tail -f` especially useful?

### Question 4

How do you exit `less`?

---

# 15. Knowledge Check

1. Which command displays an entire file?
2. Which command is best for reading large files?
3. How many lines does `head` show by default?
4. What does `tail -f` do?
5. Which key exits `less`?

---

# 16. Related Lessons

- Lesson 06 – Deleting Files and Directories Safely
- Lesson 08 – Finding Files and Searching Text

