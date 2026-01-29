# Sytemarchitecture Refactored 

This is a refactor of the original System Architecture delivered during sprint 02 in regards to issue items [#46](https://github.com/amosproj/amos2025ws03-rtdip-timeseries-forecasting/issues/46) and [#89](https://github.com/amosproj/amos2025ws03-rtdip-timeseries-forecasting/issues/89). 

This refactor contains the components currently used in the development scope of this project.

## Components

<img width="451" height="601" alt="Components drawio" src="https://github.com/user-attachments/assets/6cf814c5-9594-4ac6-90f5-e9021eac6adf" />

**DataSource**  
A mock component that simulates loading data from real RTDIP sources such as Azure Delta tables, Blob Storage, or other cloud providers.

**PandaPreProcess**  
A component that collects all Pandas-based preprocessing steps, including cleaning, feature engineering, timestamp handling, encoding, and outlier detection.

**ForecastingModel**  
A component that groups all forecasting model implementations. In this project it wraps the AutoGluon time-series predictor for training and inference.

**Decomposition**
A component that performs time series decomposition to extract trend, seasonal, and residual components. Supports STL Decomposition, MSTL Decomposition and Automated period calculation.

**AnomalyDetection**
A component that identifies anomalies in time series data using statistical methods. Implements the MAD (Median Absolute Deviation) approach with configurable scoring strategies.

**Visualization**  
A component that takes the model predictions and produces plots or charts for evaluation.

## Interfaces

<img width="1081" height="391" alt="Interfaces drawio" src="https://github.com/user-attachments/assets/241b75a9-eb48-4d03-b9de-72e3086d7a09" />

**PipelineComponentInterface**  
This is the base interface for all pipeline components. It defines the common metadata each component must expose: system_type(), required libraries(), and settings().

**MachineLearningInterface**  
Specialized interface for all machine-learning components. It defines the methods train() and predict() that every forecasting model must implement.

**PandasDataManipulationInterface**  
Specialized interface for all Pandas-based preprocessing components. It defines the apply() method used to transform a DataFrame.

**DecompositionInterface**
Specialized interface for time series decomposition components. It defines the decompose() method that returns trend, seasonal, and residual components.

**AnomalyDetectionInterface**
Specialized interface for anomaly detection components. It defines the detect() method that returns a DataFrame with anomaly flags.

**ForecastingModel**
This is an abstraction layer that groups all forecasting model implementations (for example AutoGluon). It represents the generic forecasting component used in the pipeline, independent of the concrete underlying model class.

**PreProcessStep**
This is an abstraction layer that groups all individual preprocessing steps implemented in the project. It provides a unified preprocessing component, regardless of how many concrete preprocess functions or classes exist internally.

## Anomaly Detection

### MAD Anomaly Detection

<img width="941" height="531" alt="image" src="https://github.com/user-attachments/assets/e805674c-77cd-4636-b7d2-fb1998dd87ed" />

The design separates **pipeline-facing components** from **internal algorithm strategies**.

`AnomalyDetectionInterface` extends `PipelineComponentBaseInterface` and therefore defines the **pipeline-facing contract** for anomaly detection components.  

`MadAnomalyDetection` is one **concrete implementation** of this pipeline component contract shown in the diagram. 

The remaining elements serve different roles:

- `MadScorer` is a scoring strategy interface used by `MadAnomalyDetection` via composition.
  Implementations such as `MadGlobalScorer` and `MadRollingScorer` encapsulate alternative MAD-based scoring behaviors.

- `STLDecomposition` and `MSTLDecomposition` are **standalone pipeline components.**. Wrapper/adaptor logic is used so they can be consumed consistently by `MadAnomalyDetection`.

## Time Series Decomposition

<img width="402" height="302" alt="Decomp drawio" src="https://github.com/user-attachments/assets/f16d23be-4703-46ef-8b13-bf0e07a4de4e" />

**STLDecomposition**
Seasonal-Trend decomposition using LOESS. Separates a time series into trend, seasonal, and residual components for a single seasonal period.

**MSTLDecomposition**
Multiple Seasonal-Trend decomposition. Handles time series with multiple seasonal patterns (e.g., daily and weekly seasonality). Includes automated period calculation for automatic detection of seasonal periods.

Both implementations are available for Pandas and Spark backends.

## Data Manipulation
  
The design separates pipeline-facing components from cross-cutting validation concerns. PipelineComponentBaseInterface is the root interface for all pipeline components, defining system type, library dependencies, and settings. Three specialized interfaces extend this base:

- DataManipulationBaseInterface defines filter_data() for Spark-based data transformation.
- PandasDataManipulationBaseInterface defines apply() for Pandas-based local processing.
- MonitoringBaseInterface defines check() for data quality validation.

Spark Data Manipulation classes (KSigmaAnomalyDetection, MissingValueImputation, FlatlineFilter, etc.) are concrete implementations of DataManipulationBaseInterface for distributed filtering.

NormalizationBaseClass is an abstract base class using the template method pattern. Subclasses (NormalizationMean, NormalizationMinMax, NormalizationZScore) provide specific normalization algorithms.

Pandas Data Manipulation classes (MADOutlierDetection, DatetimeFeatures, etc.) are concrete implementations of PandasDataManipulationBaseInterface for single-machine processing.

Monitoring classes (FlatlineDetection, CheckValueRanges, etc.) are concrete implementations of MonitoringBaseInterface that return quality check results rather than filtered data.

## General Forecasting Sequence

<img width="579" height="401" alt="sequence drawio" src="https://github.com/user-attachments/assets/57f1ba47-adfa-46da-9bc8-fa18bab85d6d" />

This sequence diagram shows the execution flow of the RTDIP-style forecasting pipeline.

A wrapper script orchestrates the entire pipeline. It first calls the DataSource component to load the raw dataset using load_data(). The DataSource returns a raw dataframe to the wrapper script.

The wrapper script then sends this raw dataframe to the PreProcessStep component by calling apply(raw_df). The preprocessing component returns a cleaned and transformed dataframe.

Next, the wrapper script calls the ForecastingModel component. It passes the preprocessed dataframe to train(train_df). After training, it calls predict(predict_df) to obtain the forecast results. The model returns the predictions to the wrapper.

Finally, the wrapper script calls the Visualization component through visualize(predictions). The visualization component generates plots and returns them to the wrapper script.

The components never call each other directly. All communication is coordinated by the wrapper script. The data flows through the pipeline in the order: DataSource -> PreProcessStep -> ForecastingModel -> Visualization.

*Note: Some steps (eg. loading the data from azure) were not included in the wrapper demo script.*