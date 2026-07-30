# Bash Basics

> **Chapter:** 4 – Linux Shell and Terminal
> **Module:** 03 – Linux Shell and Terminal
> **Lesson:** 02
> **Difficulty:** 🟢 Beginner
> **Estimated Reading Time:** 60–75 Minutes

## Introduction

Throughout this handbook, you'll spend most of your time working with **Bash**.

Bash stands for **Bourne Again SHell**. It is one of the most widely used command-line interpreters in the Linux world.

Bash is more than a place to type commands. It can:

- Execute programs.
- Run scripts.
- Store variables.
- Automate tasks.
- Control system processes.

Learning Bash is like learning the grammar of the Linux command line.

> [!IMPORTANT]
> Mastering Bash means you can use thousands of Linux commands more effectively.

---

# 1. Learning Objectives

After completing this lesson, you should be able to:

1. Explain what Bash is.
2. Identify whether Bash is your current shell.
3. Understand the Bash prompt.
4. Execute simple commands.
5. Exit and restart a Bash session.

---

# 2. Quick Reference

| Command | Purpose |
|---------|---------|
| `echo $SHELL` | Display your default login shell |
| `bash` | Start a new Bash session |
| `exit` | Exit the current shell |
| `clear` | Clear the terminal screen |
| `whoami` | Display the current user |
| `hostname` | Display the computer name |

---

# 3. What Is Bash?

Bash is a shell program that reads commands and executes them.

It is the default shell on many Linux distributions and is available on most UNIX-like systems.

Bash supports:

- Interactive command execution.
- Shell scripting.
- Variables.
- Functions.
- Loops and conditional statements.
- Command history.

---

# 4. Checking Your Current Shell

Display your default login shell:

```bash
echo $SHELL
```

A common result is:

```text
/bin/bash
```

To check the shell currently running:

```bash
ps -p $$
```

This displays information about the active shell process.

---

# 5. Understanding the Bash Prompt

A prompt often looks like:

```text
pinchase@ubuntu:~$
```

Each part has meaning:

| Part | Meaning |
|------|---------|
| `pinchase` | Current user |
| `ubuntu` | Hostname |
| `~` | Current directory (home) |
| `$` | Standard user prompt |

If you see:

```text
#
```

instead of:

```text
$
```

you are operating as the **root** user or within a root shell.

---

# 6. Starting and Exiting Bash

Launch a new Bash session:

```bash
bash
```

Exit the current session:

```bash
exit
```

If you open a nested Bash session, `exit` returns you to the previous one.

---

# 7. Running Simple Commands

Try these:

```bash
whoami
```

```bash
hostname
```

```bash
date
```

```bash
pwd
```

```bash
clear
```

Each command performs one focused task.

---

# 8. In the Real World

Developers use Bash to:

- Build software.
- Run automated tests.
- Start local servers.
- Manage Git repositories.

System administrators use Bash to:

- Automate backups.
- Monitor system health.
- Configure servers.
- Schedule maintenance tasks.

---

# 9. Think Like an Engineer

Treat the Bash prompt as your workspace.

Every command is a conversation with the operating system.

The more precisely you communicate, the more predictable the results.

---

# 10. Security Insight

> [!CAUTION]
> A prompt ending with `#` usually indicates elevated privileges. Be especially careful when executing commands in a root shell, as they can affect the entire system.

---

# 11. Common Beginner Mistakes

### Mistake 1

Confusing the shell prompt with the command itself.

### Mistake 2

Typing the `$` symbol shown in documentation examples.

### Mistake 3

Running unfamiliar commands without reading their documentation.

---

# 12. Summary

You learned:

- What Bash is.
- How to identify your shell.
- How to interpret the Bash prompt.
- How to start and exit Bash sessions.
- Several foundational commands.

---

# 13. Hands-On Lab

Run:

```bash
echo $SHELL
```

```bash
whoami
```

```bash
hostname
```

```bash
pwd
```

Start a nested Bash session:

```bash
bash
```

Then exit it:

```bash
exit
```

---

# 14. Challenge Project

Create a file named:

```text
bash-observations.md
```

Document:

1. Your shell.
2. Your hostname.
3. Your username.
4. Your working directory.
5. The difference between `$` and `#` prompts.

---

# 15. Interview Corner

1. What does Bash stand for?
2. How do you check your default shell?
3. What does the `$` prompt indicate?
4. What does the `#` prompt usually indicate?
5. Which command exits the current shell?

---

# 16. Knowledge Check

1. Which command displays your login shell?
2. Which command starts a new Bash session?
3. Which command exits the shell?
4. What does `~` represent in the prompt?
5. Why is Bash widely used?

---

# 17. Related Lessons

- Lesson 01 – Introduction to the Linux Shell
- Lesson 03 – Command Syntax

