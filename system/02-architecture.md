# System Architecture — žmi_radionica (`zhmy_workshop`)

> **Status:** Living Source of Truth (v1.5 Frontend & Protected Backend Live; Remote Job-Prep Planned)
> **Last Updated:** 2026-12-27

---

## 1. Repository & Component Map

Each deployable unit lives in its own Git repository and is composed into one system via contracts in `specs` and deployment manifests in `deploy` *(Planned)*.

| Repository | Status | Runtime / Tech Stack | Responsibility |
|---|---|---|---|
| `specs` | **Live** | Markdown, YAML, Mermaid, Node.js (Ontology Manager CLI, UI & MCP Server) | Living Source of Truth, Spec Ontology Control Plane (`ontology:build` / `ontology:ui` / `zhmy-ontology` MCP), and Change Governance. |
| `fe` | **Live (v1.5)** | React 19, TypeScript 5.7, Vite 6, Three.js 0.172, Leaflet 1.9, Lucide Icons | Public Web Shop (guest showcase mode), registered-user Interactive 3D/CNC Framed Map Studio (Tier 1 preview), proxied place search, and *(Planned)* Admin Portal UI. |
| `be` | **Live (v1)** | Node.js 22+, TypeScript, Fastify 5, PostgreSQL (Prisma), Zod 4, Vitest 5 *(private repo `zhmy-workshop/be`)* | Unified `CUSTOMER` / `OPERATOR` / `ADMIN` auth & RBAC, protected Tier 1 map preview engine, cached Nominatim search proxy, admin-only fabrication exports, and *(Planned)* Catalog, Order Management & Job Dispatch. |
| `job-prep-service` | **Planned** | `TBD` (dedicated worker runtime; may run Python/C++/Node + slicer/CAM CLI tools) | Runs on a separate/workshop machine; consumes fabrication jobs from queue, generates/slices STL/PNG/SVG/G-code, uploads outputs to shared storage. |
| `printer-service` / `cnc-service` | **Future** | `TBD` (workshop local host) | Optional machine-control adapters (e.g., Bambu/OctoPrint/Klipper/GRBL/Mach3) reporting real-time print/carve telemetry. |
| `deploy` | **Planned** | Docker Compose / IaC / CI configs | Packs `fe`, `be`, DB, Queue, Storage, and reverse proxy into 1 runnable system. |

---

## 2. Current v1.5 Frontend Architecture (`fe`)

Deployed as a self-contained static SPA built with Vite (`npm run build` → `dist/`) with **zero** client-side fabrication exporters or direct third-party DEM/OSM/Nominatim browser calls:

- **UI Layer (`src/components/`):** `Header`, `HeroBanner`, `GuestStudioGate`, `AuthModal`, `MapSelector` (Leaflet + aspect-locked viewfinder), `Preview3D` (Three.js single-flight on-demand `rAF` scheduler + live wooden frame + crisp `1024×1024` shadows + aligned glossy water backing sheet), `ConfigPanel` (with `350ms` debounced live updates strictly for Fine-Tuning controls; search/pan/presets remain manual until **Generate**), `OrderSummaryBar`, `WorkshopShowcase`, `OrderDrawer`.
- **Services (`src/services/`):**
  - `api.ts` — Cookie-authenticated (`credentials: 'include'`) HTTP client for `/api/v1/auth/*`, `POST /api/v1/maps/preview`, and `GET /api/v1/maps/search`.
  - `previewDecoder.ts` — Validated base64 Float32 Tier 1 open-shell mesh decoder (`InvalidPreviewPayloadError` guards corrupted buffers, stride mismatches, and non-finite floats).
  - `geocoder.ts` — Place search via `be` proxy (`GET /api/v1/maps/search?q=...`) and bounding-box geodesic sizing.
- **Catalog & i18n (`src/data/catalog.ts`, `src/i18n/translations.ts`):**
  - Bilingual `SR` (Latinica) / `EN`, dual currency `RSD` / `EUR` (approx. `117.2 RSD/EUR`).

### 2.1 Current v1 Protected Backend Architecture (`be`, private `zhmy-workshop/be`)

Fastify 5 + TypeScript REST API (`Node.js 22+`, Prisma/PostgreSQL + `MemoryAuthRepository` for local dev):

