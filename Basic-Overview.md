# Fundamentals of Time Series Forecasting

## 1. Core Concepts

A **time series** is a sequence of data points collected or recorded at regular time intervals.

### Main Components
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


