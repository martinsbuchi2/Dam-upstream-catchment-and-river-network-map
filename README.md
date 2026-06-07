# Dam Upstream Catchment and River Network Map

**Country:** Ghana
**CRS:** EPSG:25000 - Leigon / Ghana Metre Grid
**Project file:** `Dam_Upstream_Catchment_River_Network_Map.qgz`

---

## Overview

This project maps the upstream hydrological catchment zones of Ghana's dams and extracts the river and waterway network within those catchments. Understanding which watercourses drain into each reservoir is critical for water resource planning, dam operations management, and upstream land-use impact assessments.

---

## Objectives

- Define upstream catchment buffer zones for each dam.
- Extract river and waterway segments within each upstream catchment zone.
- Tag river segments with their associated dam catchment for traceability.

## Methodology

1. Dam point features reprojected to EPSG:25000 and stored as `dams.gpkg`.
2. Upstream catchment buffer zones generated around each dam: `dam_upstream_buffers.gpkg`.
3. River lines intersected against catchment buffers: `rivers_in_catchment.gpkg`; tagged version stored as `rivers_upstream_tagged.gpkg`.
4. Waterway lines (secondary water features) intersected against catchment buffers: `waterways_in_catchment.gpkg`; tagged version stored as `waterways_upstream_tagged.gpkg`.
5. River network and waterway segments merged to produce a unified upstream drainage network: `river_network_in_catchment.gpkg`, `river_network_merged.gpkg`, `river_network_upstream_tagged.gpkg`.

## Output Layers

| File | Description |
|------|-------------|
| `dams.gpkg` | Dam locations reprojected to EPSG:25000 |
| `dam_upstream_buffers.gpkg` | Upstream catchment buffer zones per dam |
| `rivers.gpkg` | Full river network (input layer) |
| `rivers_in_catchment.gpkg` | River segments within upstream catchment zones |
| `rivers_upstream_tagged.gpkg` | River segments tagged with dam catchment membership |
| `waterways.gpkg` | Secondary waterway network (input layer) |
| `waterways_in_catchment.gpkg` | Waterway segments within upstream catchment zones |
| `waterways_upstream_tagged.gpkg` | Waterway segments tagged with dam catchment membership |
| `river_network_in_catchment.gpkg` | Combined river and waterway network within catchment zones |
| `river_network_merged.gpkg` | Merged river network across all catchments |
| `river_network_upstream_tagged.gpkg` | Merged network tagged by dam catchment |

## Key Findings

- Major dams in the Volta Basin have extensive upstream catchment areas spanning multiple regions, with dense tributary networks converging on reservoir inlets.
- Smaller northern dams have narrower catchment footprints and fewer tributary connections, making them more sensitive to seasonal flow variation.
- The merged network layer provides a basin-scale view of how watercourses feed into Ghana's dam infrastructure.

## Deliverables

| File | Type |
|------|------|
| `Dam_Upstream_Catchment_River_Network_Map.qgz` | QGIS project |
| `Dam_Upstream_Catchment_River_Network_Map.pdf` | Exported map layout |

## Notes

- No `reference_layout.png` is present in this folder; layout reference is available in the PDF export.
- All layers use EPSG:25000 (Leigon / Ghana Metre Grid).
- Buffer-based catchment delineation is an approximation; DEM-derived watershed analysis would improve accuracy for engineering applications.
