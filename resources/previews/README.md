# Resource Reference Images

Captured with the installed MapLibre GL JS `6.5.0` renderer at `960 × 600` (`8:5`) WebP (quality `82`). These files are static preview cards for the built-in resource catalog; source URLs, providers, and licenses are defined in `apps/loom/src/resources/catalog.ts`.

| File | Reference View |
| --- | --- |
| `ne-countries.webp` | Natural Earth GeoJSON, global country boundaries |
| `world-atlas.webp` | World Atlas `2.0.2`, shared TopoJSON arcs around Europe |
| `ne-shapefile.webp` | Natural Earth Shapefile, Asia |
| `geoparquet-example.webp` | OGC GeoParquet `1.1.0` example, North American features |
| `fgb-countries.webp` | FlatGeobuf countries sample, South America |
| `osm-xyz.webp` | OpenStreetMap standard tiles, Amsterdam, zoom `12.5` |
| `osm-wms.webp` | terrestris OSM-WMS, Berlin, zoom `12` |
| `nasa-blue-marble.webp` | NASA GIBS Blue Marble, global view, zoom `1.3` |
| `maplibre-vector.webp` | MapLibre demo countries vector tiles, Europe/Africa, zoom `1.8` |
| `maplibre-style.webp` | Unmodified MapLibre demo style, zoom `1.6` |
| `openfreemap-liberty.webp` | Unmodified Liberty style, Paris, zoom `12.3` |
| `openfreemap-bright.webp` | Unmodified Bright style, Paris, zoom `12.3` |
| `openfreemap-positron.webp` | Unmodified Positron style, Paris, zoom `12.3` |
| `openfreemap-dark.webp` | Unmodified Dark style, Paris, zoom `12.3` |
| `openfreemap-fiord.webp` | Unmodified Fiord style, Paris, zoom `12.3` |

## Attribution & Refresh

- Natural Earth and World Atlas datasets are public domain; the GeoParquet sample follows Apache-2.0.
- OSM images retain `© OpenStreetMap contributors` attribution; OpenFreeMap styles retain OpenFreeMap / OpenMapTiles / OSM attribution; NASA imagery is credited to NASA GIBS.
- To refresh previews, render the exact catalog source in an isolated capture page at `960 × 600` CSS pixels (compensating for `devicePixelRatio` when using raw CDP screenshots), wait for tiles and an idle frame, and export WebP at quality `82` keeping original filenames.
