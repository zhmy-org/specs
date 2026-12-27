---
id: EPIC-008
type: epic
title: Custom POI Icon Markers & Protected Admin Portal
status: archived
signals:
  - SIG-007
  - SIG-008
  - SIG-027
domains:
  - map-studio
  - admin-auth
  - order-management
repos:
  - be
  - fe
journeys:
  - UJ-001
  - UJ-002
  - UJ-003
  - UJ-004
  - UJ-005
living_docs:
  - system/02-architecture.md
  - domains/map-studio/design.md
  - domains/map-studio/contracts.md
  - domains/order-management/contracts.md
owner: "@zhy1co"
date: 2026-12-27
---

# EPIC-008: Custom POI Icon Markers & Protected Admin Portal

## Goal
Deliver two high-value capabilities across `be` and `fe`:
1. **Personalization (`SIG-007`):** Let buyers place up to 5 predefined 3D-printable POI icon markers (`pin`, `home`, `heart`, `star`, `flag`, `anchor`) anchored onto the unified relief surface, rendered in 3D preview and exported in `.STL`, `.SVG` (`#layer-markers`), and `.JSON`.
2. **Workshop Operations (`SIG-008`):** Persist real customer orders in `be` (`Order`, `OrderItem`, `OrderStatusEvent`) with an enforced status lifecycle state machine and deliver a role-protected **Admin Portal** (`/admin`) in `fe` with workshop health, order inspection/status transitions, and 1-click fabrication exports (`.STL`, `16-bit .PNG`, `.SVG`, `.JSON`).

## Rolling-Wave Iteration Roadmap

| Iteration | Demo / Review Goal | Stories | Status | Depends On |
|---|---|---|---|---|
| **Iteration 1** | 3D-printable POI markers (negative glue-in sockets + `Pins STL` + 2D/3D placement), X2D-aligned & custom `1–8 × 1–8` plate sizes, non-bridge STL grounding + Print Check, Order persistence & protected Admin Portal | `STORY-014`, `STORY-015` | `done` | `EPIC-007` |
| **Iteration 2** | *Catalog & pricing editor, payment gateway integration (`SIG-021`), buyer order history (`SIG-013`), and remote `job-prep-service` monitoring* | `TBD` | `draft` | Iteration 1 review |

## Linked Governance & Outcomes
- Govern: [`GOV-007`](../../../govern/done/EPIC-008-iter-1-markers-and-admin-ui/GOV-007-gate.md)
- Evolve: [`EVO-004`](../../../evolve/active/EVO-004-poi-markers-admin-portal-and-printability.md)
