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


## Application of MAD AD on the Shell dataset

In this section the application of MAD Anomaly Detection on the Shell dataset is demonstrated. Here we show two exampletory usecases.

### Sensor 1


The sensor data is mostly stationary. Towards the end of the TS the sensor data spikes tramendously.

*MAD*:

<img width="1787" height="590" alt="image" src="https://github.com/user-attachments/assets/a2846968-ef02-44b2-bad2-eb4a4841e525" />

MAD shows good results. The approach is capable of detecting the obvious anomaly but also detects one minor spike in the data.

*Rolling MAD*:

<img width="1787" height="590" alt="image" src="https://github.com/user-attachments/assets/ab5b545b-58c5-4fe1-945b-c82ce6cb71a8" />

Same as before. Both major and minor spike are marked as anomaly.

*MAD and Rolling MAD on STL*

<img width="1787" height="590" alt="image" src="https://github.com/user-attachments/assets/83f1599f-154a-4420-bbb2-cfc4fb86db71" />
<img width="1787" height="590" alt="image" src="https://github.com/user-attachments/assets/1bee5e3a-bc90-480f-b0e6-99b2c84a1ff2" />

Both STL-based approaches perform poorly on this dataset because the underlying signal shows no clear trend or seasonality. The decomposition introduces artificial residuals, which leads to many spurious anomalies in both the global and rolling variants. Consequently, there is no strong optimization need here, as these methods are simply not designed for this type of data.


*MAD and Rolling MAD on MSTL:*

<img width="1787" height="590" alt="image" src="https://github.com/user-attachments/assets/0e830873-9836-4171-975e-acfdf71a6b4f" />
<img width="1787" height="590" alt="image" src="https://github.com/user-attachments/assets/68133cf2-73e3-4325-bf85-b82c6bf7eec6" />

Compared to STL, MSTL decomposes the signal into multiple seasonal components, which stabilizes the residuals even when seasonality is weak or mixed. As a result, global MSTL + MAD performs noticeably better, producing fewer spurious anomalies and clearer separation of true regime changes It correctly flags the obvious spike, but also marks the transition into the spike because the sudden level shift causes a strong deviation in the residuals. Rolling MSTL + MAD performs worse here because the sliding window adapts too quickly to the regime change, normalizing the transition and suppressing most anomalies, so only the final extreme spike remains detectable.

### Sensor 2

The Shell time series exhibit little to no clear seasonality and only weak global trends, while showing frequent regime changes and level shifts driven by operational behavior. Anomalies are therefore mostly contextual rather than isolated point outliers. Since no ground truth labels are available, any interpretation of detected anomalies inherently requires domain knowledge and expert judgment.

*MAD and Rolling MAD*:

<img width="1790" height="590" alt="image" src="https://github.com/user-attachments/assets/02562816-ffa7-436d-a995-26b31b9f9b44" />
<img width="1790" height="590" alt="image" src="https://github.com/user-attachments/assets/e76aff25-dbe8-417b-8df7-9507cc0068d3" />

Global MAD performs well for detecting isolated point anomalies in approximately stationary segments but struggles with regime changes. Rolling MAD adapts to local distributions, which helps with gradual changes but can also normalize sudden shifts and thus miss relevant events. Decomposition-based approaches (STL/MSTL) only add value when stable seasonal structure exists; in these data, weak seasonality causes residuals to amplify transitions rather than isolate anomalies, explaining the observed behavior without indicating a need for further optimization.

*MAD and Rolling MAD on STL*:
<img width="1790" height="590" alt="image" src="https://github.com/user-attachments/assets/0c7035d7-1bca-4d4f-a962-9e61234bc904" />
<img width="1790" height="590" alt="image" src="https://github.com/user-attachments/assets/698066b6-e31c-4f32-8728-4415e81b6c46" />

Both STL-based variants primarily highlight change points and regime transitions rather than isolated point anomalies. After removing smooth components, the residuals emphasize structural breaks in the signal, so anomalous regions cluster around sharp transitions. In the absence of domain knowledge or ground truth, these flagged intervals can reasonably be interpreted as potentially anomalous behavior. The apparent masking effect is therefore expected: instead of single timestamps, entire transition phases are marked because the residual variance remains elevated throughout the change.

*MAD and Rolling MAD on MSTL*:

<img width="1790" height="590" alt="image" src="https://github.com/user-attachments/assets/db1835de-9750-4513-9684-fcd327d7f2ad" />
<img width="1790" height="590" alt="image" src="https://github.com/user-attachments/assets/24390081-09c4-460e-a038-974691ea753f" />

Using MSTL, the same behavior is observed as with STL, but on more stable residuals due to the separation of multiple seasonal components. Both global and rolling MAD mainly detect the extreme event at the end of the series, while earlier transitions are largely normalized because they occur within a relatively constant regime. The rolling variant further attenuates intermediate transitions, as local statistics adapt quickly once a new level becomes dominant, effectively treating the transition as normal behavior after a short window.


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
pytest tests/sdk/python/rtdip_sdk/pipelines/anomaly_detection/spark/test_iqr_anomaly_detection.py -v
```

## Files
- Implementation: `src/sdk/python/rtdip_sdk/pipelines/anomaly_detection/spark/iqr_anomaly_detection.py`
- Visualization: `amos_team_resources/anomaly_detection/iqr/visualizeIQR.py`

## References
The IQR method uses the standard boxplot rule with a threshold of 1.5 for identifying outliers (Tukey, J.W. "Exploratory Data Analysis", 1977). This implementation follows the RTDIP SDK architecture patterns and mirrors the MAD anomaly detection approach. For additional information, see [NIST Engineering Statistics Handbook on outlier detection](https://www.itl.nist.gov/div898/handbook/prc/section1/prc16.htm).