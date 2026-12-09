# Git and GitHub Guide

## 1. What is Git?

Git is a version control system. It records changes to files so you can review history, compare versions, create branches and work safely.

## 2. What is GitHub?

GitHub is an online platform that hosts Git repositories and supports collaboration, issues, pull requests, code review and project documentation. Git and GitHub are related but not the same thing.

## 3. Important words

- Repository (repo): a project tracked by Git.
- Commit: a saved snapshot of tracked changes.
- Branch: a separate line of development.
- Remote: a repository location hosted elsewhere.
- Clone: download a repository and its Git history.
- Push: send local commits to a remote.
- Pull: fetch and integrate remote changes.
- Pull request: propose changes for review and merging.

## 4. Common commands

```bash
git init
git status
git add .
git commit -m "Create first project"
git log --oneline
```
- `git init` starts a repository in the current folder.
- `git status` shows changed and staged files.
- `git add`` stages changes for the next commit.
- `git commit` records staged changes.
- `git log` displays commit history.

## 5. Connect to GitHub

Create an empty repository on GitHub, then connect it:
```bash
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git branch -M main
git push -u origin main
```
Replace USERNAME and REPOSITORY with your actual account and repository. Do not paste passwords or personal access tokens into public code or chat.

## 6. Daily workflow

```bash
git status
git add .
git commit -m "Describe the change"
git push
```
Write commit messages that explain the change, such as “Add responsive navigation”.

## 7. Branches

```bash
git switch -c feature/navbar
# make and commit changes
git switch main
git merge feature/navbar
```
A branch lets you work on a change without immediately changing the main branch. Resolve merge conflicts carefully by deciding which lines should remain.

## 8. .gitignore

A `.gitignore` file tells Git which untracked files or folders to ignore. Common examples include `node_modules/`, build output and local environment files such as `.env`. Ignoring a file does not remove it if it was already tracked.

## 9. README files

A good README explains what the project does, its features, technologies, how to run it, screenshots and future plans. Keep instructions accurate and up to date.

## 10. Pull requests and issues

Use an issue to describe a bug or planned improvement. Use a pull request to propose a set of changes, explain why they are needed, and request review before merging.

## 11. Common mistakes

- Forgetting to commit before switching tasks.
- Writing unclear commit messages.
- Committing passwords, tokens or `.env` files.
- Confusing `pull` with `push`.
- Editing the wrong branch.
- Assuming `.gitignore` untracks files already committed.

## Practice

Create a small HTML/CSS project, initialise Git, make three commits, create a branch, change the page, merge the branch and push the repository to GitHub.
