# Optimized Worldwide Land Polygons

A lightweight worldwide land polygon dataset generated from the official OpenStreetMap land polygons.

The purpose of this project is to provide a significantly smaller dataset suitable for offline applications while preserving the complete worldwide coastline.

## Features

- 🌍 Worldwide coverage
- 🏝️ Preserves small islands and coastline details
- 📦 Optimized GeoJSON format
- 🧭 WGS84 (EPSG:4326)
- 📱 Designed for offline applications
- 🚤 Suitable for marine navigation
- 🗺️ Compatible with MapLibre, Leaflet, OpenLayers, QGIS and OpenCPN

## Dataset

| Property | Value |
|----------|------:|
| Source | OpenStreetMap Land Polygons |
| Format | GeoJSON |
| CRS | EPSG:4326 (WGS84) |
| Features | 870,130 polygons |
| Optimized size | ~256 MB |
| Original Shapefile | ~1.3 GB |

## Processing

Generated using GDAL:

```bash
ogr2ogr -f GeoJSON \
-simplify 0.002 \
land_simplified_200.geojson \
land_polygons.shp
```

## Typical Use Cases

- Offline marine navigation
- Sailing applications
- Android mapping applications
- GIS software
- Embedded systems
- Offline maps
- Coastline rendering
- Route planning

## Download

Download the latest dataset from the **Releases** section of this repository.

## Data Source

OpenStreetMap Land Polygons

https://osmdata.openstreetmap.de/

## License

This repository contains processed data derived from OpenStreetMap.

Please make sure your use complies with the OpenStreetMap data license (ODbL).

https://www.openstreetmap.org/copyright
