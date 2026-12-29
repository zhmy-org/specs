---
id: STORY-016
type: story
title: Backend Paint-by-Numbers vectorization engine, master bottle palette & xTool SVG export
status: scoped
signals:
  - SIG-043
epic: EPIC-009
iteration: 1
tasks: []
domains:
  - web-shop
  - job-prep-and-fabrication
repos:
  - be
journeys:
  - UJ-003
  - UJ-005
actor: operator
living_docs:
  - domains/web-shop/contracts.md
  - domains/job-prep-and-fabrication/requirements.md
owner: "@milicaglumicic-speedstep"
date: 2026-12-27
---

# STORY-016: Backend Paint-by-Numbers vectorization engine, master bottle palette & xTool SVG export

## Value Statement
**As a** workshop operator, **I want** a server-side conversion pipeline that maps customer photos and real Serbia preset photos to our internal 48-bottle master palette, supports all 7 canvas formats, decoupled 6/12/24 color tiers, portrait-focus background simplification, and crop panning, and exports admin-only `.SVG` print files + bottle refill pick-lists, **so that** every canvas prints cleanly and pots can be refilled directly with zero hand-mixing.

## Acceptance Criteria
1. **Internal 48-Bottle Master Palette:** Define the fixed 48-bottle acrylic stock palette (`B01`..`B48`, official 3-digit code, name SR/EN, hex/Lab value, opacity & coats hint, luminance group, `500 / 250 / 120 ml` bottle size) internally for operator refill pick-lists — **never** expose brand names (`Royal Talens`, `Amsterdam`) in public buyer endpoints.
2. **Upload Validation, EXIF & Crop Panning:** Reject non-image files and oversized payloads (`> 15 MB`), rotate EXIF upfront, check dimensions against `1500×2000`–`3000×4000 px`, deduplicate via SHA-256 cache key, and support `cropOffsetX` / `cropOffsetY` (`0..1`) returning `cropMeta` (`canPanX`, `canPanY`, `cropBoxNorm`) plus a cached `fullSourcePreviewDataUrl` thumbnail.
3. **7 Canvas Formats & Decoupled Color Tiers:**
   - **In-house (`1–3 business days`):** `a4-21x30` (`2,900 RSD`), `square-30x30` (`3,500 RSD`), `standard-30x40` (`3,900 RSD`), `diptych-2x30x40` (`6,900 RSD`), `triptych-3x30x40` (`9,800 RSD`).
   - **Made-to-order large single-piece (`2–4 business days`, `+1–2 days` partner lead time):** `large-40x50` (`5,400 RSD`), `large-50x70` (`6,900 RSD`).
   - **Decoupled Complexity:** `express` (6 colors, `−400 RSD`), `beginner` (12 colors, base), `advanced` (24 colors, `+500 RSD`), plus `frameOption` (`stretched-only` vs `wooden-frame` add-on).
   - Adaptive working pixel cap (`MAX_WORK_PIXELS = 460_000`) ensures fast previews on multi-panel and XL formats.
4. **4 Art Styles & Portrait-Focus Background Simplification:**
   - Styles: `natural` (default true real colors), `graphite-noir` (monochrome ramp), `cartoon` (cel-smooth + ink edges), `artistic` (oil-brushstroke Kuwahara filter).
   - When `simplifyBackground=true`: stronger denoise (`median(5)`, bilateral smoothing, 2× majority filter), 100% subject-only palette sampling with `3×` face-core weighting, gentle dark facial-feature accentuation (`eyes/brows/mouth` preserved even at **6 colors**), aggressive background speck merge (`5.0×`), and smooth quadratic pull of outer background onto `2–3` calm tones from the subject's own palette (zero oval halo seam).
5. **Physical Speck Merging, Labels & Admin Fabrication `.SVG`:** Convert pixel dimensions to physical canvas millimeters, merge specks into neighboring zones, place interior safe labels, emit `#B0B0B0` outlines, `#8A8A8A` numbers, `#canvas-border`, optional `#tint-layer` (`14%`), and auto-sliced per-panel **`panelSvgs[]`** (`300×400 mm` each) for Diptych/Triptych sets.
6. **Security, Public Hygiene & Orders (`ADR-003`):**
   - `GET /api/v1/pbn/presets` and `POST /api/v1/pbn/preview` return flattened raster previews (`originalPreviewDataUrl`, `paintedPreviewDataUrl`, `lineArtPreviewDataUrl`, `fullSourcePreviewDataUrl`) — **never** raw `.SVG` and **zero** machine/tool/brand words (`xTool`, `Omni`, `CNC`, `UV`, `PLA`, `3D-štamp`, `Eco-Solvent`, `Latex`, `Royal Talens`, `Amsterdam`).
   - `POST /api/v1/pbn/export` stays strictly `ADMIN`/`OPERATOR`-only (`401` guest, `403` `CUSTOMER`), returning `.SVG`, `panelSvgs[]`, and bottle refill pick-list `.JSON` (auto-allocating `2 × 3 ml` pots when a color exceeds `25%` of a `30×40 cm+` canvas).
   - `POST /api/v1/orders` accepts `mode: 'paint-by-numbers'` items cleanly alongside 3D map orders.
7. **Curated Serbia Presets (Real CC Photos):** Load verified CC-licensed Wikimedia Commons photos with attribution for *Beograd — Kalemegdan*, *Beograd — Ušće*, and *Reljef Srbije*.
