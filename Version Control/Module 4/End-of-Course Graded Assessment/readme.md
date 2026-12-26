# End-of-Course Graded Assessment

This README summarizes the key concepts and commands covered in the Module 4 end-of-course graded assessment for the Version Control course.

## Revision History

Revision history records the changes made to a project over time. It helps teams understand:

- What changed
- When the change occurred
- Who made the change

## Distributed Version Control

A distributed version control system stores the full change history on each user's local system. Developers can work offline and only connect to a remote server when pulling or pushing changes.

## Version Control and Team Development

Version control supports team development by:

- Recording the identity of users who make changes
- Tracking changes across a shared codebase
- Supporting peer review before submitted changes are approved

It does not prevent every merge conflict or replace the need for a shared source of truth.

## Bash Commands

### List Directory Contents

Use `ls` to list the files and directories in the current working directory.

```bash
ls
```

### Other Useful Commands

- `cd` changes the current directory.
- `pwd` displays the current directory path.
- `touch` creates a new empty file or updates a file timestamp.

## Pipes

A pipe passes the output of one command as input to another command. It is represented by the vertical line character (`|`).

```bash
ls | grep ".txt"
```

In this example, `grep ".txt"` receives the output of `ls` and filters it for matching text.

## Redirection

Redirection changes where command input or output goes. Shell streams are identified by numbers:

| Stream | Number |
|---|---:|
| Standard input | `0` |
| Standard output | `1` |
| Standard error | `2` |

```bash
# Redirect standard output to a file
ls > files.txt

# Redirect standard error to a file
command_that_fails 2> errors.txt
```

## GitHub

GitHub is a cloud-based hosting service for managing Git repositories. It provides a user interface and tools for collaboration, remote repository hosting, code review, and change tracking.

## Checking Repository Status

Use `git status` to show the state of the local working directory, including:

- The current branch
- Staged changes
- Untracked files
- Whether the working tree is clean

```bash
git status
```

## Working with a Remote Repository

Use `git pull` to retrieve changes from a remote repository and apply them locally.

```bash
git pull
```

Use `git push` to upload local commits to a remote repository.

```bash
git push
```

Other commonly used Git commands include:

- `git diff` for comparing changes
- `git status` for checking repository state
- `git blame` for reviewing line history
- `git clone` for creating a local copy of a repository

## Viewing Line History

Use `git blame` to see line-by-line change information for a file. It can show the commit, author, timestamp, line number, and content associated with each line.

```bash
git blame filename
```
