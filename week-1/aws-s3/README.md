# Day 4: AWS CLI and S3

## Configure the AWS CLI

```bash
aws --version
aws configure sso            # if using IAM Identity Center
# or: aws configure          # if using IAM user access keys (never commit them)
aws sts get-caller-identity --profile <PROFILE>
```

## Bucket basics

Bucket names are globally unique, lowercase, 3–63 characters.

```bash
BUCKET=<your-unique-bucket-name>
REGION=ap-south-1

aws s3 mb s3://$BUCKET --region $REGION
aws s3 ls
```

## Upload and download

```bash
echo "hello s3" > test.txt
aws s3 cp test.txt s3://$BUCKET/
aws s3 ls s3://$BUCKET/
aws s3 cp s3://$BUCKET/test.txt downloaded.txt
aws s3 sync ./folder s3://$BUCKET/folder/
```

## Versioning

```bash
aws s3api put-bucket-versioning --bucket $BUCKET --versioning-configuration Status=Enabled
aws s3api get-bucket-versioning --bucket $BUCKET

echo "version 2" > test.txt
aws s3 cp test.txt s3://$BUCKET/
aws s3api list-object-versions --bucket $BUCKET --prefix test.txt
```

## Lifecycle rule (example)

`lifecycle.json`:

```json
{
  "Rules": [
    {
      "ID": "cleanup-old-versions",
      "Status": "Enabled",
      "Filter": { "Prefix": "" },
      "Transitions": [{ "Days": 30, "StorageClass": "STANDARD_IA" }],
      "NoncurrentVersionExpiration": { "NoncurrentDays": 7 },
      "Expiration": { "Days": 90 }
    }
  ]
}
```

```bash
aws s3api put-bucket-lifecycle-configuration --bucket $BUCKET --lifecycle-configuration file://lifecycle.json
aws s3api get-bucket-lifecycle-configuration --bucket $BUCKET
```

## Cleanup

A versioned bucket must have every version deleted before the bucket can be removed. The easiest way is the console: select the bucket, choose **Empty**, then **Delete**.

```bash
aws s3 rm s3://$BUCKET --recursive   # removes current versions only
aws s3 rb s3://$BUCKET               # fails if old versions remain
```

## Practice log

- [ ] CLI configured and `get-caller-identity` works
- [ ] Bucket created, files uploaded and downloaded
- [ ] Versioning enabled and tested
- [ ] Lifecycle rule applied
- [ ] Bucket emptied and deleted
- [ ] Screenshots saved to SharePoint

## What I learned / challenges

- 
