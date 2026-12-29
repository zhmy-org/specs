---
id: STORY-022
type: story
title: Permanent HTTPS Staging via Firebase Hosting and Google Cloud Run
status: done
signals:
  - SIG-044
epic: null
iteration: 1
tasks:
  - TASK-032
  - TASK-033
domains:
  - web-shop
  - admin-auth
repos:
  - be
  - fe
journeys:
  - UJ-001
  - UJ-003
  - UJ-004
actor: admin
living_docs:
  - system/06-devops-plan.md
  - system/07-adr/ADR-004-firebase-hosting-and-cloud-run-staging.md
owner: "@zhy1co"
date: 2026-12-28
---

# STORY-022: Permanent HTTPS Staging via Firebase Hosting and Google Cloud Run

> **Standalone Story:** Promotes `SIG-044` directly into Stage 03 (`GOV-009`: `TASK-032` + `TASK-033`) without an Epic umbrella.

## Value Statement
**As an** admin testing on mobile and desktop (and a buyer evaluating the storefront), **I want** the app hosted on a permanent same-origin HTTPS URL via **Firebase Hosting** rewriting `/api/**` to **Google Cloud Run** (`europe-west1`), **so that** testing and staging work reliably without expiring tunnels, DNS outages, or manual `CORS_ORIGIN` restarts while staying at ~\$0/month.

## Acceptance Criteria
1. **Same-Origin HTTPS Hosting (`fe`):** Firebase Hosting serves `fe/dist/` with immutable caching for `/assets/**`, `no-cache` for `/index.html`, SPA fallback (`**` → `/index.html`), and `/api/**` rewrite to Cloud Run service `zhmy-be` in Tier-1 region **`europe-west1`**.
2. **Session Cookie & CDN Hygiene (`be`):** Firebase Hosting strips all cookies except **`__session`** on proxied requests. `be` supports `SESSION_COOKIE_NAME=__session` with `COOKIE_SECURE=true` and `TRUST_PROXY=true`, and emits `Cache-Control: private, no-store` on all `/api/*` responses so CDN never caches authenticated responses across users.
3. **Health Check Through Rewrite (`be`):** `GET /api/v1/health` returns `200` (`{ status: 'ok', service: 'zhmy-be', store, modules: ['auth', 'maps', 'orders'] }`) alongside existing `GET /health` so end-to-end health probes and module discovery work cleanly through Firebase Hosting's `/api/**` rewrite.
4. **Zero-Cost Start & FinOps Guardrails:** Starts on `AUTH_STORE=memory` (auto-seeded dev accounts for immediate testing) with Cloud Run `--min-instances=0`, `--max-instances=2`, `--memory=2Gi`, `--cpu=1`, and `--timeout=60` inside Always-Free Tier-1 `europe-west1`, backed by **Google AI Pro** (\$10/mo developer credits) and a **\$5 billing alert**. Avoid Cloud SQL; document future Neon/Supabase Postgres transition via `DATABASE_URL`.
5. **Reproducible Multi-Service Deploy Workflows:** `be/.github/workflows/deploy-cloud-run.yml` exposes both `workflow_dispatch` and reusable `workflow_call` (parameterized `service_name`, `region`, `memory`, `cpu`, `max_instances`, `timeout`, `allow_unauthenticated`) so future services (figurines, picture-frame printing, etc.) plug in via either private BFF calls behind `zhmy-be` or prefix-ordered `/api/v1/<service>/**` rewrites above `/api/**` in `fe/firebase.json`.

## Task Plan (Handed off to Govern)
- [x] `TASK-032` (`be`): [`TASK-032-be-cloud-run-container-and-firebase-cookie-compat.md`](../../../govern/done/STORY-022-firebase-hosting-and-cloud-run/TASK-032-be-cloud-run-container-and-firebase-cookie-compat.md)
- [x] `TASK-033` (`fe`): [`TASK-033-fe-firebase-hosting-config-and-deploy.md`](../../../govern/done/STORY-022-firebase-hosting-and-cloud-run/TASK-033-fe-firebase-hosting-config-and-deploy.md)

## Living Docs to Update Before Done
- [x] `system/06-devops-plan.md`
- [x] `system/07-adr/ADR-004-firebase-hosting-and-cloud-run-staging.md` (accepted & updated alongside closeout)

## Linked Governance & Outcomes
- Govern: `GOV-009` (done — `be` PRs #7–#12, `fe` PRs #11–#12, #14–#15; live on `https://zhmy-org.web.app` + `https://radionica.zhmy.org` cert minting)
- Evolve: *Future 3-pillar split (`radionica`, `studio`, `igraonica`) tracked as intent in `SIG-046`*
