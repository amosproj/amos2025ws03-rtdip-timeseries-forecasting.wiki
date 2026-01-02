## Overview
This document tracks all new modules added by our team to the RTDIP SDK core repository.

---

## Data Manipulation - With Spark and Pandas Interface

**Location:** `src/sdk/python/rtdip_sdk/pipelines/data_quality/data_manipulation/pandas/` and `src/sdk/python/rtdip_sdk/pipelines/data_quality/data_manipulation/spark/`

### New Modules

#### Chronological Sort (`chronological_sort.py`)
- Sorts a DataFrame chronologically by a datetime column with support for grouped sorting.

#### Cyclical Encoding (`cyclical_encoding.py`)
- Applies sine/cosine transformation to periodic features.

#### Datetime Features (`datetime_features.py`)
- Extracts comprehensive datetime/time-based features from datetime columns.

#### Datetime String Conversion (`datetime_string_conversion.py`)
- Robust conversion of string timestamps to datetime with mixed format handling.

#### Lag Features (`lag_features.py`)
- Creates lag features from value columns with optional grouping.

#### MAD Outlier Detection (`mad_outlier_detection.py`)
- Detects and handles outliers using Median Absolute Deviation.

#### Mixed Type Separation (`mixed_type_separation.py`)
- Separates textual status values from numeric columns.

#### One-Hot Encoding (`one_hot_encoding.py`)
- Performs one-hot encoding on categorical columns.

#### Rolling Statistics (`rolling_statistics.py`)
- Computes rolling window statistics with optional grouping.

#### Drop empty columns (`drop_empty_columns.py`)
- Detects and drops columns that either consist of only None, NaN or one singular value.

#### Drop columns by NaN percentage (`drop_columns_by_NaN_percentage.py`)
- Detects and drops columns that consist of n% None or NaN.

#### Select columns by correlation (`select_columns_by_correlation.py`)
- Reduces a Dataframe to the columns that have a correlation value n with the target variable.

### Interface Addition

#### PandasDataManipulationBaseInterface
- **Location:** `src/sdk/python/rtdip_sdk/pipelines/data_quality/data_manipulation/interfaces.py`
- **Purpose:** Base interface for all Pandas-based data manipulation components

---

## Forecasting

**Location:** `src/sdk/python/rtdip_sdk/pipelines/forecasting/spark/`

### New Modules

#### AutoGluon TimeSeries (`autogluon_timeseries.py`)
- Automated ensemble time series forecasting using AutoGluon.

#### LSTM TimeSeries (`lstm_timeseries.py`)
- LSTM neural network for multivariate time series forecasting.

#### XGBoost TimeSeries (`xgboost_timeseries.py`)
- Gradient boosting for time series with feature engineering.

### Interface Addition

#### MachineLearningInterface
- **Location:** `src/sdk/python/rtdip_sdk/pipelines/forecasting/interfaces.py`
- **Purpose:** Base interface for all machine learning forecasting components

## Time Series Decomposition

**Location:** `src/sdk/python/rtdip_sdk/pipelines/decomposition/`

### Pandas Interface

**Location:** `src/sdk/python/rtdip_sdk/pipelines/decomposition/pandas/`

#### Classical Decomposition (`classical_decomposition.py`)
- Decomposes time series using classical moving average methods with additive or multiplicative models.

#### STL Decomposition (`stl_decomposition.py`)
- Seasonal-Trend decomposition using Loess for robust trend and seasonal component extraction.

#### MSTL Decomposition (`mstl_decomposition.py`)
- Multiple Seasonal-Trend decomposition for time series with multiple seasonal patterns.

#### Period Utilities (`period_utils.py`)
- Calculates seasonal periods automatically from sampling frequency for time series decomposition.

### Spark Interface

**Location:** `src/sdk/python/rtdip_sdk/pipelines/decomposition/spark/`

#### Classical Decomposition (`classical_decomposition.py`)
- Distributed classical decomposition using Spark for large-scale time series data.

#### STL Decomposition (`stl_decomposition.py`)
- Distributed STL decomposition with grouped time series support.

#### MSTL Decomposition (`mstl_decomposition.py`)
- Distributed MSTL decomposition for handling multiple seasonalities at scale.

### Interface Addition

#### PandasDecompositionBaseInterface
- **Location:** `src/sdk/python/rtdip_sdk/pipelines/decomposition/interfaces.py`
- **Purpose:** Base interface for all Pandas-based decomposition components

#### SparkDecompositionBaseInterface
- **Location:** `src/sdk/python/rtdip_sdk/pipelines/decomposition/interfaces.py`
- **Purpose:** Base interface for all Spark-based decomposition components

---

## Data Sources - Python Interface

**Location:** `src/sdk/python/rtdip_sdk/pipelines/sources/python/`

#### Azure Blob Source (`azure_blob.py`)
- Reads parquet files from Azure Blob Storage without requiring Apache Spark, returning Polars LazyFrames or DataFrames.