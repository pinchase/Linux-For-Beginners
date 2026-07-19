# Understanding Mount Points

> **Chapter:** 3 – The Linux File System
> **Module:** 02 – The Linux File System
> **Lesson:** 08
> **Difficulty:** 🟡 Intermediate
> **Estimated Reading Time:** 55–70 Minutes

## Introduction

In Windows, plugging in a USB drive usually creates a new drive letter such as:

```text
E:\
```

Linux takes a different approach.

Instead of assigning drive letters, Linux **mounts** storage devices into the existing directory tree.

This design keeps the file system unified and consistent.

Whether you're accessing your internal SSD, a USB flash drive, another hard disk, or a network share, everything becomes part of the same directory hierarchy.

> [!IMPORTANT]
> In Linux, devices are attached to directories—not assigned drive letters.

---

# 1. Learning Objectives

After completing this lesson, you should be able to:

1. Explain what mounting means.
2. Define a mount point.
3. View mounted file systems.
4. Understand why Linux uses mount points.
5. Recognize common mount locations.

---

# 2. Quick Reference

| Command | Purpose | Example |
|---------|---------|---------|
| `mount` | View mounted file systems | `mount` |
| `df -h` | Show mounted storage usage | `df -h` |
| `lsblk` | List storage devices | `lsblk` |

---

# 3. What Is Mounting?

Mounting is the process of making a storage device accessible by attaching it to a directory.

Example:

```text
/
└── media
    └── pinchase
        └── USB_DRIVE
```

The USB drive becomes part of the Linux file system.

Applications don't need to know whether they're accessing an internal disk or a removable drive—they simply follow the directory path.

---

# 4. What Is a Mount Point?

A mount point is an existing directory where another file system is attached.

For example:

```text
/media/pinchase/USB_DRIVE
```

Everything inside that directory actually comes from the USB drive.

---

# 5. Viewing Mounted File Systems

Display mounted file systems.

```bash
mount
```

Or use a more readable format:

```bash
df -h
```

This shows:

- Mounted file systems
- Size
- Used space
- Available space
- Mount point

---

# 6. Viewing Storage Devices

Use:

```bash
lsblk
```

Example output:

```text
sda
├── sda1
├── sda2
└── sda3

sdb
└── sdb1
```

This displays disks and partitions in a tree structure.

---

# 7. Common Mount Points

| Directory | Purpose |
|-----------|---------|
| `/` | Root file system |
| `/boot` | Boot partition (on some systems) |
| `/home` | User data (sometimes separate) |
| `/media` | Automatically mounted removable devices |
| `/mnt` | Temporary manual mounts |

---

# 8. In the Real World

On production servers, administrators often use separate file systems for:

- `/home`
- `/var`
- `/boot`
- Database storage
- Backup volumes

This separation improves reliability, security, and storage management.

If one partition fills up, another may continue functioning normally.

---

# 9. Think Like an Engineer

Imagine adding a new room to a house.

Instead of giving it a separate address, you connect it through an existing doorway.

Linux does the same thing.

New storage becomes another branch of the existing directory tree rather than a completely separate location.

---

# 10. Security Insight

> [!CAUTION]
> Before removing a USB drive, ensure it has been safely unmounted. Disconnecting storage while data is still being written can lead to file corruption.

---

# 11. Common Beginner Mistakes

### Mistake 1

Looking for Windows-style drive letters.

Linux uses mount points instead.

---

### Mistake 2

Deleting the mount-point directory without unmounting the file system.

---

### Mistake 3

Confusing storage devices with directories.

The directory is only the access point—the data lives on the mounted device.

---

# 12. Summary

You learned:

- What mounting is.
- What a mount point is.
- How Linux integrates storage into one directory tree.
- How to inspect mounted file systems and storage devices.

---

# 13. Hands-On Lab

View mounted file systems.

```bash
df -h
```

List storage devices.

```bash
lsblk
```

Display mounted file systems.

```bash
mount
```

Compare the information provided by each command.

---

# 14. Challenge Project

Create a comparison table documenting:

- Command
- Purpose
- Key Information Displayed
- When You Would Use It

Include:

- `mount`
- `df -h`
- `lsblk`

---

# 15. Interview Corner

1. What is a mount point?
2. Why doesn't Linux use drive letters?
3. Which command displays storage devices?
4. Which command shows disk usage?
5. Where are USB drives commonly mounted?

---

# 16. Knowledge Check

1. What does mounting mean?
2. Which command lists block devices?
3. Which directory commonly stores removable media?
4. What command displays disk usage?
5. Why are mount points useful?

---

# 17. Related Lessons

- Lesson 07 – Understanding Inodes
- Lesson 09 – Working with Archives

