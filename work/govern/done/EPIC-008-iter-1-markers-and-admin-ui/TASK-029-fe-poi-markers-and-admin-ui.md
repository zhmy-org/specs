---
id: TASK-029
type: task
title: Add POI icon marker placement/preview, order checkout & protected Admin Portal UI in fe
status: done
story: STORY-015
epic: EPIC-008
domain: admin-auth
repo: fe
components:
  - src/types/map.ts
  - src/services/api.ts
  - src/services/previewDecoder.ts
  - src/components/MapSelector.tsx
  - src/components/Preview3D.tsx
  - src/components/OrderDrawer.tsx
  - src/components/AdminPortal.tsx
  - src/components/Header.tsx
  - src/App.tsx
  - src/i18n/translations.ts
  - src/index.css
branch: feature/TASK-029-fe-markers-and-admin-ui
assignee: "@zhy1co"
date: 2026-12-27
---

# TASK-029: Add POI icon marker placement/preview, order checkout & protected Admin Portal UI in fe

## Acceptance Criteria (ACs)
- [x] `AC-1` (`SIG-007`): Buyers can pick from 6 icons + 6 colors, place up to 5 markers by clicking the Leaflet map or clicking "Place at Center", drag/remove markers, and see them rendered live in `Preview3D`.
- [x] `AC-2` (`SIG-008`): `OrderDrawer` submits orders to `POST /api/v1/orders` with customer details and displays the created `orderNumber` (`ZMI-...`).
- [x] `AC-3` (`SIG-008`): `AdminPortal` (`/admin`, Header button visible only to `ADMIN`/`OPERATOR`) displays workshop status, filterable/searchable orders, audited status history, valid transition controls, and 1-click `.STL` / `16-bit .PNG` / `.SVG` / `.JSON` downloads.
- [x] `AC-4` (`SIG-008`): `Preview3D` displays an inline Admin Export strip (`Print Check`, `Socket / Raised` toggle, `STL`, `Pins STL`, `16-bit PNG`, `SVG`, `JSON`) exclusively for `ADMIN` / `OPERATOR` sessions; `ConfigPanel` exposes X2D-aligned presets + `custom` `1–8 × 1–8` plate picker (`SIG-027`).
- [x] `AC-5`: `npm run build` passes cleanly and bundle hygiene scan confirms 0 public exporter or upstream URL leaks.
