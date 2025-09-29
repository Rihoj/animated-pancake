# 🔐 On-Demand Database Tunnel

A port7777.com-style secure database tunnel with auto-shutdown features, built for minimal cost and maximum security.

## ✨ Features

- **🎛️ Easy Control**: Web interface + CLI for starting/stopping
- **⏱️ 1-Hour Sessions**: Supports long-running database sessions
- **🔧 GUI Compatible**: Works with MySQL Workbench, DBeaver, etc.
- **🔒 Ultra Secure**: SSM Session Manager (no SSH keys, MFA required)
- **💰 Cost Optimized**: ~$0.20-0.50/month (vs $3.50/month always-on)
- **⚡ Fast Boot**: <60 seconds startup time
- **🔄 Auto-Shutdown**: Stops after 75 minutes of inactivity

Full documentation is maintained in the `docs/` directory. The root README provides a quick GUI-focused path; see `docs/usage.md` for advanced usage (API, port forwarding, CLI examples).

## Quick Start (GUI)

1. Deploy the tunnel infrastructure (Serverless):

```bash
serverless deploy --config serverless.yml --stage prod
```

2. Open the web UI (deployed SPA) in your browser and sign in via Cognito:

- Visit: https://YOUR_API_GATEWAY_DOMAIN/tunnel-ui

3. Once signed in you can start/stop the tunnel from the web UI and follow the on-screen instructions to port-forward and connect your client.

For more advanced workflows (CLI, raw API, troubleshooting, deployment details), see the docs:

- [docs/index.md](docs/index.md) — documentation home
- [docs/usage.md](docs/usage.md) — quick start and advanced usage
- [docs/deployment.md](docs/deployment.md) — deployment notes
- [docs/security.md](docs/security.md) — PKCE, cookies, MFA notes
- [docs/functions.md](docs/functions.md) — Lambda/function reference
- [docs/testing.md](docs/testing.md) — how to run tests
