# File Ownership

> **Chapter:** 3 – The Linux File System
> **Module:** 02 – The Linux File System
> **Lesson:** 05
> **Difficulty:** 🟡 Beginner–Intermediate
> **Estimated Reading Time:** 50–60 Minutes

## Introduction

Permissions determine **what** users can do.

Ownership determines **who** those permissions apply to.

Every file and directory in Linux has an owner and a group. Together with permissions, ownership forms the core of Linux's security model.

If you've ever wondered why one user can edit a file while another receives a **Permission denied** error, ownership is often the answer.

> [!IMPORTANT]
> Linux checks ownership before deciding whether permissions allow an action.

---

# 1. Learning Objectives

After completing this lesson, you should be able to:

1. Explain file ownership.
2. Identify owners and groups.
3. View ownership information.
4. Change ownership using `chown`.
5. Change groups using `chgrp`.
6. Understand when ownership changes are appropriate.

---

# 2. Quick Reference

| Command | Purpose | Example |
|---------|---------|---------|
| `ls -l` | View ownership | `ls -l` |
| `chown` | Change owner | `sudo chown alice report.txt` |
| `chgrp` | Change group | `sudo chgrp developers report.txt` |
| `id` | Show current user info | `id` |

---

# 3. Viewing Ownership

Run:

```bash
ls -l
```

Example:

```text
-rw-r--r-- 1 pinchase developers 2048 Jul 19 report.txt
```

Important fields:

```text
Owner: pinchase
Group: developers
```

---

# 4. Owner vs Group

Every file has:

- One owner
- One primary group

The owner usually has the greatest level of control.

The group allows multiple users to share access without giving ownership to everyone.

---

# 5. Viewing Your Identity

Use:

```bash
id
```

Example:

```text
uid=1000(pinchase)
gid=1000(developers)
groups=developers,sudo
```

This displays:

- User ID
- Group ID
- Group memberships

---

# 6. Changing Ownership

Syntax:

```bash
sudo chown username filename
```

Example:

```bash
sudo chown alice report.txt
```

Change both owner and group:

```bash
sudo chown alice:developers report.txt
```

---

# 7. Changing Groups

Use:

```bash
sudo chgrp developers report.txt
```

This changes only the group.

---

# 8. In the Real World

Imagine a development team sharing one project.

Instead of giving every developer full control over every file, administrators assign a shared group.

Example:

```text
Owner: project-admin
Group: developers
```

Each developer belongs to the `developers` group, allowing collaboration while maintaining accountability.

---

# 9. Think Like an Engineer

Ownership is about responsibility.

If a service creates a configuration file, that service should own it.

If a user creates a personal document, that user should own it.

Good ownership practices reduce mistakes and improve security.

---

# 10. Security Insight

> [!CAUTION]
> Avoid changing ownership of system files unless you understand the consequences. Incorrect ownership can prevent applications or even the operating system from functioning correctly.

---

# 11. Common Beginner Mistakes

### Mistake 1

Trying to edit files owned by another user.

### Mistake 2

Confusing ownership with permissions.

### Mistake 3

Using `sudo chown` on entire system directories without understanding the impact.

---

# 12. Summary

You learned:

- What ownership is.
- How owners and groups work.
- How to view ownership.
- How to change owners and groups safely.

Ownership and permissions work together to protect Linux systems.

---

# 13. Hands-On Lab

Create a practice file.

```bash
touch ownership.txt
```

View ownership.

```bash
ls -l ownership.txt
```

Display your account details.

```bash
id
```

If you have permission on a practice machine, change the group of the file and verify the result.

---

# 14. Challenge Project

Create three files:

```text
notes.txt
project.md
backup.sh
```

For each file:

1. View its owner.
2. View its group.
3. Record the information in a Markdown table.

If you have administrator privileges, create a practice user and experiment with changing ownership on test files.

---

# 15. Interview Corner

1. What is file ownership?
2. What is the difference between an owner and a group?
3. What does `chown` do?
4. What does `chgrp` do?
5. Why is ownership important?

---

# 16. Knowledge Check

1. Which command changes ownership?
2. Which command changes a group?
3. Which command displays your user ID?
4. Can a file have multiple owners?
5. Why do Linux groups exist?

---

# 17. Related Lessons

- Lesson 04 – File Permissions
- Lesson 06 – Hard Links vs Symbolic Links

