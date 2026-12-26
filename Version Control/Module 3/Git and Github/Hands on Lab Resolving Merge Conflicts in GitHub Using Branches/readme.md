# Resolving Merge Conflicts in GitHub Using Branches

This hands-on lab demonstrates how to create a branch, produce conflicting
changes on `main` and a feature branch, open a pull request, and resolve the
conflict in GitHub.

## Prerequisites

- A GitHub account
- Git installed locally
- Git authenticated to GitHub
- A terminal or command prompt

## Step 1: Create and Clone the Repository

1. On GitHub, create a public repository named `test-repo`.
2. Initialize the repository with a README so that it has a `main` branch.
3. Clone the repository and enter the project directory:

```bash
git clone https://github.com/<your-username>/test-repo.git
cd test-repo
```

Cloning initializes the local Git repository. Running `git init` first is
unnecessary and can create an unwanted nested repository.

## Step 2: Create the Feature Branch

Ensure you are on `main`, then create and switch to a feature branch:

```bash
git switch main
git switch -c feature/update-text
```

## Step 3: Add and Commit a Change

Create `sample.txt` with the feature branch's content:

```bash
echo "Adding a new line" > sample.txt
```

On Git Bash, this command creates the file with line endings in a format Git
can handle. Configure your Git identity if you have not already done so:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Then add and commit the file:

```bash
git add sample.txt
git commit -m "Updated text file with feature update"
```

## Step 4: Push the Feature Branch

Authenticate with GitHub when prompted. GitHub recommends using a Personal
Access Token (PAT) instead of a password for HTTPS authentication.

To create a classic PAT, open **GitHub Settings > Developer settings >
Personal access tokens > Tokens (classic)**, generate a token with `repo`
scope, and copy it immediately. Never commit or share the token.

Push the feature branch:

```bash
git push -u origin feature/update-text
```

Enter your GitHub username and use the PAT as the password.

## Step 5: Create a Conflicting Change on `main`

1. Open `test-repo` on GitHub and select the `main` branch.
2. Choose **Add file > Create new file**.
3. Name the file `sample.txt`.
4. Enter this conflicting content:

```text
Add a new line to main
```

5. Commit directly to `main`.

The feature branch also changed `sample.txt`, but with different text. GitHub
will therefore report a merge conflict when the pull request is opened.

## Step 6: Open the Pull Request

1. Open the **Pull requests** tab and select **New pull request**.
2. Set:
   - Base: `main`
   - Compare: `feature/update-text`
3. Select **Create pull request**.

GitHub should report that the branches have conflicts. Select **Resolve
conflicts** to edit the file in the web editor.

## Step 7: Resolve the Conflict

The conflict editor will display content similar to:

```text
<<<<<<< feature/update-text
Adding a new line
=======
Add a new line to main
>>>>>>> main
```

Remove the conflict markers and choose the content you want to keep. This lab
uses the feature branch text:

```text
Adding a new line
```

Select **Mark as resolved**, then **Commit merge**.

## Step 8: Complete the Merge

1. Return to the pull request.
2. Select **Merge pull request**.
3. Confirm the merge.
4. Switch to the `main` branch in the **Code** tab and verify that
   `sample.txt` contains:

```text
Adding a new line
```

## Optional: Verify Locally

Update and inspect the local `main` branch:

```bash
git switch main
git pull origin main
cat sample.txt
```

## Troubleshooting

- **Authentication failed:** Recheck the username and PAT permissions.
- **Missing `main` branch:** Initialize the repository with a README.
- **Push rejected:** Make sure the branch exists locally and run
  `git switch feature/update-text` before pushing.
- **Detached HEAD:** Return to a branch with `git switch main`.
