# Day 4: AWS CLI and S3 Practice Log

What I ran, what I saw, and what I learned. Screenshots are in [screenshots/](screenshots/).

- **Account:** TGIX test account (training only)
- **Region:** `ap-south-1` (Mumbai)
- **Bucket:** `sasmita-week1-lab-5147` (deleted after the lab)
- **CLI profile:** `tgix`

Account IDs, role ARNs and user IDs are hidden in all screenshots.

## 1. Configure the AWS CLI with `aws login`

![aws login](screenshots/01-cli-login.png)

```powershell
aws --version
aws login --profile tgix
aws sts get-caller-identity --profile tgix
```

**What I saw**

- AWS CLI version `2.44.8`. `aws login` needs 2.32.0 or later.
- `aws login` asked for a default region, opened the browser, and after I signed in it saved short-term credentials to the `tgix` profile.
- `aws sts get-caller-identity` confirmed the account and identity I was using.

**What I learned**

- `aws login` gives temporary credentials that refresh automatically and expire after up to 12 hours. No access keys are stored on my laptop, so nothing long-lived can leak.
- A **profile** keeps the credentials for one account separate from others. I used `--profile tgix` on every command so nothing ran in another account by mistake.
- `aws sts get-caller-identity` is the first command to run after logging in, to check which account and identity the CLI is using.

**Challenge:** When asked for a region, I accepted the default `us-east-1` instead of `ap-south-1`. It did not affect the lab, because I passed `--region ap-south-1` when creating the bucket, and S3 finds a bucket's region automatically after that. To fix the profile default:

```powershell
aws configure set region ap-south-1 --profile tgix
```

## 2. Set up variables

![variables](screenshots/02-variables.png)

```powershell
$P = "tgix"
$R = "ap-south-1"
$B = "sasmita-week1-lab-" + (Get-Random -Maximum 99999)
$B
mkdir C:\Users\HP\s3-lab; cd C:\Users\HP\s3-lab
```

**What I learned**

- S3 bucket names are **globally unique** across all AWS accounts, so I added a random number.
- Names must be 3–63 characters, lowercase letters, numbers, dots and hyphens.
- PowerShell variables (`$P`, `$R`, `$B`) keep commands short and avoid typing mistakes.

## 3. Create a bucket, upload and download

![upload and download](screenshots/03-upload-download.png)

```powershell
aws s3 mb s3://$B --region $R --profile $P
"hello s3 - version 1" | Out-File -Encoding ascii test.txt
mkdir folder
"file a" | Out-File -Encoding ascii folder\a.txt
"file b" | Out-File -Encoding ascii folder\b.txt
aws s3 cp test.txt s3://$B/ --profile $P
aws s3 cp folder s3://$B/folder/ --recursive --profile $P
aws s3 ls s3://$B/ --recursive --human-readable --profile $P
aws s3 cp s3://$B/test.txt downloaded.txt --profile $P
Get-Content downloaded.txt
```

**What I saw**

- `aws s3 cp` uploaded `test.txt`, and `--recursive` uploaded both files in `folder`.
- `aws s3 ls --recursive --human-readable` listed `folder/a.txt` (8 Bytes), `folder/b.txt` (8 Bytes) and `test.txt` (22 Bytes).
- Downloading `test.txt` and reading it showed `hello s3 - version 1`.

**What I learned**

- S3 has no real folders. `folder/a.txt` is one object whose **key** includes `folder/`. The console shows the prefix as a folder.
- New buckets are private by default, with Block Public Access turned on.

## 4. Sync

![sync](screenshots/04-sync.png)

```powershell
"file c" | Out-File -Encoding ascii folder\c.txt
aws s3 sync folder s3://$B/folder/ --profile $P
```

**What I saw:** Only `folder\c.txt` was uploaded. `a.txt` and `b.txt` were skipped because they had not changed.

**What I learned:** `sync` copies only new or changed files, so it is faster than `cp --recursive` for backups and deployments.

## 5. Versioning

![versioning](screenshots/05-versioning.png)

