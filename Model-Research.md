# Model: ARIMA (Autoregressive Integrated Moving Average)
### Key Concept: 
Classical statistical model for time series forecasting that combines three components:
- AR (Autoregressive): Models relationship between current value and past values
- I (Integrated): Differencing to achieve stationarity (remove trends/seasonality)
- MA (Moving Average): Models dependency between current value and past forecast errors

Parameters: (p, d, q)
- p: order of autoregressive component
- d: degree of differencing
- q: order of moving average component

Variants:
- SARIMA: Seasonal ARIMA for seasonal patterns
- ARIMAX: ARIMA with exogenous variables

### Fit to refinery data:
Oil refinery sensor data exhibits cyclic patterns (shift changes, production cycles) and trends (equipment aging). SARIMA variant works well for capturing these seasonal patterns. However, with 7,759 tags, training 7,759 separate models is computationally expensive.

### Advantages:
- Computationally efficient - Fast training and inference (5-15 minutes typical)
- Highly interpretable - Clear mathematical formulation, easy to explain to stakeholders
- Well-established theory - Decades of research and best practices
- Handles seasonality - SARIMA variant captures refinery operational cycles

### Disadvantages:
- Requires stationarity - Data must be differenced, losing original scale
- Manual parameter tuning - Requires expertise to select (p,d,q) parameters
- Scales poorly - Needs separate model per tag (7,759 models = impractical)
- Limited to univariate - Cannot easily incorporate Status or other features


# Model: XGBoost (eXtreme Gradient Boosting)
### Key Concept:
Ensemble machine learning model using gradient boosting. Builds multiple decision trees sequentially, where each tree corrects errors from previous trees. Trees are trained on engineered features like lag values, rolling statistics, and temporal patterns.

### Fit to refinery data:
Refinery sensor data is multivariate (TagName, Status, EventTime) with complex non-linear relationships. XGBoost excels at capturing these patterns. A single XGBoost model can handle all 7,759 tags by treating TagName as a categorical feature, learning tag-specific behavior automatically.

### Advantages:
- Scales to all tags - One model for 7,759 sensors instead of 7,759 separate models
- Feature engineering friendly - Works well with lag features (t-1, t-24) and rolling statistics
- Handles mixed data - Easily incorporates numeric (Value, rolling mean) and categorical (TagName, Status) features
- Fast inference - Millisecond predictions on 200M rows
- Robust to outliers - Less affected by sensor noise/errors common in industrial data
- Feature importance - Clear insight into which factors drive predictions

### Disadvantages:
- Less interpretable - "Black box" compared to ARIMA (harder to explain mathematically)
- Requires feature engineering - Need to manually create lag/rolling features
- Hyperparameter tuning - Many parameters to optimize (learning rate, tree depth, etc.)
- Prone to overfitting - Needs careful validation to avoid memorizing training data


# Model: Prophet (Facebook)
### Key Concept:
Additive time series model decomposing data into trend, seasonality, and holidays:
- Trend: Long-term direction (growth, decline)
- Seasonality: Repeating patterns (daily, weekly, yearly)
- Holidays: Special events or anomalies

Automatically handles missing data and outliers.

### Fit to refinery data:
Refinery operations have strong daily/weekly seasonality (shift patterns, maintenance schedules) and occasional anomalies (equipment failures, shutdowns). Prophet naturally captures these patterns without manual parameter tuning, making it ideal for domain experts without ML experience.

### Advantages:
- Automatic seasonality detection - Identifies daily/weekly/yearly patterns without manual tuning
- Robust to missing data - Handles gaps in sensor readings gracefully
- Robust to outliers - Built-in mechanism to ignore anomalies
- Interpretable - Clear decomposition into trend + seasonality components
- Easy to use - Few hyperparameters, works well with defaults
- Handles holidays - Can account for planned maintenance windows

### Disadvantages:
- Per-tag models - Needs separate model for each of 7,759 sensors (computationally expensive)
- Less accurate for complex patterns - Additive model may miss intricate non-linear relationships
- Slower inference - Training time increases with number of tags
- Limited feature incorporation - Difficult to use Status or other categorical variables effectively
- Assumes stationarity - May struggle with non-stationary data (trends, breaks)

# Model: LSTM (Long Short-Term Memory)
### Key Concept:
specialized Recurrent Neural Network (RNN) designed to learn long-term dependencies in sequential data.
Architecture Components:

Memory Cell (Cₜ): Maintains cell state carrying information through time
Forget Gate (fₜ): Decides what information to discard from previous cell state
Input Gate (iₜ): Determines what new information to store in cell state
Output Gate (oₜ): Controls what part of cell state to output

### Advantages:
- Captures long-term dependencies - Solves vanishing gradient problem of vanilla RNNs- Robust to missing data - Handles gaps in sensor readings gracefully
- Handles non-linear patterns - Can model complex relationships
- Works with variable-length sequences - Flexible input sizes- Easy to use - Few hyperparameters, works well with defaults
- Multivariate forecasting - Can process multiple time series simultaneously

### Disadvantages:
- Requires large datasets - Needs 10K+ samples to perform well- Less accurate for complex patterns - Additive model may miss intricate non-linear relationships
- Computationally expensive - Training takes 20-30+ minutes on GPU