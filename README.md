# Frery_Alexis_Doumbia_Matie_Gadal_Sebastien_Aix_Marseille_Universite_UMR_ESPACE_2026

This is the page of the project of the detection of the "Ditched sites" in Madagascar more precisely in the site of Ankadivory  and the ditched sites nearest in the district of Ambohimanga Rova using Remote Sensing , Statistics and GEOBIA to detect the evolution of the Forest in the zone of the  ditched sites "Ditched sites" in the units of Knoweldge (Remote Sensing ,Spatial Data Geoprocessing and  Based-Knoweldge Spatial Modelling) to detect the differents  forms of  evolution of the deforestation in this site between 2016 and 2026 and predict the possible evolution of this deforestation in the 20 , 30 , 40 and 50 years with Deep Learning architectures of prediction  like Markov Chains and CA-Markov and the evolution of the Land Use between 2016 and 2056 with the deforestation in the zone  .

THe project was carried out by Matie Doumbia and Alexis Frery with the supervision of the Professor Sébastien Gadal (UMR ESPACE)

- The work will be divided into three parts: Remote Sensing for the  Course module "Remote Sensing" (HGAAU39), Geospatial Data Processing for the course module "Geospatial Data Processing" () and Geographical Knowledge for the course module "Based-Knoweldge Spatial Modelling" (HGAAU38)

The folder "Processings" contains all unprocessed master data and processed data , with Indices (NDVI) , ratio (CTVI) , color composites , statistical processing (Principal Component Analysis (PCA) , Minimum Noise Fraction (MNF)) , Models of Unsupervised (K-Means , Isoclust , K-Nearest Neigbhors (KNN)) and Supervised classification (Random Forest , Multi-Layer Perceptron) and Deep Learning Models of Prediction (Markov Chains and CA-Markov) to detect the evolution of the deforestation in first in the site of Ankadivory and after site which are hear the site of reference in the district of Ambohimanga Rova to compare the evolution of the deforestation in the different ditched sites.

- The folder "WebGIS" contain the link to access in real time to the web page of the project and the HTML file of the website 

- The folder "Informations" contain the Word documents with the informations of the project and the workflow of the project with the Diagram of the methodology and the explication of the methodology
### Processings

| Part | Processing Type |
| :--- | :--- |
| **1. [Remote Sensing](./remote_sensing)** | vegetation spectral indices, PCA, and MNF. |
| **2. [Data Analysis](./data_analysis)** | Algorithms of Clustering (Isocluster , K-Means) , Machine Learning algorithm of unsupervised classification (K-Means , K-Nearest Neighbors) and supervised classification (Random Forest) , Deep Learning algorithm of classification (Multi-layer Perceptron) and Deep Learning algorithm of prediction , Tree_cover changing |
| **3. Data Fusion** | Using of data like pluviometric data , population data , topographic data , Land surface temperature data,  |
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
