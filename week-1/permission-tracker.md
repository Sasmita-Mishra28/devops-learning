# Permission Tracker – Week 1

Record every `AccessDenied` / `UnauthorizedOperation` error here, then share it with your manager.

| # | Date | Task | Service | Action that failed | Error message (short) | Permission requested | Status |
|---|---|---|---|---|---|---|---|
| 1 | | | | | | | Pending |

## How to find the missing permission

1. Read the error. It usually names the action, for example `s3:CreateBucket` or `ec2:RunInstances`.
2. If the message is encoded, decode it (needs `sts:DecodeAuthorizationMessage`):
   ```bash
   aws sts decode-authorization-message --encoded-message <message>
   ```
3. Check the action in the [Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html).
4. Ask only for the specific action and resource you need (least privilege).
