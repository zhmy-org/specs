# Domain Contracts — Framed 3D & CNC Map Studio (`map-studio`)

> **Status:** **Live (v1.6)** — Fabrication exports, printability checks, X2D/custom plate sizes, negative pin sockets & Tier 1 preview served by `be`
> **Last Updated:** 2026-12-27

---

## 1. Workshop Job Sheet JSON Contract (`be/src/map-engine/specExporter.ts`)

Generated server-side via `POST /api/v1/admin/maps/export` (`OPERATOR` / `ADMIN` only) and used as the canonical **input job spec** passed from `be` → Object Storage → `job-prep-service`.

```json
{
  "workshop": "žmi_radionica (zhmy_workshop)",
  "generatedAt": "2026-12-16T12:00:00.000Z",
  "productType": "framed-3d-map",
  "mode": "terrain | city",
  "plaque": {
    "title": "Planina Tara",
    "subtitle": "43.91° N · 19.44° E"
  },
  "geography": {
    "bounds": { "north": 43.95, "south": 43.87, "east": 19.49, "west": 19.40 },
    "center": { "lat": 43.91, "lng": 19.445 },
    "realWorldSizeKm": { "width": 7.214, "height": 8.895 },
    "approximateScale": "1:40,078"
  },
  "woodFrameCutListMm": {
    "species": "Natural Oak",
    "speciesSr": "Prirodni Hrast",
    "outerWidthMm": 220,
    "outerHeightMm": 220,
    "innerInsertWidthMm": 180,
    "innerInsertHeightMm": 180,
    "rabbetClearanceMm": 0.5,
    "moldingWidthMm": 20,
    "frameDepthMm": 26
  },
  "fabricationInsertMm": {
    "material": "Matte Ivory (3D PLA)",
    "process": "3d-print | cnc",
    "insertWidthMm": 180,
    "insertHeightMm": 180,
    "baseThicknessMm": 3,
    "maxReliefHeightMm": 12,
    "totalMaxThicknessMm": 15,
    "exaggeration": 1.6,
    "smoothingPasses": 1,
    "meshResolution": 140,
    "svgContourLayers": 10,
    "buildingScale": 1.0
  },
  "pricing": {
    "estimatedPriceRsd": 4900,
    "estimatedPriceEur": 42
  },
  "plates": { "cols": 1, "rows": 1, "tileMm": 240 },
  "markerMount": "socket",
  "markerSocketSpec": { "tier": "small", "pegDiameterMm": 3.0, "holeDiameterMm": 3.35, "pegLengthMm": 3.5 },
  "markers": [
    { "id": "m-home", "icon": "home", "lat": 43.91, "lng": 19.445, "xMm": 90.0, "yMm": 90.0, "sizeMm": 14, "heightMm": 4.5, "color": "#c83e37", "label": "Home", "insideBounds": true }
  ]
}
```

### Frame Size Presets (Bambu Lab X2D `240 mm` Tile Alignment)
- `20x20` (Desk S): `150×150 mm` insert, `200×200 mm` outer (`1×1`, Small peg `Ø3.0 / Ø3.35 mm`)
- `30x30` (X2D M): `240×240 mm` insert, `300×300 mm` outer (`1×1`, Small peg `Ø3.0 / Ø3.35 mm`)
- `54x30` (Panorama): `480×240 mm` insert, `540×300 mm` outer (`2×1`, Large peg `Ø4.0 / Ø4.35 mm`)
- `54x54` (Gallery): `480×480 mm` insert, `540×540 mm` outer (`2×2`, Large peg `Ø4.0 / Ø4.35 mm`)
- `custom`: `customPlatesX` × `customPlatesY` (`1..8 × 1..8`, `240 mm` per tile, up to `1920×1920 mm` insert / `2000×2000 mm` outer)

---

## 2. Binary & Vector Fabrication Output Specifications

| Format | Specification | Consumers |
|---|---|---|
| **Binary `.STL`** | Standard 80-byte header + 4-byte uint32 triangle count `N` + `N × 50` bytes. Total size strictly `84 + N * 50` bytes. Units = millimeters, Z-up, manifold closed solid. Non-bridge layers (parks, non-cutout water, non-bridge roads, buildings, raised markers) grounded to `Z = 0`; explicit bridges (`isBridge: true`) split at water crossings so only spans over cutouts stay elevated. When `markerMount === 'socket'` (default), crisp 16-sided cylindrical through-hole sockets (`Ø3.35 mm` Small / `Ø4.35 mm` Large) are cut into `baseGeometry`. | Bambu Studio, PrusaSlicer, Cura, Vectric Aspire, Fusion 360 |
| **Pins Binary `.STL` (`pins-stl`)** | Upside-down X-mirrored icon caps + vertical cylindrical glue-in pegs flat at `Z = 0` (`Ø3.0 mm` Small / `Ø4.0 mm` Large) for zero-support, zero-purge-tower batch printing. | Bambu Studio, PrusaSlicer, Cura |
| **16-bit `.PNG` Heightmap** | Valid PNG signature, `IHDR` with `bitDepth = 16`, `colorType = 0` (grayscale), normalized 0–65535 elevation levels. | Vectric Aspire, VCarve, Fusion 360, CNC relief CAM |
| **Layered `.SVG`** | Explicit physical millimeter `width="<innerWidthMm>mm"` and `height="<innerHeightMm>mm"` with matching `viewBox`. Terrain: marching-squares contour layers. City: separated `<g>` layers (`water`, `water-cutout`, `parks`, `roads`, `buildings`, `layer-markers` with socket circles). | LightBurn, Vectric, 2.5D CNC / Laser |

---

## 3. Protected Map Studio REST Endpoints (`be`)

| Method | Path | Description | Auth / Guards |
|---|---|---|---|
| `POST` | `/api/v1/maps/preview` | Returns compressed (gzip/brotli) **Tier 1** open-shell preview mesh (`tier: 1`, `openShell: true`, `unitBounds` in `[-0.5, +0.5]`, `minZ > 0`, base64 Float32 layers + vertex colors + `hasWaterCutout`, `estimatedPriceRsd`, `stats`) | Authenticated (`CUSTOMER` / `OPERATOR` / `ADMIN`), per-user rate limit, bbox cap (`<= 3°` / `<= 250 km`), cached |
| `GET` | `/api/v1/maps/search?q=...` | Proxies Nominatim place search with compliant `User-Agent` and TTL cache (`{ results, cached }`) | Public, rate-limited, query length `>= 2` |
| `POST` | `/api/v1/admin/maps/printability` | Analyzes full watertight STL geometry and returns `{ printability }` (`isSupportFreeNonBridge`, `totalTriangles`, `minZMm`, `maxZMm`, `nonBridgeOverhangTriangles`, `bridgeOverhangTriangles`, `hasBridgeSpansOverCutout`, `warnings`) | `OPERATOR` / `ADMIN` only (`401` guest, `403` `CUSTOMER`), bbox cap |
| `POST` | `/api/v1/admin/maps/export` | Returns full-resolution watertight binary `.STL` (`stl`), support-free glue-in pins `.STL` (`pins-stl`), 16-bit grayscale `.PNG` (`png`), layered `.SVG` (`svg`), or Job Sheet `.JSON` (`json`) | `OPERATOR` / `ADMIN` only (`401` guest, `403` `CUSTOMER`), bbox cap |