```powershell
aws s3api get-bucket-versioning --bucket $B --profile $P
aws s3api put-bucket-versioning --bucket $B --versioning-configuration Status=Enabled --profile $P
aws s3api get-bucket-versioning --bucket $B --profile $P

"hello s3 - version 2" | Out-File -Encoding ascii test.txt
aws s3 cp test.txt s3://$B/ --profile $P
"hello s3 - version 3" | Out-File -Encoding ascii test.txt
aws s3 cp test.txt s3://$B/ --profile $P
aws s3api list-object-versions --bucket $B --prefix test.txt --query "Versions[].[VersionId,IsLatest,LastModified]" --output table --profile $P
```

**What I saw**

- The first `get-bucket-versioning` printed nothing: versioning is off by default.
- After enabling it, the status was `"Enabled"`.
- `list-object-versions` showed three versions of `test.txt`:

| Version ID | IsLatest | Meaning |
|---|---|---|
| `yPUjlLQ...` | True | Version 3 (current) |
| `Ol9TGO0...` | False | Version 2 |
| `null` | False | Version 1, uploaded **before** versioning was enabled |

**What I learned**

- With versioning on, uploading a file with the same name keeps the old copy instead of replacing it.
- Objects uploaded before versioning was enabled keep the version ID `null`.
- Every version is stored and billed, so versioning should be combined with a lifecycle rule.
- Versioning can be suspended later, but never fully turned off.

## 6. Recover an old version, delete and restore

![delete and restore](screenshots/06-delete-restore.png)

```powershell
$old = aws s3api list-object-versions --bucket $B --prefix test.txt --query "Versions[-1].VersionId" --output text --profile $P
aws s3api get-object --bucket $B --key test.txt --version-id $old old-version.txt --profile $P
Get-Content old-version.txt

aws s3 rm s3://$B/test.txt --profile $P
aws s3 ls s3://$B/ --profile $P
aws s3api list-object-versions --bucket $B --prefix test.txt --query "DeleteMarkers[].[VersionId,IsLatest]" --output table --profile $P

$dm = aws s3api list-object-versions --bucket $B --prefix test.txt --query "DeleteMarkers[0].VersionId" --output text --profile $P
aws s3api delete-object --bucket $B --key test.txt --version-id $dm --profile $P
aws s3 ls s3://$B/ --profile $P
```

**What I saw**

- Downloading the oldest version returned `hello s3 - version 1`, even though the file had been overwritten twice.
- After `aws s3 rm`, `test.txt` disappeared from `aws s3 ls`. Only `PRE folder/` was left.
- `list-object-versions` showed a **delete marker** with `IsLatest = True`.
- Deleting the delete marker returned `"DeleteMarker": true`, and `test.txt` (22 bytes) was back in the listing.

**What I learned**

- In a versioned bucket, a normal delete does not remove data. S3 adds a delete marker that hides the object.
- Removing the delete marker restores the object. This protects against accidental deletes.
- Deleting a specific `--version-id` is permanent.

## 7. Lifecycle rule

![lifecycle rule in CLI](screenshots/07-lifecycle-cli.png)

`lifecycle.json`:

```json
{
  "Rules": [
    {
      "ID": "week1-lab-rule",
      "Status": "Enabled",
      "Filter": { "Prefix": "" },
      "Transitions": [ { "Days": 30, "StorageClass": "STANDARD_IA" } ],
      "NoncurrentVersionExpiration": { "NoncurrentDays": 7 },
      "Expiration": { "Days": 90 },
      "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
    }
  ]
}
```

```powershell
aws s3api put-bucket-lifecycle-configuration --bucket $B --lifecycle-configuration file://lifecycle.json --profile $P
aws s3api get-bucket-lifecycle-configuration --bucket $B --profile $P
```

**What the rule does**

| Setting | Effect |
|---|---|
| Transition after 30 days to `STANDARD_IA` | Moves objects to a cheaper class for rarely read data |
| `NoncurrentVersionExpiration` 7 days | Deletes old versions 7 days after they are replaced |
| `Expiration` 90 days | Expires current objects after 90 days (adds a delete marker in a versioned bucket) |
| `AbortIncompleteMultipartUpload` 7 days | Cleans up unfinished large uploads |

**What I saw**

