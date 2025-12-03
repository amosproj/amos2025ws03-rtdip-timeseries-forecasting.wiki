## What is Time Series Decomposition?

Time series decomposition breaks down a time series into three main components:

1. **Trend ($T_t$)**: The long-term progression in the data (upward, downward, or flat movement over time)

2. **Seasonal ($S_t$)**: Regular, repeating patterns at fixed intervals (e.g., daily cycles, weekly patterns, yearly seasonality)

3. **Residual ($R_t$)**: Random fluctuations remaining after removing trend and seasonal components (also called "noise")

### Decomposition Models

- **Additive Model**: $Y_t = T_t + S_t + R_t$ (when seasonal variations are constant)
- **Multiplicative Model**: $Y_t = T_t \times S_t \times R_t$ (when seasonal variations change with the level of the series)

## Why Use Decomposition in Forecasting?

- **Understanding**: Visualize and identify patterns, trends, and seasonal cycles in your data
- **Better Forecasting**: Model each component separately and combine for improved predictions
- **Anomaly Detection**: Large residuals indicate outliers or data quality issues
- **Preprocessing**: Remove seasonality to make data stationary for models like ARIMA
- **Feature Engineering**: Use decomposed components as features for machine learning models

## Decomposition Methods

### Classical Decomposition
Traditional approach using moving averages. Simple and fast, but not robust to outliers and assumes constant seasonal patterns.

### STL (Seasonal and Trend decomposition using Loess)
Robust and flexible method using locally weighted regression. Handles outliers well, allows changing seasonal patterns, and is widely considered the gold standard for most applications.

### MSTL (Multiple Seasonal Decomposition)
Extension of STL for time series with multiple seasonal patterns (e.g., daily + weekly + yearly). Useful for high-frequency data like electricity demand or internet traffic.

**Example:**

<img width="1489" height="1490" alt="image" src="https://github.com/user-attachments/assets/b39a1bb5-ce25-4d14-b222-0d5f735d3984" />


### X-11/X-13-ARIMA-SEATS
Advanced methods used by statistical agencies for official statistics. Handles complex features like trading days, holidays, and provides extensive diagnostics.
