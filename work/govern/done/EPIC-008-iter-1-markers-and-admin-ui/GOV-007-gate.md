---
id: GOV-007
title: Custom POI Icon Markers & Protected Admin Portal (Iteration 1)
status: done
epic: EPIC-008
stories:
  - STORY-014
  - STORY-015
task_ids:
  - TASK-028
  - TASK-029
signals:
  - SIG-007
  - SIG-008
  - SIG-027
repos_touched:
  - be
  - fe
implementer: "@zhy1co"
date: 2026-12-27
---

# GOV-007: Custom POI Icon Markers & Protected Admin Portal (Iteration 1)

## Summary of Changes
- **`TASK-028` (`be`):** 6 printable POI marker outlines (`markerIcons.ts`), negative cylindrical glue-in pin sockets (`markerMount: 'socket' | 'raised'`, default `'socket'`, Small `Ø3.0/Ø3.35 mm` & Large `Ø4.0/Ø4.35 mm` via `ShapeUtils.triangulateShape` earcut stitching), support-free upside-down `pins-stl` export, `#layer-markers` + socket circles in SVG export, `markerMount`/`markerSocketSpec`/`plates` in Job Sheet `.JSON`, X2D-aligned frame sizes + `custom` (`1×1`–`8×8` plates), non-bridge `.STL` grounding to `Z = 0`, `POST /api/v1/admin/maps/printability`, Prisma `Order`/`OrderItem`/`OrderStatusEvent` schema, memory & Prisma order repositories, and RBAC-gated `/api/v1/orders` + `/api/v1/admin/orders*` + `/api/v1/admin/status` endpoints.
- **`TASK-029` (`fe`):** Interactive 2D/3D POI marker placement (`MapSelector`, `Preview3D`), X2D-aligned frame sizes + `custom` `1–8 × 1–8` plate picker (`ConfigPanel`), real order checkout in `OrderDrawer`, protected `AdminPortal` (`/admin`) with workshop status, order filters/inspector, audited transitions, and 1-click `.STL` / `Pins STL` / `16-bit .PNG` / `.SVG` / `.JSON` downloads (plus staff-only **Print Check** button and `Socket / Raised` toggle in `Preview3D`).

## Verification Checklist (Definition of Done)
- [x] `TASK-028` (`be`) `prisma:generate`, `typecheck`, `test` (`21/21`), and `build` pass
- [x] `TASK-029` (`fe`) `build` and bundle hygiene scan (`0` public exporter/upstream URL leaks) pass
- [x] Verified live Bela Crkva printability (`nonBridgeOverhangTriangles: 0`, `bridgeOverhangTriangles: 0`, `minZMm: 0`) and physical slicer test print started with zero supports required
- [x] Branches pushed and PRs opened into `dev` (pending user merge for `release/v0.2.0`)
