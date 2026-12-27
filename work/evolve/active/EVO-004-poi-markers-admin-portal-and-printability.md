---
id: EVO-004
title: POI Markers, Glue-In Pin Sockets, X2D Frame Sizes, Printability Check & Admin Portal
status: observing
epic: EPIC-008
govern_refs:
  - GOV-007
owner: "@zhy1co"
started: 2026-12-27
last_reviewed: 2026-12-27
---

# EVO-004: POI Markers, Glue-In Pin Sockets, X2D Frame Sizes, Printability Check & Admin Portal

## Target Outcomes & Success Metrics
| Metric | Target | Current | Notes |
|---|---|---|---|
| Automated `be` test pass rate | 100% | `21/21` (3/3 files) | Auth/RBAC, orders state machine, map cutouts, non-bridge grounding, causeway fix, negative sockets, `pins-stl`, custom `8×8` plates |
| Public `fe` bundle exporter/upstream URL leaks | `0` | `0` | Confirmed via `dist/assets/*.js` hygiene scan |
| Live Bela Crkva printability (`waterCutout: true`, `res=120`, socket marker) | `0` non-bridge overhangs | `0` non-bridge, `0` bridge, `minZMm: 0` | `157,472` tris; `pins-stl` `6,084` bytes (`120` tris) |
| Physical slicer check (Bela Crkva `.STL`) | Zero non-bridge supports needed | Confirmed by user & print started | Slicer reported zero supports required |

## Real-World Workshop & Buyer Observations
- **What worked well:**
  - Grounding all non-bridge overlays (including lake causeways) directly to `Z = 0` eliminated unnecessary slicer supports while keeping explicit OSM bridges elevated over water cutouts.
  - Switching POI markers in `.STL` exports from raised geometry to negative 16-sided cylindrical sockets (`Ø3.35 mm` Small / `Ø4.35 mm` Large) with a separate upside-down `Pins STL` batch export removes the multi-color AMS purge tower completely.
  - Using `THREE.ShapeUtils.triangulateShape` (earcut) for socket box-to-circle stitching guaranteed zero inverted triangles even for off-center holes on sloped coarse grids.
  - Aligning frame sizes to Bambu Lab X2D `240 mm` tiles (`20×20` Desk S, `30×30` X2D M, `54×30` Panorama, `54×54` Gallery, plus `custom` `1×1`–`8×8` plates) maximizes bed efficiency and supports wall-sized commissions.
- **What to monitor next:**
  - Physical fit test of `Ø3.0 mm` / `Ø4.0 mm` glue-in pegs inside `Ø3.35 mm` / `Ø4.35 mm` printed sockets (confirm `0.35 mm` diametral clearance on X2D).
  - Track C city detail & provider work (`SIG-016`–`SIG-020`, `SIG-042`).

## Physical Test Log (3D Print / CNC / Wood Frame)
- **2026-12-27 (Bela Crkva `.STL`):** Re-exported after non-bridge grounding fix; slicer reported **no supports needed** and physical print started cleanly.
- **Pending:** Verify physical press/glue fit of `Pins STL` peg inside a printed `Ø3.35 mm` / `Ø4.35 mm` socket hole.

## Follow-Up Signals Spawned
- None — ready to begin Track C (`SIG-016`–`SIG-020`, `SIG-042`).
