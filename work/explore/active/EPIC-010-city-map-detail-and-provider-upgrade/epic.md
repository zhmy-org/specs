---
id: EPIC-010
type: epic
title: City Map Detail, Address Highlighting & Map Provider Upgrade (Track C)
status: ready
signals:
  - SIG-016
  - SIG-017
  - SIG-018
  - SIG-019
  - SIG-020
  - SIG-042
domains:
  - map-studio
repos:
  - be
  - fe
journeys:
  - UJ-001
  - UJ-002
living_docs:
  - system/02-architecture.md
  - domains/map-studio/design.md
  - domains/map-studio/contracts.md
owner: "@zhy1co"
date: 2026-12-27
---

# EPIC-010: City Map Detail, Address Highlighting & Map Provider Upgrade (Track C)

## Goal
Deliver the critical-path city-map printing improvements in **Option 1 (Fast Print Wins First)** order before UI polish and payment/order tracking:
1. **Iteration 1 (Immediate printable detail & height control):** Render OSM sports pitches (`SIG-018`) and large public parking lots (`SIG-019`) as grounded `Z = 0` layers, and decouple terrain relief height from city object heights (`SIG-020`).
2. **Iteration 2 (Personalized building highlight):** Color/highlight a specific house or landmark building by address (`SIG-016`) with a manual click-to-select fallback (`SIG-017`).
3. **Iteration 3 (Provider resilience & completeness):** Introduce a provider-agnostic `MapFeatureProvider` interface and evaluate/migrate from live Overpass to **Overture Maps + self-hosted PMTiles** (`SIG-042`).

> **Note:** `EPIC-009` (`STORY-016..018`) is reserved by `feature/SIG-043-EPIC-009-paint-by-numbers`, so Track C uses `EPIC-010` / `STORY-019..021`.

## Rolling-Wave Iteration Roadmap

| Iteration | Demo / Review Goal | Stories | Status | Depends On |
|---|---|---|---|---|
| **Iteration 1** | Sports pitches, large public parking lots (grounded `Z = 0`), and independent terrain relief vs. city object height sliders | `STORY-019` | `ready` | `v0.2.0` (`EPIC-008`) |
| **Iteration 2** | Highlight/color a specific building by address with manual click-to-pick fallback when OSM address tags are missing | `STORY-020` | `scoped` | Iteration 1 |
| **Iteration 3** | `MapFeatureProvider` interface + Overture Maps & self-hosted PMTiles benchmark/migration (replacing live Overpass bottleneck) | `STORY-021` | `draft` | Iteration 2 |

## Linked Governance & Outcomes
- Govern: [`GOV-008`](../../../govern/active/EPIC-010-iter-1-pitches-parking-heights/GOV-008-gate.md)
- Evolve: _TBD (`EVO-005`)_
