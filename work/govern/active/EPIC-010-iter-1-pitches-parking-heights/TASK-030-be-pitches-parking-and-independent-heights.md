---
id: TASK-030
type: task
title: Add OSM sports pitches, filtered public parking lots & independent terrain/building heights in be
status: planned
story: STORY-019
epic: EPIC-010
domain: map-studio
repo: be
components:
  - src/map-engine/types.ts
  - src/map-engine/overpass.ts
  - src/map-engine/meshBuilder.ts
  - src/map-engine/svgExporter.ts
  - src/map-engine/specExporter.ts
  - src/routes/maps.ts
  - tests/maps.test.ts
branch: feature/TASK-030-be-pitches-parking-heights
assignee: "@zhy1co"
date: 2026-12-27
---

# TASK-030: Add OSM sports pitches, filtered public parking lots & independent terrain/building heights in be

## Acceptance Criteria (ACs)
- [ ] `AC-1` (`SIG-018`): `overpass.ts` queries `way["leisure"="pitch"]` and `relation["leisure"="pitch"]`, parses polygons (+ inner holes) into `CityData.pitches`, and keeps bbox/timeout guards intact.
- [ ] `AC-2` (`SIG-019`): `overpass.ts` queries `way["amenity"="parking"]` and `relation["amenity"="parking"]`, filters out `parking=underground|multi-storey`, `access=private`, and small lots (`< ~350 m²`), and populates `CityData.parking`.
- [ ] `AC-3` (`SIG-018`, `SIG-019`): `meshBuilder.ts` renders `pitches` and `parking` as grounded `Z = 0` low-profile pads in full `.STL` (`0` non-bridge overhangs; cleared from water cutouts & pin sockets) and emits distinct Tier 1 preview layers; `svgExporter.ts` emits `<g id="layer-pitches">` and `<g id="layer-parking">`.
- [ ] `AC-4` (`SIG-020`): `cityObjectHeightMm` is accepted in `mapRequestSchema`, included in preview cache keys and Job Sheet `.JSON`, and controls building heights independently of `maxReliefHeightMm`.
- [ ] `AC-5`: `typecheck`, `build`, and `vitest` pass 100%, including new tests for pitch/parking filtering, grounded overhangs, and independent terrain vs. building height scaling.
