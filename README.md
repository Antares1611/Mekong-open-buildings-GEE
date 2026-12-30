# Mekong Delta Open Buildings Extraction (Google Earth Engine & Python)

An automated **Google Colab** and **Google Earth Engine (GEE) Python API** workflow that extracts **Google Open Buildings V3** polygon footprints—alongside companion land-cover and surface-water rasters—for the **Mekong Delta, Vietnam**, exporting GIS-ready Shapefiles directly to Google Drive for cartographic analysis in **QGIS**.

---

## Mekong Delta Settlement Typologies (Scale 1:5,000)

All four frames are standardized at **1:5,000** (`WGS 84 / UTM Zone 48N`, degree grid `EPSG:4326`) over **Esri World Imagery** to compare building density, footprint geometry, and hydrological alignment across distinct Mekong landscapes:

<table>
  <tr>
    <th width="50%">1. Urban Core — Can Tho City</th>
    <th width="50%">2. Linear Canal Settlement</th>
  </tr>
  <tr>
    <td align="center"><img src="outputs/01_urban_core_can_tho.png" width="100%" alt="Urban Core Can Tho"></td>
    <td align="center"><img src="outputs/02_linear_canal_settlement.png" width="100%" alt="Linear Canal Settlement"></td>
  </tr>
  <tr>
    <td align="center"><em>High-density street grid, commercial blocks, and riverfront clustering (<code>10°02'N, 105°47'E</code>)</em></td>
    <td align="center"><em>Continuous ribbon development hugging meandering canals and orchard plots (<code>10°01'N, 105°42'E</code>)</em></td>
  </tr>
</table>

<table>
  <tr>
    <th width="50%">3. Rural Agricultural Settlement</th>
    <th width="50%">4. Coastal Shrimp Aquaculture Settlement</th>
  </tr>
  <tr>
    <td align="center"><img src="outputs/03_rice_field_settlement.png" width="100%" alt="Rural Agricultural Settlement"></td>
    <td align="center"><img src="outputs/04_coastal_shrimp_aquaculture.png" width="100%" alt="Coastal Shrimp Aquaculture"></td>
  </tr>
  <tr>
    <td align="center"><em>Clustered housing anchored at waterway intersections beside diked plots (<code>8°57'N, 105°06'E</code>)</em></td>
    <td align="center"><em>Dispersed residential clusters integrated with coastal shrimp ponds and mangroves (<code>9°30'N, 106°13'E</code>)</em></td>
  </tr>
</table>

---

## Workflow & Technical Highlights
1. **Cloud Authentication & Setup:** Initializes the Earth Engine Python API in Google Colab using a registered Google Cloud Project ID (`ee.Initialize`).
2. **Spatial & Confidence Filtering:** Loads the **Google Open Buildings V3** polygon collection, filters footprints by confidence score, and clips to the Mekong Delta study area bounding box.
3. **Memory-Safe Batch Export:** Uses `ee.batch.Export.table.toDrive` to export geometries in **Shapefile (`.shp`)** format rather than CSV to avoid memory bottlenecks on high-density polygon extracts.
4. **Multi-Layer Integration & Cartography:** Combined in QGIS with Esri World Imagery and companion environmental rasters (2022 Land Cover, 2021 Surface Water) using a standardized `1:5,000` Print Layout template.

## Data Quality & Map Operations Notes
- **ML Footprint Detection vs. Ground Truth:** Automated satellite-derived footprints perform strongly on dense urban roofs and clear linear canal housing, but can occasionally merge adjacent narrow tube houses or miss small structures under dense orchard/mangrove canopy.
- **Scale & Projection Hygiene:** Projected to `EPSG:32648` (UTM Zone 48N) for accurate metric scale bars and geometric area preservation, paired with an `EPSG:4326` graticule for quick geographic reference.

## Repository Structure
```text
Mekong-open-buildings-GEE/
├── README.md
├── notebooks/
│   ├── Open_Building_Footprints_Mekong.ipynb
│   └── open_building_footprints_mekong.py
└── outputs/
    ├── 01_urban_core_can_tho.png
    ├── 02_linear_canal_settlement.png
    ├── 03_rice_field_settlement.png
    └── 04_coastal_shrimp_aquaculture.png
