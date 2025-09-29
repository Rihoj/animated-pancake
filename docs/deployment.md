# Deployment & Serverless

## Deploying

This project uses the Serverless Framework and AWS resources (Lambda, API Gateway, EC2, SSM).

```bash
serverless deploy --config serverless.yml --stage prod
```

Keep secrets and configuration in environment variables declared in `serverless.yml` and do not commit secrets to the repository.

## Removing

```bash
serverless remove --config serverless.yml --stage prod
```

## Environment Variables

- See individual function docs for required env vars (e.g., `INSTANCE_ID`, `CLIENT_ID`, `USER_POOL_ID`, `USER_POOL_DOMAIN`).

## Notes

- The infrastructure includes a Cognito-backed login for the tunnel UI and an EC2 instance launched to host the SSM session.
- IAM permissions are scoped to resources with the `TunnelControl: managed` tag.
