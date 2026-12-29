---
id: SIG-046
title: Split zhmy.org into 3 department subdomains (radionica, studio, igraonica)
type: idea
status: enriched
domain: web-shop
actor: admin
reported_by: "@zhy1co"
date: 2026-12-29
promoted_to: []
---

# SIG-046: Split `zhmy.org` into 3 department subdomains (`radionica`, `studio`, `igraonica`)

> **Note:** `SIG-043` (Paint-by-Numbers) and `SIG-045` (Sewn Modular Seasonal Tree) are reserved on remote branches, so this signal uses `SIG-046`. Intentionally logged as **intent only** — do not explore or split yet.

## 1. Captured Observation (Problem or Idea)
Right now everything (storefront showcases + interactive 3D Map Studio) runs consolidated on **`radionica.zhmy.org`** (`zhmy-org.web.app`) for testing and early iteration. Once the platform matures, each product line should live under its own focused department subdomain under the **`zhmy.org`** umbrella.

## 2. Enriched Context
- **Who is affected (`actor`):** `admin` (clean separation of product lines & deployments) and `buyer` (clear browsing vs creating vs kids learning/play experiences).
- **Why does it matter:**
  - Gives each line its own UX, branding, and release cadence without extra billing accounts or extra GCP projects.
  - All 3 departments can run as separate **Firebase Hosting multi-sites** inside the single **`zhmy-org`** Firebase/GCP project (sharing Blaze billing, credits, and core backend services like `zhmy-be` auth/orders).
- **Target 3-Pillar Architecture (Deferred Until Mature):**
  - **`zhmy.org`** — Umbrella hub linking all 3 pillars.
  - **`radionica.zhmy.org`** *(Workshop)* — Predefined catalog / ready-made craft pieces (wooden toys, kids furniture, predefined maps & figurines).
  - **`studio.zhmy.org`** *(Studio)* — Interactive customizers where buyers create their own pieces (custom 3D maps, custom paint-by-numbers, custom figurines).
  - **`igraonica.zhmy.org`** *(Playground)* — Educational web games for kids where they learn through playing.
- **Current Decision (2026-12-29):** Keep everything on **`radionica.zhmy.org`** for testing and development until the apps are mature enough to split.

## 3. Next Step
- [ ] Keep parked as intent (`status: enriched`); promote to `02-explore/` when ready to split into separate Firebase Hosting sites under `zhmy-org`.
