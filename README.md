# Mapseek Loom

Public static build of Mapseek Loom. This repository contains deployment artifacts only.

Website: https://mapseekai.github.io/mapseek-loom-web/

MapSeek Loom 0.0.3 uses eMAP 0.16.5, the eMAP GDAL plugin 0.3.0, and the eMAP PostGIS plugin 0.5.0. Polygon vertex drags stay visible through release. Batch moves commit the final pointer position and support undo and redo. This build uses native IDs to distinguish same-name sublayers and PBF glyphs for map labels. The edit layer picker now uses the same symbols as the layer list. This build fixes flicker when deleting from a large layer and improves vertex drag previews on dense layers. It also improves vertex dragging with dense overlapping layers and avoids a flash on vertex undo or redo. [Build details](build-info.json).

Download the [current static ZIP](https://github.com/mapseekai/mapseek-loom-web/archive/refs/heads/main.zip), extract it, and serve its contents over HTTPS or localhost. No application backend is required. Hash routes and relative asset URLs support subdirectory hosting.

Projects remain in your browser storage. Use .msk exports to back up or transfer projects between sites. External basemaps and optional GIS resources require an internet connection.
