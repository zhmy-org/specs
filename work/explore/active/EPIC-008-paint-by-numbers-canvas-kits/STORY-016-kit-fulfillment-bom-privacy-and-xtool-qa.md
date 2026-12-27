---
id: STORY-016
type: story
title: Kit BOM, order fulfillment, customer photo privacy retention & physical xTool QA
status: draft
signals:
  - SIG-043
epic: EPIC-008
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

# STORY-016: Kit BOM, order fulfillment, customer photo privacy retention & physical xTool QA

## Value Statement
**As a** workshop operator, **I want** kit pricing/BOM, private photo retention policies, Admin xTool downloads, and physical test-plot QA documented and verified, **so that** every shipped Paint-by-Numbers kit is profitable, legally compliant, and physically crisp.

## Acceptance Criteria *(Draft — refine after Iteration 1 demo)*
1. **Authoritative Kit Pricing & BOM:** Server-side pricing covering canvas (`A4` vs. `30×40 cm`), **Assembled** frame vs. **Rolled** shipping tube, **1–2 brushes**, and **12 / 24** filled acrylic pots (plus refill ml estimate and automatic **`2 × 3 ml` pot allocation** whenever any single zone color exceeds **`25%`** of a `30×40 cm` canvas area).
2. **Hybrid Sourcing Strategy:**
   - **Local Serbia art shops & wholesalers (*Ars*, *Hijeroglif Art*, *NB Hobby & Art*, *Kengur*, *Artmie.rs*):** **48-bottle Royal Talens Amsterdam Standard Series** acrylic paint (`500 ml` core + `250/120 ml` skin/accent shades; avoids heavy liquid shipping, winter freeze damage, and shade drift; EN 71-3 / CE non-toxic + Serbian *faktura*), plus cotton gessoed canvas rolls and pine stretcher bars.
   - **Temu / AliExpress bulk (`< €50` batches → 20% PDV, 0% customs duty):** Lightweight dry consumables — **3 ml 6-pot linked strips**, bulk **nylon brushes (`#00`, `#2`, `#6`)**, **`1–24` pot lid stickers**, and **sawtooth hangers**.
3. **Admin Fulfillment Pack:** Inside `/admin/orders`, operator downloads private xTool O1 Omni `.SVG`, numbered reference print sheet (SVG/PDF/PNG for the buyer to follow), and master-bottle refill pick-list `.JSON`.
4. **Privacy & Retention (GDPR / ZZPL):** Customer photos stored in private Object Storage with explicit consent, no public URLs, and automated purge after order delivery/retention window.
5. **Physical xTool O1 Omni UV QA (`EVO-NNN`):** Test-print one **A4 / 12-color** preset (e.g., *Natureland Map of Serbia* or *Kalemegdan*) and one **30×40 cm / 24-color** portrait on real gessoed canvas (testing both pre-stretched **Assembled** frame using `150 mm+` Z-clearance + Pixel-Scan™ ±0.2 mm alignment, and flat **Rolled** canvas) using **xTool Studio**; verify line crispness (`#B0B0B0`), optional `#tint-layer` clarity, readability of smallest sans-serif numbers, speck-merge legibility, and Amsterdam acrylic coverage (`1–2` vs. `2–3` coats) over waterproof UV ink.
