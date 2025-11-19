# EIA Refinery Yield Data Preprocessing

## Overview
Preprocessing pipeline for EIA refinery yield data (2006+) to prepare time series data for machine learning models (XGBoost, Random Forest, LSTM).

**⚠️ Important Note**: This dataset has significant limitations for traditional time series forecasting due to sparse temporal coverage and inconsistent product reporting.

## Quick Start
- Data automatically loaded from: `amos_team_resources/eia/exploration/data/raw/v2_petroleum_pnp_refp2_data_*/merged.json`
- Run all cells sequentially
- Output saved to: `amos_team_resources/eia/preprocessing/data/`

## Dataset Limitations for Forecasting

### Why This Data Is Challenging:
1. **Discontinuous Time Series**: Data only available for Sep-Dec each year (4 months), with 8-month gaps between reporting periods
   - Makes lag features unreliable (lag_1 from December → September = 8-month gap)
   - Rolling statistics require consecutive data points
   - LSTM models expect continuous sequences

2. **Sparse Product Coverage**: Not all products produced in all areas/months
   - Creates excessive NaN values when adding lag_12 (year-over-year) at product level
   - Product availability inconsistent across years
   - ~943 missing values (2.05%) in target variable

3. **Lag/Rolling Features Don't Work**:
   - lag_1, lag_2, lag_3: Mostly NaN due to gaps
   - lag_12: Useful for year-over-year but creates NaN for sparse products
   - Rolling windows: Insufficient consecutive data

### Potential Solutions:
- **Aggregate to area level** (duoarea only, not product-level) → Eliminates sparse product issue but still has gap problem
- **Use categorical features only** (no lag/rolling) → What this notebook does
- **Predict only specific months** (e.g., December) using previous Decembers

---

## What This Notebook Does

### 1. Data Loading & Type Conversion
- Loads JSON data from most recent EIA extraction
- Converts `period` to datetime
- Converts `value` to numeric (production in MBBL)
- **Result**: 100,000 raw records

### 2. Data Quality Investigation
**Explores**:
- Temporal coverage patterns (which months have data)
- Product completeness (how consistently products are reported)
- Value distribution and outliers
- Negative values (legitimate net consumption, kept)
- NUS aggregate verification (NUS = sum of PADDs R10-R50)

**Key findings**:
- Only Sep-Dec months available (76 months over 19 years)
- 16 duoareas, 56 products
- Negative values are legitimate (net consumption)
- NUS is aggregate → excluded to avoid data leakage

### 3. Filtering & Preparation
**Filters applied**:
- Units: MBBL only (monthly production)
- Exclude NUS (National aggregate to prevent leakage)
- Select essential columns: period, duoarea, product, value
- Sort chronologically

**Functions used**:
- `filter_to_mbbl_and_exclude_aggregates()`
- `select_time_series_columns()`
- `sort_by_datetime()`

**Result**: 45,999 records, 15 duoareas, 56 products

### 4. Feature Engineering
**Time features** (no lag/rolling due to data sparsity):
- `year`: 2006-2025 (trend)
- `month`: 9-12 (seasonality indicator)
- `month_sin`, `month_cos`: Cyclical encoding for seasonality

**Functions used**:
- `add_calendar_features()`
- `add_cyclical_month_encoding()`

**Why no lag features**: Would create 18-20% NaN due to gaps and sparse products

### 5. Categorical Encoding
**One-hot encoding** for categorical features:
- `duoarea`: 15 binary columns (duoarea_R10, duoarea_R20, ...)
- `product`: 56 binary columns (product_EP00, product_EPD0, ...)

**Rationale**: One-hot encoding works for both tree models and neural networks with this cardinality (15 + 56 = 71 columns is acceptable with 45k rows)

**Alternative considered**: Binary encoding (10 columns) or label encoding (tree-only)

### 6. Data Type Validation
Ensures correct types:
- datetime64[ns]: period
- float64: value, month_sin, month_cos
- int32: year, month
- uint8: one-hot encoded features

### 7. Feature Scaling (Optional)
Creates scaled version for neural networks:
- `year_scaled`: MinMax scaled (0-1)
- `month_sin`, `month_cos`: Already scaled ([-1, 1])
- One-hot features: Already scaled ([0, 1])

**Note**: Tree models (XGBoost, Random Forest) don't need scaling

### 8. Missing Value Handling
- Target variable (`value`): 943 NaN (2.05%)
- **Decision**: Drop rows with missing target (can't train on unknown values)
- **Result**: 45,056 clean rows

**Function used**: `remove_missing_target_values()`

### 9. Data Quality Validation
Comprehensive checks using `validate_eia_data_quality()`:
- Missing values
- Infinite values
- Data types
- Timestamp validity
- Target distribution
- Duplicates
- Memory usage

### 10. Save Model-Specific Datasets

**Two optimized datasets created**:

#### Dataset 1: Tree-Based Models (`refinery_yield_tree.parquet`)
- **Features**: year, month, one-hot encoded duoarea/product
- **Use for**: XGBoost, Random Forest, LightGBM, CatBoost
- **No scaling** (trees work with raw values)

#### Dataset 2: LSTM/Neural Networks (`refinery_yield_lstm.parquet`)
- **Features**: year_scaled, month_sin, month_cos, one-hot encoded duoarea/product
- **Use for**: LSTM, GRU, MLP, Linear Models
- **Scaled features** for better convergence

---

## Output Files
- `refinery_yield_tree.parquet` - For XGBoost, Random Forest (~45k rows)
- `refinery_yield_lstm.parquet` - For LSTM, Neural Networks (~45k rows)
- `preprocessing_metadata.json` - Dataset documentation

---

## Model Expectations

### What Models Can Learn (Without Lag Features):
- **Seasonal patterns**: December typically produces more than September
- **Area patterns**: R30 (Gulf Coast) produces more than R40 (Rocky Mountain)
- **Product patterns**: Some products consistently high/low production
- **Categorical interactions**: R30 + EPJKC in December has typical production range
- **Year trends**: Overall production increasing/decreasing over time

### What Models Cannot Learn:
- Recent momentum (no lag_1, lag_2)
- Year-over-year growth (no lag_12 at product level)
- Within-season trends (no rolling windows)
- Sequential dependencies (gaps prevent this)

### Recommended Approach:
- Use **XGBoost/LightGBM** with categorical features
- Model learns "typical production" for each area+product+month combination
- Performance will be reasonable but not optimal due to lack of historical features

---

## Reusable Functions (RTDIP-Ready)

All preprocessing functions designed for potential RTDIP integration:

- `filter_to_mbbl_and_exclude_aggregates()` - Filter units and remove aggregates
- `select_time_series_columns()` - Select essential columns
- `add_calendar_features()` - Add year, month from datetime
- `add_cyclical_month_encoding()` - Add sin/cos month encoding
- `one_hot_encode_categorical_features()` - One-hot encode categoricals
- `sort_by_datetime()` - Sort by timestamp
- `validate_eia_data_quality()` - Comprehensive data quality checks
- `remove_missing_target_values()` - Drop rows with missing targets

---

## Notes
- **Data period**: 2006-2025
- **Units**: MBBL (thousand barrels per month)
- **Negative values**: Kept (represent net consumption)
- **NUS excluded**: National aggregate excluded to prevent data leakage
- **Missing products**: Some duoarea-product combinations sparse/inconsistent
- **Temporal coverage**: Only Sep-Dec months, 4 months per year