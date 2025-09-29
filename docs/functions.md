# Functions (Lambda) Reference

This directory contains two main Lambda handlers used by the application:

1. `tunnel_control.lambda_handler`
   - Purpose: Start/stop and check status of the EC2 tunnel instance.
   - Handler: `tunnel_control.lambda_handler`
   - Environment variables: `INSTANCE_ID` (required)
   - Endpoints:
     - `POST /tunnel` - body: `{"action": "start|stop"}`
     - `GET /tunnel` - returns status

2. `auth_handler.lambda_handler`
   - Purpose: Serve SPA, handle sign-in and callback flows with Cognito, return session token via `/session`.
   - Handler: `auth_handler.lambda_handler`
   - Important endpoints:
     - `GET /login` - serves login page and sets short-lived `tunnel_code_verifier` cookie for PKCE flows
     - `POST /login` - server-side username/password authentication (Cognito `USER_PASSWORD_AUTH` / admin fallback)
     - `GET /callback` - receives OAuth2 Authorization Code callback and exchanges code for tokens (reads `tunnel_code_verifier` cookie if present)
     - `GET /tunnel-ui` - serves SPA `index.html`
     - `GET /session` - returns `id_token` from HttpOnly cookie as JSON (SPA calls this endpoint)
     - `GET /logout` - clears the `tunnel_id_token` cookie and redirects to `/login`

## Tests

- Unit tests for helper functions are located under `infrastructure/functions/tests/` (includes PKCE helper tests).
