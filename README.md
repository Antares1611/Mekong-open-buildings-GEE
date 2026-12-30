# Mekong Delta Open Buildings Extraction (Google Earth Engine & Python)

![Mekong Delta Building Footprints Preview](images/mekong_buildings_preview.png)

## Overview
An automated Google Colab and Earth Engine Python API workflow that extracts **Google Open Buildings V3** polygon footprints (plus companion land-cover and surface-water rasters) for the **Mekong Delta, Vietnam**, exporting GIS-ready Shapefiles directly to Google Drive for use in QGIS.

## Workflow & Technical Highlights
1. **Authentication & Setup:** Initializes the Google Earth Engine Python API in Google Colab using a Google Cloud Project ID.
2. **Spatial & Confidence Filtering:** Loads the Google Open Buildings V3 dataset, filters polygons by confidence threshold, and clips to the Mekong Delta study area bounding box.
3. **Batch Export for Large Datasets:** Uses `ee.batch.Export.table.toDrive` to export geometries in **Shapefile (`.shp`)** format rather than CSV to avoid memory bottlenecks on high-density polygon extracts.
4. **Companion Environmental Layers:** Extracted alongside 2022 Land Cover and 2021 Surface Water GeoTIFF rasters for integrated urban–rural spatial analysis.

## Output Inventory *(Stored Externally Due to File Size)*
Large vector and raster outputs are excluded from Git tracking and stored in Google Drive:
- `Mekong_Delta_Buildings_SHP.shp` (+ `.cpg`, `.dbf`, `.fix`, `.prj`, `.shx`) — Filtered building footprint polygons[cite: 17]
- `Mekong_Delta_LandCover_Raster_2022.tif` — Land cover raster[cite: 17]
- `Mekong_Delta_Water_Raster_2021.tif` — Surface water raster[cite: 17]

## Repository Structure
- `notebooks/` — Google Colab notebook (`.ipynb`) and standalone Python script (`.py`).
- `images/` — Visual preview of the extracted footprints loaded in QGIS.

## How to Run
1. Open `notebooks/Open_Building_Footprints_Mekong.ipynb` in Google Colab.
2. Replace `'YOUR-GCP-PROJECT-ID'` with your own Earth Engine–enabled Google Cloud Project ID.
3. Run the cells sequentially and monitor export progress in the **Google Cloud Console / Earth Engine Tasks** tab.
