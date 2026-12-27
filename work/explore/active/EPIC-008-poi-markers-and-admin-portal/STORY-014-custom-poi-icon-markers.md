---
id: STORY-014
type: story
title: Custom predefined 3D-printable POI icon markers
status: ready
signals:
  - SIG-007
epic: EPIC-008
iteration: 1
tasks:
  - TASK-028
  - TASK-029
domains:
  - map-studio
repos:
  - be
  - fe
journeys:
  - UJ-001
  - UJ-002
actor: buyer
living_docs:
  - domains/map-studio/design.md
  - domains/map-studio/contracts.md
owner: "@zhy1co"
date: 2026-12-27
---

# STORY-014: Custom predefined 3D-printable POI icon markers

## Value Statement
**As a** buyer ordering a framed 3D map, **I want** to place recognizable icon markers (`pin`, `home`, `heart`, `star`, `flag`, `anchor`) at meaningful locations and preview them in 3D, **so that** my map becomes a personalized keepsake ready for 3D printing or CNC engraving.

## Acceptance Criteria
1. Predefined set of 6 printable vector icons (`pin`, `home`, `heart`, `star`, `flag`, `anchor`) extruded cleanly from `zBottom` anchored onto `sampleZ(nx, ny)`.
2. Buyers can pick icon + color, click to place up to 5 markers on the 2D Leaflet map (or place at center), drag to reposition, and remove them.
3. Tier 1 preview returns `layers.markers` with per-vertex colors; `Preview3D` renders them live (`350ms` debounce).
4. Admin fabrication exports include raised marker geometry in `.STL`, `<g id="layer-markers">` in `.SVG`, and marker metadata in Job Sheet `.JSON`.

## Task Plan
- [ ] `TASK-028` (`be`): [`TASK-028-be-poi-markers-and-orders-api.md`](../../../govern/active/EPIC-008-iter-1-markers-and-admin-ui/TASK-028-be-poi-markers-and-orders-api.md)
- [ ] `TASK-029` (`fe`): [`TASK-029-fe-poi-markers-and-admin-ui.md`](../../../govern/active/EPIC-008-iter-1-markers-and-admin-ui/TASK-029-fe-poi-markers-and-admin-ui.md)
