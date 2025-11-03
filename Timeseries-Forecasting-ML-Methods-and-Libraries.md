# Summary of ML Methods for TS Forecasting
For further detail and explanations please read the according sources (mainly the documentation from skforecast)

https://skforecast.org/0.18.0/introduction-forecasting/introduction-forecasting.html

https://tsfresh.readthedocs.io/en/latest/


## Single-step forecasting
In single step forecasting, n consecutive steps of the time series are used as input to predict step n+1.

<img width="3762" alt="Bild1" src="https://github.com/user-attachments/assets/b1bc3798-dfe4-4025-bbc2-bf9db00c7821" />

## Recursive multi-step forecasting
Recursive multi-step forecasting predicts not only the next step, but an entire interval. The input is always the same length (i.e., the same number of steps). The prediction of the first step works in exactly the same way as in single-step forecasting. From the second step onwards, the model's own predictions are used to predict further steps. If we had [T1 - T5] -> P6 for the first prediction, then [T2 - P6] -> P7 applies for the second prediction, and so on.

Recursive multi-step forecasting requires only one model.

<img width="5270"  alt="Bild2" src="https://github.com/user-attachments/assets/ada164fb-7d58-4ed1-8050-85c1ce047d9e" />

## Direct multi-step forecasting
In direct multi-step forecasting, a different model is trained for each step. Let's assume we train our model to forecast time series that have a length of n. Overall, we want to predict the next 3 steps of the time series. Then we need a total of 3 models, one that predicts step n+1, one that predicts step n+2, and one that predicts step n+3. All 3 models receive the same input data for their predictions. The predictions of the models are independent of each other. 

<img width="5270" alt="Bild3" src="https://github.com/user-attachments/assets/d3c18cb0-efbd-4672-a90c-60ebceb2e344" />

## Feature-based time series predictions
Features can also be derived from a time series. Let's assume, for example, that we have a data set consisting of data recorded by an accelerometer. This data set would contain the current acceleration for each moment recorded. Features such as average acceleration, maximum acceleration, etc. can then be calculated from this time series. 

<img width="4400" alt="Bild4" src="https://github.com/user-attachments/assets/7459208c-e497-4be0-9d9e-bf0756235251" />

These features can then be used to train a machine learning model. Forecasting becomes rather difficult with this approach, but time series classification, on the other hand, is very feasible.

<img width="3115" alt="Bild5" src="https://github.com/user-attachments/assets/6e031cc9-b20f-41be-b3e8-addfa09bb2fe" />

# Machine Learning and Preprocessing Libraries

* [mambapy](https://pypi.org/project/mambapy/)
     * Implements the Mamba architecture, a modern Selective State Space Model (SSM) that combines the efficiency of RNNs with the long-range context modeling of Transformers — but with linear time and memory scaling.
     * Ideal for long time series forecasting, classification, and sequential anomaly detection, especially in high-frequency or multivariate data (e.g., sensors, finance, healthcare).
     * Offers efficient GPU/TPU support, sequence-to-sequence training, and can handle streaming or continuous inputs — making it a strong alternative to Transformer-based forecasting models.

* [Autogluon](https://auto.gluon.ai/stable/index.html)
     * An AutoML framework that automates model selection, hyperparameter tuning, and ensembling for tabular and time series data
     * Provides a high-level time series forecasting API supporting models like DeepAR, Temporal Fusion Transformer, and classical ML methods with minimal coding effort
     * [AutoGluon Time Series Tutorial](https://auto.gluon.ai/stable/tutorials/timeseries/forecasting-quick-start.html)

* [skforecast](https://skforecast.org/0.18.0/)
     * A scikit-learn–compatible library for time series forecasting with regression models (e.g., RandomForest, XGBoost, LightGBM)
     * Supports recursive, direct, and multi-step forecasting, and easily incorporates exogenous features (exog variables)
     * [skforecast tutorial code](https://skforecast.org/0.18.0/quick-start/quick-start-skforecast)

* [tsfresh](https://tsfresh.readthedocs.io/en/latest/)
     * A library for automated feature extraction from time series, generating hundreds of interpretable statistical, temporal, and frequency-based features
     * Commonly used for time series classification, regression, or anomaly detection as part of feature engineering pipelines with classical ML models.


