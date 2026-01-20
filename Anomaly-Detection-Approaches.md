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

This section documents the design, optimization, and evaluation of an **IQR-based anomaly detection component** applied to the **Shell sensor dataset**.  
The objective is to improve detection accuracy while ensuring robustness, configurability, and compatibility with the RTDIP framework.


## 1. Raw Signal Overview

Before applying anomaly detection, the Shell sensor signal is inspected after preprocessing to understand its baseline behavior, variability, and noise characteristics.


<img width="1311" height="470" alt="sensor_raw_signal" src="https://github.com/user-attachments/assets/e77a1a91-c0c6-4ef0-8583-09ee8f4499dc" />

The signal is largely stable within a narrow operating range, with occasional extreme spikes that justify the use of robust, distribution-based methods such as IQR.


## 2. Baseline IQR Anomaly Detection (Global)

A baseline **global IQR** approach is first implemented. Quartiles are computed over the entire time series, and anomalies are defined as values outside fixed IQR bounds.

<img width="1336" height="547" alt="baselineIQRglobal" src="https://github.com/user-attachments/assets/d6fb6c8f-5fe7-41cd-9472-bb9404cd4f99" />

This method reliably detects large outliers but remains conservative and insensitive to local distribution changes.


## 3. Local Inspection of Global IQR Anomalies

To better understand the behavior of the global IQR method, a local zoom around detected anomalies is performed.

<img width="1321" height="470" alt="ZOOMofbaselineIQRglobal" src="https://github.com/user-attachments/assets/885aa8ef-32f3-4853-858a-0fb85389b9fb" />

This visualization shows that the global IQR mainly flags extreme spikes, while subtler contextual anomalies remain undetected.


## 4. Rolling IQR — Adaptive Anomaly Detection

To overcome the limitations of the global baseline, a **rolling IQR** approach is introduced.  
Quartiles are computed over a sliding window, allowing thresholds to adapt dynamically to local signal behavior.


## 5. Global vs Rolling IQR — High-Level Comparison

A direct comparison highlights the practical impact of the adaptive rolling IQR approach.

<img width="1315" height="547" alt="globalVSrolling" src="https://github.com/user-attachments/assets/90017d9a-f35e-456f-af5f-c937b3f62cca" />

- **Red points** correspond to anomalies detected by the global IQR  
- **Blue points** correspond to anomalies detected by the rolling IQR  

The rolling IQR detects a significantly larger set of anomalies aligned with local deviations rather than only extreme values.


## 6. Clear Comparison View

A focused view is provided to clearly illustrate the difference between both approaches.

<img width="1590" height="590" alt="CLEARviewofglobalVSrolling" src="https://github.com/user-attachments/assets/f22689bd-b6b4-4d7c-a883-9e08366cff25" />

This view emphasizes that the rolling IQR adapts naturally to local signal variations, whereas the global IQR remains overly restrictive.


## 7. Sensitivity Analysis — Rolling Window and Threshold

The rolling IQR introduces two key configurable parameters: the rolling window size and the sensitivity factor \( k \).  
A sensitivity analysis is performed to evaluate their impact on anomaly detection.

<img width="989" height="490" alt="sensitivitytoRollingWindowsize" src="https://github.com/user-attachments/assets/1a1f6d60-538f-4e28-af52-e79ac7c3d7b2" />

Smaller windows increase sensitivity, while larger windows and higher \( k \) values reduce false positives by enforcing more conservative thresholds.


## 8. Comparison with Z-Score Detection

To further contextualize the IQR-based approach, a comparison with a classical **Z-score** anomaly detection method is performed.

<img width="1590" height="590" alt="globalVSrollingvszscore" src="https://github.com/user-attachments/assets/0a35c88c-ea0a-427a-bfe1-5793b06be974" />

The rolling IQR demonstrates greater robustness to non-Gaussian distributions and local variance changes compared to the Z-score method.


## 9. Summary and Outcome

- The **global IQR** method effectively detects extreme outliers but lacks adaptability  
- The **rolling IQR** improves detection accuracy by adapting to local signal behavior  
- Sensitivity and window size are intuitive, configurable parameters  
- The approach is modular, reusable, and validated on the Shell dataset  

Overall, the rolling IQR represents a clear improvement over the baseline approach and fulfills the task objective of enhancing anomaly detection within the RTDIP framework.


# Anomaly Detection on the 3W Dataset

## Overview

This section documents the application and evaluation of the existing **RTDIP anomaly detection approaches** on the **3W Dataset**, a real-world industrial dataset containing oil well sensor measurements with labeled fault events.

The goal of this task is to **demonstrate and evaluate anomaly detection functionality**.


## Dataset Description

The **3W Dataset** contains multivariate time-series data collected from offshore oil wells operated by Petrobras.

