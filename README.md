# Hydraulic Hazard Index — Project

Repository containing notebooks and supporting materials to create, process, and explore a Hydraulic Hazard Index (HHI) dataset. The project focuses on geospatial data processing, feature engineering, and exploratory analysis to assess hydraulic hazard patterns across the study area.

## Repository structure

- `Hydraulic Hazard Index - Dataset Creation.ipynb` — Notebook that ingests raw geospatial data, performs cleaning and feature engineering, computes hazard-related indicators, and exports a processed dataset (CSV/GeoPackage) ready for analysis.
- `Exploratory Data Analysis - Hydraulic Hazard.ipynb` — Notebook providing EDA and visualizations: summary statistics, spatial plots, correlation analysis and exploratory charts used to interpret hazard patterns.

Recommended local folders (not included by default):
- `data/` — Put raw input files here (shapefiles, CSVs, rasters). Update the notebook path variables if you store data elsewhere.
- `output/` — Target folder for exported datasets, figures and map outputs.

## Quick start

1. Create and activate a Python virtual environment (macOS zsh example):

	```bash
	python3 -m venv .venv
	source .venv/bin/activate
	pip install --upgrade pip
	```

2. Install core Python packages used by the notebooks. Adjust or extend as needed:

	```bash
	pip install pandas numpy matplotlib seaborn plotly geopandas shapely scikit-learn jupyterlab
	```

	Note: Geospatial packages such as `geopandas`, `rasterio`, and `fiona` may require system dependencies (e.g., GDAL). On macOS, install GDAL via Homebrew if needed: `brew install gdal`.

3. Start Jupyter and open the notebooks:

	```bash
	jupyter lab
	# or
	jupyter notebook
	```

4. Place raw data in `data/` or update paths inside the dataset creation notebook, then run cells to produce the processed dataset in `output/`.

## Goals

- Build a reproducible Hydraulic Hazard Index dataset for the chosen spatial units.
- Produce EDA and visual artifacts that help interpret hydraulic risk and support modelling or reporting.

## Reproducibility tips

- Create a pinned `requirements.txt` or `environment.yml` for exact package versions.
- If notebooks download external data, verify sources and credentials prior to running.
- Use consistent Coordinate Reference Systems (CRS) across vector and raster inputs; the dataset-creation notebook includes CRS-check cells — adapt them to your project's CRS.

## Next steps and suggestions

- Add `requirements.txt` or `environment.yml` to simplify environment setup.
- Add a `data/README.md` explaining required raw files, expected filenames, formats, and CRS.
- Export a rendered HTML/PDF report of the EDA notebook for sharing with stakeholders.
- Add basic validation tests for processed outputs (expected columns, value ranges, CRS checks).

## License

Add your preferred license here (e.g., MIT, CC-BY). Replace this section with the full license text or a link to it.

---

Generated on 2026-02-22.

