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
  - EPIC-009
---

# SIG-043: Custom Paint-by-Numbers canvas kits (xTool SVG, refillable acrylic pots, Serbia presets)

## 1. Captured Observation (Problem or Idea)
Expand **žmi_radionica** with a new physical product line: **custom Paint-by-Numbers painting canvas kits** sold and shipped with **1–2 brushes** and **numbered acrylic paint pots**.

- Buyers can **upload their own photo** or choose from curated **Serbia fixed designs** (e.g., *Belgrade Kalemegdan*, *Ušće*, *Natureland Map of Serbia*).
- Strictly paired difficulty/size tiers so finished paintings always look crisp and professional and print in **1 native pass** on the **xTool O1 Omni** (`330 × 420 mm` active flatbed):
  - **Beginner:** `A4` (`210 × 297 mm`), **12 colors**
  - **Advanced:** `30 × 40 cm` (`300 × 400 mm`), **24 colors** *(updated from `40 × 50 cm` to fit the `330 × 420 mm` O1 Omni bed with 15 mm margins; `40 × 50 cm` deferred as future multi-pass/diptych)*
- Mounting choice: **Assembled** (stretched on wooden frame) vs. **Rolled** (unframed canvas in protective tube).
- Palette & replenishment: **strong light-to-dark contrast** across each set, snapped to a **fixed 48-bottle master palette of refillable Royal Talens Amsterdam Standard Series acrylic bottles** (off-the-shelf in Serbian art shops; 500 ml core + 250/120 ml skin & accent shades) so workshop staff refill customer pots directly **with zero hand-mixing**.
- Vectorization quality: merge tiny **1–2 mm** specks into neighboring color zones (scaled to physical canvas millimeters).
- Fabrication output: **`.SVG`** generated for **xTool O1 Omni Printer** (4-in-1 UV/UV-DTF/DTG/DTF flatbed, `330 × 420 mm` bed, `150 mm+` Z-clearance, Pixel-Scan™ ±0.2 mm alignment, `720 × 1440 dpi`, **xTool Studio**) — waterproof instant-cure UV ink prints directly onto pre-stretched **Assembled** frames or flat **Rolled** canvas panels with crisp light-grey outlines (`#B0B0B0`), clean sans-serif numbers (`#8A8A8A`), and an optional toggleable `#tint-layer`.
- Upload guidance tips shown in UI: small canvas (`A4`) for animals/flowers, big canvas (`30×40 cm`) for portraits, main subject filling **60–80%** of frame, simple background, recommended image resolution **1500×2000 up to 3000×4000 px**.

## 2. Enriched Context
- **Who is affected (`actor`):** `buyer` (personalized keepsake gift & relaxing DIY painting kit) and workshop `operator` (repeatable xTool O1 Omni UV printing + fast direct bottle-to-pot kitting).
- **Why does it matter:** High-margin gift product that reuses existing `zhmy-workshop` infrastructure (`fe`, protected `be` generation per `ADR-003`, private photo storage & FinOps guardrails per `SIG-038`, Order/Admin fulfillment pipeline).
- **Evidence / Examples:**
  - Product & workshop decisions confirmed on 2026-12-27:
    1. xTool production: **xTool O1 Omni** direct UV flatbed printing (replaced earlier pen-plotting assumption) prints waterproof grey outlines and clean sans-serif numbers directly on both stretched frames (`150 mm+` Z-clearance) and flat canvas panels.
    2. Paint replenishment: refill customer pots directly from big stock **Royal Talens Amsterdam Standard Series** bottles stocked in Serbia without manual color mixing (algorithm maps to nearest in-stock master bottle ID).
    3. Size/color pairing: keep `A4 + 12 colors` (Beginner) and `30×40 cm + 24 colors` (Advanced) paired so large canvases never look sparse or overly posterized and both fit natively on the `330 × 420 mm` O1 Omni bed.

## 3. Next Step
- [x] Promoted to `02-explore/` — [`EPIC-009`](../../explore/active/EPIC-009-paint-by-numbers-canvas-kits/epic.md) (`STORY-016`, `STORY-017`, `STORY-018`)
