# Day 1: Linux Practice Log

What I ran, what I saw, and what I learned. Screenshots are in [screenshots/](screenshots/).

**Environment:** I practised in the MSYS2 UCRT64 terminal on Windows (a Linux-like Bash shell), without installing Ubuntu. Most commands work the same as on Linux. A few differences are noted below as challenges. I will repeat some commands on a real Linux EC2 instance on Day 5.

All practice was done inside a lab folder, `~/linux-lab`, so no real files were touched.

## 1. Who and where am I

![whoami, hostname, pwd, date, uname](screenshots/01-whoami.png)

```bash
mkdir -p ~/linux-lab && cd ~/linux-lab
whoami
hostname
pwd
date
uname -a
```

**What I saw**

- `whoami` printed my user name and `hostname` printed the computer name.
- `pwd` printed `/c/Users/HP/linux-lab`. In this shell, the Windows `C:` drive appears as `/c`.
- `date` showed the date and time zone (IST).
- `uname -a` showed `MINGW64_NT-10.0 ... Msys`, which confirms this is a Windows-based shell, not a full Linux kernel.

**What I learned**

- `mkdir -p dir && cd dir` creates a folder and moves into it in one line. `&&` runs the second command only if the first succeeds.

## 2. Navigation

![navigation](screenshots/02-navigation.png)

```bash
cd /
ls
cd /etc
pwd
cd ..
pwd
cd -
cd ~/linux-lab
```

**What I saw**

- `ls` in `/` listed folders like `bin/`, `etc/`, `tmp/` and `usr/`. Folders end with `/` and are shown in blue.
- `cd ..` moved up from `/etc` to `/`.
- `cd -` jumped back to the previous folder and printed it (`/etc`).

**What I learned**

| Path | Meaning |
|---|---|
| `/` | Root, the top of the file system |
| `~` | My home folder |
| `.` | Current folder |
| `..` | Parent folder |
| `-` | Previous folder (with `cd`) |

## 3. Files and folders

![files and folders](screenshots/03-files.png)

```bash
mkdir -p project/src project/logs
touch project/src/app.sh project/readme.txt
ls -R project
cp project/readme.txt project/readme-backup.txt
mv project/readme-backup.txt project/notes.txt
ls project
rm project/notes.txt
ls project
```

**What I saw**

- `mkdir -p` created both nested folders in one command.
- `ls -R` listed the folder and every subfolder.
- `mv` renamed `readme-backup.txt` to `notes.txt`. `mv` is used for both moving and renaming.
- After `rm`, `notes.txt` was gone. There is no Recycle Bin in Linux.

## 4. Write and view files

![write and view files](screenshots/04-view-files.png)

```bash
echo "Hello DevOps" > project/readme.txt
echo "Day 1 Linux practice" >> project/readme.txt
cat project/readme.txt
for i in $(seq 1 50); do echo "line $i INFO ok" >> project/logs/app.log; done
echo "line 51 ERROR disk full" >> project/logs/app.log
echo "line 52 ERROR timeout" >> project/logs/app.log
head -n 5 project/logs/app.log
tail -n 5 project/logs/app.log
wc -l project/logs/app.log
```

**What I saw**

- `cat` showed both lines, so `>>` added the second line instead of replacing the first.
- The `for` loop wrote 50 log lines, to make a sample log file.
- `head -n 5` showed lines 1 to 5, and `tail -n 5` showed lines 48 to 52, including the two ERROR lines.
- `wc -l` counted 52 lines.

**What I learned**

- `>` overwrites a file and `>>` appends to it. Using `>` by mistake can wipe a file.
- `tail` is the quickest way to see the latest entries in a log. `tail -f` follows a log live.

## 5. Search with grep and find, and use pipes

![grep and find](screenshots/05-grep-find.png)

```bash
grep "ERROR" project/logs/app.log
grep -i "error" project/logs/app.log
grep -c "ERROR" project/logs/app.log
grep -n "timeout" project/logs/app.log
grep -rn "Hello" project/
find . -name "*.log"
find . -type d
cat project/logs/app.log | grep ERROR | wc -l
```

**What I saw**

| Command | Result |
|---|---|
| `grep "ERROR"` | The 2 ERROR lines |
| `grep -i "error"` | Same 2 lines, matching any case |
| `grep -c "ERROR"` | `2` (count only) |
| `grep -n "timeout"` | `52:line 52 ERROR timeout` (with line number) |
| `grep -rn "Hello" project/` | `project/readme.txt:1:Hello DevOps` (file, line, text) |
| `find . -name "*.log"` | `./project/logs/app.log` |
| `find . -type d` | Every folder under the current one |
| `cat ... \| grep ERROR \| wc -l` | `2` |

**What I learned**

