# GNSS-R Soil Moisture Downscaling with Sentinel-1

**Study area:** Ludhiana, Punjab, India  
**Approach:** CYGNSS soil-moisture observations matched with Sentinel-1 SAR features and modelled using XGBoost.

This repository documents a research workflow for producing spatially detailed soil-moisture estimates from coarse-resolution GNSS-reflectometry (GNSS-R) observations and Sentinel-1 backscatter-derived predictors.

> **Reproducibility note:** This repository contains the notebooks supplied for the project, reorganised with documentation. It is not yet a turnkey, end-to-end pipeline. Several notebooks contain hard-coded Google Drive paths and depend on project-specific rasters, AOI files, and downloaded satellite data that are not included. Review the limitations in [`docs/quality_review.md`](docs/quality_review.md) before interpreting or reusing the outputs.

## Research workflow

1. **Explore SMAP–CYGNSS data** — inspect HDF5 soil-moisture fields and create exploratory spatial and temporal summaries.
2. **Prepare Sentinel-1 predictors** — derive backscatter and neighbourhood features from a dual-polarisation VV/VH feature stack.
3. **Match CYGNSS and Sentinel-1** — create spatial sampling polygons around CYGNSS observations, extract Sentinel-1 feature statistics, and export date-wise training tables.
4. **Train and evaluate XGBoost** — train a regression model and report both a random hold-out evaluation and grouped spatial cross-validation.
5. **Downscale** — apply the trained model to Sentinel-1 feature-stack pixels and write GeoTIFF predictions.
6. **Visualise** — generate maps and temporal/spatial summaries from the predicted rasters.

## Repository layout

```text
.
├── data/
│   └── README.md
├── docs/
│   └── quality_review.md
├── notebooks/
│   ├── 01_data_preprocessing_outline.ipynb
│   ├── 02_smap_cygnss_exploratory_analysis.ipynb
│   ├── 03_sentinel1_feature_extraction.ipynb
│   ├── 04_cygnss_sentinel1_matching.ipynb
│   ├── 05_xgboost_training_and_spatial_cv.ipynb
│   ├── 06_pixelwise_downscaling.ipynb
│   └── 07_results_visualization.ipynb
├── results/
│   ├── evaluation/
│   └── figures/
├── .gitignore
├── CITATION.cff
├── LICENSE
└── requirements.txt
```

## Data sources

The project work references the following products:

- **CYGNSS Level-3 soil moisture:** GNSS-R-derived soil-moisture product used as the model target/reference in the matching and training workflow.
- **SMAP–CYGNSS HDF5 product:** used in the exploratory soil-moisture analysis notebook.
- **Sentinel-1 GRD IW dual-polarisation VV/VH:** SAR input used to derive predictor features.
- **Sentinel-2 L2A and SRTM DEM:** identified in the broader project concept/presentation as potential or planned ancillary inputs. The currently supplied training notebook uses columns named `band_*`; do not assume Sentinel-2 or DEM variables were included in the trained model unless the feature tables confirm this.

Download data from the official providers and follow their access and use conditions. Large satellite files and derived rasters are intentionally not committed to this repository.

## Sentinel-1 processing

The project presentation describes Sentinel-1 GRD preprocessing in ESA SNAP, including orbit-file application, thermal-noise removal, radiometric calibration to sigma-nought (VV/VH), and Range-Doppler terrain correction using SRTM. The supplied feature-extraction notebook starts from an already prepared two-band GeoTIFF; it does not reproduce the SNAP processing chain.

## Model evaluation

The project results reported:

| Evaluation | R² | RMSE |
|---|---:|---:|
| Random 75:25 hold-out split | 0.836 | 0.0163 m³/m³ |
| Grouped 5-fold spatial cross-validation | approximately 0.5002 | approximately 0.0252 m³/m³ |

The random split and spatial cross-validation answer different questions. The lower spatial-CV score indicates that performance is less strong when evaluating across spatial groups. These are reported project results, not independently reproduced by this repository packaging step. See [`docs/quality_review.md`](docs/quality_review.md).

## Environment

A starting dependency list is provided in `requirements.txt`. The notebooks were originally developed in Google Colab and may require path changes and environment-specific adjustments.

Typical setup:

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Open the notebooks in JupyterLab or Google Colab. Update the directory variables near the beginning of each notebook to point to your local data directories.

## Important interpretation limits

- A 10 m output grid is a pixel spacing, not proof that the predictions have independent 10 m measurement resolution.
- CYGNSS sampling polygons are an approximation used for matching; they are not necessarily the physical antenna footprint or an exact observation-support model.
- Spatial cross-validation is more informative than a random split for assessing geographic transfer, but the grouping strategy and spatial separation still need further validation.
- Predictions should be independently validated against in-situ measurements or a suitable independent reference before operational use.

## Status

Research prototype / academic project repository. The notebooks are preserved as supplied and documented; known issues and next validation steps are listed in [`docs/quality_review.md`](docs/quality_review.md).
