## Overview
This document tracks all new modules added by our team to the RTDIP SDK core repository.

**Changes were made to the following subfolders / files:**
* SDK components (covered in detail on this page) ---------- src/sdk/python/rtdip_sdk/pipelines/ 
* SDK component tests ---------------------------------------- tests/sdk/rtdip_sdk/pipelines 
* SDK component documentation ---------------------------- docs/sdk/code-reference/pipelines 
* Documentation linking --------------------------------------- mkdocs.yml 
* Environment changes ---------------------------------------- environment.yml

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
- NOTE: The spark version of this component was already part of the repository at `src/sdk/python/rtdip_sdk/pipelines/transformers/spark/machine_learning/one_hot_encoding.py`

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

#### CatBoost TimeSeries (`catboost_timeseries_refactored.py`)
- Gradient boosting for time series with feature engineering.

#### Prophet (`prophet.py`)
- Time series forecasting with meta's model prophet.

### Interface Addition

#### MachineLearningInterface
- **Location:** `src/sdk/python/rtdip_sdk/pipelines/forecasting/interfaces.py`
- **Purpose:** Base interface for all machine learning forecasting components

### Helper Script Addition

#### Prediction Evaluation 
- **Location:** `src/sdk/python/rtdip_sdk/pipelines/forecasting/prediction_evaluation.py`
- **Purpose:** Contains importable functions for evaluating ML predictions by calculating various metrics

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

## Anomaly Detection

**Location:**
```
src/sdk/python/rtdip_sdk/pipelines/anomaly_detection/
```

### Spark Interface

**Location:**
```
src/sdk/python/rtdip_sdk/pipelines/anomaly_detection/spark/
```
### IQR Anomaly Detection

**Location:**
```
src/sdk/python/rtdip_sdk/pipelines/anomaly_detection/spark/iqr/
```

#### Components

- **IQR Anomaly Detection** (`iqr_anomaly_detection.py`)  
  Statistical anomaly detection using Interquartile Range (IQR) thresholds, supporting global and rolling-window detection on time series data.

- **Decomposition IQR Anomaly Detection** (`decomposition_iqr_anomaly_detection.py`)  
  Applies IQR anomaly detection on decomposed time series components (e.g. residuals) for improved sensitivity.

#### Interface Addition

**IQR Configuration Interface**

**Location:**
```
src/sdk/python/rtdip_sdk/pipelines/anomaly_detection/spark/iqr/interfaces.py
```

Defines configuration parameters for IQR-based anomaly detection components.

### MAD Anomaly Detection

**Location:**
```
src/sdk/python/rtdip_sdk/pipelines/anomaly_detection/spark/mad/
```

#### Components

- **MAD Anomaly Detection** (`mad_anomaly_detection.py`)  
  Introduces MAD-based anomaly detection classes, including support for decomposition-based detection.


#### Interface Addition

**MAD Scorer Interface**

**Location:**
```
src/sdk/python/rtdip_sdk/pipelines/anomaly_detection/spark/mad/interfaces.py
```
Defines the MAD scorer interface used by detection components.



## Data Sources - Python Interface

**Location:** `src/sdk/python/rtdip_sdk/pipelines/sources/python/`

#### Azure Blob Source (`azure_blob.py`)
- Reads parquet files from Azure Blob Storage without requiring Apache Spark, returning Polars LazyFrames or DataFrames.

## Visualization - Matplotlib & Plotly

**Location:** `src\sdk\python\rtdip_sdk\pipelines\visualization`

#### Visualization Configuration (src\sdk\python\rtdip_sdk\pipelines\visualization\config.py)
- Defines standardized colors, styles, figure sizes, and metric formats to ensure consistent visualizations across all components.

#### Utility Functions (src\sdk\python\rtdip_sdk\pipelines\visualization\utils.py)
- Provides reusable helper functions for plot setup, saving, formatting axes, data preparation, and common visualization tasks.

#### Data Validation (src\sdk\python\rtdip_sdk\pipelines\visualization\validation.py) 
- Handles column aliasing, input validation, type coercion, and descriptive error messages for visualization data preparation.


### Matplotlib 

**Location:** `src\sdk\python\rtdip_sdk\pipelines\visualization\matplotlib` 

#### Anomaly Detection Plot (src\sdk\python\rtdip_sdk\pipelines\visualization\matplotlib\anomaly_detection.py)
- matplotlib-based visualization component that plots time series sensor data with detected anomalies highlighted as markers, offering hover tooltips and exportable HTML or static image outputs.

#### Model Comparison (src\sdk\python\rtdip_sdk\pipelines\visualization\matplotlib\comparison.py)
- Creates bar charts, leaderboards, overlay plots, and distribution comparisons for evaluating multiple forecasting models.

#### Time Series Decomposition (src\sdk\python\rtdip_sdk\pipelines\visualization\matplotlib\decomposition.py)
- Generates multi-panel plots showing original signal, trend, seasonal components, and residuals from STL/MSTL decomposition.

#### Forecasting Plots (src\sdk\python\rtdip_sdk\pipelines\visualization\matplotlib\forecasting.py)
- Produces forecast visualizations with confidence intervals, residual analysis, scatter plots, and comprehensive dashboards.

### Plotly

**Location:** `src\sdk\python\rtdip_sdk\pipelines\visualization\plotly` 

#### Anomaly Detection 
- Plotly-based visualization component that plots time series sensor data with detected anomalies highlighted as markers, offering hover tooltips and exportable HTML or static image outputs.

#### Model Comparison (src\sdk\python\rtdip_sdk\pipelines\visualization\plotly\comparison.py)
- Builds interactive bar charts, model overlays, and forecast distribution box plots for comparing model performance.

#### Decomposition (src\sdk\python\rtdip_sdk\pipelines\visualization\plotly\decomposition.py)
- Renders interactive decomposition plots with linked zoom, range sliders, and statistical dashboards showing variance analysis.

#### Forecasting (src\sdk\python\rtdip_sdk\pipelines\visualization\plotly\forecasting.py)
- Generates interactive forecast plots with confidence intervals, residual analysis, and scatter plots with hover details.

### Interface Addition

#### Interfaces (src\sdk\python\rtdip_sdk\pipelines\visualization\interfaces.py)
- Defines abstract base classes for visualization components. Ensures consistent APIs across Matplotlib and Plotly implementations.

