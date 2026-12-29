---
id: TASK-033
type: task
title: Add Firebase Hosting config and deploy workflow in fe
status: done
story: STORY-022
epic: null
domain: web-shop
repo: fe
components:
  - firebase.json
  - .firebaserc
  - .github/workflows/deploy-firebase.yml
branch: feature/TASK-033-fe-firebase-hosting
assignee: "@zhy1co"
date: 2026-12-28
---

# TASK-033: Add Firebase Hosting config and deploy workflow in `fe`

## Implementation Plan
Configure `zhmy-org/fe` for Firebase Hosting serving static `dist/` with same-origin `/api/**` rewrites to Cloud Run `zhmy-be` in Tier-1 `europe-west1`, plus a manual `workflow_dispatch` deploy workflow.

## Acceptance Criteria (ACs)
- [x] `AC-1`: `fe/firebase.json` configures `hosting.public: "dist"`, rewrites `/api/**` → Cloud Run (`serviceId: "zhmy-be"`, `region: "europe-west1"`) and SPA fallback `**` → `/index.html` (keeping specific `/api/v1/<service>/**` rewrites ordered above `/api/**` for future standalone services), sets `Cache-Control: public, max-age=31536000, immutable` on `/assets/**`, and `Cache-Control: no-cache` on `/index.html`.
- [x] `AC-2`: `fe/.firebaserc` provides a clean default project ID (`zhmy-org`, overridable via `FIREBASE_PROJECT_ID` secret/input in CI).
- [x] `AC-3`: `fe/.github/workflows/deploy-firebase.yml` builds `dist/` (`npm ci && npm run build`) and deploys to Firebase Hosting on `workflow_dispatch` using repository secrets (`FIREBASE_SERVICE_ACCOUNT`).
- [x] `AC-4`: `npm run build` (`tsc --noEmit && vite build`) passes cleanly with `0` URL/S3/exporter leaks, and `fe/vite.config.ts` remains untouched (no `allowedHosts: true`).

## Verification Steps
- [x] All ACs above verified
- [x] `npm run build` passes and `dist/` hygiene check reports `0` leaks
- [x] PRs merged into `dev`/`main` (`zhmy-org/fe` PRs #11, #12, #14, #15) and linked in `GOV-009-gate.md`
