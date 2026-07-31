# Environment Variables

> **Chapter:** 4 – Linux Shell and Terminal
> **Module:** 03 – Linux Shell and Terminal
> **Lesson:** 09
> **Difficulty:** 🟡 Intermediate
> **Estimated Reading Time:** 90–110 Minutes

## Introduction

Have you ever wondered:

- How does Linux know your username?
- How does it know your home directory?
- Why can you type `ls` instead of `/usr/bin/ls`?
- How do applications know where to store configuration files?

The answer is **environment variables**.

Environment variables store information about your current shell session and provide configuration that programs use while they run.

Almost every application on Linux relies on environment variables in some way.

> [!IMPORTANT]
> Environment variables are named values that influence the behavior of the shell and the programs it launches.

---

# 1. Learning Objectives

After completing this lesson, you should be able to:

1. Explain what environment variables are.
2. View existing variables.
3. Create your own variables.
4. Export variables to child processes.
5. Understand the difference between session and persistent variables.
6. Explain the purpose of `$PATH`.

---

# 2. Quick Reference

| Command | Purpose |
|---------|---------|
| `printenv` | Display environment variables |
| `env` | Show the current environment |
| `echo $HOME` | Display the home directory |
| `echo $PATH` | Display executable search paths |
| `export NAME=value` | Export a variable |
| `unset NAME` | Remove a variable |

---

# 3. What Is an Environment Variable?

An environment variable is a **named value** stored by the shell.

Example:

```text
HOME=/home/pinchase
```

Here:

- `HOME` is the variable name.
- `/home/pinchase` is the value.

Programs can read these values while they execute.

---

# 4. Viewing Variables

Display one variable:

```bash
echo $HOME
```

### Expected Output

```text
/home/pinchase
```

Display your username:

```bash
echo $USER
```

Example:

```text
pinchase
```

Display your shell:

```bash
echo $SHELL
```

Example:

```text
/bin/bash
```

Display your current directory:

```bash
echo $PWD
```

---

# 5. Viewing the Entire Environment

Display all exported variables:

```bash
printenv
```

or:

```bash
env
```

Example output:

```text
HOME=/home/pinchase
USER=pinchase
LANG=en_US.UTF-8
SHELL=/bin/bash
PWD=/home/pinchase/projects
PATH=/usr/local/bin:/usr/bin:/bin
```

Your output will vary depending on your system.

---

# 6. Creating Variables

Create a shell variable:

```bash
course="Linux for Beginners"
```

Display it:

```bash
echo $course
```

### Expected Output

```text
Linux for Beginners
```

This variable exists only in the current shell session unless exported.

---

# 7. Exporting Variables

Export the variable:

```bash
export course
```

Or create and export it in one step:

```bash
export PROJECT="linux-handbook"
```

Exported variables are inherited by child processes started from the current shell.

---

# 8. Session vs Persistent Variables

Variables created in the terminal exist only for the current shell session.

If you close the terminal:

```bash
course="Linux"
```

is lost.

To make variables available automatically in future sessions, add them to an appropriate startup file such as:

```text
~/.bashrc
```

or, depending on your login environment:

```text
~/.profile
```

After updating `.bashrc`, reload it without opening a new terminal:

```bash
source ~/.bashrc
```

or:

```bash
. ~/.bashrc
```

---

# 9. Understanding `$PATH`

`PATH` is one of the most important environment variables.

Display it:

```bash
echo $PATH
```

Example:

```text
/usr/local/bin:/usr/bin:/bin:/usr/local/sbin
```

Each directory is separated by a colon (`:`).

When you type:

```bash
ls
```

Bash searches those directories in order until it finds the executable.

---

# 🔍 Under the Hood

Suppose your `PATH` contains:

```text
/usr/local/bin:/usr/bin:/bin
```

When you run:

```bash
python
```

Bash checks:

```text
/usr/local/bin/python
```

If not found:

