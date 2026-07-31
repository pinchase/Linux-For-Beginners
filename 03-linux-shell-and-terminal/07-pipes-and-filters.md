# Pipes and Filters

> **Chapter:** 4 – Linux Shell and Terminal
> **Module:** 03 – Linux Shell and Terminal
> **Lesson:** 07
> **Difficulty:** 🟡 Intermediate
> **Estimated Reading Time:** 75–90 Minutes

## Introduction

Imagine you have a factory.

One machine cuts wood.

Another sands it.

Another paints it.

Another packages it.

Instead of building one giant machine that does everything, you connect several specialized machines together.

Linux follows exactly the same philosophy.

Each command performs one specific task.

Pipes allow the output of one command to become the input of another, creating powerful workflows from simple building blocks.

This philosophy has been at the heart of Unix and Linux for decades.

> [!IMPORTANT]
> A pipe (`|`) connects commands together by sending the output of one command directly into another command's input.

---

# 1. Learning Objectives

After completing this lesson, you should be able to:

1. Explain what a pipe is.
2. Understand how data flows between commands.
3. Use common filter commands.
4. Chain multiple commands together.
5. Build efficient command-line workflows.

---

# 2. Quick Reference

| Symbol/Command | Purpose |
|---------------|---------|
| `|` | Pipe output into another command |
| `sort` | Sort lines alphabetically or numerically |
| `uniq` | Remove adjacent duplicate lines |
| `wc` | Count lines, words, and characters |
| `head` | Display the beginning of a file |
| `tail` | Display the end of a file |
| `grep` | Search for matching text |

---

# 3. What Is a Pipe?

A pipe transfers the standard output of one command to the standard input of another.

General syntax:

```text
command1 | command2
```

Instead of displaying the output on the screen, Linux passes it directly to the next command.

---

# 4. Your First Pipe

Command:

```bash
ls | wc -l
```

### 🧩 Command Breakdown

| Part | Purpose |
|------|---------|
| `ls` | Lists directory contents |
| `|` | Sends output to another command |
| `wc -l` | Counts the number of lines |

### Expected Output

```text
12
```

If there are twelve entries in the directory, the output will be `12`.

---

# 5. Filtering Text with grep

Suppose you only want to display Markdown files.

Command:

```bash
ls | grep ".md"
```

### Expected Output

```text
README.md
notes.md
linux-guide.md
```

`grep` filters the input and displays only matching lines.

---

# 6. Sorting Data

Command:

```bash
ls | sort
```

This sorts directory entries alphabetically.

Reverse order:

```bash
ls | sort -r
```

---

# 7. Removing Duplicates

Suppose a file contains:

```text
apple
banana
banana
banana
grape
orange
orange
```

Command:

```bash
sort fruits.txt | uniq
```

### Expected Output

```text
apple
banana
grape
orange
```

> **Note:** `uniq` removes only adjacent duplicate lines. Sorting first ensures identical entries are grouped together.

---

# 8. Viewing the Beginning or End

Display the first five lines:

```bash
cat notes.txt | head -5
```

Display the last five lines:

```bash
cat notes.txt | tail -5
```

Although this works, many commands (including `head` and `tail`) can read files directly:

```bash
head -5 notes.txt
tail -5 notes.txt
```

Understanding both approaches helps you recognize pipelines in scripts.

---

# 9. Counting Words and Lines

Count lines:

```bash
cat notes.txt | wc -l
```

Count words:

```bash
cat notes.txt | wc -w
```

Count characters:

```bash
cat notes.txt | wc -m
```

---

# 10. Chaining Multiple Commands

Pipes are not limited to two commands.

Example:

```bash
ls | grep ".md" | sort | wc -l
```

### 🧩 Command Breakdown

| Step | Action |
|------|--------|
| `ls` | List files |
| `grep ".md"` | Keep Markdown files |
| `sort` | Sort alphabetically |
| `wc -l` | Count matching files |

Each command receives input from the previous command and passes output to the next.

---

# 11. In the Real World

Developers use pipes to:

- Search source code.
- Count files.
- Filter logs.
- Analyze test results.

System administrators use them to:

- Inspect log files.
- Monitor running processes.
- Analyze disk usage.
- Search configuration files.

Many automation scripts rely heavily on pipelines.

---

# 12. Think Like an Engineer

Instead of writing one massive program, combine simple tools.

One tool generates data.

Another filters it.

Another sorts it.

Another counts it.

This modular approach is one of the defining strengths of Unix-like systems.

---

# 13. Security Insight

> [!CAUTION]
> Pipelines process data exactly as it is received. Before piping commands that modify files or systems, verify the output of earlier stages to avoid unintended changes.

---

# 14. Common Beginner Mistakes

### Mistake 1

Confusing the pipe symbol (`|`) with the logical OR operator (`||`).

### Mistake 2

Expecting `uniq` to remove non-adjacent duplicates without sorting first.

### Mistake 3

Building long pipelines without testing each command individually.

---

# 15. Summary

You learned:

- What pipes are.
- How data flows between commands.
- How to use common filter commands.
- How to chain multiple commands.
- Why pipelines are central to Linux.

---

# 16. Hands-On Lab

Create a practice file:

```bash
printf "orange\napple\nbanana\nbanana\ngrape\n" > fruits.txt
```

Sort it:

```bash
sort fruits.txt
```

Remove duplicates:

```bash
sort fruits.txt | uniq
```

Count the entries:

```bash
sort fruits.txt | uniq | wc -l
```

Search for one fruit:

```bash
cat fruits.txt | grep banana
```

---

# 17. Mini Project

Create a directory containing at least ten files, including several Markdown files.

Use pipelines to answer:

1. How many files are in the directory?
2. How many Markdown files exist?
3. Which file appears first alphabetically?
4. Which file appears last alphabetically?
5. How many unique filenames remain after sorting (if duplicates are present in a generated list)?

Document each command and explain what every stage of the pipeline does.

---

# 18. Interview Corner

1. What is a pipe?
2. What symbol represents a pipe?
3. Why are pipelines useful?
4. What does `grep` do?
5. Why is `sort` commonly used before `uniq`?

---

# 19. Knowledge Check

1. Which symbol connects commands?
2. Which command searches text?
3. Which command counts lines?
4. Which command displays the first lines of output?
5. Why are pipes considered a core Unix feature?

---

# 20. Further Reading

- `man grep`
- `man sort`
- `man uniq`
- `man wc`
- `man head`
- `man tail`

---

# 21. Related Lessons

- Lesson 06 – Input and Output Redirection
- Lesson 08 – Command Substitution

