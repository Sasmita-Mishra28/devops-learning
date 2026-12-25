# Day 5: EC2 Practice Log

What I did, what I saw, and what I learned. Screenshots are in [screenshots/](screenshots/).

- **Account:** TGIX test account (training only)
- **Region:** `ap-south-1` (Mumbai), Availability Zone `ap-south-1b`
- **Instance:** `sasmita-week1-lab`, `t3.micro`, Amazon Linux 2023 (terminated after the lab)

Public IP addresses, account IDs and emails are hidden in all screenshots.

## 1. Launch settings

![launch settings](screenshots/01-launch-settings.png)

| Setting | Value | Why |
|---|---|---|
| Name and tags | `sasmita-week1-lab`, `Owner=sasmita`, `Purpose=training` | Find the instance and its cost later |
| AMI | Amazon Linux 2023 | AWS-maintained Linux, free to use |
| Instance type | `t3.micro` (2 vCPU, 1 GiB) | Smallest practical size; manager asked for t3.micro/t3.small |
| Key pair | New RSA `.pem` key | Log in with a key instead of a password |
| Auto-assign public IP | Enable | Needed to SSH from my laptop |
| Security group | New: `sasmita-week1-sg` | Firewall for the instance |
| Storage | 1 volume, 8 GiB | Default root volume |
| Metadata (IMDS) | V2 only (token required) | Blocks a common way to steal instance credentials |

**What I learned**

- An **AMI** is the template (operating system and software) the instance starts from.
- The **instance type** sets CPU and memory, and so the price.
- A **key pair** has two halves: AWS keeps the public key on the instance, and I keep the private `.pem` file. It can be downloaded only once.
- **T3 instances default to "Unlimited" CPU credits**, which can add charges if the CPU stays busy. Setting the credit specification to **Standard** avoids this.

## 2. Security group

![security group](screenshots/02-security-group.png)

**What I saw:** The inbound rule allowed SSH (TCP port 22) from `0.0.0.0/0`.

**Challenge: SSH was open to the whole internet**

- `0.0.0.0/0` means any IP address in the world can try to connect on port 22. Bots scan the internet for open SSH ports all the time.
- The plan was **Source type: My IP**, which allows only my laptop's public IP. I missed changing it in the launch wizard.
- Risk in this lab was low: login still needed my private key (no passwords), the instance ran for a short time, and it was terminated the same day.
- Lesson: always check the security group rules **before** launching. For SSH use **My IP**, or use **EC2 Instance Connect / Session Manager** so port 22 does not need to be open at all.

To fix it on a running instance: EC2 → **Security Groups** → select the group → **Edit inbound rules** → change Source to **My IP** → **Save rules**.

## 3. Instance running

![instance running](screenshots/03-running.png)

**What I saw**

- **Instance state:** Running.
- **Status check:** Initializing at first. It changes to **2/2 checks passed** after 1–2 minutes. I waited for that before connecting.
- **Availability Zone:** `ap-south-1b`. I left the subnet as "No preference", so AWS chose the AZ.

**What I learned**

| Status check | What it tests |
|---|---|
| System status check | AWS hardware and network (fix: stop and start to move to new hardware) |
| Instance status check | The operating system and its network setup (fix: reboot or fix the OS) |

## 4. Connect securely with SSH

![ssh connected](screenshots/04-ssh-connected.png)

```powershell
cd C:\Users\HP\.ssh
icacls .\sasmita-week1-key.pem /inheritance:r /grant:r "$($env:USERNAME):(R)"
icacls .\sasmita-week1-key.pem
ssh -i C:\Users\HP\.ssh\sasmita-week1-key.pem ec2-user@<PUBLIC_IP>
```

**What I saw**

- `icacls` removed inherited permissions and left only my user with read access: `SASMITA\HP:(R)`. This is the Windows version of `chmod 400`.
- SSH asked to confirm the server's **ED25519 key fingerprint**. I typed `yes` and it was saved to `known_hosts`.
- The Amazon Linux 2023 banner appeared, and the prompt changed to `[ec2-user@ip-172-31-...]$`. Commands now ran on the server in Mumbai.

**What I learned**

| Part | Meaning |
|---|---|
| `-i <file>.pem` | The private key that proves who I am |
| `ec2-user` | Default user on Amazon Linux (Ubuntu uses `ubuntu`) |
| Host fingerprint | The server's identity. SSH warns if it changes, which protects against fake servers |
| `ip-172-31-...` | The instance's **private** IP, used inside the VPC |

- SSH refuses a key file that other users can read (`UNPROTECTED PRIVATE KEY FILE`), which is why the key must be locked down first.
- The `.pem` file is kept in `C:\Users\HP\.ssh`, never in the Git repository. `.gitignore` also blocks `*.pem`.

## 5. Clean up

Verified with the AWS CLI after the lab:

```powershell
aws ec2 describe-instances --instance-ids <INSTANCE_ID> --profile tgix --query "Reservations[].Instances[].[State.Name,MetadataOptions.HttpTokens]" --output text
aws ec2 describe-security-groups --filters Name=group-name,Values=sasmita-week1-sg --profile tgix
aws ec2 describe-key-pairs --profile tgix --query "KeyPairs[?KeyName=='sasmita-week1-key']"
```

| Resource | Result |
|---|---|
| Instance | `terminated` (IMDSv2 was `required`) |
| Root EBS volume | Deleted with the instance (Delete on termination) |
| Security group `sasmita-week1-sg` | Deleted |
| Key pair `sasmita-week1-key` | Deleted in AWS |
| Local `.pem` file | Delete from `C:\Users\HP\.ssh` (not needed any more) |

## Not completed in this lab

The Linux practice on the instance (real-Linux `chmod` check, processes, `dnf`/`systemctl`/nginx, networking and the IMDSv2 token test) was not done before termination. To do next time on a new short-lived instance.

## Problems faced and how I solved them

| # | Problem | Cause | Fix / lesson |
|---|---|---|---|
| 1 | SSH open to `0.0.0.0/0` | Did not change Source to My IP in the launch wizard | Check rules before launch; use My IP or Session Manager |
| 2 | Status check showed Initializing | Instance still booting | Wait for 2/2 checks passed before connecting |
| 3 | SSH needs a protected key file | Windows files inherit permissions from the folder | `icacls ... /inheritance:r /grant:r "<user>:(R)"` |

## Permissions used

No `AccessDenied` errors. Actions used: `ec2:RunInstances`, `ec2:CreateKeyPair`, `ec2:CreateSecurityGroup`, `ec2:AuthorizeSecurityGroupIngress`, `ec2:CreateTags`, `ec2:Describe*`, `ec2:TerminateInstances`, `ec2:DeleteSecurityGroup`, `ec2:DeleteKeyPair`.

## Command summary

| Command | What it does |
|---|---|
| `icacls <key> /inheritance:r /grant:r "<user>:(R)"` | Make the key file read-only for me (Windows `chmod 400`) |
| `ssh -i <key>.pem ec2-user@<ip>` | Connect to the instance |
| `exit` | Disconnect |
| `aws ec2 describe-instances --instance-ids <id>` | Show instance state and settings |
| `aws ec2 describe-security-groups --filters Name=group-name,Values=<name>` | Show a security group and its rules |
| `aws ec2 terminate-instances --instance-ids <id>` | Delete an instance |
