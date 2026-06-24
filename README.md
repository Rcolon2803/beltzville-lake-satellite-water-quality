# Watching Water From Space: Satellite-Based Water Quality Monitoring in Pennsylvania

## Project Overview

This project explores whether satellite imagery can help detect water-quality changes in Pennsylvania lakes, reservoirs, or rivers.

The first study location is **Beltzville Lake / Beltzville Reservoir** in Carbon County, Pennsylvania.

The project uses remote sensing planning methods to investigate possible seasonal or storm-related changes in water conditions. Early focus areas include water masking, turbidity signals, and possible chlorophyll or algal-bloom-related patterns.

## Main Research Question

Can satellite imagery help detect seasonal or storm-related changes in water quality at Beltzville Lake?

## Why This Project Matters

Water quality can change due to storms, runoff, sediment, nutrients, temperature, pollution, seasonal biological activity, and land-use changes.

Satellite imagery gives researchers and communities a way to observe environmental changes across space and time. While satellite data does not replace field sampling or laboratory testing, it can help identify patterns that may deserve closer investigation.

## Study Area

The first study area is:

**Beltzville Lake / Beltzville Reservoir**
Carbon County, Pennsylvania

A basic study-area map was created in Notebook 01.

![Beltzville Lake Study Area](reports/figures/beltzville_study_area_map.png)

## Satellite Source Decision

Notebook 02 compared several possible satellite data sources and selected **Sentinel-2 MSI** as the first workflow target.

Sentinel-2 was selected because it provides useful spatial detail for a lake-sized study area and includes visible, near-infrared, and red-edge bands that can support the first planned water-quality indicators.

![Satellite Source Scorecard](reports/figures/satellite_source_scorecard.png)

## Planned Remote Sensing Indicators

This project will begin with three planned satellite-based indicators:

| Indicator | Full Name                               | Purpose                                                              | Sentinel-2 Formula          |
| --------- | --------------------------------------- | -------------------------------------------------------------------- | --------------------------- |
| NDWI      | Normalized Difference Water Index       | Helps identify water areas and separate water from land              | `(B03 - B08) / (B03 + B08)` |
| NDTI      | Normalized Difference Turbidity Index   | May help highlight muddy or sediment-heavy water conditions          | `(B04 - B03) / (B04 + B03)` |
| NDCI      | Normalized Difference Chlorophyll Index | May help explore possible chlorophyll or algal-bloom-related signals | `(B05 - B04) / (B05 + B04)` |

## Current Project Status

Completed:

* Created clean project folder structure.
* Created Notebook 01: `01_project_scope_and_location.ipynb`.
* Defined the initial study location.
* Saved Beltzville Lake location metadata as JSON.
* Created and saved a basic study-area map.
* Defined planned remote sensing indicators.
* Created Notebook 02: `02_satellite_data_exploration.ipynb`.
* Compared candidate satellite data sources.
* Created a first-pass satellite source scorecard.
* Selected Sentinel-2 MSI as the first workflow target.
* Connected planned indicators to Sentinel-2 bands.
* Saved the first Sentinel-2 imagery search criteria.
- Created Notebook 03: `03_sentinel2_image_search.ipynb`.
- Connected to the Planetary Computer STAC API.
- Searched for Sentinel-2 Level-2A scenes over Beltzville Lake.
- Found candidate spring, summer, and fall 2024 scenes.
- Selected one low-cloud Sentinel-2 scene for each season.
- Confirmed selected scenes include the target bands B03, B04, B05, and B08.
* Created Notebook 04: `04_sentinel2_band_loading.ipynb`.
* Loaded selected Sentinel-2 scene and band metadata from Notebook 03.
* Prepared signed Sentinel-2 target band asset links.
* Added retry logic and local STAC item caching for more reliable API access.
* Created a GitHub-safe band loading manifest.
* Estimated remote Sentinel-2 band asset sizes.
* Installed and tested `rasterio`.
* Opened a remote Sentinel-2 GeoTIFF and read raster metadata.
* Converted the Beltzville Lake bounding box into the Sentinel-2 raster coordinate system.
* Read only the Beltzville Lake study-area raster window instead of the full satellite tile.
* Loaded and previewed Fall 2024 target bands B03, B04, B05, and B08.
* Documented Sentinel-2 band resolution differences before index calculation.
* Created Notebook 05: `05_water_quality_indices_fall_2024.ipynb`.
* Loaded Fall 2024 Sentinel-2 10-meter bands B03, B04, and B08.
* Calculated Fall 2024 NDWI for the Beltzville Lake study-area window.
* Created an initial NDWI-based water mask using `NDWI > 0`.
* Calculated Fall 2024 NDTI for the study-area window.
* Applied the NDWI water mask to NDTI to create a water-only NDTI result.
* Saved NDWI, NDTI, water-mask, and water-only NDTI statistics.
* Created and saved Fall 2024 NDWI, water-mask, NDTI, and water-only NDTI figures.
* Added first-pass interpretation and documented limitations.
* Created Notebook 06: `06_seasonal_index_comparison_2024.ipynb`.
* Loaded selected Spring, Summer, and Fall 2024 Sentinel-2 scenes.
* Prepared the 10-meter Sentinel-2 bands needed for NDWI and NDTI:

  * B03 / Green
  * B04 / Red
  * B08 / Near Infrared
