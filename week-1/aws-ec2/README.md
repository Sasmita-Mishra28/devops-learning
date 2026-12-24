# Day 5: EC2

## Launch a small instance (console)

1. EC2 → **Launch instance**.
2. Name: `sasmita-week1-lab`. Add tags such as `Owner` and `Purpose=training`.
3. AMI: Amazon Linux 2023 or Ubuntu.
4. Instance type: **t3.micro** (or t3.small at most).
5. Key pair: create a new one, download the `.pem`, and keep it **outside** this repo.
6. Network: allow SSH (port 22) from **My IP only**, never `0.0.0.0/0`.
7. Launch.

## Connect securely

**Option A: SSH with a key**

```bash
chmod 400 ~/keys/week1.pem
ssh -i ~/keys/week1.pem ec2-user@<PUBLIC_IP>     # Amazon Linux
ssh -i ~/keys/week1.pem ubuntu@<PUBLIC_IP>       # Ubuntu
```

On Windows PowerShell, restrict the key file instead of `chmod`:

```powershell
icacls .\week1.pem /inheritance:r /grant:r "$($env:USERNAME):(R)"
```

**Option B: EC2 Instance Connect or Session Manager** (no open SSH port, if permitted).

## Useful commands

```bash
aws ec2 describe-instances --filters "Name=tag:Name,Values=sasmita-week1-lab" \
  --query "Reservations[].Instances[].[InstanceId,State.Name,PublicIpAddress]" --output table
aws ec2 stop-instances --instance-ids <INSTANCE_ID>
aws ec2 terminate-instances --instance-ids <INSTANCE_ID>
```

## Cleanup

- [ ] Instance terminated
- [ ] Lab security group deleted
- [ ] Key pair deleted (if not needed)
- [ ] No leftover EBS volumes or Elastic IPs

## Practice log

- [ ] Launched t3.micro with tags
- [ ] Connected securely (SSH restricted to my IP)
- [ ] Ran Linux commands on the instance
- [ ] Terminated and cleaned up
- [ ] Screenshots saved to SharePoint

## What I learned / challenges

- 
