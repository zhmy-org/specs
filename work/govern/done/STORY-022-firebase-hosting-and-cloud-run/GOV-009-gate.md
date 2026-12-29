---
id: GOV-009
title: Firebase Hosting & Google Cloud Run Staging Deployment
status: done
epic: null
stories:
  - STORY-022
task_ids:
  - TASK-032
  - TASK-033
signals:
  - SIG-044
repos_touched:
  - be
  - fe
implementer: "@zhy1co"
date: 2026-12-28
---

# GOV-009: Firebase Hosting & Google Cloud Run Staging Deployment

## Summary of Changes (Planned)
- **`TASK-032` (`be`):** Add multi-stage Node 22 `Dockerfile` + `.dockerignore` for Cloud Run (`HOST=0.0.0.0`, `PORT=8080`, non-root user), register `GET /api/v1/health` alongside `GET /health`, enforce `Cache-Control: private, no-store` on all `/api/*` responses, document Firebase Hosting + Cloud Run env vars (`SESSION_COOKIE_NAME=__session`, `COOKIE_SECURE=true`, `TRUST_PROXY=true`, `AUTH_STORE=memory`) in `.env.example`, add regression tests in `tests/auth.test.ts`, and add `workflow_dispatch` workflow `.github/workflows/deploy-cloud-run.yml`.
- **`TASK-033` (`fe`):** Add `firebase.json` (static `dist/`, `/api/**` → Cloud Run `zhmy-be` in `europe-west1`, SPA fallback, asset caching headers), `.firebaserc` template, and `workflow_dispatch` workflow `.github/workflows/deploy-firebase.yml`, keeping `vite.config.ts` untouched and `0` bundle leaks.

## Key Technical / Fabrication Decisions
- **Same-origin rewrite + `__session` cookie:** Firebase Hosting strips all cookies except `__session` when rewriting to Cloud Run; using `SESSION_COOKIE_NAME=__session` + `Cache-Control: private, no-store` avoids cross-origin CORS cookies on mobile Safari/Chrome and prevents CDN caching of authenticated responses (see [`ADR-004`](../../../system/07-adr/ADR-004-firebase-hosting-and-cloud-run-staging.md)).
- **Tier-1 Region (`europe-west1`):** Cloud Run Always Free tier (`2M` req, `180k` vCPU-s, `360k` GiB-s/mo) applies to Tier-1 regions including `europe-west1` (Belgium), keeping latency low for Serbia and cost at ~\$0/month alongside Google AI Pro \$10/mo developer credits.
- **Database phasing:** Phase 1 runs `AUTH_STORE=memory` (auto-seeded dev accounts, \$0). Phase 2 switches to free-tier **Neon** or **Supabase** Postgres via `DATABASE_URL` — never Cloud SQL (~\$7–10/mo) during staging.
- **Multi-service extensibility:** Future services (`figurines`, `picture-frames`, etc.) either run privately (`--no-allow-unauthenticated`) behind `zhmy-be` BFF routes or add a specific `/api/v1/<service>/**` rewrite above `/api/**` in `fe/firebase.json`, reusing `be/.github/workflows/deploy-cloud-run.yml` via `workflow_call`.
- **Proxy limits:** Firebase Hosting → Cloud Run enforces **60s timeout** and **32 MB response cap** (adequate for previews and `1×1`–`2×2` `.3MF` ZIPs; oversized `custom` multi-plate exports will later use signed object-storage URLs per `system/06-devops-plan.md`).

## Files & Repos Touched *(Planned)*
- `be`: `Dockerfile`, `.dockerignore`, `.env.example`, `src/app.ts`, `tests/auth.test.ts`, `.github/workflows/deploy-cloud-run.yml`
- `fe`: `firebase.json`, `.firebaserc`, `.github/workflows/deploy-firebase.yml`

## Verification Checklist (Definition of Done)
- [x] `TASK-032` (`be`) `typecheck`, `test`, and `build` pass 100% (`zhmy-org/be` PRs #7, #8, #9, #10, #11, #12 — `Deploy Cloud Run Service #2` green, `31/31` Vitest passed)
- [x] `TASK-033` (`fe`) `tsc --noEmit && vite build` passes with `0` bundle leaks and clean `vite.config.ts` (`zhmy-org/fe` PRs #11, #12, #14, #15 — `Deploy Firebase Hosting #1` green)
- [x] Manual Firebase project `zhmy` (`zhmy-org`) created (Blaze plan linked to `Firebase Payment` holding Google AI Pro credits + \$1 monthly budget alert; `zhmy-deployer@zhmy-org.iam.gserviceaccount.com` configured with required IAM roles including `Artifact Registry Administrator` and `Logs Viewer`)
- [x] Live smoke check on `https://zhmy-org.web.app`: `/` returns `200`, `/api/v1/health` returns `200` with `Cache-Control: private, no-store`, login/me/logout (`admin@zmi.local`) persists via `__session` cookie; `radionica.zhmy.org` CNAME added in Cloudflare (`DNS only`) and verified in Firebase Hosting (`Minting certificate`)
- [x] **Living Source of Truth updated (`system/` & `domains/`):**
  - [x] `system/06-devops-plan.md` updated with Firebase Hosting + Cloud Run staging environment
  - [x] `system/07-adr/ADR-004-firebase-hosting-and-cloud-run-staging.md` accepted & updated with 3-pillar `zhmy.org` model (`SIG-046`)
- [x] Delivered `STORY-022` archived to `work/explore/archive/`, `GOV-009` moved to `work/govern/done/`, and `SIG-044` closed to `work/signals/done/`
