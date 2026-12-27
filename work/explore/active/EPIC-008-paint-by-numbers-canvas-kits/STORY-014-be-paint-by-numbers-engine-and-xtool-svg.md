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
**As a** workshop operator, **I want** a server-side conversion pipeline that maps customer photos and fixed Serbia designs to our stocked master acrylic bottles, merges tiny 1–2 mm specks, and exports xTool-ready `.SVG` + bottle refill pick-lists, **so that** every canvas kit plots cleanly and pots can be refilled directly with zero hand-mixing.

## Acceptance Criteria
1. **Master Bottle Palette Catalog:** Define an initial fixed stock palette (48–60 acrylic shades with Bottle ID, name SR/EN, hex/Lab value, light-to-dark luminance group) so pots are refilled straight from big bottles without mixing.
2. **Upload Validation & Dedup:** Reject non-image files and oversized payloads (`> 15 MB`) before processing; check dimensions against the `1500×2000`–`3000×4000 px` recommendation and return warnings for low-res uploads; deduplicate identical `(image SHA-256 + tier)` previews.
3. **High-Contrast Quantization:** Select **12** colors (`A4`) or **24** colors (`40×50 cm`) snapped to the master bottle palette, enforcing strong light-to-dark luminance contrast across the chosen set.
4. **Physical Speck Merging:** Convert pixel dimensions to physical canvas millimeters and merge connected regions smaller than **`1–2 mm`** (configurable threshold per tier) into their best-matching neighboring zone.
5. **Label Placement & xTool `.SVG`:** Compute interior pole-of-inaccessibility / safe label coordinates inside each region, emit clean non-overlapping contour paths (`stroke` scaled for xTool pen-plotter) and **single-line stick-font numbers** in dedicated SVG layers (`#outlines`, `#labels`, `#border-crop`).
6. **Security (`ADR-003`):**
   - Buyer preview endpoint returns flattened low-res preview images (colored simulation + numbered line-art preview) — **never** raw `.SVG` or full-res print data.
   - Admin/Operator-only export endpoint (`ADMIN`/`OPERATOR` RBAC, `403` for `CUSTOMER`, `401` for guests) returns the xTool `.SVG` and a **paint-pot refill pick-list `.JSON`** (pot #1..12/24 → Master Bottle ID + ml estimate).
7. **Curated Serbia Presets:** Pre-baked preset metadata & previews for *Belgrade Kalemegdan*, *Ušće*, and *Natureland Map of Serbia*.