- **Security & Performance Middleware (`src/app.ts`, `src/config.ts`):** `@fastify/helmet`, `@fastify/compress` (gzip/brotli), global rate limit (`120/min`), per-route auth/preview/search rate limits, configurable `TRUST_PROXY`, Zod 4 validation, and periodic expired session cleanup.
- **Unified Auth & RBAC (`src/auth/`, `src/routes/auth.ts`):** Async native `crypto.argon2` (`argon2id`, with `scrypt` fallback), constant-time dummy-hash verification on unknown email, SHA-256 hashed session tokens in `HttpOnly` / `SameSite=Lax` cookies, and `CUSTOMER` / `OPERATOR` / `ADMIN` roles.
- **Protected Map Engine (`src/map-engine/`, `src/routes/maps.ts`):**
  - `elevation.ts` — AWS Terrarium DEM tile fetching with bbox caps (`MAX_BBOX_SPAN_DEG = 3.0`, `MAX_BBOX_SPAN_KM = 250`) and tile cap (`MAX_ELEVATION_TILES = 16`, never falling back to `z = 8`).
  - `overpass.ts` — Two-output Overpass QL (`out tags geom;` for ways; `out geom;` for multipolygon water/building/bridge relations), `building:part` + courtyard holes, `*_link` ramps, `man_made=bridge` decks, rail/tram bridges, raised caps (`7,500` buildings, `3,500` roads), quantized TTL caching, and OSM API 0.6 `/map` + procedural fallbacks.
  - `meshBuilder.ts` — `buildUnifiedMapMeshes` (full watertight mm solid for admin exports) and `buildTier1Preview` (decimated `MAX_PREVIEW_GRID = 112` open-shell normalized `[-0.5, +0.5]` preview with recessed inner shoreline walls). Features sub-cell **Marching Squares SDF water cutouts** and **Option A SDF bank-snap + implicit bank-to-bank bridges** (`resolveRoadOverWater`).
  - `stlExporter.ts`, `heightmapExporter.ts`, `svgExporter.ts`, `specExporter.ts` — Served exclusively via `POST /api/v1/admin/maps/export` (`OPERATOR` / `ADMIN` only).

---

## 3. Planned Multi-Service Architecture (`be` + Remote `job-prep-service`)

### 3.1 Communication Patterns
- **`fe` ↔ `be`:** Synchronous HTTPS JSON REST API (contracts documented in `domains/*/contracts.md`).
- **`be` ↔ `job-prep-service`:** Asynchronous **Job Queue** (`TBD`: Redis/BullMQ, RabbitMQ, or DB-backed job polling API) so the remote machine can work offline-resiliently and never blocks web requests.
- **File Exchange (`be` ↔ `job-prep-service`):** **Shared Object Storage** (`TBD`: S3-compatible / MinIO) holding immutable job inputs (`job-spec.json`, customer uploads) and processed fabrication outputs (`.stl`, `.png`, `.svg`, `.gcode`).

### 3.2 Core Data Stores *(Planned)*
| Store | Purpose | Technology |
|---|---|---|
| **Primary Database** | Products, Users/Admins, Orders, Order State History, Fabrication Job Metadata | `TBD` (Recommended: PostgreSQL) |
| **Job Queue** | Pending/in-progress fabrication prep jobs with retries & dead-letter queue | `TBD` (Recommended: Redis or RabbitMQ) |
| **Object Storage** | Heavy binary files (`.stl`, 16-bit `.png`, `.svg`, `.gcode`, product images) | `TBD` (Recommended: S3 / MinIO) |

---

## 4. Diagrams
See [`03-diagrams/`](./03-diagrams/):
- [`system-context.md`](./03-diagrams/system-context.md)
- [`order-to-fabrication-flow.md`](./03-diagrams/order-to-fabrication-flow.md)
- [`deployment-topology.md`](./03-diagrams/deployment-topology.md)

---

## 5. Architecture Decision Records
- [`ADR-001`](./07-adr/ADR-001-separate-repos-and-living-specs.md) — Separate Repositories with Living Spec Repo as Source of Truth
- [`ADR-002`](./07-adr/ADR-002-dedicated-remote-job-prep-service.md) — Dedicated Remote Job Preparation Service for Printer & CNC Processing
- [`ADR-003`](./07-adr/ADR-003-node-ts-backend-tier1-preview-and-account-gated-customization.md) — Node.js/TS Backend, Tier 1 Open-Shell Preview & Account-Gated Customization
