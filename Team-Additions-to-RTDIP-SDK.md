## Overview
This document tracks all new modules added by our team to the RTDIP SDK core repository.

---

## Data Manipulation - Pandas Interface

**Location:** `src/sdk/python/rtdip_sdk/pipelines/data_quality/data_manipulation/pandas/`

### New Modules

#### Chronological Sort (`chronological_sort.py`)
Sorts a DataFrame chronologically by a datetime column with support for grouped sorting.

#### Cyclical Encoding (`cyclical_encoding.py`)
Applies sine/cosine transformation to periodic features.

#### Datetime Features (`datetime_features.py`)
Extracts comprehensive datetime/time-based features from datetime columns.

#### Datetime String Conversion (`datetime_string_conversion.py`)
Robust conversion of string timestamps to datetime with mixed format handling.

#### Lag Features (`lag_features.py`)
Creates lag features from value columns with optional grouping.

#### MAD Outlier Detection (`mad_outlier_detection.py`)
Detects and handles outliers using Median Absolute Deviation.

#### Mixed Type Separation (`mixed_type_separation.py`)
Separates textual status values from numeric columns.

#### One-Hot Encoding (`one_hot_encoding.py`)
Performs one-hot encoding on categorical columns.

#### Rolling Statistics (`rolling_statistics.py`)
Computes rolling window statistics with optional grouping.

### Interface Addition

**New Interface:** `PandasDataManipulationBaseInterface`
- **Location:** `src/sdk/python/rtdip_sdk/pipelines/data_quality/data_manipulation/interfaces.py`
- **Purpose:** Base interface for all Pandas-based data manipulation components

---

## Forecasting - Deep Learning & AutoML Modules

**Location:** `src/sdk/python/rtdip_sdk/pipelines/forecasting/spark/`

### New Modules

#### AutoGluon TimeSeries (`autogluon_timeseries.py`)
Automated ensemble time series forecasting using AutoGluon.

#### LSTM TimeSeries (`lstm_timeseries.py`)
LSTM neural network for multivariate time series forecasting.

#### XGBoost TimeSeries (`xgboost_timeseries.py`)
Gradient boosting for time series with feature engineering.

### Interface Addition

**New Interface:** `MachineLearningInterface`
- **Location:** `src/sdk/python/rtdip_sdk/pipelines/forecasting/interfaces.py`
- **Purpose:** Base interface for all machine learning forecasting components