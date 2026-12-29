---
id: STORY-018
type: story
title: Kit BOM, order fulfillment, customer photo privacy retention & physical xTool QA
status: draft
signals:
  - SIG-043
epic: EPIC-009
iteration: 2
tasks: []
domains:
  - web-shop
  - order-management
  - job-prep-and-fabrication
repos:
  - fe
  - be
journeys:
  - UJ-003
  - UJ-005
actor: operator
living_docs:
  - domains/web-shop/requirements.md
  - domains/job-prep-and-fabrication/requirements.md
owner: "@milicaglumicic-speedstep"
date: 2026-12-27
---

# STORY-018: Kit BOM, order fulfillment, customer photo privacy retention & physical xTool QA

## Value Statement
**As a** workshop operator, **I want** kit pricing/BOM, private photo retention policies, Admin xTool downloads, and physical test-plot QA documented and verified, **so that** every shipped Paint-by-Numbers kit is profitable, legally compliant, and physically crisp.

## Acceptance Criteria *(Draft — refine after Iteration 1 demo)*
1. **Authoritative Kit Pricing, Promo & BOM:** Server-side pricing covering all 7 formats (in-house `21×30`, `30×30`, `30×40`, `Diptych 2× 30×40`, `Triptych 3× 30×40`; outsourced `40×50`, `50×70`), decoupled `6 / 12 / 24` color tiers, optional wooden outer display frame, `2` brushes (`2` sizes), pot organizer tray, rigid protective shipping box, and automatic **`2 × 3 ml` pot allocation** when a color exceeds **`25%`** of a `30×40 cm+` canvas. Promo rules: **`4,500 RSD`** free-shipping threshold (`400 RSD` standard), **`10%`** bundle discount on `2+` items, free local pickup (**Zemun / Novi Beograd**).
2. **Hybrid Sourcing & Lead Times (Internal Only):**
   - **In-house (`1–3 business days`):** Pre-stretched cotton canvases (`250–280 g/m²`, back-stapled), sealed `3 ml` pots refilled from the internal 48-bottle stock palette (zero hand-mixing), wooden outer display frames (birch / pine), and pot organizer trays.
   - **Outsourced large single-piece (`40×50`, `50×70` — `2–4 business days`, `+1–2 days` partner lead time):** Local Belgrade print partners using **matte cotton canvas, waterproof ink, and NO protective varnish (`bez lakiranja`)** so acrylic paints adhere cleanly.
   - **Bulk dry consumables:** `3 ml` 6-pot linked strips, synthetic nylon brushes, pot stickers, and hanging hardware imported in small `< €50` batches.
3. **Admin Fulfillment Pack:** Inside `/admin/orders`, operator downloads private `.SVG` (and per-panel `panelSvgs[]` for Diptych/Triptych), numbered A4 reference print sheet, and master-bottle refill pick-list `.JSON`.
4. **Privacy & Retention (GDPR / ZZPL):** Customer photos stored privately with explicit copyright consent, no public URLs, and automated purge after order delivery/retention window.
5. **Physical Canvas Print QA (`EVO-NNN`):** Test-print one **Express 6-color** portrait (verifying face likeness & denoised calm background), one **Beginner 12-color** preset, and one **30×40 cm / 24-color** kit on real pre-stretched gessoed cotton canvas; verify line crispness (`#B0B0B0`), optional `14%` `#tint-layer` clarity, number legibility, acrylic coverage over waterproof ink, and wooden outer frame fit.
