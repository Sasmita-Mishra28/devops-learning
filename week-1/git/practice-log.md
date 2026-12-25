# Day 2: Git Practice Log

What I ran, what I saw, and what I learned. Screenshots are in [screenshots/](screenshots/).

## 1. Check changes with `git status` and `git diff`

![git status and git diff](screenshots/02-status-diff.png)

```powershell
notepad week-1\linux\README.md
git status
git diff
```

**What I saw**

- `git status` showed `modified: week-1/linux/README.md` in red under **Changes not staged for commit**. The file was changed but not yet staged.
- `git diff` showed my new lines in green with `+` and the removed line in red with `-`.
- The `@@ -105,4 +105,6 @@` line means the change starts at line 105. The old version had 4 lines in that block and the new one has 6.

**What I learned**

- A changed file is not saved in Git until I run `git add` and `git commit`.
- `git diff` shows unstaged changes. After `git add`, use `git diff --staged` to see them.

## 2. Push a branch and switch back to `main`

![branch push, switch and pull](screenshots/01-branch-push.png)

```powershell
git push -u origin add-git-notes
git switch main
git pull
```

**What I saw**

- The push created a new branch on GitHub: `* [new branch] add-git-notes -> add-git-notes`.
- GitHub printed a link to open a Pull Request for the branch.
- `-u` linked my local branch to the remote one, so next time a plain `git push` works.
- `git switch main` showed `M week-1/git/README.md`. Uncommitted changes move with me when I switch branches.
- `git pull` said `Already up to date`.

**Challenge and fix**

- The push said `Total 0`, which means it sent no new commits. I had edited `week-1/git/README.md` but had not run `git add` and `git commit` before pushing, so the branch had nothing new.
- Fix: switch back to the branch, commit, then push again:

  ```powershell
  git switch add-git-notes
  git add week-1/git/README.md
  git commit -m "Add Git practice notes"
  git push
  ```

- Lesson: always run `git status` before `git push` to check that the work is committed.

## 3. Authentication error on first push

**Error**

```
remote: Invalid username or token. Password authentication is not supported for Git operations.
fatal: Authentication failed
```

**Cause:** GitHub does not accept account passwords for Git over HTTPS.

**Fix:** Removed the saved login, set the Windows credential manager, and signed in through the browser.

```powershell
cmdkey /delete:git:https://github.com
git config --global credential.helper manager
git push origin main
```

## Command summary

| Command | What it did for me |
|---|---|
| `git status` | Showed which files changed and whether they were staged |
| `git diff` | Showed the exact lines I changed |
| `git add <file>` | Staged a file for the next commit |
| `git commit -m "..."` | Saved a snapshot |
| `git push -u origin <branch>` | Sent a new branch to GitHub and linked it |
| `git switch <branch>` | Moved between branches |
| `git pull` | Got the latest changes from GitHub |
