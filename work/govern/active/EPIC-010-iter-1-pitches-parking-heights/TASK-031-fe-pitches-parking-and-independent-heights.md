---
id: TASK-031
type: task
title: Render pitches/parking layers and expose independent terrain/building height sliders in fe
status: planned
story: STORY-019
epic: EPIC-010
domain: map-studio
repo: fe
components:
  - src/types/map.ts
  - src/services/previewDecoder.ts
  - src/components/Preview3D.tsx
  - src/components/ConfigPanel.tsx
  - src/App.tsx
  - src/i18n/translations.ts
branch: feature/TASK-031-fe-pitches-parking-heights
assignee: "@zhy1co"
date: 2026-12-27
---

# TASK-031: Render pitches/parking layers and expose independent terrain/building height sliders in fe

## Acceptance Criteria (ACs)
- [ ] `AC-1` (`SIG-018`, `SIG-019`): `previewDecoder.ts` safely decodes optional `pitches` and `parking` Tier 1 layers without breaking older cached responses.
- [ ] `AC-2` (`SIG-018`, `SIG-019`): `Preview3D.tsx` renders pitches (distinct sporty turf/court color) and large public parking lots (neutral-slate paved color) cleanly in both natural and single-color preview modes.
- [ ] `AC-3` (`SIG-020`): `ConfigPanel.tsx` exposes independent bilingual (`SR`/`EN`) sliders for terrain relief height (`maxReliefHeightMm`) and city object height (`cityObjectHeightMm`) without coupling them.
- [ ] `AC-4` (`SIG-020`): `App.tsx` includes `cityObjectHeightMm` in `INITIAL_SETTINGS`, `geometrySignature`, `buildCurrentMapPayload`, and order items (`mapConfig`).
- [ ] `AC-5`: `npm run build` (`tsc --noEmit && vite build`) passes cleanly and bundle hygiene scan confirms `0` public exporter / upstream URL leaks.
