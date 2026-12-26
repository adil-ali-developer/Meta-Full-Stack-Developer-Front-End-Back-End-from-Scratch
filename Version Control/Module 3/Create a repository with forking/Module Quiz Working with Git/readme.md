# Working with Git: Module Quiz

This README summarizes the Git and GitHub concepts covered in the module quiz.

## 1. What does Git help developers do?

Track changes to files within a project.

Git is a distributed version control system used to manage and review changes throughout a project's history.

## 2. What is GitHub?

GitHub is a cloud-based hosting service for managing Git repositories.

It provides repository hosting and tools for collaboration, review, issues, pull requests, and project management.

## 3. What are the Git workflow states?

- **Modified:** A file has been added, removed, or updated in the working directory.
- **Staged:** A file has been added to the staging area with `git add`.
- **Committed:** A staged snapshot has been saved to the repository with `git commit`.

`Published` and `Archived` are not workflow states in this Git workflow.

## 4. Which command adds file changes to the staging area?

```bash
git add
```

Staged changes can then be included in a commit.

## 5. Which command shows the state of the local working directory?

```bash
git status
```

`git status` displays the current branch, untracked files, staged changes, unstaged changes, and whether the working tree is clean.

## 6. Which command uploads local commits to a remote repository?

```bash
git push
```

This sends local commits to the configured remote repository.

## 7. Which command downloads changes from a remote repository?

```bash
git pull
```

`git pull` retrieves and applies the latest changes from the remote repository to the local repository.

## 8. How can you create a new branch named `feature`?

Create the branch without switching to it:

```bash
git branch feature
```

Create and immediately switch to the branch:

```bash
git checkout -b feature
```

## 9. What is a feature branch and pull request?

### Feature branch

A feature branch allows development to proceed separately from the main branch.

### Pull request

A pull request lets team members review proposed changes before they are merged.

After approval, the pull request changes can be merged into the main branch.

## 10. What does `git blame` show?

```bash
git blame
```

`git blame` shows line-by-line file history, including:

- Commit
- Author
- Timestamp
- Line number
- Current line content