* Loaded seasonal raster windows for the Beltzville Lake study area without downloading full Sentinel-2 tiles.
* Calculated NDWI for Spring, Summer, and Fall 2024.
* Created initial `NDWI > 0` possible-water masks for each season.
* Calculated NDTI for each season.
* Applied seasonal NDWI water masks to NDTI to create water-only NDTI results.
* Saved seasonal comparison tables for water-mask percentage and water-only NDTI.
* Created seasonal comparison figures for water-mask percentage, mean water-only NDTI, seasonal water masks, and seasonal water-only NDTI maps.
* Added first-pass seasonal interpretation and documented key limitations.
* Created Notebook 07: `07_water_mask_refinement.ipynb`.
* Loaded seasonal 2024 NDWI bands B03 and B08 for Spring, Summer, and Fall.
* Recreated seasonal NDWI layers.
* Tested multiple NDWI water-mask thresholds:

  * `NDWI > 0.00`
  * `NDWI > 0.02`
  * `NDWI > 0.05`
  * `NDWI > 0.10`
* Compared threshold effects using water-pixel counts and seasonal mask visualizations.
* Selected `NDWI > 0.02` as the first refined water-mask threshold.
* Compared original and refined seasonal water masks.
* Visualized removed pixels from the mask-refinement process.
* Saved refined seasonal water-mask arrays to `seasonal_2024_refined_water_masks.npz`.
* Saved refined mask metadata to `seasonal_2024_refined_water_mask_metadata.csv`.
* Saved threshold decision documentation to `seasonal_2024_refined_water_mask_decision.json`.
* Verified that the saved refined-mask files can be reopened successfully.
* Created Notebook 08: `08_refined_ndti_seasonal_comparison.ipynb`.
* Loaded refined seasonal water masks created in Notebook 07.
* Reloaded Spring, Summer, and Fall 2024 Sentinel-2 B03, B04, and B08 raster windows.
* Recreated original `NDWI > 0.00` masks.
* Applied refined `NDWI > 0.02` masks.
* Recalculated seasonal water-only NDTI using both original and refined masks.
* Compared original-mask and refined-mask NDTI statistics.
* Created original vs refined NDTI mean comparison figure.
* Created original vs refined water-pixel count comparison figure.
* Created map-based comparisons of original-mask NDTI, refined-mask NDTI, and removed pixels.
* Confirmed that the refined mask made the analysis more conservative while preserving the seasonal NDTI pattern.
* Created Notebook 09: `09_ndci_red_edge_alignment.ipynb`.
* Loaded Sentinel-2 B04 and B05 band assets for Spring, Summer, and Fall 2024.
* Confirmed the spatial-resolution difference between B04 and B05:

  * B04 / Red: 10-meter resolution
  * B05 / Red Edge 1: 20-meter resolution
* Aligned B05 to the B04 10-meter grid using raster resampling.
* Checked valid pixels after alignment.
* Calculated full-window seasonal NDCI.
* Applied refined seasonal water masks from Notebook 07.
* Calculated refined water-only seasonal NDCI.
* Created seasonal refined water-only NDCI mean figure.
* Created seasonal refined water-only NDCI maps.
* Documented limitations of B05-to-B04 alignment and chlorophyll-related satellite-index interpretation.
### Notebook 10 — Monitoring Data Context