- **Sampling frequency:** 1 Hz  
- **Sensors:** Pressure, temperature, and flow-related signals  
- **Label (`class` column):**
  - `0` → Normal operation
  - `> 0` → Fault present (multiple fault types)

The dataset was preprocessed using the `ThreeWPreprocessing` component and exported in **Parquet format**, making it suitable for further processing and evaluation.


## Preprocessing Output Format

The preprocessing pipeline produces a structured dataset with the following properties:

- Standardized and sorted timestamps
- Clean numeric sensor values (no missing values)
- Scenario and well traceability
- Efficient storage format for downstream pipelines

**Output format:**
- `Parquet` (primary)
- Compatible with:
  - Decomposition pipelines
  - Anomaly detection components
  - Future machine learning models


## Anomaly Detection Approach

The anomaly detection method employed in this evaluation is **Interquartile Range (IQR) anomaly detection**, applied independently to each sensor based on the existing RTDIP implementation. IQR is used as a **baseline statistical anomaly detector** because it requires no training, is easy to interpret, and is commonly used in industrial monitoring systems. This makes it an ideal starting point for evaluating anomaly detection functionality on real-world industrial datasets.

## Evaluation Methodology

### Ground Truth Definition
A data point is considered faulty if:
```text
class > 0
```

### Anomaly Prediction
A data point is considered anomalous if it is flagged by the IQR detector.

### Metrics Computed
For each sensor:

- Precision
- Recall
- F1-score

These metrics measure how well detected anomalies align with real fault labels.


The evaluation uses three standard classification metrics to assess detector performance. 
**Precision** measures the proportion of detected anomalies that correspond to actual faults, answering the question "when the detector flags an anomaly, how often is it correct?" **Recall** (also known as sensitivity or true positive rate) measures the proportion of actual faults that were successfully detected, answering "of all the real faults, how many did we catch?" The **F1-score** is the harmonic mean of precision and recall, providing a single metric that balances both concerns. An F1-score reaches its best value at 1 (perfect precision and recall) and worst at 0. These metrics collectively measure how well detected anomalies align with real fault labels, with high precision indicating reliable detections and high recall indicating comprehensive fault coverage.


## Quantitative Results
<img width="331" height="187" alt="Screenshot 2026-01-20 at 12 48 07 PM" src="https://github.com/user-attachments/assets/e1e9c6cd-9a43-4a89-96dd-2753801ffad9" />



## Interpretation of Results

- **High precision** across most sensors indicates that detected anomalies are usually real faults.
- **Low recall** is expected, as many faults do not produce extreme statistical outliers.
- **Temperature-based sensors** show stronger anomaly–fault alignment than pressure or flow signals.
- These results are consistent with the limitations of simple statistical detectors.


## Precision–Recall Analysis

A precision–recall curve was computed to visualize the trade-off between precision and recall.

**Observed behavior:**
- High precision at low recall
- Gradual precision decrease as recall increases
- This confirms the conservative nature of the IQR detector.

### 📊 Precision–Recall Curve
<img width="448" height="348" alt="Screenshot 2026-01-20 at 12 25 38 PM" src="https://github.com/user-attachments/assets/4a98c338-b257-4ca7-a3e4-3570073f7030" />


## Visual Analysis

Additional plots were generated to better understand anomaly behavior over time.

### 📉 Confusion matrix
<img width="402" height="335" alt="Screenshot 2026-01-20 at 12 27 19 PM" src="https://github.com/user-attachments/assets/95b6eb2f-9797-4134-bcd7-b02380c7f37f" />


### 📉 Sensor Signal with Detected Anomalies
<img width="825" height="322" alt="Screenshot 2026-01-20 at 12 26 16 PM" src="https://github.com/user-attachments/assets/58b2ee14-e3a3-4b90-9821-28b789a07baa" />


## Key Observations

- Statistical anomalies do not fully overlap with operational fault labels.
- The IQR method is effective for detecting strong, localized deviations.
- Gradual or contextual faults require more advanced detection techniques.


## Best-Performing Sensor

Among the evaluated signals, **T-JUS-CKP** achieved the highest F1-score, indicating the best balance between precision and recall.

This sensor is a strong candidate for:
- Further decomposition-based detection
- Rolling-window anomaly detection
- Model-based approaches

## Conclusion

The RTDIP IQR anomaly detection approach was successfully applied to the 3W Dataset.

- All evaluation metrics were computed and logged.
- The results demonstrate both the strengths and limitations of statistical anomaly detection.
- This evaluation provides a solid baseline for more advanced anomaly detection methods.

## References
The IQR method uses the standard boxplot rule with a threshold of 1.5 for identifying outliers (Tukey, J.W. "Exploratory Data Analysis", 1977). This implementation follows the RTDIP SDK architecture patterns and mirrors the MAD anomaly detection approach. For additional information, see [NIST Engineering Statistics Handbook on outlier detection](https://www.itl.nist.gov/div898/handbook/prc/section1/prc16.htm).