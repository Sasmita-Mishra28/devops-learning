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

## 4. Read history with `git log` and `git show`

![git log and git show](screenshots/03-log-graph.png)

```powershell
git log --oneline
git log --oneline --graph --all
git show HEAD
```

**What I saw**

- `git log --oneline` lists one commit per line: a short ID and the message.
- `HEAD -> main` marks where I am now. `origin/main` is where GitHub is.
- `git show HEAD` shows the author, date, message and the diff of the latest commit.

## 5. Staged vs unstaged changes

![git diff --staged](screenshots/04-diff-staged.png)

```powershell
git add week-1/git/README.md
git diff
git diff --staged
git commit -m "Practise staged diff"
```

**What I learned**

- After `git add`, plain `git diff` shows nothing because the change is staged.
- `git diff --staged` shows what will go into the next commit.

## 6. Undo with `git restore`

![git restore](screenshots/05-restore.png)

```powershell
Add-Content week-1\git\README.md "- this line is a mistake"
git add week-1/git/README.md
git restore --staged week-1/git/README.md
git status
```

**What I learned**

- `git restore --staged <file>` unstages a file but keeps the edit in the file.
- `git restore <file>` throws the edit away.

**Challenge:** I only ran `restore --staged`, so the mistake line stayed in the file. It was committed later with my branch note (the commit showed `2 insertions` instead of 1). Lesson: after unstaging, run `git restore <file>` too if the change is not wanted, and check `git diff` before committing.

## 7. Test `.gitignore`

![gitignore test](screenshots/06-gitignore.png)

```powershell
New-Item test.env -Value "PASSWORD=fake123"
New-Item mykey.pem -Value "fake key"
git status
git check-ignore -v test.env mykey.pem
Remove-Item test.env, mykey.pem
```

**What I saw**

- `mykey.pem` was ignored by rule `.gitignore:4:*.pem`.
- `test.env` was **not** ignored. It showed under **Untracked files**.

**Why:** `.gitignore` had `.env` and `.env.*`. Those match files named `.env` or `.env.local`, but not a file that *ends* in `.env`, like `test.env`.

**Fix:** Added `*.env` to `.gitignore`. Lesson: always test ignore rules with `git check-ignore -v`, because a wrong pattern can leak a secret.

## 8. Branch, Pull Request and merge

![push branch](screenshots/07-push-branch.png)

![pull request merged](screenshots/08-pull-request.png)

![after merge](screenshots/09-after-merge.png)

```powershell
git switch -c lab-branch
Add-Content week-1\git\README.md "- Practised a full branch and Pull Request flow"
git add week-1/git/README.md
git commit -m "Add branch practice note"
git push -u origin lab-branch
# On GitHub: Compare & pull request -> Create -> Merge -> Delete branch
git switch main
git pull
git branch -d lab-branch
git log --oneline --graph -5
```

**What I saw**

- GitHub created Pull Request #1, merged it into `main` and deleted `lab-branch`.
- `git pull` did a **Fast-forward**, bringing the merge into my local `main`.
- The graph shows the merge commit with the branch line joining `main`.

## 9. Create and resolve a merge conflict

![conflict](screenshots/10-conflict.png)

![conflict markers in Notepad](screenshots/11-conflict-notepad.png)

![conflict resolved and pushed](screenshots/12-conflict-resolved.png)

```powershell
git switch -c conflict-a
Add-Content week-1\git\README.md "- Line from branch A"
git commit -am "Branch A change"
git switch main
git switch -c conflict-b
Add-Content week-1\git\README.md "- Line from branch B"
git commit -am "Branch B change"
git switch main
git merge conflict-a      # Fast-forward
git merge conflict-b      # CONFLICT
```

**What I saw**

- The first merge was a fast-forward because `main` had not changed.
- The second merge failed: `CONFLICT (content): Merge conflict in week-1/git/README.md`. Both branches changed the same line.
- In the file, Git marked both versions:

  ```
  <<<<<<< HEAD
  - Line from branch A
  =======
  - Line from branch B
  >>>>>>> conflict-b
  ```

**Fix**

1. Deleted the `<<<<<<<`, `=======` and `>>>>>>>` lines and kept both lines.
2. `git add week-1/git/README.md`
3. `git commit -m "Resolve merge conflict"`
4. `git branch -d conflict-a conflict-b`
5. `git push origin main`

## 10. Save work for later with `git stash`

![git stash](screenshots/13-stash.png)

```powershell
git stash
git status
git stash list
git stash pop
git restore week-1/git/README.md
```

**What I learned**

- `git stash` put my change aside. `git status` then showed a clean working tree.
- `git stash list` showed `stash@{0}: WIP on main`.
- `git stash pop` brought the change back and removed it from the stash list.

## 11. Undo a pushed commit with `git revert`

![git revert](screenshots/14-revert.png)

```powershell
git commit -am "Add a bad line"
git push origin main
git revert HEAD --no-edit
git log --oneline -3
git push origin main
```

**What I learned**

- `git revert` creates a new commit (`Revert "Add a bad line"`) that undoes the old one.
- History is not rewritten, so it is safe for commits that are already on GitHub.
- Before the second push, `git log` showed `HEAD -> main` one commit ahead of `origin/main`.

## 12. Tags and remotes

![tag and remote](screenshots/15-tag-remote.png)

```powershell
git tag -a week-1-v1 -m "Week 1 progress"
git tag
git push origin week-1-v1
git remote -v
git fetch
git status
```

**What I learned**

- An annotated tag (`-a`) marks a version with a message. Tags must be pushed separately.
- `git remote -v` shows the fetch and push URLs for `origin`.
- `git fetch` downloads changes without merging them. `git pull` = `fetch` + `merge`.

## Command summary

| Command | What it did for me |
|---|---|
| `git status` | Showed which files changed and whether they were staged |
| `git diff` / `git diff --staged` | Showed unstaged / staged changes |
| `git add <file>` | Staged a file for the next commit |
| `git commit -m "..."` / `-am` | Saved a snapshot (`-a` stages tracked files first) |
| `git log --oneline --graph --all` | Showed history and branches |
| `git show HEAD` | Showed the latest commit in detail |
| `git restore` / `git restore --staged` | Discarded a change / unstaged a file |
| `git check-ignore -v <file>` | Showed which `.gitignore` rule matches a file |
| `git switch -c <branch>` | Created and moved to a new branch |
| `git push -u origin <branch>` | Sent a new branch to GitHub and linked it |
| `git merge <branch>` | Merged a branch into the current one |
| `git branch -d <branch>` | Deleted a merged branch |
| `git stash` / `git stash pop` | Put work aside / brought it back |
| `git revert HEAD` | Safely undid the last commit |
| `git tag -a` / `git push origin <tag>` | Created and published a version tag |
| `git remote -v` / `git fetch` | Showed remotes / downloaded without merging |
| `git pull` | Got the latest changes from GitHub |
