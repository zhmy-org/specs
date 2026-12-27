---
id: STORY-015
type: story
title: Order persistence, Admin Portal UI & 1-click fabrication exports
status: ready
signals:
  - SIG-008
epic: EPIC-008
iteration: 1
tasks:
  - TASK-028
  - TASK-029
domains:
  - admin-auth
  - order-management
  - map-studio
repos:
  - be
  - fe
journeys:
  - UJ-002
  - UJ-003
  - UJ-004
  - UJ-005
actor: admin
living_docs:
  - domains/order-management/contracts.md
  - system/02-architecture.md
owner: "@zhy1co"
date: 2026-12-27
---

# STORY-015: Order persistence, Admin Portal UI & 1-click fabrication exports

## Value Statement
**As a** workshop administrator or operator, **I want** customer orders persisted with an enforced lifecycle and a protected Admin Portal displaying workshop health, order details, status transitions, and 1-click fabrication downloads, **so that** every framed map order can be tracked and exported safely without exposing tools to customers.

## Acceptance Criteria
1. `POST /api/v1/orders` validates and persists orders (`ZMI-YYYY-NNNN`), line items (including `mapConfig`), and initial `NEW` status event.
2. `GET /api/v1/admin/orders`, `GET /api/v1/admin/orders/:id`, `PATCH /api/v1/admin/orders/:id/status`, and `GET /api/v1/admin/status` are strictly gated to `OPERATOR` / `ADMIN` (`401` guest, `403` `CUSTOMER`), enforcing `ALLOWED_ORDER_TRANSITIONS` (`400 INVALID_TRANSITION`).
3. `fe` `OrderDrawer` submits real orders via `POST /api/v1/orders` and shows the assigned order number.
4. `fe` `AdminPortal` (accessible to `ADMIN` / `OPERATOR` via Header toggle or `/admin`) displays workshop status, filterable/searchable orders, audited status history, transition buttons, and 1-click `.STL` / `16-bit .PNG` / `.SVG` / `.JSON` downloads (plus inline Admin Export strip on `Preview3D` for staff only).

## Task Plan
- [ ] `TASK-028` (`be`): [`TASK-028-be-poi-markers-and-orders-api.md`](../../../govern/active/EPIC-008-iter-1-markers-and-admin-ui/TASK-028-be-poi-markers-and-orders-api.md)
- [ ] `TASK-029` (`fe`): [`TASK-029-fe-poi-markers-and-admin-ui.md`](../../../govern/active/EPIC-008-iter-1-markers-and-admin-ui/TASK-029-fe-poi-markers-and-admin-ui.md)