```text
/usr/bin/python
```

If still not found:

```text
/bin/python
```

If the executable is never found, Bash reports:

```text
command not found
```

This search process happens automatically every time you execute a command without specifying its full path.

---

# 10. Adding a Directory to PATH

Suppose you have custom scripts in:

```text
~/bin
```

Temporarily add it:

```bash
export PATH="$HOME/bin:$PATH"
```

Now Bash searches your personal scripts before the existing directories.

To make the change persistent, add the line to your shell startup file.

---

# 11. Removing Variables

Remove a variable:

```bash
unset course
```

Verify:

```bash
echo $course
```

Expected output:

```text

```

The variable no longer exists in the current shell.

---

# 12. 💡 Pro Tip

Use uppercase names for environment variables:

```bash
PROJECT_NAME
DATABASE_URL
EDITOR
JAVA_HOME
```

Use lowercase names for variables that are local to your own shell scripts.

This convention improves readability and helps distinguish system variables from script variables.

---

# 13. In the Real World

Developers use environment variables to store:

- API endpoints
- Database connection strings
- Application configuration
- Build settings
- Default editors

System administrators use them to configure:

- Search paths
- Locale settings
- Proxy configuration
- Logging behavior
- Service environments

Keeping configuration outside source code makes applications easier to deploy across different environments.

---

# 14. Think Like an Engineer

Instead of embedding configuration directly into a program, keep configuration separate from code.

The same application can then behave differently depending on its environment without changing a single line of source code.

This principle is widely used in modern software engineering and cloud deployments.

---

# 15. Security Insight

> [!CAUTION]
> Avoid storing passwords, API keys, or other sensitive secrets in shell startup files or environment variables on shared systems unless you fully understand the security implications. Environment variables may be visible to processes running under the same user or appear in debugging output.

---

# 16. Common Beginner Mistakes

### Mistake 1

Forgetting the `$` when reading a variable.

### Mistake 2

Adding spaces around the `=` sign.

Incorrect:

```bash
course = Linux
```

Correct:

```bash
course=Linux
```

### Mistake 3

Replacing the entire `PATH` variable instead of extending it.

Incorrect:

```bash
export PATH=/home/pinchase/bin
```

Correct:

```bash
export PATH="$HOME/bin:$PATH"
```

---

# 17. Summary

You learned:

- What environment variables are.
- How to display variables.
- How to create and export variables.
- The difference between session and persistent variables.
- Why `$PATH` is essential.
- How Bash locates executable programs.

---

# 18. Hands-On Lab

Display:

```bash
echo $HOME
```

Display:

```bash
echo $PATH
```

Create:

```bash
course="Linux Handbook"
```

Display it:

```bash
echo $course
```

Export a new variable:

```bash
export PROJECT="linux-course"
```

Verify:

```bash
printenv | grep PROJECT
```

Remove the variable:

```bash
unset PROJECT
```

---

# 19. Challenge Project

Create a custom environment for your practice session.

Tasks:

1. Create variables for:
   - Project name
   - Author
   - Course version
2. Export them.
3. Display all three.
4. Add `~/bin` to your `PATH` temporarily.
5. Verify the updated `PATH`.
6. Document each step and explain why it works.

---

# 20. Interview Corner

1. What is an environment variable?
2. What is the difference between a shell variable and an exported variable?
3. What is the purpose of `$PATH`?
4. Which command removes a variable?
5. Why is `export` important?

---

# 21. Knowledge Check

1. Which command displays all environment variables?
2. What does `$HOME` represent?
3. What happens if a command is not found in any directory listed in `$PATH`?
4. Which file is commonly used to configure Bash for future sessions?
5. Why should you extend `PATH` instead of replacing it?

---

# 22. Further Reading

- `man bash`
- `man env`
- `man printenv`
- `help export`

---

# 23. Related Lessons

- Lesson 08 – Command Substitution
- Lesson 10 – Shell Customization

