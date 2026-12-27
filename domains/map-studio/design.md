# Domain Design — Framed 3D & CNC Map Studio (`map-studio`)

> **Status:** **Live (v1.5)** — Protected map engine in `be`; Tier 1 preview & UI in `fe`
> **Last Updated:** 2026-12-27

---

## 1. Purpose & Boundaries
`map-studio` owns interactive geographic area selection, terrain/city data ingestion, 3D framed visualization, and millimeter-accurate fabrication file generation.

- **Owns:** Viewfinder bounds calculation, DEM/Overpass fetching & fallback, Z-up manifold mesh construction, `.STL` / 16-bit `.PNG` / `.SVG` / Job Sheet `.JSON` generation.
- **Delegates to `order-management` (Planned):** Persisting customer orders and dispatching remote fabrication jobs.

---

## 2. Core Data Structures (`fe/src/types/map.ts`)
- `GeoBounds`: `{ north, south, east, west }`
- `FabricationSettings`: `mode` (`terrain` | `city`), `frameSizeId`, `woodFinishId`, `reliefMaterialId`, `baseThicknessMm`, `maxReliefHeightMm`, `exaggeration`, `smoothing`, `resolution`, `contourLayers`, `buildingScale`, `plaqueTitle`, `plaqueSubtitle`, `showFrame`, `wireframe`.
- `TerrainGrid`: Row-major `Float32Array` elevation grid (row 0 = north), `minElevation`, `maxElevation`, `source` (`aws-terrarium` | `procedural-fallback`).
- `CityData`: Normalized `[0..1]` `buildings`, `roads` (`motorway` | `primary` | `secondary` | `residential`), `water`, `parks`, `source` (`osm-overpass` | `procedural-fallback`).

---

## 3. Fabrication Geometry Invariants
1. **Native Z-Up Physical Millimeters:** All geometry in `meshBuilder.ts` is generated in Z-up physical millimeters (`Z = 0` = build plate bottom, `X/Y` = frame `innerWidthMm × innerHeightMm`). Three.js rotates the preview group `-90°` around X solely for viewport rendering—exports have zero axis-flip errors.
2. **Watertight Manifold Bottom Cap:** Terrain solids seal `Z = 0` with a perimeter-to-center fan sharing exact boundary vertices with the four side walls (zero T-junctions).
3. **16-Bit CNC Heightmap:** Pure TypeScript PNG encoder writes bit depth `16`, color type `0` (grayscale), IEEE CRC32, and Adler-32 zlib blocks to eliminate 8-bit CNC relief stair-stepping.
4. **Frame Fitment Tolerance:** Wood frame cut list specifies `rabbetClearanceMm = 0.5` so printed/carved inserts seat cleanly inside the mitered wooden frame.

---

## 4. External Dependencies & Engine Architecture
- **Leaflet + OpenStreetMap Tiles (`fe`):** 2D map viewport.
- **Place Search Proxy (`be` `GET /api/v1/maps/search`):** Rate-limited, cached proxy over OpenStreetMap Nominatim with compliant `User-Agent` (zero direct browser calls to Nominatim).
- **AWS Terrarium DEM Tiles (`be/src/map-engine/elevation.ts`):** Terrain elevation data capped at `MAX_BBOX_SPAN_DEG = 3.0`, `MAX_BBOX_SPAN_KM = 250`, and `MAX_ELEVATION_TILES = 16` (scanning `z = 14..0`, never falling back to `z = 8`).
- **OSM Overpass API + OSM API 0.6 `/map` Fallback (`be/src/map-engine/overpass.ts`):** Two-output Overpass QL (`out tags geom;` for ways; `out geom;` for multipolygon water, building, and bridge relations so member rings and island/courtyard holes stay intact). Supports regional overlays (`<= 25 km`) and full city detail (`<= 4.5 km`), including `building:part`, `relation["building"]` with courtyard holes, `*_link` bridge ramps, `man_made=bridge` decks, and rail/tram bridges (caps: `7,500` buildings, `3,500` roads). Greenery covers `park`, `garden`, `pitch`, `nature_reserve`, `wood`, `scrub`, `grassland`, `grass`, `forest`, `meadow`, `recreation_ground`, `village_green`, `orchard`, `allotments`, and `vineyard`. *(Future upgrade to Overture Maps + PMTiles tracked in `SIG-042`.)*
- **Unified Map Mesh Builder (`be/src/map-engine/meshBuilder.ts`):**
  - `buildUnifiedMapMeshes` (watertight mm solid for `OPERATOR`/`ADMIN` exports) and `buildTier1Preview` (decimated `MAX_PREVIEW_GRID = 112` open-shell normalized `[-0.5, +0.5]` preview with recessed inner shoreline walls, omitting bottom cap and outer perimeter walls).
  - Combines DEM elevation (`sampleZ`) with OSM layers, vertex-painted natural colors (`SIG-004`), flat-town relief damping, sloped road/water ribbons, bridge decks, hillside-anchored building foundations with courtyard holes, **Marching Squares sub-cell SDF water cutouts** (dilated shoreline band for smooth diagonal/curved edges), and **Option A SDF bank-snap + implicit bank-to-bank bridges** (`resolveRoadOverWater`) with slimmer waterway cutout radii (`river: 0.0085`, `canal: 0.0065`, `stream: 0.005`).
- **Three.js (`fe/src/components/Preview3D.tsx` + `src/services/previewDecoder.ts`):** Validated Tier 1 decoder (`InvalidPreviewPayloadError`), single-flight guarded on-demand `rAF` scheduler (smooth mobile/desktop orbiting, idle when settled), crisp `1024×1024` shadow map (`d = 3.2`, `normalBias = 0.018`, `shadowSide: THREE.FrontSide`), glossy blue backing sheet aligned flush beneath Tier 1's recessed shoreline lip, and `350ms` debounced live updates strictly for **Fine-Tuning** controls.
