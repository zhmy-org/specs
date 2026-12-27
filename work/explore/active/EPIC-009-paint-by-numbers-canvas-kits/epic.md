---
id: EPIC-009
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

# EPIC-009: Custom Paint-by-Numbers Canvas Kits (xTool SVG & Refillable Acrylic Sets)

## Goal
Launch a new **žmi_radionica** craft line allowing buyers to upload a photo (or pick a curated Serbia design) and order a complete **Paint-by-Numbers canvas kit** (canvas + 1–2 brushes + numbered acrylic pots refilled from stocked big bottles). All conversion logic and **xTool-ready `.SVG`** files stay protected server-side (`ADR-003`), while buyers enjoy guided photo tips and an interactive preview.

## Key Product & Workshop Decisions
1. **xTool Output Method (xTool O1 Omni Printer — Direct UV Flatbed):**
   - Target hardware: **xTool O1 Omni Printer** (4-in-1 UV / UV-DTF / DTG / DTF flatbed, **`330 × 420 mm`** A3+ active print bed, **`150 mm+`** Z-axis vertical clearance, **Pixel-Scan™ ±0.2 mm** alignment, `720 × 1440 dpi`, controlled via **xTool Studio** importing `.SVG` / `.PNG` / `.PDF`).
   - Instant-cure, waterproof UV ink prints directly onto both **pre-stretched wooden-framed canvases (Assembled)** and flat **Rolled** canvas panels — no pen-plotting or stick-font workaround needed, zero scorch marks or bleed.
   - Output `.SVG` uses crisp light-grey outlines (`#B0B0B0`, `0.25–0.35 mm` stroke), clean sans-serif numbers (`#8A8A8A`), `#canvas-border`, and an optional toggleable `#tint-layer` (~12–14% pastel zone fill) that the operator can turn on/off in xTool Studio.
2. **Zero-Mixing Paint Refill Model (48-Bottle Royal Talens Amsterdam Master Palette):**
   - Workshop stocks a fixed **48-bottle master library** of **Royal Talens Amsterdam Standard Series** acrylics (official 3-digit codes, EN 71-3 / CE non-toxic, off-the-shelf in Serbian art shops: *Ars*, *Hijeroglif Art*, *NB Hobby & Art*, *Kengur*, *Artmie.rs* — `500 ml` for core high-use shades, `250 ml` / `120 ml` tubes for skin tones & accents).
   - Quantizer selects **12** (Beginner) or **24** (Advanced) colors directly from the master bottle library using CIELAB perceptual distance + contrast-spread optimization (preferring opaque/semi-opaque paints over transparent ones when close) so staff simply **refill pots by Bottle ID with zero hand-mixing**.
   - Multi-pot rule: auto-allocate `2 × 3 ml` pots in the refill pick-list when any single zone color exceeds `25%` of a `30 × 40 cm` canvas area.
3. **Strictly Paired Tiers (Quality & Single-Pass Bed Fit Guarantee):**
   - **Beginner:** `A4` (`210 × 297 mm`), **12 colors**, 1–2 brushes (e.g., #2 flat + #00 detail).
   - **Advanced:** `30 × 40 cm` (`300 × 400 mm`), **24 colors**, 2 brushes *(fits natively in 1 pass on the `330 × 420 mm` xTool O1 Omni flatbed with `15 mm` margin all around; `40 × 50 cm` deferred to future multi-pass/diptych exploration)*.
   - Keeping size and color count paired guarantees crisp, professional results (preventing large canvases from looking flat or posterized with only 12 colors).
4. **Mounting Options:**
   - **Assembled:** Stretched onto wooden frame (ready to hang; printable directly on the O1 Omni flatbed thanks to `150 mm+` Z-clearance).
   - **Rolled:** Unframed canvas shipped in protective cardboard tube.
5. **Curated Serbia Fixed Designs:**
   - Pre-generated, tested kits ready to order with zero upload needed: **Belgrade — Kalemegdan**, **Ušće**, **Natureland Map of Serbia** (expandable catalog).
6. **Upload Quality Tips (Shown in UI):**
   - Small canvas (`A4`) best for **animals & flowers**; big canvas (`30×40 cm`) best for **portraits**.
   - Main subject should fill **60–80%** of the frame.
   - **Simplest background** possible for clean zones.
   - Target resolution: **1500×2000 px up to 3000×4000 px**.
7. **IP, Privacy & FinOps Guardrails (`ADR-003`, `SIG-038`):**
   - Raw xTool `.SVG` stays strictly **Admin/Operator-only**; buyers receive flattened preview renders only.
   - Uploaded customer photos stored privately with SHA-256 deduplication, strict type/size validation (`<= 15 MB`), per-account quota, and retention/purge policy.
   - Buyers confirm they hold copyright/permission for uploaded images.

## User Journeys & E2E Test Focus
- `UJ-003` (`browse-and-checkout`): Buyer chooses a Serbia fixed design or uploads a photo, sees tips & resolution check, selects Beginner (`A4` / 12) or Advanced (`30×40` / 24), picks Assembled vs. Rolled, previews colored + numbered line-art, and checks out.
- `UJ-005` (`manage-and-fulfill-order`): Operator views confirmed order, downloads private xTool `.SVG` + master-bottle refill pick list `.JSON`, UV-prints canvas on xTool O1 Omni, packs pots/brushes, and progresses order status.
- *(Planned new journey `UJ-008`: `configure-paint-by-numbers` to add into `system/08-user-journeys.md` during Stage 03.)*

## Rolling-Wave Iteration Roadmap

| Iteration | Demo / Review Goal | Stories | Status | Depends On |
|---|---|---|---|---|
| **Iteration 1** | Backend SVG/quantization engine + Storefront studio with Serbia presets, photo upload tips, preview & Admin xTool export | `STORY-016`, `STORY-017` | `scoped` | `EPIC-007` |
| **Iteration 2** | Kit BOM/pricing, hybrid sourcing, Checkout & Admin fulfillment, private photo retention policy, physical xTool O1 Omni UV QA (`EVO-NNN`) | `STORY-018` | `draft` *(TBD)* | Iteration 1 review OK |

## Scope Boundaries
### In Scope
- Backend Paint-by-Numbers conversion engine (contrast-aware 12/24 Amsterdam master-bottle quantization, physical 1–2 mm speck merge, layered UV-ready `.SVG` export for xTool O1 Omni).
- Storefront studio with Serbia presets, upload tips, Beginner (`A4`)/Advanced (`30×40 cm`) & Assembled/Rolled options, and preview.
- Admin-only xTool `.SVG` + bottle refill pick-list `.JSON` export.

### Out of Scope (for now)
- Freeform mixing of custom size × color counts (e.g., `30×40 + 12 colors`) unless physical QA shows demand.
- `40 × 50 cm` canvases requiring multi-pass tiling or diptych splits (exceeds the `330 × 420 mm` xTool O1 Omni active flatbed).
- Automated brush/ink CNC switching or full-opaque pre-painted canvases.
- Public `.SVG` download for buyers.

## Target Living Docs Affected (DoD Gate)
- [ ] `system/02-architecture.md`
- [ ] `system/08-user-journeys.md` (add `UJ-008`)
- [ ] `domains/web-shop/requirements.md`, `design.md`, `contracts.md`, `test-cases.md`
- [ ] `domains/job-prep-and-fabrication/requirements.md`

## Linked Governance & Outcomes
- Govern: _TBD (`GOV-NNN`)_
- Evolve: _TBD (`EVO-NNN`)_
