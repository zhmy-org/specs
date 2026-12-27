---
id: GOV-008
title: Sports Pitches, Large Public Parking Lots & Independent Heights (Iteration 1)
status: planned
epic: EPIC-010
stories:
  - STORY-019
task_ids:
  - TASK-030
  - TASK-031
signals:
  - SIG-018
  - SIG-019
  - SIG-020
repos_touched:
  - be
  - fe
implementer: "@zhy1co"
date: 2026-12-27
---

# GOV-008: Sports Pitches, Large Public Parking Lots & Independent Heights (Iteration 1)

## Summary of Changes (Planned)
- **`TASK-030` (`be`):** Query OSM `leisure=pitch` and filtered public `amenity=parking` polygons in `overpass.ts`, add `pitches`/`parking` to `CityData`, render grounded `Z = 0` STL pads and Tier 1 preview layers in `meshBuilder.ts`, emit `<g id="layer-pitches">` and `<g id="layer-parking">` in `svgExporter.ts`, decouple `maxReliefHeightMm` from new `cityObjectHeightMm` across schema/mesh/cache/JSON spec, and add Vitest regression tests.
- **`TASK-031` (`fe`):** Decode/render `pitches` and `parking` layers in `Preview3D` with distinct natural-mode colors, add separate bilingual (`SR`/`EN`) sliders for terrain relief height vs. city object height in `ConfigPanel`, wire `cityObjectHeightMm` through `App.tsx`, and verify build + `0` bundle leaks.

## Verification Checklist (Definition of Done)
- [ ] `TASK-030` (`be`) `typecheck`, `build`, and `vitest` pass 100%
- [ ] `TASK-031` (`fe`) `tsc --noEmit && vite build` and bundle hygiene scan (`0` leaks) pass
- [ ] Live Zlatibor / Bela Crkva printability check confirms pitches & parking render with `0` non-bridge overhangs
- [ ] PRs merged into `dev`, living docs & ontology promoted before archiving
