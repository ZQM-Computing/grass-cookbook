# Installation and runtime prerequisites

## Required software

The README identifies GRASS GIS 8.5.0 as the reference runtime. Python/shell static checks do not install GRASS or prove that GIS modules execute.

Install GRASS GIS from the official [GRASS GIS download and installation documentation](https://grass.osgeo.org/download/), selecting the exact supported package for the target OS and architecture. Record the package version, installer/source, architecture, and any bundled Python/GDAL/PROJ runtime. Do not mix PyGRASS bindings from one GRASS build with an unrelated system Python.

Verify the installed executable before running a pattern:

```bash
grass --version
grass --help
```

A valid GRASS location/mapset or the sample data described by pattern 01 is required. Bash is required for the documented shell commands; Windows users need a supported GRASS shell environment.

## Runtime validation boundary

The five examples are written patterns. The README explicitly states GRASS 8.5.0 analytical behavior and outputs remain unverified; CI checks compilation/contracts but does not execute GRASS modules. Begin in a disposable location/mapset with synthetic/sample data. Confirm the exact executable supports the documented temporary-location options before running any script. Do not use production datasets until outputs and cleanup have been validated.

**Status: vendor installation source and version checks documented; GRASS module execution and analytical results remain unverified.**
