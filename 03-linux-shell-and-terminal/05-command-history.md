# Command History

> **Chapter:** 4 – Linux Shell and Terminal
> **Module:** 03 – Linux Shell and Terminal
> **Lesson:** 05
> **Difficulty:** 🟢 Beginner
> **Estimated Reading Time:** 50–65 Minutes

## Introduction

Imagine typing a command that is over 100 characters long.

A few minutes later, you need to run it again.

Would you type everything from scratch?

Thankfully, Bash remembers the commands you execute.

This feature is called **Command History**.

Command history improves productivity, reduces typing errors, and helps you recall commands you've already used.

Professional Linux users rely on it every day.

> [!IMPORTANT]
> Efficient Linux users rarely type the same command twice.

---

# 1. Learning Objectives

After completing this lesson, you should be able to:

1. View command history.
2. Re-run previous commands.
3. Search command history.
4. Clear history when necessary.
5. Understand where Bash stores history.

---

# 2. Quick Reference

| Command | Purpose |
|---------|---------|
| `history` | Display command history |
| `!!` | Run the previous command |
| `!25` | Run command number 25 |
| `!git` | Run the most recent command beginning with `git` |
| `history -c` | Clear the current session history |

---

# 3. What Is Command History?

Every command you execute is recorded by Bash.

When you close your shell, these commands are typically saved to a history file.

This allows you to:

- Repeat commands.
- Search previous work.
- Build on earlier commands.
- Save time.

---

# 4. Viewing History

Run:

```bash
history
```

### Expected Output

```text
1  pwd
2  ls
3  cd Documents
4  mkdir projects
5  history
```

Each command is assigned a history number.

---

# 5. Repeating Commands

Run the previous command:

```bash
!!
```

Example:

```bash
$ pwd
/home/pinchase

$ !!
pwd

/home/pinchase
```

Run a specific command:

```bash
!3
```

Bash executes command number three.

---

# 6. Searching History

Instead of scrolling through hundreds of commands, press:

```text
Ctrl + R
```

Type part of a previous command.

Example:

```text
(reverse-i-search)`git':
git status
```

Press **Enter** to execute it.

Press **Ctrl + R** again to cycle through older matches.

---

# 7. History File

Your history is usually stored in:

```text
~/.bash_history
```

View it with:

```bash
cat ~/.bash_history
```

This file is updated when your shell session ends.

---

# 8. Clearing History

Clear the current session:

```bash
history -c
```

Clear the history file:

```bash
history -w
```

> **Note:** The exact behavior depends on your Bash configuration.

---

# 9. In the Real World

Developers use history to:

- Repeat build commands.
- Re-run Git operations.
- Recall package installation commands.
- Find previous debugging steps.

System administrators use history to:

- Repeat maintenance tasks.
- Review recently executed commands.
- Troubleshoot recurring issues.

---

# 10. Think Like an Engineer

Command history is your command-line memory.

Instead of memorizing every command, learn how to retrieve what you've already done.

Efficiency comes from using your tools well—not from typing faster.

---

# 11. Security Insight

> [!CAUTION]
> Avoid typing passwords directly into commands. Commands entered into the shell may be stored in your history file unless the application handles input securely.

---

# 12. Common Beginner Mistakes

### Mistake 1

Typing long commands repeatedly instead of using history.

### Mistake 2

Running `!!` without remembering what the previous command was.

### Mistake 3

Assuming deleted history cannot be recovered if it has already been written elsewhere or logged by other systems.

---

# 13. Summary

You learned:

- How Bash stores command history.
- How to repeat previous commands.
- How to search history.
- Where history is stored.
- When to clear history.

---

# 14. Hands-On Lab

Run:

```bash
pwd
```

```bash
ls
```

```bash
date
```

Display your history:

```bash
history
```

Use:

```bash
!!
```

Press:

```text
Ctrl + R
```

Search for one of your previous commands.

---

# 15. Challenge Project

Perform ten different Linux commands.

Then:

1. Display your history.
2. Re-run the fifth command.
3. Search for one command using `Ctrl + R`.
4. Identify the location of your history file.

---

# 16. Interview Corner

1. What command displays command history?
2. What does `!!` do?
3. How do you search command history?
4. Where is Bash history commonly stored?
5. Why is command history useful?

---

# 17. Knowledge Check

1. Which command lists previous commands?
2. Which shortcut searches history?
3. What does `!25` do?
4. Where is Bash history saved?
5. Why should sensitive information not be entered directly into commands?

---

# 18. Further Reading

- `man history`
- `man bash`

---

# 19. Related Lessons

- Lesson 04 – Getting Help
- Lesson 06 – Input and Output Redirection

