# Usage & Quick Start

## Features

- Easy Control: Web interface + CLI for starting/stopping
- 1-Hour Sessions: Supports long-running database sessions
- GUI Compatible: Works with MySQL Workbench, DBeaver, etc.
- Ultra Secure: SSM Session Manager (no SSH keys, MFA required)
- Cost Optimized: ~$0.20-0.50/month (vs $3.50/month always-on)
- Fast Boot: <60 seconds startup time
- Auto-Shutdown: Stops after 75 minutes of inactivity

## Quick Start

### 1. Deploy the Tunnel

```bash
# Deploy tunnel infrastructure
serverless deploy --config serverless.yml --stage prod

# NOTE: A CLI wrapper will be provided in a future release. For now use the API examples below.
```

### 2. Grant User Access

Attach the generated IAM policy to developers:

```bash
# Get policy ARN from deployment output
POLICY_ARN=$(aws cloudformation describe-stacks \
  --stack-name starlight-dominion-tunnel-prod \
  --query 'Stacks[0].Outputs[?OutputKey==`TunnelUserPolicyArn`].OutputValue' \
  --output text)

# Attach to developer user
aws iam attach-user-policy \
  --user-name DEVELOPER_USERNAME \
  --policy-arn $POLICY_ARN
```

### 3. Start Using the Tunnel

#### Option A: API (temporary CLI replacement)

Start the tunnel:

```bash
curl -X POST "${API_BASE:-https://YOUR_API_GATEWAY}/tunnel" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <ID_TOKEN_OR_AWS_AUTH>" \
  -d '{"action":"start"}'
```

Check status:

```bash
curl -X GET "${API_BASE:-https://YOUR_API_GATEWAY}/tunnel" \
  -H "Authorization: Bearer <ID_TOKEN_OR_AWS_AUTH>"
```

Stop the tunnel:

```bash
curl -X POST "${API_BASE:-https://YOUR_API_GATEWAY}/tunnel" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <ID_TOKEN_OR_AWS_AUTH>" \
  -d '{"action":"stop"}'
```

#### Option B: Web Interface

1. Use the deployed SPA endpoint (served by the `auth_handler` Lambda) at `/tunnel-ui` on your API Gateway base URL, for example:

   https://YOUR_API_GATEWAY_DOMAIN/tunnel-ui

2. Or host the static SPA yourself: copy `infrastructure/functions/static/tunnel/index.html` and update the inline API URL(s) in the script to point to your API Gateway base URL before opening it in a browser.

## Connection Methods

### Port Forwarding (recommended)

1. Start the tunnel (see API example above)
2. Start port forwarding using the SSM session command printed in the tunnel status response
3. Connect with MySQL client:

```bash
mysql -h 127.0.0.1 -P 3307 -u stellar -p users
```

### GUI Tools (MySQL Workbench, DBeaver)

Configure your GUI tool as follows once port forwarding is active:

- Host: `127.0.0.1`
- Port: `3307`
- Username: `stellar`
- Database: `users`
- Password: [Get from Secrets Manager]
# Usage & Quick Start

## Features

- Easy Control: Web interface + CLI for starting/stopping
- 1-Hour Sessions: Supports long-running database sessions
- GUI Compatible: Works with MySQL Workbench, DBeaver, etc.
- Ultra Secure: SSM Session Manager (no SSH keys, MFA required)
- Cost Optimized: ~$0.20-0.50/month (vs $3.50/month always-on)
- Fast Boot: <60 seconds startup time
- Auto-Shutdown: Stops after 75 minutes of inactivity

## Quick Start

### 1. Deploy the Tunnel

```bash
# Deploy tunnel infrastructure
serverless deploy --config serverless.yml --stage prod

# Make CLI script executable
chmod +x scripts/tunnel-control.sh
```

### 2. Grant User Access

Attach the generated IAM policy to developers:

```bash
# Get policy ARN from deployment output
POLICY_ARN=$(aws cloudformation describe-stacks \
  --stack-name starlight-dominion-tunnel-prod \
  --query 'Stacks[0].Outputs[?OutputKey==`TunnelUserPolicyArn`].OutputValue' \
  --output text)

# Attach to developer user
aws iam attach-user-policy \
  --user-name DEVELOPER_USERNAME \
  --policy-arn $POLICY_ARN
```

### 3. Start Using the Tunnel

#### Option A: API (recommended, temporary)

```bash
# Start tunnel
./scripts/tunnel-control.sh start

# Check status
./scripts/tunnel-control.sh status

# Connect with port forwarding
./scripts/tunnel-control.sh connect

# Stop tunnel
./scripts/tunnel-control.sh stop
```

#### Option B: Web Interface

1. Use the deployed SPA endpoint (served by the `auth_handler` Lambda) at `/tunnel-ui` on your API Gateway base URL, for example:

  https://YOUR_API_GATEWAY_DOMAIN/tunnel-ui

2. Or host the static SPA yourself: copy `infrastructure/functions/static/tunnel/index.html` and update the inline API URL(s) in the script to point to your API Gateway base URL before opening it in a browser.

## Connection Methods

See `usage.md` for port forwarding, GUI tool configs, and direct terminal access examples.
