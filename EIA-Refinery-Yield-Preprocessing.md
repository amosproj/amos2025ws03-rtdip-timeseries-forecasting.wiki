# EIA Refinery Yield Data Preprocessing

## Overview
Preprocessing pipeline for EIA refinery yield data (2006+) to prepare for forecasting models. 

**Important Note**: This dataset is **not well-suited for traditional time series forecasting** methods (LSTM, ARIMA) due to severe data limitations.

## Quick Start
- Data automatically loaded from: `amos_team_resources/eia/exploration/data/raw/v2_petroleum_pnp_refp2_data_*/merged.json`
- Run all cells sequentially
- Output: `amos_team_resources/eia/preprocessing/data/processed_refinery_yield.csv`

---

## Why This Data Is NOT Suitable for Traditional Time Series Forecasting

### 1. **Discontinuous Time Series**
- Data only available for **Sep-Dec each year** (4 months)
- **8-month gaps** between December and September
- Traditional lag features (lag_1, lag_2, lag_3) are mostly NaN due to gaps
- LSTM expects continuous sequences → fails with these gaps

### 2. **Sparse Product Coverage**
- Not all products produced in all duoareas/months
- Many duoarea × product combinations have inconsistent reporting
- Adding lag_12 (year-over-year) creates **excessive NaN** at product-level granularity
- Example: Product EPPMF appears in only 1-2 months in some areas

### 3. **Lag & Rolling Features Don't Work**
- **lag_1 to lag_8**: Mostly NaN (Sep has no Aug data, Oct has no Sep-1 month ago due to gap pattern)
- **lag_12**: Would work BUT creates huge number of NaN`s due to sparse products
- **Rolling windows**: Need consecutive data → not available

### 4. **Potential Workarounds (Not Implemented)**
- **Aggregate to duoarea only** (not duoarea × product): Fixes sparse product issue but still has 8-month gap problem
- **Use only Dec → Dec predictions**: Only predict December using previous Decembers (very limited use case)
- **LSTM with gaps**: Not feasible - LSTMs need continuous sequences

### Decision Made:
**No lag/rolling features → Use boosting models with categorical features + time only**

---

## What This Notebook Does

### 1. Data Loading & Type Conversion
- Loads JSON data from most recent EIA extraction
- Converts `period` to datetime
- Converts `value` to numeric (production in MBBL - thousand barrels)
- **Result**: 100,000 raw records

### 2. Data Quality Investigation
**Explores**:
- Temporal coverage (which months have data)
- Product completeness per duoarea
- Value distribution and outliers
- Negative values investigation (legitimate net consumption)
- NUS aggregate verification

**Key findings**:
- Only Sep-Dec available (76 months over 19 years)
- 16 duoareas, 56 products
- ~2% missing values in target
- Negative values are legitimate → kept
- NUS = sum of PADDs → excluded to prevent data leakage

### 3. Filtering & Preparation
**Functions used**:
- `filter_to_mbbl_and_exclude_aggregates()` - Filter to MBBL units, exclude NUS
- `select_time_series_columns()` - Keep only: period, duoarea, product, value
- `sort_by_datetime()` - Sort chronologically

**Result**: 45,999 records, 15 duoareas, 56 products

### 4. Feature Engineering (No Lag/Rolling Features!)

**Time features added**:
- `year`: 2006-2025 (captures long-term trend)
- `month_sin`, `month_cos`: Cyclical encoding of month (captures seasonality)
- **Note**: Raw `month` column **dropped** before saving (use cyclical encoding instead)

**Functions used**:
- `add_calendar_features()` - Adds year, month
- `add_cyclical_month_encoding()` - Adds month_sin, month_cos

**NOT added** (would create too many NaN):
- ❌ lag_1, lag_2, lag_3, lag_6, lag_12
- ❌ rolling_mean, rolling_std, etc.

### 5. Categorical Encoding

**One-hot encoding** applied:
- `duoarea`: 15 binary columns (duoarea_R10, duoarea_R20, ...)
- `product`: 56 binary columns (product_EP00, product_EPD0, ...)
- **Total**: 71 one-hot columns

**Function used**: `one_hot_encode()`

**Alternative if memory issues**: Use label encoding instead (2 columns vs 71)

### 6. Data Type Validation
- datetime64[ns]: period
- float64: value, month_sin, month_cos
- int32: year
- bool: one-hot encoded features

### 7. Missing Value Handling
- Only missing values: `value` column (943 rows, 2.05%)
- **Decision**: Drop rows with missing target
- **Result**: 45,056 clean rows (lost only 2%)

### 8. Data Quality Validation
Comprehensive checks using `validate_eia_data_quality()`:
- ✓ No missing values
- ✓ No infinite values
- ✓ All timestamps valid
- ✓ No duplicates
- ✓ Data ready for modeling

### 9. Save Output
**Single file saved**: `processed_refinery_yield.csv`
- 45,056 rows × 76 columns
- ~20 MB

**Features**:
- period, value (target)
- year, month_sin, month_cos (time features)
- 15 duoarea one-hot columns
- 56 product one-hot columns

---

## What Models Can Learn (Without Lag Features)

Since there are **no lag/rolling features**, models learn from:

### ✅ What Boosting Models CAN Learn:
1. **Seasonal patterns**: December typically higher production than September
2. **Area patterns**: R30 (Gulf Coast) produces more than R40 (Rocky Mountain)
3. **Product patterns**: Some products consistently high/low
4. **Categorical interactions**: R30 + EPJKC in December → typical range
5. **Long-term trends**: Production increasing/decreasing over years

### ❌ What Models CANNOT Learn:
1. Recent momentum (no lag_1, lag_2)
2. Year-over-year growth (no lag_12)
3. Within-season trends (no rolling windows)
4. Sequential dependencies

### Expected Performance:
- **Reasonable** accuracy for predicting "typical production" for each area+product+month
- **Not optimal** - lacks historical context that lag features would provide
- Better than baseline, but limited by data structure

---

## Recommended Models

### Use: Boosting Models
- Work well with categorical features
- Don't require continuous time series
- Can learn from area×product×month patterns

### Don't Use: LSTM/Sequential Models
- Requires continuous sequences
- 8-month gaps break temporal flow
- Would need complex preprocessing
- Not worth the effort for this data

---

## Output Files
- `processed_refinery_yield.csv` - Final preprocessed dataset (45k rows, 76 cols)
- `preprocessing_metadata.json` - Dataset documentation

---

## Reusable Functions (RTDIP-Ready)

All preprocessing functions designed for potential RTDIP integration:

- `filter_to_mbbl_and_exclude_aggregates()` - Filter units and remove aggregates
- `select_time_series_columns()` - Select essential columns
- `add_calendar_features()` - Add year, month from datetime
- `add_cyclical_month_encoding()` - Add sin/cos month encoding
- `one_hot_encode()` - One-hot encode categorical column
- `sort_by_datetime()` - Sort by timestamp
- `validate_eia_data_quality()` - Comprehensive data quality checks

**Note**: Lag/rolling functions are defined but **not used** in final output due to data sparsity.

---

## Notes
- **Data period**: 2006-2025
- **Temporal coverage**: Sep-Dec only (4 months/year)
- **Units**: MBBL (thousand barrels per month)
- **Negative values**: Kept (represent net consumption)
- **NUS excluded**: National aggregate excluded to prevent data leakage
- **No lag/rolling features**: Would create huge number of NaN`s
- **Model type**: Optimized for boosting, NOT for LSTM