---
id: TASK-028
type: task
title: Add POI icon marker geometry/exports and order persistence + admin REST API in be
status: done
story: STORY-014
epic: EPIC-008
domain: map-studio
repo: be
components:
  - prisma/schema.prisma
  - src/map-engine/types.ts
  - src/map-engine/markerIcons.ts
  - src/map-engine/meshBuilder.ts
  - src/map-engine/svgExporter.ts
  - src/map-engine/specExporter.ts
  - src/routes/maps.ts
  - src/orders/
  - src/routes/orders.ts
  - src/app.ts
  - src/index.ts
  - tests/maps.test.ts
  - tests/orders.test.ts
branch: feature/TASK-028-be-markers-and-orders
assignee: "@zhy1co"
date: 2026-12-27
---

# TASK-028: Add POI icon marker geometry/exports and order persistence + admin REST API in be

## Acceptance Criteria (ACs)
- [x] `AC-1` (`SIG-007`): `markerIcons.ts` defines clean CCW outlines for `pin`, `home`, `heart`, `star`, `flag`, `anchor`; `meshBuilder.ts` anchors raised markers onto `sampleZ(nx, ny)` in Tier 1 preview (`layers.markers`) and cuts negative cylindrical glue-in pin sockets (`markerMount: 'socket'`, default) or grounded raised markers (`'raised'`) in `.STL`, with support-free upside-down `pins-stl` export.
- [x] `AC-2` (`SIG-007`): `svgExporter.ts` emits `<g id="layer-markers">` (plus socket circles) and `specExporter.ts` emits `markers`, `markerMount`, `markerSocketSpec`, and `plates` metadata.
- [x] `AC-3` (`SIG-008`): Prisma schema includes `OrderStatus`, `Order`, `OrderItem`, and `OrderStatusEvent`; `MemoryOrderRepository` and `PrismaOrderRepository` implement sequential `ZMI-YYYY-NNNN` orders and audited transitions.
- [x] `AC-4` (`SIG-008`): `POST /api/v1/orders` returns `201`; `/api/v1/admin/orders*`, `/api/v1/admin/status`, and `POST /api/v1/admin/maps/printability` enforce `OPERATOR` / `ADMIN` RBAC (`401`/`403`) and state machine (`400 INVALID_TRANSITION`).
- [x] `AC-5`: `prisma:generate`, `typecheck`, `build`, and `vitest` (`21/21`) pass 100%, including X2D/custom `8×8` frame catalog (`SIG-027`).
