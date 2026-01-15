# SCADA Power Output Decomposition

## Quick Start

**Location:** `amos_team_resources/scada/decomposition/`

**Files:**
- `scada_power_decomposition.py` - Command-line script
- `scada_power_decomposition.ipynb` - Interactive notebook

**Run the script:**
```bash
# Average all turbines (default)
python scada_power_decomposition.py --turbine_id all

# Single turbine with custom patterns
python scada_power_decomposition.py --turbine_id 1 --patterns daily weekly
```

**Prerequisites:** Preprocessed data at `amos_team_resources/scada/preprocessing/scada_prepro.parquet`

---

## Overview

This pipeline performs **MSTL (Multiple Seasonal-Trend decomposition using LOESS)** on wind turbine power output data from the Kelmarsh wind farm. It decomposes the time series into trend, multiple seasonal components, and residuals.

## Data Processing Pipeline

### 1. Data Loading
- Loads preprocessed SCADA data (6 turbines, ~313k rows total)
- Uses parquet format for efficiency

### 2. Turbine Selection & Aggregation
- **Single turbine:** Analyze one turbine (1-6)
- **All turbines:** Average power output across all 6 turbines at each timestamp

### 3. Resampling
- Resamples to regular **10-minute intervals**
- Aggregation method: mean

### 4. Gap Handling
- Identifies gaps in the time series (largest gap: ~22 hours)
- Interpolates missing values using time-based interpolation
- ~417 values interpolated (0.79% of data)

### 5. Outlier Detection
- Optional capping using std deviation + percentile method
- Default threshold: 20 standard deviations

---

## Decomposition Results

The MSTL decomposition extracts the following components:

| Component | Period (intervals) | Variance Explained |
|-----------|-------------------|-------------------|
| Trend | - | 14.75% |
| Daily | 144 (24h) | 3.66% |
| Weekly | 1008 (7 days) | 10.44% |
| Monthly | 4320 (30 days) | 15.54% |
| Residual | - | 47.87% |

**Combined seasonal components:** 29.64% of total variance

---

## Output Visualizations

### Raw Data Before Decomposition

<img width="2400" height="750" alt="data_before_decomposition" src="https://github.com/user-attachments/assets/bb1cb015-78d1-4f83-bae1-efb59552f356" />

Shows the averaged power output across all turbines over the full year (2020), resampled to 10-minute intervals.

### Full Decomposition

<img width="1912" height="2224" alt="decomposition_all_turbines_average" src="https://github.com/user-attachments/assets/95529c26-018e-474c-9f98-c710b2df336e" />

MSTL decomposition showing:
- Original signal
- Trend component
- Daily seasonal pattern (144 intervals = 24 hours)
- Weekly seasonal pattern (1008 intervals = 7 days)
- Monthly seasonal pattern (4320 intervals = 30 days)
- Residual

### 14-Day Zoom

<img width="1912" height="2245" alt="patterns_14days" src="https://github.com/user-attachments/assets/3c8078d2-8eb9-4c8b-9efa-fbba6c84941e" />

Zoomed view of the first 14 days to better visualize the daily and weekly patterns.

---

## Output Files

| File | Description |
|------|-------------|
| `decomposition_all_turbines_average.parquet` | Decomposed data with all components |
| `decomposition_all_turbines_average.json` | Metadata and variance analysis |
| `output_images/*.png` | Visualization plots |

---

## Configuration Options

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--turbine_id` | `all` | Turbine to analyze ('all' or '1'-'6') |
| `--patterns` | `daily weekly monthly` | Seasonal patterns to extract |
| `--use_robust` | `False` | Use robust MSTL (outlier resistant) |
| `--cap_outliers` | `False` | Enable outlier capping |
| `--interpolation_limit` | `None` | Max gap to interpolate (minutes) |
