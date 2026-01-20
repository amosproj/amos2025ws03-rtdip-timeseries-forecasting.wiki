# User Documentation

## Overview

Guide for using RTDIP Forecasting Components to analyze and forecast Shell sensor data using machine learning models.

## Prerequisites

- Dev container built and running (VS Code Dev Containers)
- Conda environment activated: conda activate rtdip-sdk
- Azure credentials configured for data ingestion from Azure Blob Storage

## Build and Deploy Documentation

Build Process:
1. Clone Repository:
- `git clone https://github.com/amosproj/amos2025ws03-rtdip-timeseries-forecasting.git`  
- `cd amos2025ws03-rtdip-timeseries-forecasting`  

2. Build Dev Container:
- VS Code detects .devcontainer/devcontainer.json
- Click "Reopen in Container" when prompted
- Manual rebuild: Ctrl+Shift+P → "Dev Containers: Rebuild Container"

3. Activate Environment:
- `conda activate rtdip-sdk`

## Quick Start

### End-to-End Pipeline

- `cd amos_team_resources/shell`
- `python pipeline_shell_data.py`

This invokes the AMOS-added workflow:
1. Data Ingestion - Download data from Azure Blob Storage
2. Preprocessing - Outlier removal, data cleaning, feature extraction
3. Flat Sensor Detection - Identify sensors with minimal variation
4. Flat Sensor Filtering - Remove uninformative sensors
5. Model Training - Train AutoGluon ensemble
6. Model Optimization - Tag best model for deployment
7. Visualization - Generate forecast plots
Note: Decomposition and Anomaly Detection is still missing from the pipeline.


### Pipeline Options:
Full pipeline with data ingestion
- `export AZURE_ACCOUNT_URL="https://<placeholder>.blob.core.windows.net"`
- `export AZURE_CONTAINER_NAME="<placeholder>"`
- `export AZURE_SAS_TOKEN="?sv=..."`
- `python pipeline_shell_data.py --ingest-format parquet`


Skip specific steps (if data already exists)
- `python pipeline_shell_data.py --skip-ingestion`
- `python pipeline_shell_data.py --skip-preprocessing`
- `python pipeline_shell_data.py --skip-flat-detection`
- `python pipeline_shell_data.py --skip-flat-filtering`
- `python pipeline_shell_data.py --skip-training`
- `python pipeline_shell_data.py --skip-visualization`

Custom data paths
- `python pipeline_shell_data.py --raw-data data/ShellData.parquet --preprocessed-data output.parquet`

Use sample of data (for testing/memory-constrained systems)
- `python pipeline_shell_data.py --sample 0.1`

Use Plotly for interactive HTML visualizations
- `python pipeline_shell_data.py --use-plotly`

Customize flat sensor detection thresholds
- `python pipeline_shell_data.py --std-threshold 0.05 --unique-ratio-threshold 0.02`

Customize outlier detection
- `python pipeline_shell_data.py --n-sigma 5.0`

## Basic Workflow

1. Ingest data from Azure Blob Storage (Parquet format)
2. Preprocess data:
   - Separate text values from numeric Value column
   - Convert EventTime strings to datetime
   - One-hot encode Status column
   - Extract datetime features (day, week, weekday, month)
   - Handle missing values
   - Sort chronologically
   - Detect and handle outliers using MAD
 3. Detect flat sensors (sensors with minimal variation that provide no forecasting value)
 4. Filter flat sensors from the dataset
 5. Train models with 70/15/15 train/validation/test split
 6. Generate forecasts with confidence intervals (quantiles 0.1 and 0.9)
 7. Evaluate using MAE, RMSE, MAPE, MASE, SMAPE metrics
 8. Visualize results with Matplotlib (static PNG) or Plotly (interactive HTML)

### Training Scripts
Option A: AutoGluon Only (train_autogluon_shell.py)
- `cd amos_team_resources/shell/training`
- `python train_autogluon_shell.py`
Used by the main pipeline. Trains AutoGluon ensemble and saves the model.

Option B: Model Comparison (train_comparison.py)
- `cd amos_team_resources/shell/training`
- `python train_comparison.py`
Trains and compares AutoGluon, LSTM, and XGBoost. Generates comparison reports.


## Testing
Run all tests
- `pytest tests/ -v`
Run with coverage
- `pytest --cov=. --cov-report=xml:cov.xml tests/`
Run specific test modules
- `pytest tests/sdk/python/rtdip_sdk/pipelines/forecasting/ -v`

## SDK Integration
```python
from rtdip_sdk.pipelines.sources import PythonAzureBlobSource
from rtdip_sdk.pipelines.forecasting.spark import LSTMTimeSeries
from rtdip_sdk.pipelines.visualization.plotly.forecasting import ForecastPlotInteractive

- Data Ingestion
  source = PythonAzureBlobSource(
      account_url="https://<account>.blob.core.windows.net",
      container_name="<container>",
      credential="<sas_token>",
      file_pattern="*.parquet",
      combine_blobs=True,
      eager=True
  )
  df = source.read_batch()

- LSTM Model
  lstm = LSTMTimeSeries(
      prediction_length=24,
      lookback_window=72,
      lstm_units=48,
      num_lstm_layers=2,
      embedding_dim=8
  )
  lstm.train(train_spark_df)
  predictions = lstm.predict(test_spark_df)
  metrics = lstm.evaluate(test_spark_df)

- Visualization
  plot = ForecastPlotInteractive(
      historical_data=historical_df,
      forecast_data=forecast_df,
      sensor_id="TAG_001"
  )
  plot.plot()
  plot.save("forecast.html")
  ```