Notebook 10 connects the Beltzville Lake satellite workflow to official environmental monitoring data sources.

Completed work includes:

* loaded the seasonal Sentinel-2 satellite summary outputs,
* created a compact satellite context summary table,
* built a monitoring-source inventory,
* created satellite date-matching windows,
* pulled USGS daily-value data for the 2024 satellite context period,
* matched USGS daily values to the selected Sentinel-2 scene dates,
* merged satellite-derived results with USGS environmental context,
* visualized satellite index patterns alongside reservoir elevation, streamflow, and water temperature,
* searched the Water Quality Portal for monitoring stations and discrete result records,
* documented that monitoring stations exist inside the study-area bounding box,
* and documented that no Water Quality Portal result records were returned for the selected 2024 satellite context period.

Key official context variables included:

* Beltzville Lake reservoir water-surface elevation,
* Pohopoco Creek streamflow below Beltzville Dam,
* and Pohopoco Creek water temperature below Beltzville Dam.

Main interpretation:

The satellite-derived NDWI, NDTI, and NDCI results are supported by official environmental context, but they are not directly validated by date-matched field water-quality samples in this notebook.

This strengthens the project by connecting remote sensing outputs to official monitoring data while clearly separating environmental context from direct validation.



## Project Structure

```text
SAT Quality/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── external/
│
├── notebooks/
│   ├── 01_project_scope_and_location.ipynb
│   └── 02_satellite_data_exploration.ipynb
│
├── references/
│
├── reports/
│   └── figures/
│
├── src/
│   ├── __init__.py
│   ├── config.py
│   ├── geometry.py
│   ├── indices.py
│   └── visualization.py
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Tools Used So Far

* Python
* Jupyter Notebook
* pandas
* matplotlib
* JSON metadata files
* CSV planning tables

## Possible Future Tools

* pystac-client
* planetary-computer
* stackstac
* rioxarray
* xarray
* geopandas
* rasterio
* folium
* Google Earth Engine

## Important Limitations

This project is for environmental data science exploration and portfolio development.

Satellite-based water-quality indicators are not the same as direct field measurements. The results should be interpreted as possible environmental signals, not confirmed laboratory water-quality readings.

Future work should compare satellite-derived signals with official monitoring data when available.

## Notebook Index

| Notebook                              | Description                                                                                                 | Status   |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------- | -------- |
| `01_project_scope_and_location.ipynb` | Defines the project scope, study location, metadata files, and first study-area map                         | Complete |
| `02_satellite_data_exploration.ipynb` | Compares satellite sources, selects Sentinel-2, maps indicators to bands, and defines first search criteria | Complete |
| `03_sentinel2_image_search.ipynb`     | Planned notebook for searching available Sentinel-2 imagery over Beltzville Lake                            | Planned  |
| `04_sentinel2_band_loading.ipynb` | Loads selected Sentinel-2 target bands, reads study-area raster windows, previews Fall 2024 bands, and documents resolution issues | Complete |
| `05_water_quality_indices_fall_2024.ipynb` | Calculates Fall 2024 NDWI, creates an initial water mask, calculates NDTI, and summarizes water-only NDTI patterns | Complete |
| `06_seasonal_index_comparison_2024.ipynb` | Applies the NDWI and NDTI workflow to Spring, Summer, and Fall 2024 scenes and creates seasonal comparison tables and figures | Complete |
| `07_water_mask_refinement.ipynb` | Tests NDWI thresholds, selects `NDWI > 0.02` as a refined water-mask threshold, and saves reusable refined seasonal masks | Complete |
| `08_refined_ndti_seasonal_comparison.ipynb` | Compares original-mask and refined-mask seasonal NDTI results and confirms the refined mask preserves the seasonal pattern | Complete |
| `09_ndci_red_edge_alignment.ipynb` | Aligns Sentinel-2 B05 red-edge data to the B04 grid and calculates refined water-only seasonal NDCI | Complete |
| `10_monitoring_data_context.ipynb` | Planned notebook for adding official monitoring, weather, or environmental context to the satellite-derived results | Planned |

