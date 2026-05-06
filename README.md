# ATMS596-IL3DMESO

## Overview
Five-year climatological analysis of boundary layer height (BLH) across Illinois using HRRR model output and KILX radiosonde observations.

## Repository Structure
-  Fetching_Data.ipynb    # Downloads HRRR data from AWS
- BLH_Analysis.ipynb      # KILX radiosondes via SounderPy, validation, climatology analysis, and figure generation
- results/                # Output CSVs and figures

## Data
- **HRRR**: AWS HRRR archive (https://registry.opendata.aws/noaa-hrrr-pds/)
- **Radiosondes**: University of Wyoming sounding archive via SounderPy (Gillett 2025)
- **Illinois boundary**: ISGS Clearinghouse (https://clearinghouse.isgs.illinois.edu/data/reference/illinois-state-boundary)

## Requirements
- python >= 3.11
- xarray
- numpy
- pandas
- matplotlib
- metpy
- sounderpy
- scipy
- Herbie
- dask
- glob
- cartopy

## Contact
Delilah Smithey — smithey2@illinois.edu — University of Illinois Urbana-Champaign
