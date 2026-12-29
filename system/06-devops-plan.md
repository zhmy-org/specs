# DevOps & Deployment Plan — žmi_radionica (`zhmy`)

> **Status:** Living Source of Truth
> **Last Updated:** 2026-12-29

---

## 1. Repository & Branching Model (All Repos)

Every repository (`specs`, `fe`, and future `be`, `job-prep-service`, `printer-service`, `cnc-service`, `deploy`) follows the same branch protection flow:

```text
feature/TASK-NNN-*  ──(PR + CI)──▶  dev (protected)  ──▶  release/vX.Y.Z  ──(PR + CI)──▶  main (protected)
```

- **`main`:** Production branch. Only accepts PRs from `release/*` (or `hotfix/*`) with passing CI.
- **`dev`:** Integration branch. Accepts PRs from `feature/*` with passing CI.
- **Versioning:** Semantic Versioning tags (`vX.Y.Z`) per repo so `deploy` can pin exact tested versions of each service.

---

## 2. Independent Deployment Strategy (Single-Service Change)

Because each deployable unit lives in its own repository:
- **Change in `fe` only:** `fe` CI builds `dist/` (or `fe` Docker image) and deploys static assets / `fe` container. `be` and `job-prep-service` are untouched.
- **Change in `be` only:** `be` CI runs tests + DB migration check, builds `be` Docker image, and rolls out `be` container only.
- **Change in `job-prep-service` only:** `job-prep-service` CI builds worker image/package; the workshop machine pulls the new version and restarts the worker daemon.
- **Change in `specs` only:** No runtime redeployment; triggers documentation/contract review.

---

## 3. Environments

| Environment | Purpose | Deployed Services | Hosting Target |
|---|---|---|---|
| **Local Dev** | Developer machine | `fe` (`npm run dev`), plus `deploy/docker-compose.dev.yml` for `be`, DB, Queue, MinIO, `job-prep-service` | Local Docker / Node |
| **Staging** *(Live)* | Permanent HTTPS staging & mobile/desktop testing | `main` branch releases of `fe` (Firebase Hosting) and `be` (`zhmy-be` on Cloud Run, `AUTH_STORE=memory`, `__session` cookie, `Cache-Control: private, no-store`) | **Firebase Hosting** (`zhmy-org.web.app` / `radionica.zhmy.org`, Cloudflare DNS-only CNAME) + **Google Cloud Run** (`europe-west1`, `min=0`, `max=2`, `2Gi` / `1` vCPU, `60s` timeout) |
| **Production** | Live **žmi_radionica** store & workshop | `main` branch releases of `fe`, `be`, managed DB/Queue/Storage + Workshop PC running `job-prep-service` | `TBD` (Cloud VPS / Managed PaaS + Local Workshop Machine) |

---

## 4. Current Live CI/CD (`fe` & `be`)
- **Frontend (`fe`):**
  - **Build Command:** `npm run build` (`tsc --noEmit && vite build`)
  - **CI Checks:** `Build & Typecheck` + `Branch Flow Guard` (`fe/.github/workflows/ci.yml`)
  - **Hosting:** **Firebase Hosting** (project `zhmy-org`, `https://zhmy-org.web.app`, custom domain `https://radionica.zhmy.org` via Cloudflare DNS-only CNAME), deployed via `workflow_dispatch` workflow `fe/.github/workflows/deploy-firebase.yml`.
- **Backend (`be`):**
  - **Build & Verify:** `npm run prisma:generate && npm run typecheck && npm test && npm run build` (`be/.github/workflows/ci.yml`)
  - **Hosting:** **Google Cloud Run** (`zhmy-be` in Tier-1 **`europe-west1`**, multi-stage Node 22 `Dockerfile`, `AUTH_STORE=memory`, `SESSION_COOKIE_NAME=__session`, `COOKIE_SECURE=true`, `TRUST_PROXY=true`, `min=0`, `max=2`, `2Gi` / `1` vCPU, `60s` timeout), deployed via `be/.github/workflows/deploy-cloud-run.yml` (`workflow_dispatch` + reusable `workflow_call`).
- **Billing & Architecture:** Linked to existing Blaze billing account `Firebase Payment` (Google AI Pro credits + \$1 monthly budget alert). See [`ADR-004`](./07-adr/ADR-004-firebase-hosting-and-cloud-run-staging.md). Future 3-pillar split (`radionica`, `studio`, `igraonica` under `zhmy.org`) is tracked in `SIG-046`.

---

## 5. Planned Infrastructure & Operations (`be` + `job-prep-service`)

### 5.1 Packing Into 1 System (`deploy` Repo — Planned)
- Maintain a `deploy` repository containing:
  - `docker-compose.yml` for local full-stack spin-up and single-host VPS deployment.
  - `.env.example` documenting every required environment variable (never commit real secrets).
  - Reverse proxy config (e.g., Caddy or Nginx) routing `/` → `fe` and `/api/*` → `be` over HTTPS.

### 5.2 Remote Workshop Machine (`job-prep-service`)
- Runs as a Docker container or system service (`systemd` / Windows Service) on the workshop PC.
- **Network Security:** Connects **outbound-only** over TLS to the cloud Queue/API and Object Storage using a scoped machine API key/token. No public ports opened on the workshop router.
- **Auto-Restart & Health:** Configured with `restart: unless-stopped` and periodic heartbeat reporting to `be` so Admin UI can show whether the workshop machine is `ONLINE` or `OFFLINE`.

### 5.3 Secrets, Backups & Observability *(Planned)*
- **Secrets:** Managed via environment variables / secret manager (DB credentials, JWT signing key, S3 keys, worker token).
- **Backups:** Automated daily encrypted backups of Primary DB + lifecycle retention policy on Object Storage fabrication artifacts.
- **Logs & Alerts:** Structured JSON logs per service; alert workshop owner on failed fabrication jobs or dead-letter queue entries.
