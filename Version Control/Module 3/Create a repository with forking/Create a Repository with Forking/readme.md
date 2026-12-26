# Create a Repository with Forking

## Overview

In this ungraded lab, you will practice version control by forking a repository, creating a branch, making a change, and submitting a pull request to the source repository.

## Goal

Create a pull request from a forked repository.

## Objectives

- Fork a repository.
- Clone the forked repository locally.
- Create a new branch.
- Add and commit changes.
- Push the branch to the fork.
- Open a pull request against the source repository.

## Prerequisites

- A GitHub account
- Git installed locally
- Access to a terminal or command prompt

## Workflow

1. Fork the source repository.
2. Clone your fork:

   ```bash
   git clone <your-fork-url>
   cd <repository-folder>
   ```

3. Create and switch to a branch:

   ```bash
   git checkout -b <branch-name>
   ```

4. Make your changes, then stage and commit them:

   ```bash
   git add .
   git commit -m "Describe your changes"
   ```

5. Push the branch to your fork:

   ```bash
   git push origin <branch-name>
   ```

6. On GitHub, open a pull request from the branch in your fork to the appropriate branch in the source repository.

## Completion Checklist

- [ ] Repository forked
- [ ] Fork cloned locally
- [ ] Branch created
- [ ] Changes committed
- [ ] Branch pushed
- [ ] Pull request opened

