# Domain Contracts — Unified Auth & RBAC (`admin-auth`)

> **Status:** **Live (v1)** — Implemented in `zhmy-workshop/be`
> **Last Updated:** 2026-12-27

## Unified Auth Endpoints (`be`)

Sessions use SHA-256 hashed tokens stored in `HttpOnly` / `SameSite=Lax` cookies (`Secure` controlled via `COOKIE_SECURE`). Passwords are hashed with async native `crypto.argon2` (`argon2id`, `scrypt` fallback on older runtimes). Login performs dummy-hash verification for unknown emails to resist timing enumeration (`SIG-036`), and expired sessions are pruned periodically.

| Method | Path | Description | Auth / Guards |
|---|---|---|---|
| `POST` | `/api/v1/auth/register` | Register a `CUSTOMER` account with `{ email, name, password }`; sets session cookie (`201`, `409` on duplicate) | Public (Rate-Limited) |
| `POST` | `/api/v1/auth/login` | Authenticate user (`CUSTOMER` / `OPERATOR` / `ADMIN`) with `{ email, password }`; sets session cookie | Public (Rate-Limited) |
| `POST` | `/api/v1/auth/logout` | Revoke current session & clear auth cookie | Authenticated |
| `GET` | `/api/v1/auth/me` | Return current `{ id, email, name, role }` (`401` if unauthenticated) | Authenticated |

## Roles & Access Control
- **`CUSTOMER`:** Access to interactive map customization & `POST /api/v1/maps/preview` (`403` on `/api/v1/admin/*`).
- **`OPERATOR` / `ADMIN`:** Full access including `POST /api/v1/admin/maps/export`.

## Security Middleware & Error Codes
- `@fastify/helmet` security headers and global rate limit (`120/min`, `TRUST_PROXY` configurable).
- `401 UNAUTHORIZED` — Missing, expired, or invalid credentials/session.
- `403 FORBIDDEN` — Valid session, but role lacks permission for the target action.
- `409 CONFLICT` — Email already registered.
- `429 TOO_MANY_REQUESTS` — Rate limit exceeded.
