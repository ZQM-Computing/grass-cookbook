# GRASS Cookbook — script geoscientific and terrain-analysis workflows

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)


## Purpose and scope

A **GRASS cookbook** for geoscientific analysis, terrain, and watershed modeling. Patterns are drawn from the ZQM fleet's GRASS 8.5.0 installs (bundled with the QGIS stack). It is intended for GIS analysts who need GRASS's analytical depth behind a scriptable interface. Validate each pattern against your own data, software versions, and operating environment before adopting it.

GIS analysts who need GRASS's analytical depth behind a scriptable interface.

## Status

**Status:** Active, public — five documented pattern drafts. CI checks example inventory, required README/runner files, Python compilation, and shell syntax; GRASS 8.5.0 runtime behavior and analytical outputs remain unverified.

**What this repository is:** GRASS patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- GRASS 8.5.0
- A location/mapset for your study area, or the sample data in the first pattern
- Bash

## Quickstart

<badge color="warning">No runtime-validated quickstart</badge>

The five examples are documented patterns, but the repository states that GRASS 8.5.0 runtime behavior and analytical outputs remain unverified. CI compiles Python, checks inventory/contracts and shell syntax, and parses XML fixtures; it does not run GRASS modules or compare analytical results against reference data. Begin with [pattern 01](examples/01-location-setup/README.md) and confirm the exact GRASS 8.5.0 executable, `--tmp-location` support, and shell environment before running it in an isolated workspace. Do not interpret the expected output as a recorded runtime result. No production dataset or cleanup workflow is validated.

## Examples / Patterns

### Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|----------------------|
| 01 | [01-location-setup](examples/01-location-setup/README.md) | Written | Creating a location and mapset, importing rasters and vectors |
| 02 | [02-raster-analysis](examples/02-raster-analysis/README.md) | Written | Map algebra and neighborhood analysis |
| 03 | [03-watershed](examples/03-watershed/README.md) | Written | Watershed delineation and flow accumulation |
| 04 | [04-vector-overlay](examples/04-vector-overlay/README.md) | Written | Vector overlay, buffering, and attribute joins |
| 05 | [05-python-scripting](examples/05-python-scripting/README.md) | Written | Driving GRASS from Python scripts |

### Repository layout

```text
grass-cookbook/
├── examples/01-location-setup/
├── examples/02-raster-analysis/
├── examples/03-watershed/
├── examples/04-vector-overlay/
├── examples/05-python-scripting/
├── README.md
└── LICENSE
```

## Validation

### Validation

The configured workflows compile example Python, run inventory/contract tests, check shell syntax, and parse XML fixtures. They do not launch GRASS, validate module availability, compare raster/vector outputs with reference results, or establish watershed/model accuracy. Pattern 01 explicitly leaves the exact Windows binary path and `--tmp-location` behavior to confirm at validation. A successful static workflow is not evidence that the geospatial analysis ran correctly.

## Coordinate reference systems and spatial semantics

### Coordinate reference systems and spatial semantics

Pattern 01 explicitly creates a temporary location with `EPSG:3857` and a synthetic 5×5 raster whose cell size and extent are expressed in that location's map units. EPSG:3857 units are projected metres with scale distortion; they are not suitable as a universal analysis CRS. The other patterns do not establish a single repository-wide CRS. Choose a projection appropriate to the study area and analysis, record horizontal/vertical units and datum, and verify the GRASS location/mapset CRS before importing data or interpreting area, distance, slope, or watershed outputs.

## Data provenance and licensing

### Data provenance and licensing

Pattern 01 uses a generated synthetic ASCII raster; it is not an authoritative elevation model or hydrologic dataset. Other patterns are documented examples and do not establish validated results on real study data. For real inputs, record source agency/provider, acquisition date, license, resolution, vertical datum, CRS, processing lineage, and known completeness/accuracy limits. Repository code is MIT-licensed; GRASS GIS, QGIS, external datasets, and providers retain their own terms.

## Performance and operational limits

### Performance and operational limits

No analytical performance or accuracy benchmark is established. The synthetic 5×5 raster is only a small execution fixture. The repository does not prove runtime scaling, memory behavior, large-region processing, hydrologic calibration, terrain accuracy, or suitability for regulatory/engineering decisions. Validate outputs against independent reference data and domain-specific methods before operational use.

## Security

### Security

Run examples against isolated workspaces and data paths; do not point unreviewed scripts at production datasets or shared mapsets. Treat input paths, imported datasets, and generated GIS commands as untrusted. Avoid embedding credentials in scripts, and review location-sensitive or personally identifiable data before sharing outputs. The current static workflows do not establish runtime sandboxing, access control, or data privacy.

## Relationships

### Relationships

- **Raster/vector processing:** [GDAL cookbook](https://github.com/ZQM-Computing/gdal-cookbook) documents adjacent conversion and reprojection patterns; no automated data flow is provided.
- **Terrain/hydrology alternatives:** [Whitebox cookbook](https://github.com/ZQM-Computing/whitebox-cookbook) documents related command-line terrain and hydrology methods; it is a conceptual comparison, not a dependency.
- **Database workflows:** [PostGIS cookbook](https://github.com/ZQM-Computing/postgis-cookbook) covers spatial database patterns; this repository does not require PostGIS for the documented first pattern.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) is an index, not a runtime dependency.

### More from this series

- [gdal-cookbook](https://github.com/ZQM-Computing/gdal-cookbook) — GDAL/OGR conversion, reprojection, and raster/vector utilities
- [whitebox-cookbook](https://github.com/ZQM-Computing/whitebox-cookbook) — Terrain and hydrology analysis from the command line
- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — Spatial indexing, joins & KNN, SRID management, vector tiles

## Maintenance

### Maintenance

Maintained independently by ZQM Computing. The documented target is GRASS 8.5.0 bundled with the QGIS stack; Python 3.11 is used by the static/contract workflow. Recheck the executable path and command-line behavior on the target OS before running examples. Keep design-stage and runtime-validated patterns distinct, and record independent analytical validation before changing their status.

### Roadmap

- First pattern pass: the first two table rows
- Second pass: the remaining rows, from fleet-verified setups

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

### License

MIT — see [LICENSE](LICENSE). Third-party software and datasets retain their own terms.
