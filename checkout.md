# Git Checkout (Old) vs New Commands

## Overview

In older versions of Git, the `git checkout` command was used for multiple purposes such as:

- Switching between branches
- Creating new branches
- Restoring files

Because this caused confusion, Git introduced new commands starting from **Git 2.23** to separate these responsibilities.

The new commands are:

- `git switch` → for **branch operations**
- `git restore` → for **restoring files**

---

# 1. Old Command: `git checkout`

## Switch to an existing branch

```bash
git checkout branch-name
```

Example:

```bash
git checkout develop
```

---

## Create a new branch and switch to it

```bash
git checkout -b new-branch-name
```

Example:

```bash
git checkout -b feature-login
```

---

## Restore a file from the last commit

```bash
git checkout -- file-name
```

Example:

```bash
git checkout -- index.html
```

---

# 2. New Commands (Recommended)

Starting from **Git 2.23**, Git introduced clearer commands.

---

# `git switch` (Branch Management)

## Switch to existing branch

```bash
git switch branch-name
```

Example:

```bash
git switch develop
```

---

## Create a new branch and switch to it

```bash
git switch -c new-branch-name
```

Example:

```bash
git switch -c feature-login
```

---

# `git restore` (Restore Files)

## Restore a file to the last committed version

```bash
git restore file-name
```

Example:

```bash
git restore index.html
```

---

# Comparison Table

| Operation              | Old Command              | New Command            |
| ---------------------- | ------------------------ | ---------------------- |
| Switch branch          | `git checkout branch`    | `git switch branch`    |
| Create branch + switch | `git checkout -b branch` | `git switch -c branch` |
| Restore file           | `git checkout -- file`   | `git restore file`     |

---

# Why Git Introduced New Commands

The `checkout` command had **too many responsibilities**, which could confuse beginners.
To improve clarity, Git separated tasks into two commands:

- `git switch` → Only for **branch switching**
- `git restore` → Only for **restoring files**

This makes Git commands **clearer, safer, and easier to learn**.

---

# Recommendation

For modern Git workflows, it is recommended to use:

- `git switch` for branch operations
- `git restore` for restoring files

However, `git checkout` still works and is kept for **backward compatibility**.

---

# Summary

- `git checkout` = old multi-purpose command
- `git switch` = new command for branch switching
- `git restore` = new command for restoring files
- Use the **new commands for better clarity and modern Git practices**
