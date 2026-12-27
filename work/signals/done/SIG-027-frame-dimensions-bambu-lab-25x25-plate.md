---
id: SIG-027
title: Align inner frame dimensions with Bambu Lab 25x25 cm printing plate
type: workshop-issue
status: done
domain: job-prep-and-fabrication
actor: operator
reported_by: "@milicaglumicic-speedstep"
date: 2026-12-25
promoted_to:
  - EPIC-008
---

# SIG-027: Align inner frame dimensions with Bambu Lab 25x25 cm printing plate

## 1. Captured Observation (Problem or Idea)
From hands-on app/workshop feedback: Dimensions should accommodate the **Bambu Lab 25 × 25 cm printing plate** (~256 × 256 mm physical bed / ~250 × 250 mm usable print area) to use the machine more efficiently — e.g., inner `25 × 25 cm` (1 plate), `25 × 50 cm` (2 plates), `50 × 50 cm` (4 plates), or sizes up to `25 cm`.

## 2. Enriched Context
- **Who is affected (`actor`):** Workshop `operator` (more efficient print bed usage, fewer awkward tile splits, better throughput) and `buyer` (frame sizes aligned with real manufacturing capability).
- **Why does it matter:** Inserts slightly larger than 25 cm force unnecessary tiling and waste print time/filament, while smaller sizes leave bed space unused. Aligning frame options with 25 cm multiples maximizes machine efficiency.
- **Evidence / Examples:**
  - Workshop/app feedback (2026-12-24): *"dimensions should acomodate bambu lab printing plate dimentions 25x25 to use machine more eficient (e.g. inner 25x25 or 25x50, or 50x50, or up to 25 )"*.
  - `FRAME_SIZES` (`180×180`, `270×270`, `370×270`, and `460×360 mm` — `270×270 mm` exceeds a single 25×25 cm Bambu Lab plate) is currently defined in **both** `fe/src/data/catalog.ts` (`3d6f978`) and `be/src/map-engine/catalog.ts` (`f8b2de5`). Both repositories must stay aligned when updating to Bambu Lab `25×25 cm` plate multiples.

## 3. Next Step
- [x] Promoted to `02-explore/` (`EPIC-008`) and delivered across `be` (`TASK-028`) and `fe` (`TASK-029`) with X2D-aligned presets (`20×20`, `30×30`, `54×30`, `54×54`) + `custom` (`1×1`–`8×8` plates).
