# Notebook audit and reproducibility checklist

This review is based on the notebooks supplied for repository preparation. It distinguishes what the notebooks currently implement from checks that remain necessary. The notebooks have been preserved rather than silently rewritten.

## Notebook inventory

| Notebook | What it currently contains | Important caveats |
|---|---|---|
| `01_data_preprocessing_outline.ipynb` | Dataset list and a high-level outline of reprojection, resampling, temporal alignment, masking, and normalisation. | Primarily documentation; it does not implement a complete preprocessing pipeline. |
| `02_smap_cygnss_exploratory_analysis.ipynb` | HDF5 reading, extraction of `SM_obs` / `SM_interp`, and exploratory spatial/temporal summaries. | Contains repeated exploratory cells and hard-coded paths. Check coordinate dimensions, fill-value attributes, and grid consistency before relying on aggregate maps. |
| `03_sentinel1_feature_extraction.ipynb` | Reads a two-band Sentinel-1 GeoTIFF and derives VV, VH, VH−VV, VH/VV, and local statistics. | The supplied script processes a hard-coded raster. Its `detect_db` heuristic needs review: a ratio should be calculated from linear backscatter, not by dividing dB values. Confirm whether the source bands are linear or dB and document conversion explicitly. The notebook uses a 5×5 neighbourhood; ensure this matches the method ultimately reported. |
| `04_cygnss_sentinel1_matching.ipynb` | Reads CYGNSS NetCDF data, filters to the study area, creates sampling polygons, extracts raster statistics, and writes date-wise CSV files. | Uses hard-coded directories and date-based file matching. Confirm date matching, time selection, nodata handling, and the validity of the polygon as an observation-support approximation. Broad exception handling can conceal failed extractions. |
| `05_xgboost_training_and_spatial_cv.ipynb` | Merges training CSVs, filters soil moisture, trains XGBoost, reports random hold-out metrics, and performs GroupKFold evaluation using coordinate-derived groups. | Grouping coordinates rounded to 0.1° does not by itself guarantee spatial independence or a buffer between train/test areas. Record exact feature columns, split seed, model parameters, package versions, and fold-wise metrics. |
| `06_pixelwise_downscaling.ipynb` | Loads the saved XGBoost model, reads Sentinel-1 feature stacks, predicts pixel-wise values, and writes GeoTIFF outputs. | Verify predictor count/order exactly matches training. Mask nodata/invalid pixels before prediction and preserve nodata in output. Confirm output CRS, transform, bounds, and pixel size. |
| `07_results_visualization.ipynb` | Maps predictions and produces histograms, boxplots, difference maps, and mean-soil-moisture time series. | Difference rasters must be aligned by CRS, transform, resolution, and extent—not merely cropped to equal array dimensions. Check nodata treatment in all statistics. |

## Key consistency checks before public release

1. **Feature definition:** resolve the neighbourhood-window discrepancy (the supplied feature notebook uses 5×5; the project presentation describes 3×3 local statistics).
2. **Backscatter units:** document whether the two input bands are linear sigma-nought or dB. Calculate physical ratios in linear units. If the model uses a ratio derived from dB values, regenerate the feature stack and retrain.
3. **Training/inference parity:** save an explicit ordered feature-name list during training and use exactly the same order during pixel-wise prediction.
4. **Spatial validation:** inspect the rounded-coordinate grouping and consider spatial blocks with an explicit separation distance. Report the split design, not only the metrics.
5. **Observation support:** justify the 0.25° matching polygon and assess sensitivity to alternative support sizes or a more physically representative CYGNSS footprint.
6. **Temporal matching:** document how Sentinel-1 acquisitions are selected for each CYGNSS date and the maximum allowed time difference.
7. **Nodata and quality control:** apply product quality flags and nodata masks consistently during matching, training, prediction, and visualisation.
8. **Independent validation:** compare against in-situ observations if available; otherwise clearly state that the reported metrics are internal model evaluations and explain the limitations of the reference product.
9. **Reproducible configuration:** replace personal Google Drive paths with relative paths or a small configuration file; record data product versions, date range, AOI, CRS, and processing parameters.
10. **Clean notebook execution:** restart the kernel and run each notebook from top to bottom after configuring paths. Remove stale output cells that contain unrelated errors or intermediate results before public release.

## Reported project results

The project materials report a random-split R² of 0.836 and RMSE of 0.0163 m³/m³, and grouped spatial-CV R² of approximately 0.5002 and RMSE of approximately 0.0252 m³/m³. These values are reproduced here as reported results only; this packaging step did not rerun the complete workflow or independently verify the metrics.

## What is not included

- Raw CYGNSS, SMAP, Sentinel-1, Sentinel-2, or SRTM data.
- The AOI boundary file, original SNAP project, complete Sentinel-1 preprocessing graph, or all intermediate feature stacks.
- The trained `xgb_quick.model` and prediction GeoTIFFs, unless added separately after checking redistribution rights and file size.
- A fully automated end-to-end command-line pipeline.

## Suggested next technical improvement

Refactor the matching, feature extraction, training, and prediction steps into small Python modules only after the checks above are resolved. Keep the notebooks as readable research records and use the modules for repeatable processing.
