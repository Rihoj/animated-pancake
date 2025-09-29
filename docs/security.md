# Security

This page captures security-relevant decisions and configuration.

## PKCE (Proof Key for Code Exchange)

The project enables PKCE for the Cognito Hosted UI Authorization Code flow to mitigate authorization code interception attacks.

Implementation details:
- On `/login`, the server generates a `code_verifier` (random base64url string, 43-128 chars) and derives a `code_challenge` using SHA256 (S256).
- The `code_challenge` is sent in the authorization request to Cognito (`/oauth2/authorize`), and the `code_verifier` is stored in a short-lived HttpOnly Secure cookie named `tunnel_code_verifier` (Max-Age=300).
- After the user authenticates at Cognito and Cognito redirects back to `/callback`, the Lambda reads `tunnel_code_verifier` and includes `code_verifier` in the `/oauth2/token` exchange.
- The `tunnel_code_verifier` cookie is cleared immediately after the exchange.

Why server-side cookie for verifier?
- Keeping the `code_verifier` out of browser JS reduces exposure (not stored in localStorage or accessible to scripts). The cookie is HttpOnly and short-lived to reduce replay risk.

Notes / Cognito configuration:
- Ensure the Cognito App Client is configured to allow Authorization Code flow and has the callback URL configured.
- If you prefer a pure-SPA flow where the browser performs PKCE, generate the `code_verifier` in JS and handle storage accordingly (but that exposes it to the page context).

## Session cookie

- The Id token is stored in an HttpOnly Secure cookie named `tunnel_id_token` with `SameSite=Lax` so the SPA can retrieve the token by calling `/session` (the SPA does not directly access the cookie).

## MFA and IAM

- Tunnel control requires AWS credentials with an attached policy (deployment outputs a policy ARN). MFA is recommended for interactive API access and is part of the recommended operational workflow.
