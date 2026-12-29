---
id: SIG-044
title: Deploy frontend and backend on Firebase Hosting and Google Cloud Run
type: idea
status: enriched
domain: web-shop
actor: admin
reported_by: "@zhy1co"
date: 2026-12-28
promoted_to:
  - STORY-022
---

# SIG-044: Deploy frontend and backend on Firebase Hosting and Google Cloud Run

> **Note:** `SIG-043` is reserved by `origin/feature/SIG-043-EPIC-009-paint-by-numbers`, so this signal uses `SIG-044`.

## 1. Captured Observation (Problem or Idea)
Temporary quick tunnels (`trycloudflare.com` and `localhost.run`) expire after network idle, rotate URLs, require restarting `be` with updated `CORS_ORIGIN`, and can fail completely during external outages (on 2026-12-28, Cloudflare's degraded service returned `NXDOMAIN` on `kevin.ns.cloudflare.com` for newly created Quick Tunnels). We need a permanent HTTPS deployment on Firebase so mobile and desktop testing work normally without tunnels.

## 2. Enriched Context
- **Who is affected (`actor`):** `admin` (reliable testing & staging without managing tunnels) and `buyer` (stable, fast HTTPS storefront and configurator).
- **Why does it matter:**
  - Eliminates flaky quick tunnels and manual `CORS_ORIGIN` restarts.
  - Provides a permanent same-origin HTTPS URL (`https://<project>.web.app` or custom domain) where HttpOnly session cookies work cleanly on mobile browsers.
  - Keeps staging and light production cost at **~\$0/month** by combining Always-Free quotas with **Google AI Pro** monthly developer credits.
- **Target Architecture:**
  - **Firebase Hosting** serves the static React/Vite SPA (`fe/dist/`) with a same-origin `/api/**` rewrite to **Google Cloud Run**.
  - **Google Cloud Run** runs the existing Node 22 Fastify backend (`be/Dockerfile`, binding `0.0.0.0:$PORT`, `COOKIE_SECURE=true`, `TRUST_PROXY=true`) — no Fastify rewrite needed.
- **Cost / FinOps Strategy:**
  - Requires upgrading the Firebase project from Spark to **Blaze** (pay-as-you-go) to attach Cloud Run.
  - Cloud Run Always-Free quota (`2M` requests, `180k` vCPU-seconds, `360k` GiB-seconds/month) plus Firebase Hosting free tier covers low/staging traffic at **\$0**.
  - **Google AI Pro** includes **\$10/month** in Google Cloud developer credits (valid 12 months each, claimed via Google AI Studio / Google Developer Program). Linking the Firebase project to the same billing account absorbs minor EU egress, Artifact Registry storage, and export bursts.
  - Avoid Cloud SQL (~\$7–10/mo). Use `AUTH_STORE=memory` for quick staging, or free-tier **Neon / Supabase Postgres** via `DATABASE_URL` when persistent users and orders are needed.
  - Guardrails: set Cloud Run `--max-instances=2` and a **\$5 budget alert** in Google Cloud Billing.
- **Known Constraints for Explore / Govern:**
  - Firebase Hosting → Cloud Run proxy limits: **60s request timeout** and **32 MB response cap** (sufficient for previews and `1×1`–`2×2` `.3MF` ZIPs; oversized `custom` multi-plate exports should later use signed object-storage URLs per `system/06-devops-plan.md`).
  - Scale-to-zero cold starts (~1–2s after idle).
  - Add GitHub Actions auto-deploy (`dev` → staging, `main` → production) once project ID and secrets are configured.

## 3. Next Step
- [x] Promoted to `02-explore/` (`STORY-022`) & planned in `03-govern/` (`GOV-009`: `TASK-032`, `TASK-033`)