- `get-bucket-lifecycle-configuration` returned the rule with `"Status": "Enabled"`.
- Both commands also returned `"TransitionDefaultMinimumObjectSize": "all_storage_classes_128K"`. By default, S3 does not move objects smaller than 128 KB to another storage class, because it would not save money. My test files are only a few bytes, so they would stay in Standard.

**What I learned**

- Lifecycle rules cut storage costs automatically, for example by archiving old logs and removing old versions.
- Rules work in days and S3 runs them about once a day, so nothing changes during a short lab.
- A transition to Standard-IA cannot happen earlier than 30 days.

## 8. Check in the console

![console versions](screenshots/08-console-versions.png)

![console lifecycle rule](screenshots/09-console-lifecycle.png)

**What I saw**

- With **Show versions** on, the console showed the three versions of `test.txt` with the same version IDs as the CLI, all in the **Standard** storage class.
- The **Management** tab showed `week1-lab-rule` as **Enabled** with scope **Entire bucket**.

## 9. Clean up

![cleanup](screenshots/10-cleanup.png)

1. In the console: selected the bucket → **Empty** → typed `permanently delete`, then **Delete** → typed the bucket name.
2. Deleted the local lab folder:

   ```powershell
   cd C:\Users\HP
   Remove-Item -Recurse C:\Users\HP\s3-lab
   ```

3. Verified the bucket is gone: `aws s3api head-bucket --bucket sasmita-week1-lab-5147 --profile tgix` returned `404 Not Found`.

**What I learned:** A versioned bucket cannot be deleted until every version and delete marker is removed. The console **Empty** button removes them all at once.

## Problems faced and how I solved them

| # | Problem | Cause | Fix |
|---|---|---|---|
| 1 | Profile default region set to `us-east-1` | Accepted the default at the `aws login` prompt | Passed `--region ap-south-1` for the bucket; can set the default with `aws configure set region ap-south-1 --profile tgix` |
| 2 | Not sure where to paste the multi-line lifecycle JSON | PowerShell here-strings (`@' ... '@`) need the closing `'@` at the start of a line | Created `lifecycle.json` in Notepad instead |
| 3 | `AWS_PROFILE` on my laptop pointed to another account | Set earlier for a different tool | Used `--profile tgix` on every command |
| 4 | Small files will not transition to Standard-IA | S3 default minimum object size for transitions is 128 KB | Understood; expiration rules still apply |

## Permissions used

No `AccessDenied` errors in this lab. Actions used:

`sts:GetCallerIdentity`, `s3:CreateBucket`, `s3:ListAllMyBuckets`, `s3:ListBucket`, `s3:ListBucketVersions`, `s3:PutObject`, `s3:GetObject`, `s3:GetObjectVersion`, `s3:DeleteObject`, `s3:DeleteObjectVersion`, `s3:PutBucketVersioning`, `s3:GetBucketVersioning`, `s3:PutLifecycleConfiguration`, `s3:GetLifecycleConfiguration`, `s3:DeleteBucket`.

## Command summary

| Command | What it does |
|---|---|
| `aws login --profile <name>` | Sign in through the browser and save short-term credentials |
| `aws sts get-caller-identity` | Show which account and identity the CLI is using |
| `aws s3 mb s3://<bucket> --region <r>` | Create a bucket |
| `aws s3 ls`, `aws s3 ls s3://<bucket>/ --recursive` | List buckets / objects |
| `aws s3 cp <src> <dst> [--recursive]` | Upload or download |
| `aws s3 sync <dir> s3://<bucket>/<prefix>/` | Upload only new or changed files |
| `aws s3 rm s3://<bucket>/<key>` | Delete an object (adds a delete marker if versioned) |
| `aws s3api put-bucket-versioning ... Status=Enabled` | Turn on versioning |
| `aws s3api list-object-versions --bucket <b>` | List versions and delete markers |
| `aws s3api get-object --version-id <id>` | Download a specific version |
| `aws s3api delete-object --version-id <id>` | Permanently delete a version or delete marker |
| `aws s3api put-bucket-lifecycle-configuration` | Apply a lifecycle rule |
| `aws s3api get-bucket-lifecycle-configuration` | Show the lifecycle rule |
| `aws s3api head-bucket --bucket <b>` | Check whether a bucket exists |
