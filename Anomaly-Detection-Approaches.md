## Median Absolute Deviation (MAD) Anomaly Detection

### Overview

The **Median Absolute Deviation (MAD)** is a robust statistical measure widely used for anomaly detection.  
It identifies values that deviate strongly from the central location of a dataset without assuming any specific distribution.

MAD is defined as:

MAD = median(|x - median(x)|)

A robust z-score is computed as:

z = 0.6745 * (x - median(x)) / MAD

A value is considered anomalous when:

|z| > threshold

Default threshold in RTDIP: **3.5**

### Advantages
- Very robust against outliers  
- Simple and deterministic  
- Fast and scalable  

### Limitations  

- **Does not handle trend**  
  MAD assumes a stationary distribution.

- **Does not support seasonality**  
  Seasonal patterns inflate residuals → false detections.

- **Not ideal for non-stationary time series**  
  Using a single global median/MAD ignores local changes in level or variance.

- **Masking**  
  Multiple outliers can hide each other so that **no** anomalies are detected.

- **Swamping**  
  Large spikes can inflate MAD so that nearby normal points are falsely flagged.

### Example Plot

<img width="1392" height="459" alt="image" src="https://github.com/user-attachments/assets/e0b4572c-5959-409e-995c-1a9a2068e092" />

## References

**National Institute of Standards and Technology (NIST).**  
1.3.5.17. Detection of Outliers — Engineering Statistics Handbook.
https://www.itl.nist.gov/div898/handbook/eda/section3/eda35h.htm

## Rolling Median Absolute Deviation (Rolling MAD)

### Overview
Rolling MAD extends classical MAD by computing the median and median absolute deviation inside a **sliding time window**.  
This allows anomaly detection that adapts to **local changes** rather than relying on a single global median/MAD.

The method is commonly implemented using:

rolling_median(t) = median(x[t−w … t])  
rolling_MAD(t) = median(|x[t−w … t] − rolling_median(t)|)

Robust rolling z-score:

z(t) = 0.6745 * (x(t) − rolling_median(t)) / rolling_MAD(t)

An observation is an anomaly when:

|z(t)| > threshold

### Advantages

- **Same as global MAD**

- **Adapts to local changes**  
  The sliding window allows the method to adjust when the data distribution shifts.  
  *Source: Agar (Rolling MAD implementation)*

### Limitations

- **Same limitations as global MAD**  
  MAD is non-parametric and robust, but remains sensitive to choice of threshold.  

- **Window size must be tuned**  
  Too small → very reactive, noisy  
  Too large → smooths over local anomalies  
  *Source: Agar (“window length” discussion)*

- **Local estimation only**  
  Rolling MAD reacts to immediate local context and does not include global structure.  
  *Source: Agar*

- **Performance sensitive to data sparsity in the window**  
  Windows with too few points may produce unstable statistics.  
  *Source: Agar (comment on data density & window applicability)*

<img width="1374" height="455" alt="image" src="https://github.com/user-attachments/assets/0fe157de-05f0-4721-b5d5-161a118b83ea" />

## Reference

**Crispin Agar (2024).**  
Simple anomaly detection using MAD.
https://crispinagar.github.io/blogs/mad-anomaly-detection.html

**Sunny, Allen Daniel (2025)**
StructuralDecompose: A Modular Framework for Robust Time Series Decomposition in R.
arXiv preprint arXiv:2510.04974

## STL + MAD Anomaly Detection

### Overview
STL + MAD is a hybrid method combining:

1. **STL decomposition** (Seasonal-Trend decomposition using Loess)  
2. **MAD-based robust anomaly scoring on the residual component**

STL decomposes a time series into:

- Trend T(t)
- Seasonal component S(t)
- Residual R(t)

y(t) = T(t) + S(t) + R(t)

MAD is then applied to the residuals:

z = 0.6745 * (R − median(R)) / MAD(R)

An observation is anomalous when:

|z| > threshold

### Advantages  

- **Explicitly models trend and seasonal structure**  
  STL separates trend and seasonality before anomaly scoring.  

- **Effective for periodic industrial time series**  
  Seasonal patterns (daily/weekly cycles) are removed before evaluation.  

- **MAD is robust to extreme outliers**  
  Like shown before.

### Limitations  

- **Requires sufficient data per seasonal cycle**  
  STL needs multiple full periods to estimate seasonality reliably.  
 
- **Computationally heavier than global or rolling MAD**  
  STL uses LOESS smoothing, increasing cost on large time series.  

- **Residual dependence**  
  STL assumes additive, independent decomposition; correlated residuals reduce anomaly detection sensitivity.

- **Masking und Swamping***
  Discussed in earlier sections.

### Example Plot

<img width="1847" height="366" alt="image" src="https://github.com/user-attachments/assets/082e1e86-5d7e-4b83-81a5-e908adbda1b1" />

### References

**Cleveland, R. B., Cleveland, W. S., McRae, J. E., & Terpenning, I. (1990)**  
STL: A Seasonal-Trend Decomposition Procedure Based on Loess.  
Journal of Official Statistics, Vol. 6, No. 1.

**Sunny, Allen Daniel (2025)**  
StructuralDecompose: A Modular Framework for Robust Time Series Decomposition in R.  
arXiv preprint arXiv:2510.04974



# IQR Anomaly Detection

## Overview
IQR (Interquartile Range) anomaly detection identifies outliers in time-series data using statistical bounds based on quartiles. Two implementations are available: simple IQR for static data and rolling window IQR for trending data.

## Implementation
Calculates Q1 (25th percentile) and Q3 (75th percentile) to compute IQR = Q3 - Q1. Values outside [Q1 - 1.5×IQR, Q3 + 1.5×IQR] are flagged as anomalies. IQR is clamped to minimum 1.0 to prevent over-sensitivity.

**Classes:**
- `IqrAnomalyDetection` - Global statistics across entire dataset
- `IqrAnomalyDetectionRollingWindow` - Adaptive detection with sliding windows

## Usage
```python
from src.sdk.python.rtdip_sdk.pipelines.anomaly_detection.spark.iqr_anomaly_detection import (
    IqrAnomalyDetection, IqrAnomalyDetectionRollingWindow
)

# Simple detection
detector = IqrAnomalyDetection(threshold=1.5)
anomalies = detector.detect(spark_dataframe)

# Rolling window detection
rolling_detector = IqrAnomalyDetectionRollingWindow(threshold=1.5, window_size=30)
anomalies = rolling_detector.detect(spark_dataframe)
```

## Testing
```bash

# Run IQR tests
pytest tests/sdk/python/rtdip_sdk/pipelines/anomaly_detection/spark/test_iqr_anomaly_detection.py -v```

## Files
- Implementation: `src/sdk/python/rtdip_sdk/pipelines/anomaly_detection/spark/iqr_anomaly_detection.py`
- Visualization: `amos_team_resources/anomaly_detection/iqr/visualizeIQR.py`

## References
The IQR method uses the standard boxplot rule with a threshold of 1.5 for identifying outliers (Tukey, J.W. "Exploratory Data Analysis", 1977). This implementation follows the RTDIP SDK architecture patterns and mirrors the MAD anomaly detection approach. For additional information, see [NIST Engineering Statistics Handbook on outlier detection](https://www.itl.nist.gov/div898/handbook/prc/section1/prc16.htm).