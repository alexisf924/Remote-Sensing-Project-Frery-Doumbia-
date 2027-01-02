# Frery_Alexis_Doumbia_Matie_Gadal_Sebastien_Aix_Marseille_Universite_UMR_ESPACE_2026

This is the page of the project for the detection of "Ditched sites" in Madagascar—more precisely at the Ankadivory site and neighboring ditched sites in the district of Ambohimanga Rova—using Remote Sensing, Statistics, and GEOBIA to detect forest evolution in the units of knowledge (Remote Sensing, Spatial Data Geoprocessing, and Knowledge-Based Spatial Modelling), analyze deforestation forms between 2016 and 2026, and project potential evolution over 20, 30, 40, and 50 years (including Land Use from 2016 to 2026 and 2056) using prediction models such as Markov Chains and CA-Markov.

The project was carried out by Matie Doumbia and Alexis Frery under the supervision of Professor Sébastien Gadal (UMR ESPACE).

- **Remote Sensing** — Course module *Remote Sensing* (`HGAAU39`)
- **Geospatial Data Processing** — Course module *Geospatial Data Processing*
- **Geographical Knowledge / Knowledge-Based Spatial Modelling** — Course module *Based-Knowledge Spatial Modelling* (`HGAAU38`)
- **`Processings/`** — Unprocessed master data and processed outputs (indices, ratios, composites, PCA, MNF, classification, and prediction models)
- **`WebGIS/`** — Real-time web page access link and HTML file
- **`Informations/`** — Word documents, methodology diagram, workflow, and explanations


| Part | Processing Type |
| :--- | :--- |
| **1. [Remote Sensing (HGAAU39)](./Processings)** | Master data pre-processing, NDVI indices, CTVI ratio, color composites, PCA (Principal Component Analysis), and MNF (Minimum Noise Fraction). |
| **2. [Geospatial Data Processing](./Processings)** | Spatial data geoprocessing, GEOBIA, multi-site comparison (Ankadivory vs. Ambohimanga Rova reference sites), unsupervised classification (K-Means, Isoclust, KNN), and supervised classification (Random Forest, Multi-Layer Perceptron). |
| **3. [Knowledge-Based Spatial Modelling (HGAAU38)](./Processings)** | 2016–2026 deforestation & Land Use evolution analysis, 2056 projection (and 20/30/40/50-year horizons), Markov Chains, CA-Markov, plus synthesis in [`WebGIS/`](./WebGIS). |
| **4. [Informations](https://github.com/alexisf924/Frery_Alexis_Doumbia_Matie_Gadal_Sebastien_Aix_Marseille_Universite_UMR_ESPACE_2026/tree/main/Informations)** | Project documentation (Word documents), methodology diagram, workflow, and detailed explanations. |

### Data Download

To fetch only the data file or folder using Git (without downloading the full repository history):

- **Sparse checkout (HTTPS, recommended for GitHub):**
  ```bash
  git clone --filter=blob:none --no-checkout [https://github.com/](https://github.com/)<USERNAME>/<REPO>.git
  cd <REPO>
  git sparse-checkout set --no-cone /data/data.zip
  git checkout main

# Link for the access of the website
- The access at the webGIS is possible with this link : https://alexisf924.github.io/Frery_Alexis_Doumbia_Matie_Gadal_Sebastien_Aix_Marseille_Universite_UMR_ESPACE_2026/
## About

### Sources and License

| Item | Origin / Details | License | Link |
| :--- | :--- | :--- | :--- |
| Main project code | Repository authors | MIT | [LICENSE](./LICENSE) |
| VHR imagery — Wayback (2016/2017, 2020, 2026) | Esri Living Atlas — World Imagery Wayback (47.535, -18.774, zoom 16) | Esri Master License Agreement (terms of use apply) | [2016/2017](https://livingatlas.arcgis.com/wayback/#active=3201&mapCenter=47.535%2C-18.774%2C16) · [2020](https://livingatlas.arcgis.com/wayback/#active=19187&mapCenter=47.535%2C-18.774%2C16) · [2026](https://livingatlas.arcgis.com/wayback/#active=3692&mapCenter=47.535%2C-18.774%2C16) |
| Pléiades 1A & 1B (2025) | Airbus DS / CNES — 2025 acquisitions | Specific license (e.g., academic, commercial, or sample) | [Pléiades Documentation](https://www.airbus.com/) |
| ESA WorldCover (2020 and 2021) | ESA — Global land cover products at 10 m resolution based on Sentinel-1 and Sentinel-2 | CC BY 4.0 | [WorldCover Portal](https://esa-worldcover.org/) |
| WorldPop data (2016 and 2026) | WorldPop (University of Southampton) — 2016 and 2026 demographic grids | CC BY 4.0 | [WorldPop Portal](https://www.worldpop.org/) |
| GHSL data | European Commission / JRC — *Global Human Settlement Layer* (layer/epoch to be specified) | CC BY 4.0 | [GHSL Portal](https://human-settlement.emergency.copernicus.eu/) |
| MODIS data (2016, 2020, and 2026) | NASA / USGS — *Moderate Resolution Imaging Spectroradiometer* (product to be specified, e.g., LST, NDVI) | NASA Open Data (public domain / free to use) | [NASA Earthdata MODIS](https://www.earthdata.nasa.gov/data/instruments/modis) |
| ECOSTRESS data (2016, 2020, and 2026) | NASA / JPL — thermal products (dry season and rest of the year) | NASA Open Data (public domain / free to use) | [ECOSTRESS Portal](https://ecostress.jpl.nasa.gov/) |
| CHIRPS rainfall data | Climate Hazards Center (UC Santa Barbara) — precipitation estimates (version/period to be specified) | Public domain / CC BY 4.0 (depending on version) | [CHIRPS Portal](https://www.chc.ucsb.edu/data/chirps3) |
| SRTM 30m topographic data | NASA / USGS — *Shuttle Radar Topography Mission* (~30 m / 1 arc-second resolution) | NASA Open Data (public domain / free to use) | [NASA Earthdata SRTM](https://www.earthdata.nasa.gov/topics/land-surface/shuttle-radar-topography-mission-srtm) |

> **Attribution:**
> - **VHR Imagery (Wayback 2016/2017, 2020, 2026):** Source: Esri, Maxar, Earthstar Geographics, and the GIS User Community — accessed via [ArcGIS Living Atlas World Imagery Wayback](https://livingatlas.arcgis.com/wayback/).
> - Contains Pléiades 1A/1B data — © CNES 2025, Distribution Airbus DS. All rights reserved.
> - **ESA WorldCover (2020, 2021):** © ESA WorldCover project 2020 / 2021 — global 10 m land cover products derived from Sentinel-1 and Sentinel-2 data, used under the **CC BY 4.0** license.
> - Demographic data from **WorldPop** (2016, 2026), University of Southampton, used under the **CC BY 4.0** license.
> - Data from the **Global Human Settlement Layer (GHSL)**, European Commission / Joint Research Centre (JRC), used under the **CC BY 4.0** license.
> - **MODIS** data (2016, 2020, 2026) provided by **NASA / USGS** via LP DAAC (public domain / free to use).
> - **ECOSTRESS** data (2016, 2020, 2026 — dry season and rest of the year) provided by **NASA / JPL** via LP DAAC.
> - **CHIRPS** rainfall data provided by the **Climate Hazards Center (UC Santa Barbara)** (public domain / CC BY 4.0 depending on the version).
> - **SRTM 30m** topographic data provided by **NASA / USGS** (public domain / free to use).
