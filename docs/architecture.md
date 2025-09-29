# Architecture

```
┌──────────────────────────────────────────────────────┐
│                 Developer Machine                    │
│  ┌─────────────────┐    ┌─────────────────────────┐  │
│  │ MySQL Workbench │    │ CLI / Web Interface     │  │
│  │ localhost:3307  │    │ tunnel-control.sh       │  │
│  └─────────────────┘    └─────────────────────────┘  │
└──────────────────────────────────────────────────────┘
                           │
                    ┌──────▼──────┐
                    │ AWS SSM     │
                    │ Session Mgr │
                    └──────┬──────┘
                           │ Encrypted
                    ┌──────▼───────┐
                    │ EC2 Instance │
                    │ t4g.nano     │
                    │ Auto-shutdown│
                    └──────┬───────┘
                           │ Port 3306
                    ┌──────▼──────┐
                    │ Aurora      │
                    │ Serverless  │
                    │ v2          │
                    └─────────────┘
```

Responsibilities
- API Gateway + Lambda (`tunnel_control`) implement control endpoints (start/stop/status).
- `auth_handler` serves the SPA and manages Cognito authentication and session cookies.
- EC2 instance acts as the ephemeral tunnel host reachable via SSM Session Manager.
