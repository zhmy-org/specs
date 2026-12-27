# Domain Contracts — Framed 3D & CNC Map Studio (`map-studio`)

> **Status:** **Live (v1.5)** — Fabrication exports & Tier 1 preview served by `be`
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
  }
}
```

---

## 2. Binary & Vector Fabrication Output Specifications

| Format | Specification | Consumers |
|---|---|---|
| **Binary `.STL`** | Standard 80-byte header + 4-byte uint32 triangle count `N` + `N × 50` bytes. Total size strictly `84 + N * 50` bytes. Units = millimeters, Z-up, manifold closed solid. | Bambu Studio, PrusaSlicer, Cura, Vectric Aspire, Fusion 360 |
| **16-bit `.PNG` Heightmap** | Valid PNG signature, `IHDR` with `bitDepth = 16`, `colorType = 0` (grayscale), normalized 0–65535 elevation levels. | Vectric Aspire, VCarve, Fusion 360, CNC relief CAM |
| **Layered `.SVG`** | Explicit physical millimeter `width="<innerWidthMm>mm"` and `height="<innerHeightMm>mm"` with matching `viewBox`. Terrain: marching-squares contour layers. City: separated `<g>` layers (`water`, `water-cutout`, `parks`, `roads`, `buildings`). | LightBurn, Vectric, 2.5D CNC / Laser |

---

## 3. Protected Map Studio REST Endpoints (`be`)

| Method | Path | Description | Auth / Guards |
|---|---|---|---|
| `POST` | `/api/v1/maps/preview` | Returns compressed (gzip/brotli) **Tier 1** open-shell preview mesh (`tier: 1`, `openShell: true`, `unitBounds` in `[-0.5, +0.5]`, `minZ > 0`, base64 Float32 layers + vertex colors + `hasWaterCutout`, `estimatedPriceRsd`, `stats`) | Authenticated (`CUSTOMER` / `OPERATOR` / `ADMIN`), per-user rate limit, bbox cap (`<= 3°` / `<= 250 km`), cached |
| `GET` | `/api/v1/maps/search?q=...` | Proxies Nominatim place search with compliant `User-Agent` and TTL cache (`{ results, cached }`) | Public, rate-limited, query length `>= 2` |
| `POST` | `/api/v1/admin/maps/export` | Returns full-resolution watertight binary `.STL`, 16-bit grayscale `.PNG`, layered `.SVG`, or Job Sheet `.JSON` (`format` field) | `OPERATOR` / `ADMIN` only (`401` guest, `403` `CUSTOMER`), bbox cap |
