---
id: GOV-006
title: Security, Reliability & Performance Hardening (Track 1)
status: done
epic: EPIC-007
stories:
  - STORY-012
  - STORY-013
task_ids:
  - TASK-026
  - TASK-027
signals:
  - SIG-028
  - SIG-030
  - SIG-031
  - SIG-032
  - SIG-033
  - SIG-034
  - SIG-035
  - SIG-036
  - SIG-037
repos_touched:
  - be
  - fe
implementer: "@zhy1co"
date: 2026-12-25
---

# GOV-006: Security, Reliability & Performance Hardening (Track 1)

## Summary of Changes
Iteration 1 governance gate for **`EPIC-007`**, promoting Track 1 signals (`SIG-028`, `SIG-030`–`SIG-037`) into single-repo tasks:
- **`TASK-026` (`be`, PR #2 `250471c`):** Bbox cap & tile-explosion fix, async Argon2id + timing-leak fix + session cleanup + global rate limit + `trustProxy`, `@fastify/helmet`, `@fastify/compress` + quantized caching, Nominatim search proxy, dependency audit remediation, and test timeout/Node 22 portability fixes — plus **Marching Squares SDF water cutouts** (`MAX_PREVIEW_GRID = 112`, recessed Tier 1 shoreline walls), **two-output Overpass QL (`out geom;`)** restoring full river/building/bridge multipolygons (`building:part`, courtyard holes, `*_link` ramps, `man_made=bridge`, rail bridges), and **Option A SDF bank-snap + implicit bank-to-bank bridges**.
- **`TASK-027` (`fe`, PR #6 `417b4f0`):** `previewDecoder.ts` corrupted payload/non-finite float guard, backend place search proxy integration, and on-demand `Preview3D` rendering — refined with a **single-flight `rAF` scheduler**, crisp `1024×1024` shadow settings (`normalBias`, `shadowSide: THREE.FrontSide`), aligned glossy water backing sheet, and **Fine-Tuning-only live debounced refresh** (search/pan/presets stay manual until **Generate**).

## Verification Checklist (Definition of Done)
- [x] `TASK-026` (`be`) `typecheck`, `test` (13/13), `build`, and `npm audit --omit=dev` (0 vulnerabilities) verified
- [x] `TASK-027` (`fe`) `build` and bundle hygiene scan (`0` direct Nominatim/Overpass/DEM/exporter URLs) verified
- [x] PRs merged into `dev` for both `be` (PR #2 `250471c`) and `fe` (PR #6 `417b4f0`)
- [x] Living docs updated & `ontology:build` passes before archiving
- [x] Outcome tracking opened in [`EVO-003`](../../../evolve/active/EVO-003-protected-backend-and-map-hardening.md)
