---
id: TASK-026
type: task
title: Harden be security, reliability, caching, search proxy, dependencies & tests
status: done
story: STORY-012
epic: EPIC-007
domain: map-studio
repo: be
components:
  - package.json
  - vitest.config.ts
  - src/app.ts
  - src/config.ts
  - src/auth/password.ts
  - src/routes/auth.ts
  - src/routes/maps.ts
  - src/map-engine/elevation.ts
  - src/map-engine/overpass.ts
  - tests/
branch: feature/TASK-026-be-security-reliability-perf
assignee: "@zhy1co"
date: 2026-12-25
---

# TASK-026: Harden be security, reliability, caching, search proxy, dependencies & tests

## Acceptance Criteria (ACs)
- [x] `AC-1` (`SIG-035`): Reject oversized map bboxes (`> 3°` or `> 250 km` span) with `400`, and cap `elevation.ts` zoom/tile count (`<= 16` tiles, never falling back to `z = 8` for wide bboxes).
- [x] `AC-2` (`SIG-036`): Async Argon2id hashing/verification (off main thread via `crypto.argon2`), dummy-hash verification when user is null (constant-time email check), periodic `deleteExpiredSessions()`, global rate limit + `trustProxy` config.
- [x] `AC-3` (`SIG-032`): Register `@fastify/helmet` emitting standard HTTP security headers (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, etc.).
- [x] `AC-4` (`SIG-037`): Register `@fastify/compress` (gzip/brotli), quantize DEM/OSM cache keys, and cache Tier 1 preview responses for repeated/preset requests.
- [x] `AC-5` (`SIG-030`): Add rate-limited, cached `GET /api/v1/maps/search?q=...` proxying Nominatim with compliant `User-Agent`.
- [x] `AC-6` (`SIG-031`): Upgrade vulnerable dependencies (`zod`, `vitest`, etc.) so `npm audit --omit=dev` has 0 high/critical vulnerabilities (0 vulnerabilities total).
- [x] `AC-7` (`SIG-033`): Configure Vitest `testTimeout` (`15000 ms`) and make `auth.test.ts` hash assertion portable on Node 22 (`$scrypt$`) and Node 24+ (`$argon2id$`), with all 13/13 unit/security/geometry tests passing.

## Follow-Up Map Engine Quality Fixes (Included in PR #2)
- Marching Squares sub-cell SDF water cutout (`MAX_PREVIEW_GRID = 112`) with recessed Tier 1 inner shoreline walls.
- Two-output Overpass QL (`out geom;` for multipolygon water/building/bridge relations), `way["building:part"]`, courtyard holes, `*_link` bridge ramps, `man_made=bridge` decks, and rail/tram bridges (Belgrade check: 1,710 buildings, 16 with holes, 693 roads, 3 bridges, Sava `wr-535556-0` & Danube `wr-2089103-0`).
- Option A SDF bank-snap + implicit bank-to-bank bridges (`resolveRoadOverWater`) and slimmer waterway cutout radii (`river: 0.0085`).

## Verification Steps
- [x] All ACs above verified with automated tests (13/13 passed)
- [x] `typecheck`, `test`, and `build` pass cleanly
- [x] PR merged into `dev` (`zhmy-workshop/be` PR #2 `250471c`) and linked in `GOV-006-gate.md`
