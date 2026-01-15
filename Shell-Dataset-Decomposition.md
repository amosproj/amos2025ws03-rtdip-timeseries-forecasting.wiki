# Shell Sensor Time Series Decomposition

## Quick Start

**Location:** `amos_team_resources/shell/decomposition/`

**Files:**
- `decomposition_1min_resample_interpolated.py` - Command-line script
- `decomposition_1min_resample_interpolated.ipynb` - Interactive notebook

**Run the script:**
```bash
# Basic usage with daily and weekly patterns
python decomposition_1min_resample_interpolated.py --sensor "0SP116X5V:NXR.0"

# With outlier capping (RECOMMENDED - see data_before_decomposition image)
python decomposition_1min_resample_interpolated.py --sensor "0SP116X5V:NXR.0" --cap-outliers

# Only daily pattern
python decomposition_1min_resample_interpolated.py --sensor "0SP116X5V:NXR.0" --patterns daily
```

**Prerequisites:** Raw data at `amos_team_resources/shell/data/ShellData.parquet`

---

## Overview

This pipeline performs **MSTL (Multiple Seasonal-Trend decomposition using LOESS)** on Shell sensor data. It decomposes the time series into trend, seasonal components (daily/weekly), and residuals.

## Important: Outlier Removal

**The raw data contains extreme outliers that must be handled before decomposition.** As visible in the `data_before_decomposition.png` image, there are spike values that would otherwise distort the decomposition results.

Use the `--cap-outliers` flag to enable automatic outlier capping using a two-stage approach:
1. Identify values beyond 20 standard deviations
2. Cap those extreme values to 0.1st/99.9th percentiles

---

## Data Processing Pipeline

### 1. Data Loading
- Loads Shell sensor data from parquet file
- Filters to selected sensor (e.g., `0SP116X5V:NXR.0`)

### 2. Preprocessing
- Converts timestamps and values
- Removes invalid values (-1 markers, NaN)

### 3. Resampling
- Resamples to regular **1-minute intervals**
- Aggregation method: mean

### 4. Gap Handling
- Interpolates all missing values using time-based interpolation
- ~1,484 values interpolated (3.5% of data)

### 5. Outlier Capping
- Two-stage method: std deviation threshold + percentile capping
- Only caps truly extreme values (beyond 20 std)

---

## Decomposition Results

Analysis of sensor `0SP116X5V:NXR.0` over 29 days:

| Component | Period (intervals) | Variance Explained |
|-----------|-------------------|-------------------|
| Trend | - | 10.77% |
| Daily | 1440 (24h) | 4.77% |
| Weekly | 10080 (7 days) | 27.91% |
| Residual | - | 48.50% |

**Combined seasonal components:** 32.68% of total variance

---

## Output Visualizations

### Raw Data Before Decomposition

<img alt="data_before_decomposition" src="https://github.com/user-attachments/assets/ea3c389f-d2fa-454a-bcc1-ae13c9ea8a93" />

Shows the raw sensor data with visible outlier spikes. **This demonstrates why outlier removal is necessary** - extreme values would distort the decomposition.

### Interpolation Comparison

<img alt="interpolation_comparison" src="https://github.com/user-attachments/assets/7d8dba50-65ca-4b8c-9abb-acaf2e6a3228" />

Comparison showing the effect of time-based interpolation on gaps in the data.

### Full Decomposition

<img alt="decomposition_0SP116X5V_NXR 0_1min_full" src="https://github.com/user-attachments/assets/b64062ad-9df0-467f-90c8-56f2669e0572" />


MSTL decomposition showing:
- Original signal
- Trend component
- Daily seasonal pattern (1440 intervals = 24 hours)
- Weekly seasonal pattern (10080 intervals = 7 days)
- Residual

### 7-Day Zoom

<img alt="patterns_7days" src="https://github.com/user-attachments/assets/1ecd6b58-2ae1-4871-a7af-bfc79330a1a1" />

Zoomed view of 7 days to better visualize the daily patterns.

---

## Output Files

| File | Description |
|------|-------------|
| `decomposition_0SP116X5V_NXR.0_1min_full.parquet` | Decomposed data with all components |
| `decomposition_0SP116X5V_NXR.0_1min_full.json` | Metadata and variance analysis |
| `*.png` | Visualization plots |

---

## Configuration Options

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--sensor` | (required) | Sensor TagName to analyze |
| `--patterns` | `daily weekly` | Seasonal patterns to extract |
| `--cap-outliers` | `False` | Enable outlier capping (RECOMMENDED) |
| `--outlier-threshold` | `20.0` | Std deviations for outlier detection |
| `--robust` | `False` | Use robust MSTL mode |
