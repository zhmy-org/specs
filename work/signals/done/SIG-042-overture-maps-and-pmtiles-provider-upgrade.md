---
id: SIG-042
title: Replace live Overpass map provider with Overture Maps and self-hosted PMTiles
type: idea
status: done
domain: map-studio
actor: buyer
reported_by: "@zhy1co"
date: 2026-12-27
promoted_to:
  - EPIC-010
---

# SIG-042: Upgrade map feature provider from live Overpass to Overture Maps and self-hosted PMTiles

## 1. Captured Observation (Problem or Idea)
Even after adding `relation["building"]`, `way["building:part"]`, `*_link` bridge ramps, `man_made=bridge` decks, and rail/tram bridges to the Overpass query, rural/suburban areas can still have missing footprints or missing building heights — and live public Overpass mirrors remain subject to timeouts and `429` rate limits under concurrent traffic.

## 2. Enriched Context
- **Who is affected (`actor`):** `buyer` (preview completeness & speed) and `operator` (reliable fabrication geometry).
- **Why does it matter:**
  - Commercial STL/CNC fabrication requires an open, commercially permissive license (Mapbox ToS restricts offline geometry extraction and Google Photorealistic 3D Tiles strictly forbids STL/physical goods).
  - **Overture Maps Foundation** (CDLA-Permissive / ODbL) fuses OSM with Microsoft/Google AI-derived building footprints and richer height estimates.
  - Serving Overture + OSM data via self-hosted **PMTiles** (e.g., Cloudflare R2 / S3) eliminates Overpass `429`/timeout issues and improves generation latency dramatically.
- **Proposed direction:**
  - Evaluate Overture Maps buildings + transportation/water extracts for Serbia/Europe packed as static PMTiles.
  - Keep live Overpass only as a fallback (or drop once PMTiles covers target regions).
  - Measure coverage delta on Belgrade, Novi Sad, Bela Crkva, and Tara before migrating.

## 3. Next Step
- [x] Promoted to `02-explore/` (`EPIC-010`, Iteration 3 — `STORY-021`) and delivered on `be` (`0071e87`..`2112739`) & `fe` (`37d93b2`) — Overture Maps `2026-12-16.0` PMTiles provider plus **Hybrid (`Overture + OSM`)** default provider with 4.5s-capped parallel Overpass enrichment, silent Overture fallback, 14+ calibrated layers, watertight 45° multi-plate `.3MF`, and 3-way staff toggle (`Overture+OSM` / `Overture` / `OSM`).
