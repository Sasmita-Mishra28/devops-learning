# Day 2: Git and GitHub Basics

## One-time setup

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --list
```

## Clone this repo and push notes

```bash
git clone https://github.com/Sasmita-Mishra28/devops-learning.git
cd devops-learning
# edit files...
git status
git add week-1/linux/README.md
git commit -m "Add Linux practice notes"
git push origin main
```

## Core commands

| Command | What it does |
|---|---|
| `git init` | Start a new repo |
| `git status` | Show changed and staged files |
| `git add <file>` | Stage a file |
| `git commit -m "msg"` | Save a snapshot |
| `git log --oneline` | Short history |
| `git diff` | Show unstaged changes |
| `git pull` | Get latest changes from GitHub |
| `git push` | Send commits to GitHub |

## Branches

| Command | What it does |
|---|---|
| `git branch` | List branches |
| `git switch -c feature-x` | Create and switch to a branch |
| `git switch main` | Switch back |
| `git merge feature-x` | Merge a branch into the current one |
| `git push -u origin feature-x` | Push a new branch |

## Undoing things

| Command | What it does |
|---|---|
| `git restore <file>` | Discard local changes to a file |
| `git restore --staged <file>` | Unstage a file |
| `git revert <commit>` | Create a new commit that undoes an old one (safe) |

## GitHub workflow

1. Create a branch.
2. Commit and push.
3. Open a Pull Request on GitHub.
4. Review and merge.

## If I commit a secret by mistake

1. Revoke or rotate the secret immediately (deleting the commit is not enough; it is already public).
2. Remove it from the code and add the file to `.gitignore`.
3. Tell your manager.

## Practice log

- [ ] Configured Git
- [ ] Cloned repo, edited, committed and pushed
- [ ] Created a branch and a Pull Request
- [ ] Screenshots saved to SharePoint

## What I learned / challenges

- Error	
git is not recognized	Open a new PowerShell window after installing
Please tell me who you are	Run the Part 2 config commands
- Practised git diff --staged
- this line is a mistake
- Practised a full branch and Pull Request flow
 HEAD
- Line from branch A

- Line from branch B
 conflict-b
- Bad line I will revert
