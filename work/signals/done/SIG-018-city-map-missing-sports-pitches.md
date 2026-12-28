---
id: SIG-018
title: Sports pitches from OpenStreetMap are not shown on the city map
type: problem
status: done
domain: map-studio
actor: buyer
reported_by: "@milicaglumicic-speedstep"
date: 2026-12-25
promoted_to:
  - EPIC-010
---

# SIG-018: Sports pitches from OpenStreetMap are not shown on the city map

## 1. Captured Observation (Problem or Idea)
From hands-on app feedback (`fe`): Any sports pitch mapped on OpenStreetMap should be rendered on the city map — currently sports pitches are missing.

## 2. Enriched Context
- **Who is affected (`actor`):** `buyer` (expects recognizable neighborhood landmarks like sports fields/pitches to appear on their city map).
- **Why does it matter:** Omitting sports pitches leaves noticeable blank gaps in towns and neighborhoods where fields are key visual landmarks.
- **Evidence / Examples:**
  - App feedback (2026-12-24 / clarified 2026-12-25): *"Sports pitch is not shown on the city map (mapid #159164848..."* → *"it was just example, any sportpitch on openmap should be shown here too"*.
  - `fe/src/services/overpass.ts` currently queries only `building`, `highway`, `natural=water`, `waterway=riverbank`, `leisure=park`, and `landuse=grass|forest|meadow|recreation_ground` — omitting `leisure=pitch`.

## 3. Next Step
- [x] Promoted to `02-explore/` (`EPIC-010`, Iteration 1 — `STORY-019`) and delivered on `be` (`2c8bce2`, `2112739`) & `fe` (`fea7625`) — sports pitches (`+0.55 mm`), running tracks (`+0.60 mm`), and stadiums (`+0.95 mm`) are extracted from Hybrid `Overture + OSM` and rendered in the 3D preview & dedicated `Details` `.3MF`/`.STL` part.
