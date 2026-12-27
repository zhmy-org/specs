---
id: STORY-020
type: story
title: Highlight/color specific house or building by address with manual click fallback
status: scoped
signals:
  - SIG-016
  - SIG-017
epic: EPIC-010
iteration: 2
domains:
  - map-studio
repos:
  - be
  - fe
journeys:
  - UJ-001
  - UJ-002
actor: buyer
owner: "@zhy1co"
date: 2026-12-27
---

# STORY-020: Highlight/color specific house or building by address with manual click fallback

## Value Statement
**As a** buyer ordering a personalized city map, **I want** to search an address (or click directly on a building footprint if OSM lacks the house number) and assign a highlight color (`red`, `yellow`, `purple`, `black`, `white`), **so that** my home or special venue stands out visually in 3D preview and workshop fabrication.

## Scope (Draft — Refine After Iteration 1)
- **Address Lookup (`SIG-016`):** Proxied address geocoding via `be` matching the nearest building footprint polygon (`buildingId` + fallback coordinate anchor).
- **Manual Fallback (`SIG-017`):** Interactive "Select building manually" mode in `MapSelector` / `Preview3D` so buyers can pick a footprint directly when house-number tags are absent in OSM.
- **Fabrication Output:** Dedicated color metadata + optional separate STL export (`highlighted-building-stl`) or SVG highlight layer so operators can print/paint it cleanly without multi-color purge towers.
