# Chapter Review and Capstone Project

> **Chapter:** 3 – The Linux File System
> **Module:** 02 – The Linux File System
> **Difficulty:** 🟡 Beginner–Intermediate
> **Estimated Completion Time:** 2–3 Hours

## Congratulations!

You've completed one of the most important chapters in this handbook.

You now understand more than just where files are stored—you understand **how Linux organizes, protects, and manages information**.

These concepts form the foundation of system administration, software development, cloud computing, and cybersecurity.

Take a moment to appreciate how much you've learned.

---

# 1. Chapter Summary

Throughout this chapter, you explored:

| Lesson | Topic |
|---------|-------|
| 01 | Understanding the Linux File System |
| 02 | The Linux Directory Hierarchy |
| 03 | Understanding Paths |
| 04 | File Permissions |
| 05 | File Ownership |
| 06 | Hard Links vs Symbolic Links |
| 07 | Understanding Inodes |
| 08 | Mount Points |
| 09 | Working with Archives |
| 10 | Working with Compression |

Each lesson builds on the previous one, creating a complete picture of how Linux stores and manages data.

---

# 2. File System Cheat Sheet

## Common Directories

| Directory | Purpose |
|-----------|---------|
| `/` | Root directory |
| `/home` | User files |
| `/etc` | Configuration files |
| `/usr` | Installed applications |
| `/var` | Logs and variable data |
| `/tmp` | Temporary files |
| `/boot` | Boot loader and kernel |
| `/dev` | Device files |
| `/proc` | Kernel and process information |
| `/media` | Removable devices |
| `/mnt` | Temporary mount points |
| `/root` | Home directory of the root user |

---

## Common Commands

| Command | Purpose |
|---------|---------|
| `pwd` | Display current directory |
| `cd` | Change directory |
| `ls -l` | List files with permissions |
| `chmod` | Change permissions |
| `chown` | Change owner |
| `chgrp` | Change group |
| `ln` | Create a hard link |
| `ln -s` | Create a symbolic link |
| `ls -i` | Display inode numbers |
| `stat` | Show detailed metadata |
| `mount` | Display mounted file systems |
| `df -h` | Show disk usage |
| `lsblk` | List storage devices |
| `tar` | Create and extract archives |
| `gzip` | Compress files |
| `gunzip` | Decompress files |

---

# 3. Comprehensive Knowledge Quiz

Answer the following without referring to previous lessons.

1. What is the root directory?
2. What does the `/etc` directory contain?
3. What is stored in `/var`?
4. Why is `/home` important?
5. What is an absolute path?
6. What is a relative path?
7. What does the `~` symbol represent?
8. What does `..` represent?
9. What does the execute permission allow?
10. What is the difference between owner and group?
11. Which command changes permissions?
12. Which command changes ownership?
13. What is the purpose of `chgrp`?
14. What is a hard link?
15. What is a symbolic link?
16. Which type of link points to a pathname?
17. What is an inode?
18. Does an inode store the filename?
19. Which command displays inode numbers?
20. What is a mount point?
21. Which command lists mounted storage?
22. Which command displays storage devices?
23. What is an archive?
24. What command creates a `.tar` archive?
25. Does `tar` compress files by itself?
26. What does `gzip` do?
27. Which compression tool generally produces the smallest files?
28. What is the purpose of `df -h`?
29. Why should `chmod 777` be avoided?
30. Why should you inspect archives before extracting them?

If you can answer at least 25 correctly, you've built a solid understanding of the Linux file system.

---

# 4. Troubleshooting Scenarios

## Scenario 1

You try to execute a shell script and receive:

```text
Permission denied
```

Questions:

- What is the first command you should run?
- Which permission might be missing?
- How would you correct it?

---

## Scenario 2

You accidentally deleted a symbolic link.

Questions:

- Did you delete the original file?
- How would you recreate the link?

---

## Scenario 3

A teammate sends you a file named:

```text
backup.tar.gz
```

Questions:

- How would you inspect its contents?
- How would you extract it safely?

---

## Scenario 4

A user reports that a shared document cannot be edited.

Questions:

- Which command would you use to inspect permissions?
- Which command would you use to inspect ownership?
- How would you determine whether the issue is permissions or ownership?

---

# 5. Capstone Project

## Project: Organize a Development Server

Create the following directory structure:

```text
development-server
├── apps
│   ├── frontend
│   ├── backend
│   └── api
├── backups
├── configs
├── logs
├── scripts
├── shared
└── users
```

### Tasks

1. Create every directory.
2. Create placeholder files:

```text
README.md
deploy.sh
server.log
config.yaml
```

3. Set appropriate permissions.

4. Create a symbolic link from:

```text
shared/latest-log
```

to:

```text
logs/server.log
```

5. Display inode numbers.

6. Archive the project.

7. Compress the archive using gzip.

8. Extract the archive into another directory.

9. Compare the restored project with the original.

10. Document every command you used.

---

# 6. Practical Administration Lab

Complete the following tasks on your practice environment.

## Permissions

Assign:

| File | Permission |
|------|------------|
| README.md | 644 |
| deploy.sh | 755 |
| config.yaml | 640 |

Verify using:

```bash
ls -l
```

---

## Ownership

View ownership:

```bash
ls -l
```

If you have administrator privileges, assign an appropriate owner and group to one practice file.

---

## Links

Create:

- One hard link
- One symbolic link

Record the differences.

---

## Archives

Archive your project.

```bash
tar -cvf project.tar development-server/
```

---

## Compression

Compress it.

```bash
gzip project.tar
```

Restore it and verify all files exist.

---

# 7. Best Practices

As you continue learning Linux, remember these habits:

1. Keep personal files in your home directory.
2. Verify your current directory before running destructive commands.
3. Apply the principle of least privilege.
4. Use symbolic links when flexibility is required.
5. Inspect archives before extracting them.
6. Create backups before making major system changes.
7. Read command documentation with `man` or `--help`.
8. Avoid using `sudo` unless it's necessary.
9. Organize projects with a consistent directory structure.
10. Practice regularly.

---

# 8. Glossary

| Term | Definition |
|------|------------|
| Archive | A file containing multiple files and directories |
| Compression | Reducing file size |
| Directory | A container used to organize files |
| Hard Link | Another directory entry pointing to the same inode |
| Inode | Metadata describing a file |
| Mount Point | A directory where another file system is attached |
| Owner | User responsible for a file |
| Path | The location of a file or directory |
| Permission | Rules controlling access to files |
| Root Directory | The top of the Linux file system |
| Symbolic Link | A file that points to another path |

---

# 9. Chapter Completion Checklist

Before moving on, confirm that you can confidently:

- Explain the Linux file system hierarchy.
- Navigate using absolute and relative paths.
- Read and modify file permissions.
- Understand file ownership and groups.
- Create hard links and symbolic links.
- Explain what an inode is.
- Understand how mount points work.
- Create and extract archives.
- Compress and decompress files.
- Troubleshoot common file system issues.

If you can complete every item on this checklist, you're ready for the next chapter.

---

# 10. What's Next?

In Chapter 4, you'll move from managing files to managing **software and processes**.

You'll learn how Linux runs programs, installs applications, manages packages, monitors processes, and controls services.

These skills are essential for developers, system administrators, and DevOps engineers.

---

# Final Thoughts

The Linux file system is one of the operating system's greatest strengths.

It is logical, consistent, and designed to scale from a single laptop to thousands of servers.

Mastering it gives you a strong foundation for everything that comes next.

Congratulations on completing Chapter 3!

