---
id: STORY-014
type: story
title: Backend Paint-by-Numbers vectorization engine, master bottle palette & xTool SVG export
status: scoped
signals:
  - SIG-043
epic: EPIC-008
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

# STORY-014: Backend Paint-by-Numbers vectorization engine, master bottle palette & xTool SVG export

## Value Statement
**As a** workshop operator, **I want** a server-side conversion pipeline that maps customer photos and fixed Serbia designs to our stocked 48-bottle Royal Talens Amsterdam master palette, merges tiny 1–2 mm specks, and exports xTool O1 Omni UV-ready `.SVG` + bottle refill pick-lists, **so that** every canvas prints cleanly in 1 pass and pots can be refilled directly with zero hand-mixing.

## Acceptance Criteria
1. **Master Bottle Palette Catalog:** Define the fixed **48-bottle Royal Talens Amsterdam Standard Series** stock palette (Bottle ID `B01`..`B48`, official 3-digit brand code, name SR/EN, hex/Lab value, opacity & coats hint, luminance group, `500 / 250 / 120 ml` bottle size) sourced off-the-shelf in Serbia so pots are refilled straight from stocked bottles without mixing.
2. **Upload Validation & Dedup:** Reject non-image files and oversized payloads (`> 15 MB`) before processing; check dimensions against the `1500×2000`–`3000×4000 px` recommendation and return warnings for low-res uploads; deduplicate identical `(image SHA-256 + tier)` previews.
3. **High-Contrast Quantization:** Select **12** colors (`A4`, `210 × 297 mm`) or **24** colors (`30×40 cm`, `300 × 400 mm`) snapped to the master bottle palette in CIELAB, enforcing strong light-to-dark luminance contrast (forced shadow/highlight seeds) and preferring opaque/semi-opaque bottles over transparent ones when ΔE is close.
4. **Physical Speck Merging:** Convert pixel dimensions to physical canvas millimeters and merge connected regions smaller than **`1–2 mm`** (configurable threshold per tier) into their best-matching neighboring zone.
5. **Label Placement & xTool O1 Omni UV `.SVG`:** Compute interior safe label coordinates inside each region, emit deduplicated non-overlapping contour paths (`#B0B0B0`, `0.25–0.35 mm` stroke for waterproof UV print at `720 × 1440 dpi`), clean sans-serif numbers (`#8A8A8A`), `#canvas-border`, and an optional toggleable `#tint-layer` (~12–14% pastel zone fill) for **xTool Studio** on the **`330 × 420 mm`** O1 Omni flatbed.
6. **Security (`ADR-003`):**
   - Buyer preview endpoint returns flattened low-res preview images (colored simulation + numbered line-art preview) — **never** raw `.SVG` or full-res print data.
   - Admin/Operator-only export endpoint (`ADMIN`/`OPERATOR` RBAC, `403` for `CUSTOMER`, `401` for guests) returns the xTool `.SVG` and a **paint-pot refill pick-list `.JSON`** (pot #1..12/24 → Master Bottle ID, Royal Talens code, coats hint, estimated ml, and `pots3mlCount`, auto-allocating `2 × 3 ml` pots when any single zone color exceeds `25%` of a `30×40 cm` canvas area).
7. **Curated Serbia Presets:** Pre-baked preset metadata & previews for *Belgrade Kalemegdan*, *Ušće*, and *Natureland Map of Serbia*.
