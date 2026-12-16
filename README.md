# forest-biomass-carbon-lidar-analysis
Forest biomass and carbon analysis using LiDAR-derived canopy height models and GIS.
Forest Biomass and Carbon Analysis Using LiDAR-Derived Canopy Height Models

Project Overview

This project investigates spatial and temporal patterns of aboveground biomass (AGB) and carbon stocks in two German forest landscapes: Hainich National Park and Eifel National Park.

Using airborne LiDAR-derived elevation products, GIS-based analysis and spatial statistics, the study examines differences between selected managed and unmanaged forest patches and explores changes in forest biomass over time.

This work was conducted as part of my MSc thesis in Environmental Planning at Technische Universität Berlin.

Study Areas

Hainich National Park: Temporal analysis covering 2010–2013 and 2014–2019.

Eifel National Park: Structural comparison using 2023 data.

Objectives

Generate Canopy Height Models (CHMs) from Digital Surface Models (DSM) and Digital Terrain Models (DTM).

Estimate aboveground biomass and carbon stocks.

Compare selected managed and unmanaged forest patches.

Examine temporal biomass patterns in Hainich.

Investigate spatial clustering using Local Moran's I.

Methodology

Data preparation: Acquired pre-processed DSM and DTM products from official German geospatial data portals.

Canopy Height Models: Generated CHMs using DSM − DTM.

Biomass estimation: Applied a literature-based allometric equation using canopy height and fixed DBH and wood-density parameters.

Carbon estimation: Converted estimated aboveground biomass to carbon stock using a 0.5 conversion factor.

Zonal statistics: Summarised biomass and carbon values within selected forest patches.

Spatial autocorrelation: Applied Local Moran's I to identify spatial clusters and outliers.

Key Findings

Selected unmanaged patches generally showed higher estimated aboveground biomass than managed patches.

Biomass estimates increased across the analysed Hainich patches between the two observation periods.

Hainich showed a dominance of High–High spatial clusters, whereas Eifel displayed greater spatial heterogeneity.

The results suggest differences in forest structure and biomass distribution under contrasting management conditions.

Software and Methods

QGIS 3.34

ArcGIS

Raster analysis

Canopy Height Models

Allometric biomass estimation

Zonal statistics

Local Moran's I

Limitations

The biomass estimates should be interpreted with caution. The allometric equation was originally developed for subtropical forests and adapted to temperate forest conditions. DBH and wood density were assigned fixed literature-based values rather than measured through field inventories.

Other uncertainties include differences in LiDAR data resolution, noise in the earlier Hainich dataset and the absence of field-based validation.

Consequently, the results are more useful for interpreting relative spatial patterns than for treating the absolute biomass estimates as validated carbon-stock measurements.

Author

MSc Environmental Planning, Technische Universität Berlin


## Project Visuals

### GIS Workflow

![GIS workflow for forest biomass and carbon analysis](images/gis_workflow_forest_biomass_carbon.png)

### Forest Biomass Maps

![Selected aboveground biomass maps from Eifel and Hainich forests](images/selected_forest_agb_maps.png)

### Temporal Biomass Comparison – Hainich National Park

![Temporal comparison of aboveground biomass in Hainich National Park](images/hainich_temporal_agb_comparison.png)

Research interests: Forest ecology, remote sensing, LiDAR, forest biomass, carbon dynamics and geospatial analysis.
