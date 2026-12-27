---
id: EVO-003
title: Protected Backend, Tier 1 Preview, Hardening & Map Geometry Quality Outcomes
status: observing
epic: EPIC-007
govern_refs:
  - GOV-005
  - GOV-006
owner: "@zhy1co"
started: 2026-12-27
last_reviewed: 2026-12-27
---

# EVO-003: Protected Backend, Tier 1 Preview, Hardening & Map Geometry Quality Outcomes

## Target Outcomes & Success Metrics
| Metric | Target | Current | Notes |
|---|---|---|---|
| Public `fe` bundle exporter/upstream URL leaks | `0` | `0` | Confirmed via `dist/assets/*.js` hygiene scan (`fe` PR #5, #6) |
| Production `npm audit` vulnerabilities (`be`) | `0` high/critical | `0` total | Resolved in `TASK-026` (`be` PR #2) |
| Automated `be` test pass rate | 100% | `13/13` (2/2 files) | Auth/RBAC, timing-leak, bbox cap, Marching Squares, Overpass query, road bank-snap, admin exports |
| Belgrade live OSM water/building completeness | Full river polygons + courtyard buildings | Sava (`209` pts), Danube (`45` pts + island hole), `1,710` buildings (`16` w/ holes), `3` bridge decks | Two-output Overpass QL (`out geom;` for relations) |
| Mobile 3D preview orbiting responsiveness | Smooth 60 fps during drag, idle when settled | Confirmed smooth by user | Single-flight guarded `rAF` scheduler fixed exponential `rAF` bug |
| Physical water cutout & road bank-snap QA | Clean CNC/3D print edges & zero floating non-bridge roads | Pending physical test print | Next workshop print/carve verification |

## Real-World Workshop & Buyer Observations
- **What worked well:**
  - Single-flight `Preview3D` `rAF` scheduler completely resolved choppy orbiting/panning on mobile and desktop.
  - Marching Squares sub-cell SDF cutouts eliminated 90° stair-stepped lakes/rivers.
  - Splitting Overpass queries (`out geom;` for relations) restored full river widths for Belgrade's Sava and Danube and courtyard holes in large apartment blocks.
  - Option A SDF bank-snap + implicit bank-to-bank bridges kept riverside roads continuous on dry land without chopping them.
  - Keeping search/pan/presets manual while restoring `350ms` debounced live updates strictly for **Fine-Tuning** gave the right responsiveness balance.
- **What caused friction or defects:**
  - Live Overpass can still miss suburban AI-detected buildings and can hit rate limits under high concurrency → tracked in `SIG-042` (Overture Maps / PMTiles).

## Physical Test Log (3D Print / CNC / Wood Frame)
- **Pending:** Print one Belgrade (Sava/Danube + Branko's Bridge) and one mountain-valley relief to confirm physical cutout wall quality, road width, and bank-snap clearance in PLA and CNC wood/acrylic.

## Follow-Up Signals Spawned
- [`SIG-041`](../../signals/active/SIG-041-forgot-and-reset-password-flow.md): Forgot-password & email reset-password flow for registered users.
- [`SIG-042`](../../signals/active/SIG-042-overture-maps-and-pmtiles-provider-upgrade.md): Upgrade map feature provider from live Overpass to Overture Maps + self-hosted PMTiles.
