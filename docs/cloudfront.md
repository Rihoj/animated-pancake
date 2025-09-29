# Deploying the CloudFront static assets stack

This repository splits the tunnel functions (deployed in `us-east-2`) from the
CloudFront + ACM + Route53 resources which must be created in `us-east-1` for
CloudFront TLS certificates.

Files:
- `serverless-cloudfront.yml` — CloudFormation template with S3, OAI, CloudFront,
  ACM (DNS validation), and Route53 records. Deploy this file in `us-east-1`.

Prerequisites:
- You must own the parent domain `rayprogramming.com` in Route53. Obtain the
  Hosted Zone ID for `rayprogramming.com`.

Find HostedZoneId:

```bash
aws route53 list-hosted-zones | jq -r '.HostedZones[] | select(.Name=="rayprogramming.com.") | .Id'
```

Deploy instructions (recommended):

1. Switch AWS region to us-east-1 (CloudFront ACM must be in us-east-1):

```bash
export AWS_REGION=us-east-1
```

2. Deploy the CloudFormation template (example using AWS CLI):

```bash
aws cloudformation deploy \
  --template-file serverless-cloudfront.yml \
  --stack-name starlight-cloudfront-<stage> \
  --parameter-overrides HostedZoneId=Z123456ABCDEFG \
  --capabilities CAPABILITY_NAMED_IAM
```

3. After deployment, note the outputs:
- `StaticAssetsBucketName` — bucket to upload static files to
- `StaticAssetsDistributionDomain` — CloudFront domain
- `StaticAssetsDomain` — assets.sdadmin.rayprogramming.com

4. Upload files to the bucket with correct Content-Type and Cache-Control (example):

```bash
aws s3 cp infrastructure/functions/static/tunnel/styles.css s3://BUCKET_NAME/styles.css --content-type text/css
aws s3 cp infrastructure/functions/static/tunnel/main.js s3://BUCKET_NAME/main.js --content-type application/javascript
aws s3 cp infrastructure/functions/static/tunnel/favicon.ico s3://BUCKET_NAME/favicon.ico --content-type image/x-icon
```

Notes:
- The ACM certificate is DNS-validated automatically via the Route53 record
  created in the template (requires the HostedZoneId to be correct and the
  account to own the hosted zone).
- Use versioned filenames and long TTLs to avoid CloudFront invalidations.
- If you prefer to manage ACM separately (e.g., already have cert ARN in
  us-east-1), modify the template to accept an ACM ARN instead of creating
  one.
