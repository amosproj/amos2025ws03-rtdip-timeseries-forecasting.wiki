# Sytemarchitecture Refactored 

This is a refactor of the original System Architecture delivered during sprint 02. 

This refactor contains the components currently used in the development scope of this project.

## Components

<img width="451" height="601" alt="Components drawio" src="https://github.com/user-attachments/assets/6cf814c5-9594-4ac6-90f5-e9021eac6adf" />

**DataSource**  
A mock component that simulates loading data from real RTDIP sources such as Azure Delta tables, Blob Storage, or other cloud providers.

**PandaPreProcess**  
A component that collects all Pandas-based preprocessing steps, including cleaning, feature engineering, timestamp handling, encoding, and outlier detection.

**ForecastingModel**  
A component that groups all forecasting model implementations. In this project it wraps the AutoGluon time-series predictor for training and inference.

**Visualization**  
A component that takes the model predictions and produces plots or charts for evaluation.

## Interfaces

<img width="522" height="402" alt="class" src="https://github.com/user-attachments/assets/345873bd-d326-40b9-b76b-91ded1d1c973" />

**PipelineComponentInterface**  
This is the base interface for all pipeline components. It defines the common metadata each component must expose: system_type(), required libraries(), and settings().

**MachineLearningInterface**  
Specialized interface for all machine-learning components. It defines the methods train() and predict() that every forecasting model must implement.

**PandasDataManipulationInterface**  
Specialized interface for all Pandas-based preprocessing components. It defines the apply() method used to transform a DataFrame.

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

## General Forecasting Sequence

<img width="579" height="401" alt="sequence drawio" src="https://github.com/user-attachments/assets/57f1ba47-adfa-46da-9bc8-fa18bab85d6d" />

This sequence diagram shows the execution flow of the RTDIP-style forecasting pipeline.

A wrapper script orchestrates the entire pipeline. It first calls the DataSource component to load the raw dataset using load_data(). The DataSource returns a raw dataframe to the wrapper script.

The wrapper script then sends this raw dataframe to the PreProcessStep component by calling apply(raw_df). The preprocessing component returns a cleaned and transformed dataframe.

Next, the wrapper script calls the ForecastingModel component. It passes the preprocessed dataframe to train(train_df). After training, it calls predict(predict_df) to obtain the forecast results. The model returns the predictions to the wrapper.

Finally, the wrapper script calls the Visualization component through visualize(predictions). The visualization component generates plots and returns them to the wrapper script.

The components never call each other directly. All communication is coordinated by the wrapper script. The data flows through the pipeline in the order: DataSource -> PreProcessStep -> ForecastingModel -> Visualization.

*Note: Some steps (eg. loading the data from azure) were not included in the wrapper demo script.*