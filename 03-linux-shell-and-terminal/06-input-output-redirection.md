# Input and Output Redirection

> **Chapter:** 4 – Linux Shell and Terminal
> **Module:** 03 – Linux Shell and Terminal
> **Lesson:** 06
> **Difficulty:** 🟡 Intermediate
> **Estimated Reading Time:** 70–90 Minutes

## Introduction

Most beginners think commands simply display text on the screen.

In reality, every Linux command works with **streams** of data.

A command can:

- Receive input.
- Produce output.
- Report errors.

Linux allows you to redirect these streams to files or other commands.

This is one of the features that makes the shell so powerful.

> [!IMPORTANT]
> In Linux, almost everything is treated as a stream of data.

---

# 1. Learning Objectives

After completing this lesson, you should be able to:

1. Explain standard input, output, and error.
2. Redirect output to files.
3. Append output.
4. Redirect errors.
5. Combine output and error streams.

---

# 2. Quick Reference

| Symbol | Meaning |
|---------|---------|
| `>` | Redirect output (overwrite) |
| `>>` | Redirect output (append) |
| `<` | Redirect input |
| `2>` | Redirect standard error |
| `&>` | Redirect both output and error (Bash) |

---

# 3. Standard Streams

Every command has three standard streams.

| Stream | Number | Purpose |
|---------|--------|---------|
| Standard Input | 0 | Receives data |
| Standard Output | 1 | Normal output |
| Standard Error | 2 | Error messages |

Think of them as three separate communication channels.

---

# 4. Redirecting Output

### Command

```bash
echo "Hello Linux" > notes.txt
```

### Why it Works

The `>` operator sends standard output to a file.

If the file exists, it is overwritten.

### Expected Output

The terminal shows nothing.

Check the file:

```bash
cat notes.txt
```

Output:

```text
Hello Linux
```

---

# 5. Appending Output

Instead of replacing the file:

```bash
echo "Second line" >> notes.txt
```

### Expected Output

```text
Hello Linux
Second line
```

---

# 6. Redirecting Errors

Example:

```bash
ls missing-directory
```

Expected output:

```text
ls: cannot access 'missing-directory': No such file or directory
```

Save the error:

```bash
ls missing-directory 2> errors.txt
```

Now inspect:

```bash
cat errors.txt
```

---

# 7. Redirecting Both Output and Errors

Example:

```bash
command &> output.log
```

Both successful output and error messages are written to the same file.

---

# 8. Input Redirection

Instead of typing input manually:

```bash
sort < names.txt
```

The command reads its input from `names.txt`.

---

# 9. In the Real World

Developers redirect output to:

- Build logs.
- Test reports.
- Deployment logs.

System administrators redirect output to:

- Backup logs.
- Error reports.
- Scheduled job results.

Logging command output makes troubleshooting much easier.

---

# 10. Think Like an Engineer

Imagine water flowing through pipes.

Instead of letting it spill onto the floor, you guide it into a container.

Redirection works the same way—it directs data where you want it to go.

---

# 11. Security Insight

> [!CAUTION]
> Using `>` overwrites the destination file without prompting. Verify the filename before running the command, especially when working with important data.

---

# 12. Common Beginner Mistakes

### Mistake 1

Using `>` when `>>` was intended.

### Mistake 2

Forgetting that errors are separate from standard output.

### Mistake 3

Assuming redirected output is still visible in the terminal.

---

# 13. Summary

You learned:

- The three standard streams.
- How to redirect output.
- How to append data.
- How to redirect errors.
- How to redirect input.

---

# 14. Hands-On Lab

Create a file:

```bash
echo "Linux" > practice.txt
```

Append another line:

```bash
echo "Shell" >> practice.txt
```

View the file:

```bash
cat practice.txt
```

Generate an error:

```bash
ls missing-folder 2> error.log
```

Inspect the log:

```bash
cat error.log
```

---

# 15. Challenge Project

Create a script that produces both normal output and an intentional error.

Capture:

1. Output only.
2. Errors only.
3. Both streams together.

Compare the resulting files.

---

# 16. Interview Corner

1. What are the three standard streams?
2. What does `>` do?
3. What is the difference between `>` and `>>`?
4. How do you redirect standard error?
5. Why are logs important?

---

# 17. Knowledge Check

1. Which stream has file descriptor `1`?
2. Which symbol appends to a file?
3. Which symbol redirects standard error?
4. Which stream carries error messages?
5. Why is redirection useful?

---

# 18. Further Reading

- `man bash`
- `help redirection`

---

# 19. Related Lessons

- Lesson 05 – Command History
- Lesson 07 – Pipes and Filters

