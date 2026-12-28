# ADR-0003: Asymmetric JWT validated at gateway and services

- Status: Accepted
- Date: 2026-12-15

## Context
The gateway must not be the only security boundary, but sharing a signing secret across services spreads risk.

## Decision
- User Service signs access tokens with a private key (RS256/ES256) and publishes the public key at `/.well-known/jwks.json`.
- The gateway and each service act as OAuth2 resource servers validating tokens via JWKS, and enforce roles with `@PreAuthorize`.
- Access tokens: 10-15 minutes. Refresh tokens: opaque, stored hashed, rotated on use, reuse revokes the token family.
- **Browser flow:** the refresh token is delivered as an HttpOnly cookie by Next.js route handlers (`/api/auth/login|refresh|logout`), which proxy to user-service. The access token is held in memory and sent to the gateway in the `Authorization` header. Nginx routes `/api/v1/**` to the gateway and `/api/auth/**` to Next.js.
- The gateway strips client-supplied identity/correlation headers.
- Payment webhooks are public routes protected by provider signature verification.

## Consequences
- (+) Defence in depth; services can't mint tokens; key rotation possible via `kid`.
- (-) Every service needs resource-server config; short token life requires refresh logic in the frontend.
