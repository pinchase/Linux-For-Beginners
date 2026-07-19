# Working with Archives

> **Chapter:** 3 – The Linux File System
> **Module:** 02 – The Linux File System
> **Lesson:** 09
> **Difficulty:** 🟡 Beginner–Intermediate
> **Estimated Reading Time:** 60–75 Minutes

## Introduction

Imagine you need to send an entire project folder to a teammate.

The folder contains:

- Source code
- Images
- Documentation
- Configuration files

Sending hundreds of individual files would be slow and inconvenient.

Instead, Linux allows you to combine everything into a single **archive**.

An archive groups multiple files and directories into one file while preserving their structure.

One of the most widely used tools for this is **tar**.

> [!IMPORTANT]
> An archive combines files into one package. It does **not** necessarily reduce the file size.

---

# 1. Learning Objectives

After completing this lesson, you should be able to:

1. Explain what an archive is.
2. Create archives with `tar`.
3. Extract archive contents.
4. View archive contents without extracting.
5. Use archives for backups and file transfers.

---

# 2. Quick Reference

| Command | Purpose | Example |
|---------|---------|---------|
| `tar -cvf` | Create archive | `tar -cvf project.tar project/` |
| `tar -xvf` | Extract archive | `tar -xvf project.tar` |
| `tar -tvf` | List archive contents | `tar -tvf project.tar` |

---

# 3. What Is an Archive?

An archive is a single file that contains other files and directories.

Example:

```text
project/
├── src/
├── images/
├── README.md
└── LICENSE
```

becomes:

```text
project.tar
```

The directory structure is preserved.

---

# 4. Creating an Archive

Syntax:

```bash
tar -cvf archive.tar folder/
```

Example:

```bash
tar -cvf website.tar website/
```

Options explained:

| Option | Meaning |
|--------|---------|
| `c` | Create a new archive |
| `v` | Verbose output |
| `f` | Specify archive filename |

---

# 5. Viewing Archive Contents

Before extracting an archive, inspect it.

```bash
tar -tvf website.tar
```

This displays every file stored inside.

---

# 6. Extracting an Archive

Extract using:

```bash
tar -xvf website.tar
```

Options:

| Option | Meaning |
|--------|---------|
| `x` | Extract |
| `v` | Verbose |
| `f` | Archive file |

---

# 7. Extracting to Another Directory

Create a destination:

```bash
mkdir restore
```

Extract into it:

```bash
tar -xvf website.tar -C restore/
```

The `-C` option specifies the target directory.

---

# 8. In the Real World

Archives are used daily for:

- Server backups
- Website deployments
- Sharing project source code
- Packaging software releases
- Migrating data between systems

Many downloadable open-source projects are distributed as `.tar` archives.

---

# 9. Think Like an Engineer

An archive is like packing your belongings into a moving box.

The box keeps everything together and organized.

Whether you move the box across the room or across the world, the contents remain intact.

---

# 10. Security Insight

> [!CAUTION]
> Before extracting an archive from an unknown source, inspect its contents using `tar -tvf`. This helps you verify what will be unpacked and reduces the risk of accidentally extracting unexpected files.

---

# 11. Common Beginner Mistakes

### Mistake 1

Expecting a `.tar` file to be smaller than the original directory.

### Mistake 2

Extracting archives into the wrong directory.

### Mistake 3

Forgetting to inspect an archive before extracting it.

---

# 12. Summary

You learned:

- What archives are.
- How to create archives.
- How to list archive contents.
- How to extract archives.
- Practical uses for archives.

---

# 13. Hands-On Lab

Create a practice directory.

```bash
mkdir project-demo
touch project-demo/index.html
touch project-demo/styles.css
```

Create an archive.

```bash
tar -cvf project-demo.tar project-demo/
```

View the archive.

```bash
tar -tvf project-demo.tar
```

Extract it into a new directory.

```bash
mkdir restore
tar -xvf project-demo.tar -C restore/
```

---

# 14. Challenge Project

Create the following structure:

```text
portfolio
├── assets
├── css
├── js
├── images
├── README.md
└── LICENSE
```

Tasks:

1. Archive the project.
2. Verify its contents.
3. Extract it into a new folder.
4. Compare the original and restored versions.

---

# 15. Interview Corner

1. What is the purpose of an archive?
2. What does the `c` option do?
3. Which option extracts an archive?
4. Why might you list an archive before extracting it?
5. Is a `.tar` archive automatically compressed?

---

# 16. Knowledge Check

1. Which command creates an archive?
2. Which command extracts one?
3. Which option lists archive contents?
4. What does the `f` option specify?
5. What is the difference between an archive and a compressed file?

---

# 17. Related Lessons

- Lesson 08 – Mount Points
- Lesson 10 – Working with Compression

