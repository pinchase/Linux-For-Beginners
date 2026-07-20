# Chapter 3 Cheat Sheet – The Linux File System

> **Chapter:** 3 – The Linux File System
> **Purpose:** A quick-reference guide for the commands and concepts covered in this chapter.
> **Difficulty:** 🟢 Beginner

## Quick Navigation

1. Essential Commands
2. Linux Directory Hierarchy
3. Path Shortcuts
4. File Permissions
5. File Ownership
6. Links
7. Inodes
8. Mount Points
9. Archives
10. Compression
11. Troubleshooting
12. Interview Quick Review

---

# 1. Essential Commands

| Command | Description |
|----------|-------------|
| `pwd` | Print current working directory |
| `ls` | List directory contents |
| `ls -l` | Long listing with permissions |
| `ls -la` | Include hidden files |
| `ls -i` | Show inode numbers |
| `cd` | Change directory |
| `stat file.txt` | Display detailed file information |
| `df -h` | Show disk usage |
| `lsblk` | List storage devices |
| `mount` | Display mounted file systems |

---

# 2. Linux Directory Hierarchy

| Directory | Purpose |
|-----------|---------|
| `/` | Root of the file system |
| `/home` | User home directories |
| `/root` | Home directory for the root user |
| `/etc` | System configuration files |
| `/usr` | Installed applications and utilities |
| `/bin` | Essential user commands |
| `/sbin` | System administration commands |
| `/var` | Logs, caches, and changing data |
| `/tmp` | Temporary files |
| `/boot` | Bootloader and kernel files |
| `/dev` | Device files |
| `/proc` | Virtual process and kernel information |
| `/media` | Automatically mounted removable media |
| `/mnt` | Temporary mount points |

---

# 3. Path Shortcuts

| Symbol | Meaning |
|--------|---------|
| `/` | Root directory |
| `.` | Current directory |
| `..` | Parent directory |
| `~` | Home directory |

Examples:

```bash
cd ~
cd ..
cd /
pwd
```

---

# 4. File Permissions

## Permission Letters

| Letter | Meaning |
|--------|---------|
| `r` | Read |
| `w` | Write |
| `x` | Execute |

## Permission Groups

| Group | Description |
|--------|-------------|
| `u` | Owner (User) |
| `g` | Group |
| `o` | Others |
| `a` | All users |

## Numeric Permissions

| Number | Permission |
|--------|------------|
| 7 | rwx |
| 6 | rw- |
| 5 | r-x |
| 4 | r-- |
| 3 | -wx |
| 2 | -w- |
| 1 | --x |
| 0 | --- |

Common examples:

| Permission | Meaning |
|-----------|---------|
| 644 | Owner can read/write; others read only |
| 755 | Owner has full access; others read/execute |
| 700 | Owner has full access only |
| 600 | Private file for owner |

Examples:

```bash
chmod 755 script.sh
chmod 644 notes.txt
chmod u+x script.sh
chmod g-w report.txt
```

---

# 5. File Ownership

View ownership:

```bash
ls -l
```

Change owner:

```bash
sudo chown alice file.txt
```

Change owner and group:

```bash
sudo chown alice:developers file.txt
```

Change group:

```bash
sudo chgrp developers file.txt
```

Display user information:

```bash
id
```

---

# 6. Links

## Hard Link

```bash
ln original.txt copy.txt
```

## Symbolic Link

```bash
ln -s original.txt shortcut.txt
```

Comparison:

| Feature | Hard Link | Symbolic Link |
|---------|-----------|---------------|
| Shares inode | ✅ | ❌ |
| Crosses file systems | ❌ | ✅ |
| Acts like a shortcut | ❌ | ✅ |
| Survives original rename | ✅ | Depends on path |

---

# 7. Inodes

Show inode numbers:

```bash
ls -i
```

Detailed metadata:

```bash
stat file.txt
```

Remember:

- Filenames point to inodes.
- Inodes store metadata, not filenames.
- Hard links share the same inode.

---

# 8. Mount Points

View mounted file systems:

```bash
mount
```

Show disk usage:

```bash
df -h
```

List block devices:

```bash
lsblk
```

Common mount locations:

- `/`
- `/home`
- `/boot`
- `/media`
- `/mnt`

---

# 9. Archives

Create an archive:

```bash
tar -cvf project.tar project/
```

View contents:

```bash
tar -tvf project.tar
```

Extract:

```bash
tar -xvf project.tar
```

Extract to another directory:

```bash
tar -xvf project.tar -C restore/
```

---

# 10. Compression

Compress:

```bash
gzip backup.tar
bzip2 backup.tar
xz backup.tar
```

Decompress:

```bash
gunzip backup.tar.gz
bunzip2 backup.tar.bz2
unxz backup.tar.xz
```

Create compressed archives:

```bash
tar -czvf backup.tar.gz project/
tar -cjvf backup.tar.bz2 project/
tar -cJvf backup.tar.xz project/
```

Extract compressed archives:

```bash
tar -xzvf backup.tar.gz
tar -xjvf backup.tar.bz2
tar -xJvf backup.tar.xz
```

---

# 11. Troubleshooting

## "Permission denied"

Check:

```bash
ls -l
```

Verify:

- Ownership
- Permissions
- Execute bit (if running a script)

---

## "No such file or directory"

Check:

```bash
pwd
ls
```

Verify the path is correct.

---

## Broken Symbolic Link

Display links:

```bash
ls -l
```

If the target no longer exists, recreate the symbolic link.

---

## Archive Won't Extract

Verify the file type:

```bash
file archive.tar.gz
```

Use the correct extraction command for the compression format.

---

# 12. Interview Quick Review

Be prepared to answer:

1. What is the Linux file system hierarchy?
2. What is the difference between absolute and relative paths?
3. Explain `chmod 755`.
4. What is the difference between `chown` and `chgrp`?
5. What is an inode?
6. What is the difference between a hard link and a symbolic link?
7. What is a mount point?
8. What is the purpose of `tar`?
9. What is the difference between archiving and compression?
10. Why is `chmod 777` discouraged?

---

# Best Practices

- Verify your current directory with `pwd`.
- Use the principle of least privilege.
- Inspect archives before extracting them.
- Avoid unnecessary use of `sudo`.
- Back up important data before making changes.
- Read command documentation using `man` or `--help`.

