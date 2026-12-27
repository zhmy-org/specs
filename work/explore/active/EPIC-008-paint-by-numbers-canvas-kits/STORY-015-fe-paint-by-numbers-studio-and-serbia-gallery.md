---
id: STORY-015
type: story
title: Frontend Paint-by-Numbers Studio, photo upload tips & Serbia curated gallery
status: scoped
signals:
  - SIG-043
epic: EPIC-008
iteration: 1
tasks: []
domains:
  - web-shop
repos:
  - fe
journeys:
  - UJ-003
actor: buyer
living_docs:
  - domains/web-shop/requirements.md
  - domains/web-shop/design.md
  - domains/web-shop/test-cases.md
owner: "@milicaglumicic-speedstep"
date: 2026-12-27
---

# STORY-015: Frontend Paint-by-Numbers Studio, photo upload tips & Serbia curated gallery

## Value Statement
**As a** buyer, **I want** to upload a photo (with clear photo-quality tips) or pick a curated Serbia design, choose Beginner (`A4`, 12 colors) or Advanced (`40×50 cm`, 24 colors), pick Assembled vs. Rolled, and preview the final painting before ordering, **so that** I'm confident my kit will look great.

## Acceptance Criteria
1. **Storefront Entry & Serbia Gallery:** Add **Paint-by-Numbers Canvas Kits** section showcasing curated fixed designs (**Belgrade Kalemegdan**, **Ušće**, **Natureland Map of Serbia**).
2. **Photo Upload & Interactive Tips:**
   - Visible bilingual (`SR`/`EN`) tips panel near upload: small (`A4`) best for **animals/flowers**, big (`40×50 cm`) best for **portraits**, main subject **60–80%** of frame, **simplest background**, ideal resolution **1500×2000 up to 3000×4000 px**.
   - Client-side resolution feedback badge (e.g., optimal vs. low-res warning) + crop/fit framing matching `A4` (`210:297`) or `40×50` (`4:5`) aspect ratio.
   - Required checkbox confirming the buyer holds copyright/permission for the uploaded photo.
3. **Paired Tier & Mounting Selectors:**
   - **Beginner (`A4` / 12 colors)** vs. **Advanced (`40×50 cm` / 24 colors)** — clearly explains why pairing protects visual quality.
   - **Assembled (stretched on wooden frame)** vs. **Rolled (without frame, shipped in tube)**.
4. **Live Preview:** Toggle between **Painted Result Preview** and **Numbered Canvas Line-Art Preview** + palette swatch strip showing the 12 or 24 master colors with strong light-to-dark contrast.
5. **Security & Mobile:** No raw `.SVG` download exposed in `fe`; registered-user gate & rate limiting reused for custom uploads (`ADR-003`); responsive layout verified on `390×844` mobile with zero horizontal overflow.
6. **Localization:** Full `SR` / `EN` copy and `RSD` / `EUR` pricing.
