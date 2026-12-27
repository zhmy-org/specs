---
id: TASK-027
type: task
title: Guard preview decoder, proxy place search via be & render Preview3D on demand
status: done
story: STORY-013
epic: EPIC-007
domain: map-studio
repo: fe
components:
  - src/services/previewDecoder.ts
  - src/services/geocoder.ts
  - src/services/api.ts
  - src/components/Preview3D.tsx
  - src/App.tsx
branch: feature/TASK-027-fe-decoder-search-ondemand
assignee: "@zhy1co"
date: 2026-12-25
---

# TASK-027: Guard preview decoder, proxy place search via be & render Preview3D on demand

## Acceptance Criteria (ACs)
- [x] `AC-1` (`SIG-028`): `previewDecoder.ts` catches malformed base64 and rejects non-finite floats (`NaN`/`Infinity`) cleanly, surfacing the localized error banner in `Preview3D`.
- [x] `AC-2` (`SIG-030`): `geocoder.ts` (`searchPlace`) calls `be` `GET /api/v1/maps/search?q=...` with zero direct browser calls to `nominatim.openstreetmap.org`.
- [x] `AC-3` (`SIG-034`): `Preview3D.tsx` renders on demand via a single-flight guarded `rAF` scheduler (smooth orbiting/panning on desktop & mobile, zero exponential `rAF` bug, stops when settled).
- [x] `AC-4`: `npm run build` passes cleanly and bundle hygiene scan confirms 0 matches for `nominatim.openstreetmap.org` as well as Overpass/DEM/exporters.

## Follow-Up Preview & UX Fixes (Included in PR #6)
- Restored crisp `1024×1024` shadows, tightened frustum (`d = 3.2`), tuned `bias`/`normalBias`, added `shadowSide: THREE.FrontSide` on `DoubleSide` materials, and aligned the glossy blue backing sheet flush beneath Tier 1's recessed shoreline lip.
- Kept search, map panning/zooming, and preset selection manual until **Generate**, while restoring `350ms` debounced live preview updates exclusively for **Fine-Tuning** (`ConfigPanel`) controls.

## Verification Steps
- [x] All ACs above verified
- [x] `npm run build` (`✓ built in 6.63s`) and bundle hygiene scan (`0` leaks) pass cleanly
- [x] PR merged into `dev` (`zhmy-workshop/fe` PR #6 `417b4f0`) and linked in `GOV-006-gate.md`
