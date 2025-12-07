# RTDIP Timeseries Forecasting

<p align="center">
  <img src="https://raw.githubusercontent.com/amosproj/amos2025ws03-rtdip-timeseries-forecasting/refs/heads/develop/Deliverables/sprint-01/team-logo.png" alt="" width="250"/>
</p>

# Team
Scrum Master: [@qw3rat](https://github.com/qw3rat)

Product Owner: 
[@SirGankalot](https://github.com/SirGankalot), [@zenzeii](https://github.com/zenzeii)

Developer:
[@Perimora](https://github.com/Perimora), [@simonselbig](https://github.com/simonselbig), [@hpfref](https://github.com/hpfref), [@BelmontR](https://github.com/BelmontR), [@Mehdi-kbz](https://github.com/Mehdi-kbz), [@abdulhaseeb-se](https://github.com/abdulhaseeb-se)

# Project Mission
To design, develop, and contribute open-source forecasting components for the RTDIP platform that enable trend analysis, anomaly detection, and predictive modeling on time series data.
Our mission within this project is to research and implement forecasting techniques using Python and Apache Spark, validate and enricht them with real-world datasets, and ensure they meet RTDIP’s modular, tested, and well-documented standards.
By doing so, we will enhance RTDIP’s functionality and provide the open-source community and industry users such as Shell with reliable, scalable forecasting capabilities that integrate seamlessly into existing data pipelines.

# Product Vision
To empower organizations with open-source, scalable, and transparent forecasting capabilities that enable data-driven decision-making across industries.
By extending RTDIP with advanced forecasting and anomaly detection components as well as sector specific datasets, we envision a future where time series insights such as trends, seasonality, and predictive patterns are seamlessly integrated into real-time data pipelines.
This will allow businesses to understand historical data, anticipate future behavior, optimize operations, and improve efficiency using accessible, community-driven, and production-ready forecasting tools.





## 1. Introduction to Time Series

A **time series** is a sequence of data points collected, recorded, or measured at successive, evenly-spaced time intervals. Each data point represents observations taken over time, such as stock prices, temperature readings, sales figures, or sensor measurements.

Time series data is commonly represented graphically with time on the horizontal axis and the variable of interest on the vertical axis, facilitating visualization of trends, patterns, and fluctuations over time.

### Importance of Time Series Analysis

Time series analysis and forecasting are crucial for predicting future trends and behaviors based on historical data. Key benefits include:

- **Predict Future Trends**: Anticipate market demand, stock prices, and key variables for proactive decision-making
- **Detect Patterns and Anomalies**: Identify recurring patterns and potential outliers in sequential data
- **Risk Mitigation**: Spot potential risks early and develop strategies to mitigate them
- **Resource Optimization**: Efficiently allocate inventory, workforce, and financial assets
- **Strategic Planning**: Inform long-term planning across finance, healthcare, manufacturing, and other sectors
- **Competitive Edge**: Stay ahead of market trends through data-driven decisions

**Reference:**  
- Hyndman, R.J. & Athanasopoulos, G. (2021). *Forecasting: Principles and Practice* (3rd ed.)



## Components of Time Series

Understanding time series components is essential for effective analysis and forecasting. Every time series can be decomposed into fundamental elements that combine to produce observed values.


| Component | Description | Example |
|------------|-------------|-----------------------------------|
| **Trend** | Long-term increase or decrease in the mean level of the series. | Gradual rise in throughput over months. |
| **Seasonality** | Periodic, repeating patterns. | Daily demand cycles or weekly maintenance routines. |
| **Residuals (Noise)** | Random variations not explained by trend or seasonality. | Sensor fluctuations or unexpected shutdowns. |
| **Level (Baseline)** | The average value around which short-term fluctuations occur. | Average daily flow rate. |
| **Autocorrelation (ACF)** | Correlation between observations separated by a lag. | Energy use at hour *t* correlated with *t–24*. |
| **Stationarity** | Statistical properties (mean, variance) remain constant over time. | Required for ARIMA-type models. |

**References:**  
- Hyndman, R.J. & Athanasopoulos, G. (2021). *Forecasting: Principles and Practice* (3rd ed.)  

## 2. Types of Time Series

| Type | Description | Example |
|------|--------------|---------|
| **Univariate** | One variable observed over time. | Temperature at a single sensor. |
| **Multivariate** | Multiple correlated variables. | Temperature, pressure, and flow rate. |
 
**Reference:**  
- Hyndman, R. (2018). *Hierarchical Forecasting.* *International Journal of Forecasting*, 34(4).

## 3. Forecasting Model Categories (Conceptual Overview)

| Category | Example Models | Key Characteristics |
|-----------|----------------|---------------------|
| **Statistical** | AR, MA, ARIMA, SARIMA | Linear models, interpretable, require stationarity |
| **Feature-based ML** | Random Forest, XGBoost, LightGBM | Use engineered features, scalable, robust |
| **Deep Learning** | RNN, LSTM, GRU, Transformer | Capture long-term dependencies, handle multivariate signals |
| **Hybrid / Ensemble** | ARIMA + XGBoost, LSTM + Prophet | Combine linear & nonlinear effects |
| **Probabilistic / Bayesian** | Gaussian Process, DeepAR, Prophet | Provide uncertainty intervals and confidence bounds |

**References:**  
- Bontempi, G. et al. (2012). *Machine Learning Strategies for Time Series Forecasting.*  
- Lim, B. et al. (2021). *Temporal Fusion Transformers for Interpretable Multi-horizon Forecasting.* *International Journal of Forecasting.*



## 4. Essential Preprocessing

### Stationarity: Critical Requirement

Most models require **stationary** data (constant mean, variance over time). Non-stationary data needs transformation.

| Test/Transform | Purpose | When to Use |
|----------------|---------|-------------|
| **ADF Test** | Check stationarity | p-value < 0.05 → stationary |
| **First Differencing** | Remove trend | y'[t] = y[t] - y[t-1] |
| **Seasonal Differencing** | Remove seasonality | y'[t] = y[t] - y[t-s] |
| **Log Transform** | Stabilize variance | y' = log(y) |

### Handling Missing Data

| Method | When to Use |
|--------|-------------|
| **Forward Fill** | Missing values are few, gradual changes |
| **Interpolation** | Smooth continuous series |
| **Drop** | Few missing at start/end |

**Reference:**  
- Dickey, D.A. & Fuller, W.A. (1979). *Distribution of the Estimators for Autoregressive Time Series.* *Journal of the American Statistical Association*, 74(366).



## 5. Model Selection Guide

### Quick Decision Matrix

| Your Situation | Recommended Model | Why |
|----------------|------------------|-----|
| Small data (<500 points) | ARIMA, Exponential Smoothing | Requires less data |
| Clear seasonality | SARIMA, Prophet | Automatic seasonality handling |
| Have external features | XGBoost, LightGBM | Best accuracy with features |
| Large data (>10k), complex | LSTM, Transformer | Captures complex patterns |

### ACF/PACF Pattern Guide (For ARIMA Selection)

| ACF Pattern | PACF Pattern | Model |
|-------------|--------------|-------|
| Exponential decay | Cutoff after lag p | AR(p) |
| Cutoff after lag q | Exponential decay | MA(q) |
| Slow decay | Large spike at lag 1 | Needs differencing |

**References:**  
- Box, G.E.P. & Jenkins, G.M. (1976). *Time Series Analysis: Forecasting and Control.* Holden-Day.
- Makridakis, S. et al. (2020). *The M4 Competition.* *International Journal of Forecasting*, 36(1).



## 6. Feature Engineering Essentials (For ML Models)

### Must-Have Features

| Feature Type | Examples | Code |
|--------------|----------|------|
| **Lags** | Past values | `df['lag_1'] = df['value'].shift(1)` |
| **Rolling Stats** | Moving averages | `df['ma_7'] = df['value'].rolling(7).mean()` |
| **Time Features** | Day, month, hour | `df['day'] = df['date'].dt.dayofweek` |
| **Cyclical** | Sin/cos encoding | `df['month_sin'] = np.sin(2*π*month/12)` |

**Golden Rule:** Only use past information. Never look ahead.

**Reference:**  
- Christ, M. et al. (2018). *Time Series FeatuRe Extraction (tsfresh).* *Neurocomputing*, 307.



## 7. Evaluation

### Time Series Validation

**Critical:** Never use random train-test split. Always split chronologically.

| Method | Description |
|--------|-------------|
| **Holdout** | First 80% train, last 20% test |
| **Rolling Window** | Fixed window moves forward |
| **Expanding Window** | Growing training set |

### Metrics

| Metric | Use Case | Interpretation |
|--------|----------|----------------|
| **MAE (Mean Absolute Error)** | General purpose | Average error in original units |
| **RMSE (Root Mean Squared Error)** | Large errors costly | Penalizes big mistakes |
| **MASE (Mean Absolute Scaled Error)** | **Recommended** | <1.0 = beats naive forecast |

```python
# MASE Calculation
from sklearn.metrics import mean_absolute_error

mae_model = mean_absolute_error(actual, predicted)
mae_naive = mean_absolute_error(actual[1:], actual[:-1])
mase = mae_model / mae_naive  # <1.0 is good
```

**References:**  
- Hyndman, R.J. & Koehler, A.B. (2006). *Forecast Accuracy Measures.* *International Journal of Forecasting*, 22(4).
- Bergmeir, C. et al. (2018). *Cross-Validation for Time Series.* *Computational Statistics & Data Analysis*, 120.

## 8. Key Python Libraries

| Library | Use For | Install |
|---------|---------|---------|
| **statsmodels** | ARIMA, classical methods | `pip install statsmodels` |
| **Prophet** | Quick business forecasting | `pip install prophet` |
| **XGBoost** | Best ML accuracy | `pip install xgboost` |
| **statsforecast** | Production scale (1000s series) | `pip install statsforecast` |
| **TensorFlow/Keras** | Deep learning | `pip install tensorflow` |







**Essential Resources:**

- **Free Textbook:** *Forecasting: Principles and Practice* - https://otexts.com/fpp3/
- **Interesting Website:** https://www.geeksforgeeks.org/machine-learning/time-series-analysis-and-forecasting/







