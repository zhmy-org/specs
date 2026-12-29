---
id: TASK-032
type: task
title: Prepare be Cloud Run container, /api/v1/health, __session cookie & Cache-Control headers
status: done
story: STORY-022
epic: null
domain: admin-auth
repo: be
components:
  - Dockerfile
  - .dockerignore
  - .env.example
  - src/app.ts
  - tests/auth.test.ts
  - .github/workflows/deploy-cloud-run.yml
branch: feature/TASK-032-be-cloud-run-container
assignee: "@zhy1co"
date: 2026-12-28
---

# TASK-032: Prepare `be` Cloud Run container, `/api/v1/health`, `__session` cookie & `Cache-Control` headers

## Implementation Plan
Prepare `zhmy-org/be` to run cleanly inside Google Cloud Run behind Firebase Hosting's `/api/**` rewrite (`europe-west1`, `AUTH_STORE=memory`, `SESSION_COOKIE_NAME=__session`, `COOKIE_SECURE=true`, `TRUST_PROXY=true`).

## Acceptance Criteria (ACs)
- [x] `AC-1`: Multi-stage `be/Dockerfile` (Node 22 slim, `npm ci`, `npm run prisma:generate`, `npm run build`, prune devDependencies, run as non-root `node` user, default `HOST=0.0.0.0`, `PORT=8080`) plus `be/.dockerignore` (excludes `node_modules`, `dist`, `.env*`, `.git`, `tests`).
- [x] `AC-2`: `GET /api/v1/health` is registered alongside `GET /health` in `be/src/app.ts`, returning `{ status: 'ok', service: 'zhmy-be', store: config.authStore, modules: ['auth', 'maps', 'orders'] }`.
- [x] `AC-3`: An `onSend` hook sets `Cache-Control: private, no-store` on all `/api/*` responses that do not already specify a stricter cache directive, preventing Firebase Hosting CDN from caching dynamic/authenticated payloads across users.
- [x] `AC-4`: `be/.env.example` documents Cloud Run + Firebase Hosting variables (`SESSION_COOKIE_NAME=__session`, `COOKIE_SECURE=true`, `TRUST_PROXY=true`, `AUTH_STORE=memory`, `HOST=0.0.0.0`, `PORT=8080`, `CORS_ORIGIN`), and `tests/auth.test.ts` adds assertions verifying `GET /api/v1/health` (including `modules`), `Cache-Control: private, no-store` on `/api/*`, and `__session` cookie round-trip auth.
- [x] `AC-5`: `be/.github/workflows/deploy-cloud-run.yml` supports both `workflow_dispatch` and reusable `workflow_call` (parameterized `service_name`, `region`, `memory`, `cpu`, `max_instances`, `timeout`, `allow_unauthenticated`, `auth_store`, `cors_origin`) targeting `europe-west1` with FinOps defaults (`--min-instances=0`, `--max-instances=2`, `--memory=2Gi`, `--cpu=1`, `--timeout=60`, `SESSION_COOKIE_NAME=__session`, `COOKIE_SECURE=true`, `TRUST_PROXY=true`), and existing `be` CI (`typecheck`, `test`, `build`) passes 100%.

## Verification Steps
- [x] All ACs above verified
- [x] `npm run prisma:generate`, `npm run typecheck`, `npm test`, and `npm run build` pass (31/31 Vitest passed)
- [x] PRs merged into `dev`/`main` (`zhmy-org/be` PRs #7, #8, #9, #10, #11, #12) and linked in `GOV-009-gate.md`
