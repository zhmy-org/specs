---
id: GOV-007
title: Custom POI Icon Markers & Protected Admin Portal (Iteration 1)
status: implementing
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
repos_touched:
  - be
  - fe
implementer: "@zhy1co"
date: 2026-12-27
---

# GOV-007: Custom POI Icon Markers & Protected Admin Portal (Iteration 1)

## Summary of Changes
- **`TASK-028` (`be`):** 6 printable POI marker outlines (`markerIcons.ts`), raised marker extrusion in `meshBuilder.ts` (Tier 1 colored shell + watertight `.STL`), `#layer-markers` SVG export, marker metadata in Job Sheet `.JSON`, Prisma `Order`/`OrderItem`/`OrderStatusEvent` schema, memory & Prisma order repositories, and RBAC-gated `/api/v1/orders` + `/api/v1/admin/orders*` + `/api/v1/admin/status` endpoints.
- **`TASK-029` (`fe`):** Interactive 2D/3D POI marker placement (`MapSelector`, `Preview3D`), real order checkout in `OrderDrawer`, protected `AdminPortal` (`/admin`) with workshop status, order filters/inspector, audited transitions, and 1-click `.STL` / `16-bit .PNG` / `.SVG` / `.JSON` downloads (plus staff-only quick export strip in `Preview3D`).

## Verification Checklist (Definition of Done)
- [ ] `TASK-028` (`be`) `prisma:generate`, `typecheck`, `test`, and `build` pass
- [ ] `TASK-029` (`fe`) `build` and bundle hygiene scan (`0` public exporter/upstream URL leaks) pass
- [ ] Verified live on local & mobile tunnel with pre-seeded `ADMIN` account
- [ ] PRs opened & merged into `dev`, living docs & ontology promoted before archiving
