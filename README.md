# Caspian-Twin 3D

**Interactive 3D Digital Twin & Deep Learning Pipeline for Baku Coastline Retreat (2019–2035)**

**Live 3D Map:** [togrul1r3-png.github.io/caspian-twin](https://togrul1r3-png.github.io/caspian-twin/)

---

### Overview

The Caspian Sea has been receding rapidly over the past decade, exposing shallow coastal zones and threatening port infrastructure around Baku. Standard water indices like NDWI and MNDWI often misclassify dark building shadows, asphalt, and wind-driven sediment along urban shorelines as water.

**Caspian-Twin** addresses this by combining multispectral **Sentinel-2** imagery (2019–2026), a **U-Net** segmentation model, and transect-based linear regression to map historical shoreline retreat and project changes out to **2035** in an interactive 3D browser map.

### Key Results

- **Shoreline Retreat Rate:** **10.14 m/year** (`R² = 0.960`) measured across **1,797 virtual coastal stations** spaced at 100 m intervals.
- **Segmentation Model:** U-Net (`ResNet34` backbone) trained on 450 multispectral Sentinel-2 patches (`256 × 256`, bands `B2, B3, B4, B8, B11`), filtering out urban shadow noise along the Baku waterfront.
- **2035 Infrastructure Impact:** Evaluates local shoreline displacement across 7 key sites along Baku Bay and the Absheron coast — **Port of Hovsan**, **Zigh Lagoon**, **Gum Island**, **Baku Boulevard**, **National Flag Square (Bayil)**, **Bibiheybat**, and **Shikhov**.

### What's Inside the 3D Portal

- **Time Slider & Auto-Timelapse (2019–2035):** Step through historical satellite-derived coastlines and AI-projected 2030/2035 scenarios.
- **Exposed Seabed Layer:** Highlights areas of newly desiccated seabed relative to the 2019 baseline.
- **Sector Navigation & Risk Cards:** Quick camera presets and site-specific retreat estimates for coastal infrastructure.

### Repository Structure

- `index.html` — Standalone 3D Web-GIS interface built with MapLibre GL JS.
- `caspian_twin_shorelines.geojson` — Vectorized shoreline polygons and 2030/2035 projections (`EPSG:32639` / WGS84).
- `roadtousaig.ipynb` — Google Colab notebook with the full PyTorch U-Net training, vectorization, and regression pipeline.

### Tech Stack

- **Data & Preprocessing:** Google Earth Engine (`COPERNICUS/S2_SR_HARMONIZED`, 10 m resolution, UTM Zone 39N `EPSG:32639`)
- **ML & Geospatial Analysis:** Python, PyTorch, `segmentation-models-pytorch`, `Rasterio`, `GeoPandas`, `Shapely`, `SciPy`
- **3D Visualization:** MapLibre GL JS, HTML5, CSS3, JavaScript
