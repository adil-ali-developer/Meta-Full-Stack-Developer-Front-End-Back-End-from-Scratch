# Module 2 Command Line Quiz

This README summarizes the command-line concepts covered in the Module 2 quiz.

## 1. Print the Current Directory

Use `pwd` to print the full path of the current working directory.

```bash
pwd
```

## 2. Search for Text Patterns

Use `grep` to search for text patterns in files or command output.

```bash
grep "pattern" filename
```

## 3. Standard I/O Streams

The standard input and output streams are:

- `stdin` (`0`) - standard input
- `stdout` (`1`) - standard output
- `stderr` (`2`) - standard error

## 4. Pipes

A pipe (`|`) sends the output of one command to another command as input.

```bash
ls | grep ".txt"
```

## 5. List Files and Directories

Use `ls` to list the files and directories in the current working directory.

```bash
ls
```

## 6. Move Files or Directories

Use `mv` to move or rename a file or directory.

```bash
mv source destination
```

## 7. Command Flags

Flags modify or extend command behavior. They commonly begin with `-` or `--`.

```bash
ls -l
```

## 8. Command-Line Benefits

The command line can help you:

- Perform tasks quickly
- Automate repetitive work with scripts
- Access and control remote servers

## 9. Create and Run a Bash Script

Example workflow:

```bash
vim testshell.sh
chmod +x testshell.sh
./testshell.sh
```

- `vim` creates or edits the script.
- `chmod` changes file permissions and makes the script executable.
- `./testshell.sh` runs the script.

## 10. Create an Empty File

Use `touch` to create a new empty file or update a file's timestamp.

```bash
touch filename
```
