---
id: SIG-043
title: Custom Paint-by-Numbers canvas kits (xTool SVG, refillable acrylic pots, Serbia presets)
type: idea
status: explored
domain: web-shop
actor: buyer
reported_by: "@milicaglumicic-speedstep"
date: 2026-12-27
promoted_to:
  - EPIC-008
---

# SIG-043: Custom Paint-by-Numbers canvas kits (xTool SVG, refillable acrylic pots, Serbia presets)

## 1. Captured Observation (Problem or Idea)
Expand **žmi_radionica** with a new physical product line: **custom Paint-by-Numbers painting canvas kits** sold and shipped with **1–2 brushes** and **numbered acrylic paint pots**.

- Buyers can **upload their own photo** or choose from curated **Serbia fixed designs** (e.g., *Belgrade Kalemegdan*, *Ušće*, *Natureland Map of Serbia*).
- Strictly paired difficulty/size tiers so finished paintings always look crisp and professional:
  - **Beginner:** `A4` (`210 × 297 mm`), **12 colors**
  - **Advanced:** `40 × 50 cm` (`400 × 500 mm`), **24 colors**
- Mounting choice: **Assembled** (stretched on wooden frame) vs. **Rolled** (unframed canvas in protective tube).
- Palette & replenishment: **strong light-to-dark contrast** across each set, snapped to a **fixed master palette of large refillable acrylic bottles** (e.g., 48–60 stocked shades) so workshop staff refill customer pots directly **with zero hand-mixing**.
- Vectorization quality: merge tiny **1–2 mm** specks into neighboring color zones (scaled to physical canvas millimeters).
- Fabrication output: **`.SVG`** generated for **xTool** (recommended: **pen-plotting attachment** with fine light-grey archival pigment pen + single-line stick font for numbers — clean, zero laser scorch/smoke, zero bleed).
- Upload guidance tips shown in UI: small canvas (`A4`) for animals/flowers, big canvas (`40×50 cm`) for portraits, main subject filling **60–80%** of frame, simple background, recommended image resolution **1500×2000 up to 3000×4000 px**.

## 2. Enriched Context
- **Who is affected (`actor`):** `buyer` (personalized keepsake gift & relaxing DIY painting kit) and workshop `operator` (repeatable xTool SVG plotting + fast direct bottle-to-pot kitting).
- **Why does it matter:** High-margin gift product that reuses existing `zhmy-workshop` infrastructure (`fe`, protected `be` generation per `ADR-003`, private photo storage & FinOps guardrails per `SIG-038`, Order/Admin fulfillment pipeline).
- **Evidence / Examples:**
  - Product & workshop decisions confirmed on 2026-12-27:
    1. xTool production: pen-plotting recommended as best default over laser engraving or ink/UV for crisp non-scorched outlines and readable numbers.
    2. Paint replenishment: refill customer pots directly from big stock acrylic bottles without manual color mixing (algorithm maps to nearest in-stock master bottle ID).
    3. Size/color pairing: keep `A4 + 12 colors` (Beginner) and `40×50 + 24 colors` (Advanced) paired so large canvases never look sparse or overly posterized.

## 3. Next Step
- [x] Promoted to `02-explore/` — [`EPIC-008`](../../explore/active/EPIC-008-paint-by-numbers-canvas-kits/epic.md) (`STORY-014`, `STORY-015`, `STORY-016`)
