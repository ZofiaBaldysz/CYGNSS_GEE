[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24830910.svg)](https://doi.org/10.5281/zenodo.24830910)

# Python Notebooks for Working with UCAR/CU CYGNSS v3.2 Data in Google Earth Engine

## Overview
This repository contains a collection of Jupyter notebooks for visualizing, analyzing, and comparing CYGNSS data with other geospatial datasets available through Google Earth Engine (GEE).
The notebooks are designed to support the exploration of CYGNSS observations, the analysis of their spatial and temporal patterns, and comparisons with complementary Earth observation or environmental datasets.
The repository provides a reproducible workflow for accessing geospatial data, generating visualizations, and conducting comparative analyses using Python and Google Earth Engine.

## Objectives
This project will help you to start wotk with CYGNSS data in GEE environment. The main objectives of this project are to:

- Visualize CYGNSS data and explore its spatial distribution.
- Analyze the spatial and temporal characteristics of CYGNSS observations.
- Compare CYGNSS data with selected datasets available in Google Earth Engine.
- Generate maps, plots, and summary statistics to support data interpretation.
- Provide reusable Jupyter notebooks for geospatial analysis and research.


# CYGNSS
The UCAR/CU CYGNSS v3.2 inundation maps provide estimates of fractional surface water extent derived from NASA’s Cyclone Global Navigation Satellite System (CYGNSS). The temporal range of UCAR/CU CYGNSS v3.2 data is 1 August 2018 to 31 December 2025, and each corresponding daily file contains five distinct variables: 

- 1-day inundation observations, containing retrievals for valid, directly observed grid cells (no spatio-temporal inter-polation);
- 3-day interpolated inundation, obtained by interpolating three-day observation aggregates;
- interpolation flags, distinguishing directly observed and interpolated grid cells in the three-day product;
- 1-day inundation anomalies, expressing departures of daily observations from the seasonal cycle;
- 3-day interpolated inundation anomalies ex pressing departures of the three-day interpolated values from the seasonal cycle.

The dataset has a spatial resolution of 3 km and geographic coverage extending approximately from 38° N to 38° S, consistent with the CYGNSS orbital inclination.

UCAR/CU CYGNSS v3.2 dataset is available in GEE as an collection of imagesunder name "projects/sat-io/open-datasets/CYGNSS/inundation"

# GEE datasets used in the project
This project uses couple of geospatial datasets available at GEE. These are:

- satellite imagery: Sentinel-2 Level-2A used to generate cloud-masked median composites (10 m spatial resolution for RGB bands; COPERNICUS/S2_SR_HARMONIZED)
- precipitation: GPM IMERG satellite-based precipitation estimates provided every 30 minutes, with approximately 11 km spatial resolution (NASA/GPM_L3/IMERG_V07)
- enhanced vegetation index: MODIS Terra vegetation indices (EVI) provided as 16-day composites at 250 m spatial resolution (MODIS/061/MOD13Q1)
- land cover: ESA WorldCover global land cover map for 2021, distinguishing 11 land cover classes at 10 m spatial resolution (ESA/WorldCover/v200)
- population density: WorldPop gridded population data providing estimates of the number of people per grid cell at approximately 100 m spatial resolution (WorldPop/GP/100m/pop)

## Requirements

The notebooks use Python and Google Earth Engine. 
1. It is necessarry to install earthengine.api and create an account with a project at Google Earth Engine. 
2. To properly run the notebooks it is necesarry to create an environment with:
- ee
- geemap
- cmocean
- matplotlib
- numpy
- colormaps


## Installation and Setup

To install the Google Earth Engine Python API (earthengine-api) and configure a Google Cloud project for Earth Engine access, follow the official Google documentation:

- Python Installation
https://developers.google.com/earth-engine/guides/python_install

- Authentication and Initialization
https://developers.google.com/earth-engine/guides/auth

- Get Started with Earth Engine for Python
https://developers.google.com/earth-engine/guides/quickstart_python

- Earth Engine Access
https://developers.google.com/earth-engine/guides/access



After completing the setup, you can initialize the Earth Engine API in a Jupyter Notebook:

import ee

ee.Authenticate()

ee.Initialize(project='YOUR_PROJECT_ID')

Replace YOUR_PROJECT_ID with the ID of your registered Google Cloud project.



## Notebooks and Usage
Open the notebooks in JupyterLab or another compatible Jupyter environment.
In each notebook replace 'project_name'  with your Google Cloud project ID configured for Earth Engine.

### 1. Simple CYGNSS Visualization

File: [Notebooks/simple_plot_CYGNSS_data](Notebooks/simple_plot_CYGNSS.ipynb)

Purpose: This code allows users to visualize different UCAR/CU CYGNSS v3.2 bands on interactive maps with various background layers. For example:

3-day interpolated fractional inundation from November 7, 2025:
![Simple plot of fractional inundation over South America](Figures/Simple_plot_South_America_fractional_inundation.png)

1-day fractional inundation from November 7, 2025 over Sentinel RGB (B4/B3/B2) background:
![Simple plot of fractional inundation over Makgadikgadi,](Figures/Simple_plot_Makgadikgadi,_fractional_inundation.png)

### 2. CYGNSS flood detection using splitmaps

File: [Notebooks/split_map](Notebooks/split_map.ipynb)

Purpose: This code allows users to visualize UCAR/CU CYGNSS v3.2 1-day fractional inundation anomalies and 3-day interpolated fractional inundation maps for different time periods using a split-screen map with two panels, enabling quick comparison of inundation conditions. For example:

1-day fractional inundation anomalies between 13 and 14 November 2025:
![Split map for two consecutive days over south Sumatra](Figures/split_map_south_Sumatra.png)

3-day interpolated fractional inundation maps averaged over April and October 2019-2025, over delta Mekong:
![Split map for two different months over Mekong river](Figures/split_map_Mekong.png)

### 3. CYGNSS cross-analysis with different GEE geospatial data

- File: [Notebooks/plot_CYGNSS_vs_rain](Notebooks/plot_CYGNSS_vs_rain.ipynb)

Purpose: This code allows users to simultaneously visualize CYGNSS 1-day fractional inundation anomalies and accumulated precipitation data from selected period.

1-day fractional inundation anomalies and 3-day accumulated precipitation:
![CYGNSS vs rain visualisation](Figures/CYGNSS_with_GEE_rain.png)

- File: [Notebooks/plot_CYGNSS_vs_EVI](Notebooks/plot_CYGNSS_vs_EVI.ipynb)

Purpose: This code allows users to create split-screen maps comparing UCAR/CU CYGNSS v3.2 3-day interpolated fractional inundation data with the MODIS Enhanced Vegetation Index (EVI) over a selected time period.

3-day interpolated fractional inundation maps and EVI from 1-14 March, 2025:
![CYGNSS vs EVI visualisation](Figures/CYGNSS_with_GEE_EVI.png)

- File: [Notebooks/plot_CYGNSS_vs_landcover](Notebooks/plot_CYGNSS_vs_landcover.ipynb)

Purpose: This code allows users to create split-screen maps comparing UCAR/CU CYGNSS v3.2 3-day interpolated fractional inundation data with the ESA landcover.

3-day interpolated fractional inundation maps and ESA Landcover from 1-14 March, 2025:
![CYGNSS vs landcover visualisation](Figures/CYGNSS_with_GEE_landcover.png)

- File: [Notebooks/plot_CYGNSS_vs_population](Notebooks/plot_CYGNSS_vs_population.ipynb)

Purpose: This code allows users to compare UCAR/CU CYGNSS v3.2 1-day fractional inundation anomalies data with the population data, to better access potential socio-economic impact of enhanced inundation.

1-day interpolated fractional inundation anomalies and WorldPop population:
![CYGNSS vs population visualisation](Figures/CYGNSS_with_GEE_population.png)





## Important Considerations
While further working with CYGNSS data in GEE please note that  all bands in 'projects/sat-io/open-datasets/CYGNSS/inundation' collection are encoded as 8-bit integers representing values between 0 and 255. The valid range for fractional inundation values (for both 1-day observations and 3-day inundation maps) is 0–100, encoded as a percentage of the grid-cell area. To get actual fractions, one needs to divide this value by 100. the resulting inundation fraction range is 0-1. The valid range of anomaly bands (both 1-day inundation anomalies and 3-day interpolated inundation anomalies) is 0–200. For an encoded value x, the anomaly fraction is (x − 100)/100. The resulting anomaly fractions range from −1 to 1. Pixels with no valid data are assigned a value of 255.

This preprocessing procedure is implemented by the 'mask_inundation(image)' and 'mask_anomalies(image)' definitions, in each of the notebooks.

## Citation
If you use this repository in research, please cite the repository and the original CYGNSS and comparison-dataset publications.

Repository citation: https://dataportal.igf.edu.pl/dataset/ucar-cu-cygnss-v3-2 (10.25171/InstGeoph_PAS_IGData_atmo-2026-023)

Paper citation: Baldysz, Z., Baranowski, D. B., Flatau, P. J., Flatau, M. K., & Chew, C. (2025). Detecting localized floods in tropical regions with CYGNSS SmallSat constellation: A proof of concept from the Maritime Continent. Geophysical Research Letters, 52, e2025GL118111. https://doi.org/10.1029/2025GL118111

## Contact

For questions or suggestions you can contact me directly zofia.baldysz@gmail.com