- A pipe `|` sends the output of one command into the next.
- `grep` on log files is one of the most common DevOps tasks, for example counting errors after a deployment.

## 6. Permissions

![permissions](screenshots/06-permissions.png)

```bash
echo 'echo "Script running on $(hostname)"' > project/src/app.sh
ls -l project/src/app.sh
./project/src/app.sh
chmod +x project/src/app.sh
ls -l project/src/app.sh
touch secret.pem
chmod 400 secret.pem
ls -l secret.pem
chmod 755 project/src/app.sh
ls -l project/src/app.sh
```

**How to read permissions**

```
-rw-r--r--
│└┬┘└┬┘└┬┘
│ │  │  └── others: read
│ │  └───── group:  read
│ └──────── owner:  read, write
└────────── type:   - file, d directory
```

Numbers: read = 4, write = 2, execute = 1. `755` = `rwxr-xr-x`, `644` = `rw-r--r--`, `400` = `r--------`.

**What I saw**

- `app.sh` started as `-rw-r--r--`.
- `chmod 400 secret.pem` changed it to `-r--r--r--`: write was removed.

**Challenge: permissions on Windows**

- The script ran even before `chmod +x`, and `chmod +x` / `chmod 755` did not change `-rw-r--r--`.
- `chmod 400` removed write, but group and others still showed `r`.
- Cause: this shell runs on the Windows NTFS file system, which does not store Linux permission bits. It only maps the read-only attribute.
- On real Linux, the script would fail with `Permission denied` until `chmod +x`, and `chmod 400` would give `-r--------`. I will verify this on EC2 on Day 5, where SSH requires the key file to be `400`.

## 7. Environment variables, history and help

![environment, history and help](screenshots/07-env-help.png)

```bash
echo $HOME
echo $USER
export MY_ENV=training
echo $MY_ENV
env | grep MY_ENV
history | tail -n 15
man ls
ls --help | head -n 20
```

**What I saw**

- `$HOME` printed `/c/Users/HP`.
- `export MY_ENV=training` created a variable, and `env | grep MY_ENV` confirmed it.
- `history` listed my previous commands with numbers.

**Challenges**

- `echo $USER` printed an empty line. This Windows-based shell uses `$USERNAME` instead. On Linux, `$USER` is set.
- `man ls` failed with `bash: man: command not found`, because manual pages are not installed. `ls --help` worked as an alternative.

**What I learned**

- Variables set with `export` last only for the current terminal session.
- Applications often read settings, such as the environment name, from environment variables. Secrets should never be hard-coded in scripts.

## 8. Clean up

![cleanup](screenshots/08-cleanup.png)

```bash
cd ~
rm -r ~/linux-lab
ls ~
```

**Challenge**

- `rm` asked: `remove write-protected regular empty file '.../secret.pem'?`
- On my first try I typed another command as the answer. `rm` only deletes when the answer starts with `y`, so it kept the file and failed with `Directory not empty`.
- Cause: `chmod 400` had made `secret.pem` read-only, so `rm` asked for confirmation.
- Fix: ran `rm -r ~/linux-lab` again and answered `y`. Other options are `chmod 600` first, or `rm -rf`, which deletes without asking and must be used carefully.

## Problems faced and how I solved them

| # | Problem | Cause | Fix |
|---|---|---|---|
| 1 | `chmod +x` / `755` did not change permissions | Windows NTFS does not store Linux permission bits | Noted; will verify on EC2 (real Linux) |
| 2 | `echo $USER` was empty | This shell uses `$USERNAME` | Use `$USERNAME` here; `$USER` on Linux |
| 3 | `man: command not found` | Manual pages not installed | Used `ls --help` |
| 4 | `rm` asked about a write-protected file, then `Directory not empty` | `chmod 400` made the file read-only; I didn't answer `y` | Answered `y` (or `chmod 600` / `rm -rf`) |

## Command summary

| Command | What it does |
|---|---|
| `whoami`, `hostname`, `uname -a`, `date` | Show user, computer name, system info, date |
| `pwd`, `cd`, `ls -la`, `ls -R` | Show location, move, list files |
| `mkdir -p`, `touch` | Create folders / empty files |
| `cp`, `mv`, `rm`, `rm -r` | Copy, move/rename, delete |
| `echo "x" > f`, `>>` | Write / append to a file |
| `cat`, `head -n`, `tail -n`, `wc -l` | View files and count lines |
| `grep -i -c -n -r` | Search text (ignore case, count, line numbers, recursive) |
| `find . -name`, `find . -type d` | Find files or folders |
| `cmd1 \| cmd2` | Pipe output into another command |
| `chmod +x`, `chmod 400`, `chmod 755`, `ls -l` | Change and view permissions |
| `export VAR=value`, `env`, `echo $VAR` | Set and read environment variables |
| `history`, `--help`, `man` | Command history and help |
