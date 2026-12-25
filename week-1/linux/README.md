# Day 1: Linux Basics

## Navigation

| Command | What it does |
|---|---|
| `pwd` | Print current directory |
| `ls -la` | List all files with details, including hidden ones |
| `cd /path` | Change directory (`cd ~` home, `cd ..` up one, `cd -` previous) |
| `tree` | Show directory tree (install if missing) |

## Files and directories

| Command | What it does |
|---|---|
| `touch file.txt` | Create an empty file |
| `mkdir -p a/b/c` | Create nested directories |
| `cp src dst` / `cp -r dir1 dir2` | Copy a file / directory |
| `mv old new` | Move or rename |
| `rm file` / `rm -r dir` | Delete a file / directory (no recycle bin, be careful) |
| `ln -s target link` | Create a symbolic link |

## Viewing files

| Command | What it does |
|---|---|
| `cat file` | Print the whole file |
| `less file` | Scroll through a file (`q` to quit) |
| `head -n 20 file` / `tail -n 20 file` | First / last 20 lines |
| `tail -f /var/log/syslog` | Follow a log file live |
| `wc -l file` | Count lines |

## Searching

| Command | What it does |
|---|---|
| `grep -i "error" app.log` | Find lines containing "error" (case-insensitive) |
| `grep -rn "text" dir/` | Search recursively with line numbers |
| `find / -name "*.conf" 2>/dev/null` | Find files by name |
| `which python3` | Show the path of a command |

## Permissions and ownership

| Command | What it does |
|---|---|
| `chmod 644 file` | Owner read/write, others read |
| `chmod 400 key.pem` | Owner read-only (needed for SSH keys) |
| `chmod +x script.sh` | Make a script executable |
| `chown user:group file` | Change owner |
| `sudo command` | Run as root |

Permission numbers: read = 4, write = 2, execute = 1. `755` = `rwxr-xr-x`.

## Processes and system

| Command | What it does |
|---|---|
| `ps aux` | List all processes |
| `top` / `htop` | Live process and CPU/memory view |
| `kill <PID>` / `kill -9 <PID>` | Stop / force-stop a process |
| `df -h` | Disk usage per filesystem |
| `du -sh dir/` | Size of a directory |
| `free -h` | Memory usage |
| `uname -a` | Kernel and OS info |
| `uptime` | How long the system has been running |

## Networking

| Command | What it does |
|---|---|
| `ip a` | Show IP addresses |
| `ping -c 4 google.com` | Test connectivity |
| `curl -I https://example.com` | Fetch HTTP headers |
| `ss -tulpn` | Show listening ports |
| `nslookup example.com` | DNS lookup |

## Packages and services (Ubuntu / Amazon Linux)

| Ubuntu | Amazon Linux 2023 | What it does |
|---|---|---|
| `sudo apt update` | `sudo dnf check-update` | Refresh package list |
| `sudo apt install nginx` | `sudo dnf install nginx` | Install a package |
| `sudo systemctl start nginx` | same | Start a service |
| `sudo systemctl enable nginx` | same | Start on boot |
| `systemctl status nginx` | same | Check status |
| `journalctl -u nginx -n 50` | same | Service logs |

## Pipes and redirection

| Example | What it does |
|---|---|
| `ls > out.txt` | Write output to a file (overwrite) |
| `ls >> out.txt` | Append to a file |
| `cmd 2> err.txt` | Write errors to a file |
| `ps aux \| grep nginx` | Pipe output to another command |
| `cat app.log \| grep ERROR \| wc -l` | Count error lines |

## Practice log

- [ ] Practised navigation and file commands
- [ ] Practised permissions (`chmod`, `chown`)
- [ ] Practised `grep`, `find` and pipes
- [ ] Checked processes, disk and memory
- [ ] Screenshots saved to SharePoint

## What I learned / challenges

-  Practised ls, cd, mkdir and chmod.
- Learned that chmod 400 is needed for SSH key files.

