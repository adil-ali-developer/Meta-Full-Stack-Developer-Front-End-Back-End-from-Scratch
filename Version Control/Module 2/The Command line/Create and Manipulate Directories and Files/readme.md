# Create and Manipulate Directories and Files Lab

## Introduction

Efficiently organizing files and directories is a key skill for developers. The command line provides tools for creating and managing directory structures so you can set up projects and handle files programmatically.

In this lab, you will create a directory structure with nested directories and files while practicing basic file operations.

## Goal

Create and manipulate a directory structure containing files using command-line commands.

## Objectives

- Create a working directory named `lab`.
- Create subdirectories named `dir1` and `dir2` inside `lab`.
- Create, move, and inspect files across directories and subdirectories.

## Instructions

### 1. Open a terminal

Open the terminal by navigating to **Terminal** and selecting **New Terminal**.

### 2. Create the `lab` directory

```bash
mkdir lab
```

### 3. Enter the `lab` directory

```bash
cd lab
```

### 4. Create `file1.txt`

```bash
touch file1.txt
```

### 5. Create `dir1`

```bash
mkdir dir1
```

### 6. Move `file1.txt` into `dir1`

```bash
mv file1.txt dir1/
```

### 7. Create `file2.txt`

```bash
touch file2.txt
```

### 8. Create `dir2` and nested `dir3`

```bash
mkdir -p dir2/dir3
```

### 9. Move `file2.txt` into `dir3`

```bash
mv file2.txt dir2/dir3/
```

### 10. Create `file3.txt` inside `dir2`

```bash
cd dir2
touch file3.txt
```

### 11. Move `file3.txt` into `lab`

```bash
mv file3.txt ../
```

### 12. Return to `lab`

```bash
cd ..
```

### 13. Inspect `dir1`

```bash
cd dir1
ls -l
```

Examine the number of files and directories listed.

### 14. Inspect `dir2` and `dir3`

Navigate to `dir2`:

```bash
cd ../dir2
ls -l
```

Navigate to `dir3`:

```bash
cd dir3
ls -l
```

## Tips

- Use `cd` to navigate between directories.
- Use `pwd` to confirm your current working directory.
- File and directory names are case-sensitive.
- Items beginning with `d` in `ls -l` output are directories.

## Key Takeaways

| Command | Purpose |
|---|---|
| `mkdir` | Creates directories. |
| `touch` | Creates empty files. |
| `mv` | Moves or renames files and directories. |
| `ls` | Lists directory contents. |

A clear directory structure helps organize files for efficient project management.

## Complete the Lab

Select **Mark as Completed** below the lab. Then return to the main course page and refresh it to synchronize your progress. When completion is reflected, continue to the next item.