# Git Assignment

***Name:*** Maja Piątek
***Date:*** 21 Nov 2026
***Course:*** BT4BR

# Description:

What I've done:

TERMINAL:
- mkdir git_assignment
- git init - repo initialization 
- touch README.md - creating an empty README file
- nano README.md - writing README (name etc.)
- git status - checking current status
- git add README.md - add new file to the staging area
- git commit -m “Initial commit: add README” - save current version of my project

GITHUB:
- create new repository

TERMINAL:
- I’ve already created SSH key, so I just checked the connection:
ssh -T git@github.com
- git remote add origin git@github.com:mjkku/git_assignment.git - adding local repository to GitHub
- git push -u origin main - pushing my main branch to GitHub
- nano README.md - editing README file from my local repo

## Basic Git Commands

### Configuration

- `git config --list` - displays the current Git configuration.
- `git config --global user.name "Name"` - sets the username.
- `git config --global user.email "email"` - sets the email address.

### Creating and Managing Repositories

- `git init` - creates a new local Git repository.
- `git clone <url>` - copies an existing remote repository to the computer.
- `git status` - shows the current status of the repository.

### Tracking Changes

- `git add <file>` - stages a specific file.
- `git add .` - stages changes in the current directory and its subdirectories, including new files.
- `git add -u` - stages modifications and deletions of tracked files.
- `git commit -m "message"` - saves staged changes with a description.

### Working with GitHub

- `git remote add origin <url>` - connects a local repository to a remote repository.
- `git remote -v` - displays configured remote repositories.
- `git push -u origin main` - pushes the main branch and sets its upstream.
- `git push` - uploads local commits to the remote repository.
- `git pull` - downloads and integrates changes from the remote repository.

### Useful Commands

- `git log` - displays the commit history.
- `git diff` - shows unstaged changes.
- `git branch` - lists local branches.

## Basic Git Workflow

1. Create or modify files.
2. Check changes using `git status`.
3. Stage files using `git add`.
4. Save changes using `git commit`.
5. Upload commits to GitHub using `git push`.
