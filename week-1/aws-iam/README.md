# Day 3: AWS Regions, AZs and IAM

## Global infrastructure

- **Region:** A geographic area with multiple data centres, for example `ap-south-1` (Mumbai). Most resources are created in one Region.
- **Availability Zone (AZ):** One or more isolated data centres inside a Region, for example `ap-south-1a`. Spread resources across AZs for high availability.
- **Edge location:** Used by CloudFront and Route 53 for low-latency delivery.

```bash
aws ec2 describe-regions --query "Regions[].RegionName" --output table
aws ec2 describe-availability-zones --region ap-south-1 --output table
```

## IAM concepts

| Concept | What it is |
|---|---|
| **User** | A person or app with long-term credentials (password and/or access keys) |
| **Group** | A set of users; attach policies to the group instead of each user |
| **Role** | An identity with temporary credentials, assumed by users, services (EC2, Lambda) or other accounts |
| **Policy** | A JSON document that allows or denies actions on resources |

## Policy example (read-only on one bucket)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:ListBucket", "s3:GetObject"],
      "Resource": [
        "arn:aws:s3:::<BUCKET_NAME>",
        "arn:aws:s3:::<BUCKET_NAME>/*"
      ]
    }
  ]
}
```

## How AWS evaluates permissions

1. Everything is denied by default.
2. An explicit `Allow` grants access.
3. An explicit `Deny` always wins over an `Allow`.

## Best practices

- Enable MFA on every user.
- Do not use the root user for daily work.
- Grant least privilege; add permissions only when needed.
- Prefer roles (temporary credentials) over long-term access keys.
- Never share or commit access keys.

## Useful commands

```bash
aws sts get-caller-identity
aws iam get-user
aws iam list-attached-user-policies --user-name <USER>
aws iam list-groups-for-user --user-name <USER>
```

## Practice log

- [ ] Logged in, changed temporary password, enabled MFA
- [ ] Explored my IAM user, groups and attached policies
- [ ] Read a policy and explained what it allows
- [ ] Screenshots saved to SharePoint

## What I learned / challenges

- 
