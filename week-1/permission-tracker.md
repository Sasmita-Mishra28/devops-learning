# Permission Tracker – Week 1

Record every `AccessDenied` / `UnauthorizedOperation` error here, then share it with your manager.

| # | Date | Task | Service | Action that failed | Error message (short) | Permission requested | Status |
|---|---|---|---|---|---|---|---|
| – | 25-Dec-2026 | Day 4: AWS CLI and S3 lab | S3, STS | None | No AccessDenied errors | None needed | Done |

| – | 25-Dec-2026 | Day 5: Budget alert | Budgets | None | No AccessDenied errors | None needed | Done |
| – | 25-Dec-2026 | Day 5: EC2 launch, SSH, cleanup | EC2 | None | No AccessDenied errors | None needed | Done |

### Permissions used per lab

| Lab | Actions used |
|---|---|
| Day 4: CLI and S3 | `sts:GetCallerIdentity`, `s3:CreateBucket`, `s3:ListAllMyBuckets`, `s3:ListBucket`, `s3:ListBucketVersions`, `s3:PutObject`, `s3:GetObject`, `s3:GetObjectVersion`, `s3:DeleteObject`, `s3:DeleteObjectVersion`, `s3:PutBucketVersioning`, `s3:GetBucketVersioning`, `s3:PutLifecycleConfiguration`, `s3:GetLifecycleConfiguration`, `s3:DeleteBucket` |
| Day 5: Budget | `budgets:ViewBudget`, `budgets:ModifyBudget` |
| Day 5: EC2 | `ec2:RunInstances`, `ec2:CreateKeyPair`, `ec2:CreateSecurityGroup`, `ec2:AuthorizeSecurityGroupIngress`, `ec2:CreateTags`, `ec2:Describe*`, `ec2:TerminateInstances`, `ec2:DeleteSecurityGroup`, `ec2:DeleteKeyPair` |

## How to find the missing permission

1. Read the error. It usually names the action, for example `s3:CreateBucket` or `ec2:RunInstances`.
2. If the message is encoded, decode it (needs `sts:DecodeAuthorizationMessage`):
   ```bash
   aws sts decode-authorization-message --encoded-message <message>
   ```
3. Check the action in the [Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html).
4. Ask only for the specific action and resource you need (least privilege).
