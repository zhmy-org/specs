---
id: STORY-019
type: story
title: Sports pitches, large public parking lots & independent terrain/building heights
status: ready
signals:
  - SIG-018
  - SIG-019
  - SIG-020
epic: EPIC-010
iteration: 1
tasks:
  - TASK-030
  - TASK-031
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

# STORY-019: Sports pitches, large public parking lots & independent terrain/building heights

## Value Statement
**As a** buyer customizing a framed city map (and workshop operator printing it), **I want** recognizable sports pitches and large public parking lots rendered cleanly alongside independent sliders for terrain relief height and city object height, **so that** neighborhood landmarks are accurate and flat towns with tall buildings or steep hills with low buildings both print cleanly.

## Acceptance Criteria
1. **Sports Pitches (`SIG-018`):**
   - `be/src/map-engine/overpass.ts` queries `way["leisure"="pitch"]` and `relation["leisure"="pitch"]` (respecting bbox limits and multipolygon relation `out geom;` rules).
   - Tier 1 preview renders pitches in a distinct sporty turf/court color (subtle visual separation from parks).
   - Full `.STL` export extrudes pitches as low-profile pads grounded strictly to `Z = 0` (`0` non-bridge overhangs; skips centroids inside water cutouts and polygons near negative pin sockets).
   - `.SVG` export emits `<g id="layer-pitches">`.
2. **Large Public Parking Lots (`SIG-019`):**
   - `be/src/map-engine/overpass.ts` queries `way["amenity"="parking"]` and `relation["amenity"="parking"]`, filtering out `parking=underground|multi-storey`, `access=private`, and small/single-spot lots (area threshold `>= ~350 m²` so only substantial public lots render).
   - Tier 1 preview renders qualifying lots in a distinct neutral-slate paved color.
   - Full `.STL` export grounds parking pads strictly to `Z = 0` (`0` non-bridge overhangs; clears water cutouts and pin sockets).
   - `.SVG` export emits `<g id="layer-parking">`.
3. **Independent Terrain vs. City Object Heights (`SIG-020`):**
   - Decouple `maxReliefHeightMm` (terrain elevation relief only) from a new independent `cityObjectHeightMm` parameter controlling building extrusion ceiling (default derived to preserve visual parity with existing maps).
   - Changing `maxReliefHeightMm` does **not** alter building heights, and changing `cityObjectHeightMm` does **not** alter terrain elevation.
   - `fe` `ConfigPanel` exposes clearly labeled bilingual (`SR`/`EN`) sliders for both heights; `be` persists `cityObjectHeightMm` in `mapRequestSchema`, preview cache key, and Job Sheet `.JSON`.
4. **Printability & Hygiene:**
   - `analyzePrintability` reports `isSupportFreeNonBridge: true` and `nonBridgeOverhangTriangles: 0` with pitches and parking enabled.
   - `fe` bundle hygiene scan stays at `0` leaks.

## Task Plan
- [ ] `TASK-030` (`be`): [`TASK-030-be-pitches-parking-and-independent-heights.md`](../../../govern/active/EPIC-010-iter-1-pitches-parking-heights/TASK-030-be-pitches-parking-and-independent-heights.md)
- [ ] `TASK-031` (`fe`): [`TASK-031-fe-pitches-parking-and-independent-heights.md`](../../../govern/active/EPIC-010-iter-1-pitches-parking-heights/TASK-031-fe-pitches-parking-and-independent-heights.md)
