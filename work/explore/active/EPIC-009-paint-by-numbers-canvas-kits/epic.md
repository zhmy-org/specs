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
1. **In-House Production (Internal Only — Hidden From Storefront Copy):**
   - Internal UV flatbed hardware (`330 × 420 mm` active bed, `150 mm+` Z-clearance) prints waterproof light-grey outlines (`#B0B0B0`) and labels (`#8A8A8A`) directly onto **pre-stretched cotton canvases** (`250–280 g/m²`, back-stapled), with optional `14%` pastel zone tint (`#tint-layer`).
   - Optional wooden outer display frames (birch / pine) are cut in-house, and pot organizer trays are produced in-house.
   - **Customer-facing copy guardrail:** Never display machine models, fabrication tools (`CNC`, `3D printer`, `UV`, `PLA`, `Eco-Solvent`, `Latex`), or paint brand names (`Royal Talens`, `Amsterdam`) in buyer-facing storefront UI or public API responses. Generic customer wording such as *posudice*, *2 četkice (2 veličine)*, and *spoljašnji drveni ram* is used instead.
2. **Zero-Mixing Paint Refill Model (Internal 48-Bottle Master Palette):**
   - Workshop stocks a fixed **48-bottle master library** internally; the quantizer snaps directly to stocked bottle IDs using CIELAB perceptual distance + contrast spread so staff simply refill sealed `3 ml` pots with zero hand-mixing.
   - Multi-pot rule: auto-allocate `2 × 3 ml` pots in the refill pick-list when any single color covers `>25%` of a `30 × 40 cm+` canvas.
   - Storefront palette renders **visual top-down circular paint pots** (numbered, with `×2`/`×3` extra-pot badges), omitting color names, brand codes, and contrast readouts.
3. **Canvas Formats & Decoupled Color Complexity:**
   - **In-house (`1–3 business days`):** `21×30 cm (A4)` (`2,900 RSD`), `30×30 cm (Square)` (`3,500 RSD`), `30×40 cm (Standard)` (`3,900 RSD`), `Diptych 2× 30×40 cm` (`6,900 RSD`), `Triptych 3× 30×40 cm` (`9,800 RSD`). Multi-panel sets auto-slice into individual `300×400 mm` admin SVGs.
   - **Made-to-order large single-piece (`2–4 business days`, `+1–2 days` partner lead time):** `40×50 cm` (`5,400 RSD`), `50×70 cm` (`6,900 RSD`) — printed matte cotton canvas, waterproof ink, **no protective varnish**.
   - **Decoupled Complexity Dropdown:** `Express · 6 colors` (`~1–2 hrs`, `−400 RSD`), `Beginner · 12 colors` (`~3–5 hrs`, base), `Advanced · 24 colors` (`~8–14 hrs`, `+500 RSD`). Prices appear only in the final kit total.
4. **Mounting, Orientation, Styles & Portrait Focus:**
   - **Pre-stretched canvas only** (no rolled stapling margin). Buyers pick **`Bez rama`** (clean white museum-wrap edges) vs **`Sa drvenim ramom`** (wooden outer frame add-on) via dropdown/toggle synced with the live preview.
   - **Interactive Crop Panning:** When a horizontal photo is switched to **`Uspravno`** (`Portrait`) or a narrower format, buyers drag the white crop frame directly on a thumbnail of the full photo (no slider) to choose the composition.
   - **4 Art Styles:** `Prirodne boje` (default real colors), `Crno-belo / Grafit`, `Crtani stil`, `Umetnički / Ulje`.
   - **Portrait-Focus Background Simplification (`Uprosti pozadinu`):** Samples 100% of palette slots from the central subject (3× face-core weight), gently accentuates dark facial features (eyes/brows/mouth) so faces remain recognizable even at **6 colors**, sweeps background speckles aggressively (`5.0×`), and pulls outer background smoothly onto `2–3` calm tones from the subject's own palette (zero oval halo seam).
5. **Curated Serbia Fixed Designs (CC-Licensed Real Photos):**
   - **Beograd — Kalemegdan**, **Beograd — Ušće**, and **Reljef Srbije** (real Wikimedia Commons CC photos with attribution).
6. **Upload Quality Tips & Promo Rules:**
   - Main subject fills **60–80%** of frame; resolution **1500×2000 px up to 3000×4000 px**; copy says *"Ubaci svoju fotografiju"*.
   - **Promo & Delivery:** Free courier shipping over **`4,500 RSD`** (`400 RSD` standard), **`10%` bundle discount** on `2+` items, free **local pickup in Zemun / Novi Beograd**.
7. **IP, Privacy & FinOps Guardrails (`ADR-003`, `SIG-038`):**
   - Raw fabrication `.SVG` (and per-panel `panelSvgs[]`) stays strictly **Admin/Operator-only**; buyers receive flattened raster previews only (including 3-way Compare: `Originalna slika | Naslikano | Šablon sa brojevima`).
   - Uploaded customer photos validated (`<= 15 MB`) with SHA-256 deduplication and buyer copyright confirmation.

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
