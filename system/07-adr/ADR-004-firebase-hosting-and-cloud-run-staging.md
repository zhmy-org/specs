# ADR-004: Firebase Hosting & Google Cloud Run for Permanent Staging

- **Status:** Accepted
- **Date:** 2026-12-28 *(Updated 2026-12-29)*
- **Owners:** `@zhy1co`

## Context
Mobile and desktop testing has relied on ephemeral quick tunnels (`trycloudflare.com` and `localhost.run`) pointing at local Vite preview + Fastify servers. These tunnels expire on network idle, rotate hostnames, require restarting `be` with updated `CORS_ORIGIN`, and fail completely during external outages (on 2026-12-28, Cloudflare's degraded service returned `NXDOMAIN` on `kevin.ns.cloudflare.com` for newly created Quick Tunnels).

We need a permanent same-origin HTTPS staging URL (`https://<project>.web.app`) that works reliably on mobile browsers without changing Fastify's architecture or incurring fixed monthly hosting fees during early testing.

## Decision

1. **Firebase Hosting (`fe`) + Google Cloud Run (`be`) in Tier-1 `europe-west1`:**
   - **Firebase Hosting** serves the static React/Vite SPA (`fe/dist/`) over HTTPS CDN and rewrites `/api/**` to the **Google Cloud Run** service `zhmy-be` in **`europe-west1` (Belgium)**.
   - `europe-west1` is a **Cloud Run Tier-1 pricing region**, qualifying for Google Cloud's Always Free monthly quota (`2M` requests, `180k` vCPU-seconds, `360k` GiB-seconds/month) while keeping latency low for Serbia.
   - `fe` continues calling same-origin `/api/v1/*` with zero browser CORS configuration complexity.

2. **Firebase Hosting Cookie & Caching Compatibility:**
   - Firebase Hosting strips every request cookie except **`__session`** when forwarding to Cloud Run. `be` therefore runs with `SESSION_COOKIE_NAME=__session`, `COOKIE_SECURE=true`, and `TRUST_PROXY=true`.
   - `be` emits `Cache-Control: private, no-store` on `/api/*` responses so Firebase Hosting CDN never caches dynamic or authenticated responses across users.
   - `be` exposes `GET /api/v1/health` alongside `GET /health` so end-to-end health checks pass through the `/api/**` rewrite.

3. **Phased Database & FinOps Guardrails (~\$0/month Target):**
   - **Phase 1 (Staging start):** `AUTH_STORE=memory` with auto-seeded test accounts (`\$0`, instant startup).
   - **Phase 2 (Persistent data):** Attach a free-tier **Neon** or **Supabase** PostgreSQL database via `DATABASE_URL` (`AUTH_STORE=prisma`) — avoid Cloud SQL (~\$7–10/mo) during staging.
   - Link the Firebase **Blaze** project to the billing account holding **Google AI Pro** monthly developer credits (\$10/mo, valid 12 months each, claimed via Google AI Studio / Google Developer Program) to absorb minor EU egress, Artifact Registry storage, or burst compute.
   - Enforce Cloud Run `--min-instances=0`, `--max-instances=2`, `--memory=2Gi`, `--cpu=1`, `--timeout=60`, and configure a **\$5 billing budget alert**.

## Multi-Service & Multi-Department Extensibility (`zhmy.org` Umbrella)
The **`zhmy`** umbrella uses a single Firebase/GCP project (**`zhmy-org`**, display name `zhmy`, GitHub org `zhmy-org`) to host multiple independent **Firebase Hosting sites** mapped to department subdomains under **`zhmy.org`** while sharing Blaze billing, Google AI Pro developer credits, and optional core auth/orders (`zhmy-be`):

- **Current staging/testing deployment:** Consolidated on **`radionica.zhmy.org`** (`zhmy-org.web.app`) until the platform matures.
- **Target 3-pillar split (intent logged in `SIG-046`):**
  - **`zhmy.org`** — Umbrella hub linking all 3 pillars.
  - **`radionica.zhmy.org`** *(Workshop)* — Predefined catalog / ready-made craft pieces (wooden toys, kids furniture, predefined maps & figurines).
  - **`studio.zhmy.org`** *(Studio)* — Interactive customizers where buyers create their own pieces (custom 3D maps, custom paint-by-numbers, custom figurines).
  - **`igraonica.zhmy.org`** *(Playground)* — Educational web games for kids where they learn through playing.
- **API routing:** New services plug into their own site or `/api/v1/<service>/**` without extra billing accounts or CORS setup:

1. **Pattern A — BFF / Private Cloud Run behind `zhmy-be` *(default for authenticated or billed services)*:**
   - Deploy each new domain/worker service to Cloud Run in `europe-west1` with `--no-allow-unauthenticated`.
   - Proxy/orchestrate calls through `zhmy-be` so Auth/RBAC (`__session`), FinOps spend guardrails (`SIG-038`), and unified Orders/Cart stay centralized in one place.
2. **Pattern B — Direct Firebase Hosting Prefix Rewrite *(for standalone, webhook, or streaming services)*:**
   - Add `{ "source": "/api/v1/<service>/**", "run": { "serviceId": "zhmy-<service>", "region": "europe-west1" } }` **above** the catch-all `/api/**` rewrite in `fe/firebase.json` (Firebase evaluates rewrites first-match-wins).
   - Zero DNS changes or cross-origin cookies required.
3. **Reusable Cloud Run Deploy Pipeline:**
   - `be/.github/workflows/deploy-cloud-run.yml` exposes `workflow_call` with parameterized inputs (`service_name`, `region`, `memory`, `cpu`, `max_instances`, `timeout`, `allow_unauthenticated`, `auth_store`, `cors_origin`) so every future service repo reuses the exact same Tier-1 FinOps deployment pipeline.

## Consequences

### Positive
- Permanent HTTPS URL for mobile & desktop testing; zero quick tunnels, DNS failures, or manual `CORS_ORIGIN` restarts.
- Same-origin cookies (`__session`, `HttpOnly`, `Secure`, `SameSite=Lax`) work cleanly across mobile Safari and Chrome.
- Zero rewrite of Fastify, Prisma schema, or the TypeScript map/geometry engine.
- Effectively **\$0/month** for staging and light traffic via Always-Free Tier-1 quotas + Google AI Pro credits.

### Negative / Trade-offs
- **Blaze plan required** (billing card on file) even at ~\$0 usage.
- **Firebase Hosting proxy limits:** **60s request timeout** and **32 MB response cap** (sufficient for Tier 1 previews and `1×1`–`2×2` `.3MF` ZIPs; oversized `custom` multi-plate exports must later use signed object-storage URLs per [`06-devops-plan.md`](../06-devops-plan.md)).
- **Cold starts:** Scale-to-zero incurs ~1–2s wake-up latency on the first request after idle.
- In-memory Phase 1 accounts/orders reset on container restart/scale-to-zero until Phase 2 connects Neon/Supabase Postgres.

## Alternatives Considered
- **Small EU VPS (e.g., Hetzner ~€4–5/mo with Docker Compose + Caddy):** Matches `06-devops-plan.md` long-term and avoids cold starts and proxy caps, but adds fixed monthly cost and server maintenance/TLS ops before launch. Remains viable for future production if proxy caps become limiting.
- **Firebase Cloud Functions instead of Cloud Run:** Adds Functions wrapper boilerplate around Fastify and offers less control over container runtime, memory (`2Gi`), and future Prisma/native dependencies.
- **Cloud SQL PostgreSQL:** Fixed ~\$7–10/mo minimum cost would immediately consume Google AI Pro developer credits; Neon/Supabase free tier preserves existing Prisma PostgreSQL schema at \$0.
