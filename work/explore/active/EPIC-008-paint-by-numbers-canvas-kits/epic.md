---
id: EPIC-008
type: epic
title: Custom Paint-by-Numbers Canvas Kits (xTool SVG & Refillable Acrylic Sets)
status: scoped
signals:
  - SIG-043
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
actor: buyer
living_docs:
  - system/02-architecture.md
  - system/08-user-journeys.md
  - domains/web-shop/requirements.md
  - domains/web-shop/design.md
  - domains/web-shop/contracts.md
  - domains/web-shop/test-cases.md
  - domains/job-prep-and-fabrication/requirements.md
owner: "@milicaglumicic-speedstep"
date: 2026-12-27
---

# EPIC-008: Custom Paint-by-Numbers Canvas Kits (xTool SVG & Refillable Acrylic Sets)

## Goal
Launch a new **žmi_radionica** craft line allowing buyers to upload a photo (or pick a curated Serbia design) and order a complete **Paint-by-Numbers canvas kit** (canvas + 1–2 brushes + numbered acrylic pots refilled from stocked big bottles). All conversion logic and **xTool-ready `.SVG`** files stay protected server-side (`ADR-003`), while buyers enjoy guided photo tips and an interactive preview.

## Key Product & Workshop Decisions
1. **xTool Output Method (Recommended: Pen-Plotting):**
   - Generate clean `.SVG` outlines and **single-line stick-font numbers** optimized for an xTool pen/marker attachment using a fine light-grey archival pigment pen (e.g., `0.2–0.3 mm`).
   - Avoids laser scorch marks, smoke smell, and frayed canvas weave; thin grey lines hide easily under light acrylic paints.
   - Alternative profile (optional later): ultra-low-power laser scoring if tested on gessoed cotton/linen scrap.
2. **Zero-Mixing Paint Refill Model (Fixed Master Bottle Palette):**
   - Workshop stocks a fixed master library of large refillable acrylic bottles (e.g., **48–60 named/numbered shades** covering strong light-to-dark value steps — whites/creams, warm/cool greys, blacks, skin tones, earth/greens, blues, accents).
   - Quantizer selects **12** (Beginner) or **24** (Advanced) colors directly from the master bottle library using perceptual color distance + contrast-spread optimization so staff simply **refill pots by Bottle ID with zero hand-mixing**.
3. **Strictly Paired Tiers (Quality Guarantee):**
   - **Beginner:** `A4` (`210 × 297 mm`), **12 colors**, 1–2 brushes (e.g., #2 flat + #00 detail).
   - **Advanced:** `40 × 50 cm` (`400 × 500 mm`), **24 colors**, 2 brushes.
   - Keeping size and color count paired guarantees crisp, professional results (preventing large `40×50` canvases from looking flat or posterized with only 12 colors).
4. **Mounting Options:**
   - **Assembled:** Stretched onto wooden frame (ready to hang).
   - **Rolled:** Unframed canvas shipped in protective cardboard tube.
5. **Curated Serbia Fixed Designs:**
   - Pre-generated, tested kits ready to order with zero upload needed: **Belgrade — Kalemegdan**, **Ušće**, **Natureland Map of Serbia** (expandable catalog).
6. **Upload Quality Tips (Shown in UI):**
   - Small canvas (`A4`) best for **animals & flowers**; big canvas (`40×50 cm`) best for **portraits**.
   - Main subject should fill **60–80%** of the frame.
   - **Simplest background** possible for clean zones.
   - Target resolution: **1500×2000 px up to 3000×4000 px**.
7. **IP, Privacy & FinOps Guardrails (`ADR-003`, `SIG-038`):**
   - Raw xTool `.SVG` stays strictly **Admin/Operator-only**; buyers receive flattened preview renders only.
   - Uploaded customer photos stored privately with SHA-256 deduplication, strict type/size validation (`<= 15 MB`), per-account quota, and retention/purge policy.
   - Buyers confirm they hold copyright/permission for uploaded images.

## User Journeys & E2E Test Focus
- `UJ-003` (`browse-and-checkout`): Buyer chooses a Serbia fixed design or uploads a photo, sees tips & resolution check, selects Beginner (`A4` / 12) or Advanced (`40×50` / 24), picks Assembled vs. Rolled, previews colored + numbered line-art, and checks out.
- `UJ-005` (`manage-and-fulfill-order`): Operator views confirmed order, downloads private xTool `.SVG` + master-bottle refill pick list `.JSON`, plots canvas, packs pots/brushes, and progresses order status.
- *(Planned new journey `UJ-008`: `configure-paint-by-numbers` to add into `system/08-user-journeys.md` during Stage 03.)*

## Rolling-Wave Iteration Roadmap

| Iteration | Demo / Review Goal | Stories | Status | Depends On |
|---|---|---|---|---|
| **Iteration 1** | Backend SVG/quantization engine + Storefront studio with Serbia presets, photo upload tips, preview & Admin xTool export | `STORY-014`, `STORY-015` | `scoped` | `EPIC-007` |
| **Iteration 2** | Kit BOM/pricing, Checkout & Admin fulfillment, private photo retention policy, physical xTool canvas QA (`EVO-NNN`) | `STORY-016` | `draft` *(TBD)* | Iteration 1 review OK |

## Scope Boundaries
### In Scope
- Backend Paint-by-Numbers conversion engine (contrast-aware 12/24 master-bottle quantization, physical 1–2 mm speck merge, single-line SVG export for xTool).
- Storefront studio with Serbia presets, upload tips, Beginner/Advanced & Assembled/Rolled options, and preview.
- Admin-only xTool `.SVG` + bottle refill pick-list `.JSON` export.

### Out of Scope (for now)
- Freeform mixing of custom size × color counts (e.g., `40×50 + 12 colors`) unless physical QA shows demand.
- Automated brush/ink CNC switching or multi-color pre-printed canvases.
- Public `.SVG` download for buyers.

## Target Living Docs Affected (DoD Gate)
- [ ] `system/02-architecture.md`
- [ ] `system/08-user-journeys.md` (add `UJ-008`)
- [ ] `domains/web-shop/requirements.md`, `design.md`, `contracts.md`, `test-cases.md`
- [ ] `domains/job-prep-and-fabrication/requirements.md`

## Linked Governance & Outcomes
- Govern: _TBD (`GOV-NNN`)_
- Evolve: _TBD (`EVO-NNN`)_
