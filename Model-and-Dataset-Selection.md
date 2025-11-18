After reviewing all researched models and datasets, the team agreed on a set of models to implement and datasets to use.
These decisions are not final, and we remain open to adding additional models and datasets later on.

# Selected Models
- **Gradient Boosting Model**
   - We agreed to use a Gradient Boosting approach. However, instead of implementing several GB models separately, we will:

      - either choose one model (e.g., XGBoost or CatBoost),
      - or use a high-level library that combines multiple GB approaches (e.g., AutoGluon).

   - Remark from Rene: We should definetly use [AutoGluon](https://auto.gluon.ai/stable/index.html) :D 
   - [AutoGluon Time Series Tutorial](https://auto.gluon.ai/stable/tutorials/timeseries/forecasting-quick-start.html)

- [**Mambapy**](https://pypi.org/project/mambapy/)

- [**Prophet**](https://pypi.org/project/prophet/)
   - [Prophet Example Code and Documentation](https://facebook.github.io/prophet/docs/quick_start.html#python-api)

- **LSTM**
   - [TensorFlow LSTM](https://www.tensorflow.org/api_docs/python/tf/keras/layers/LSTM)
   - [TensorFlow LSTM Time Series Forecasting Tutorial](https://www.tensorflow.org/tutorials/structured_data/time_series)
   - [PyTorch LSTM](https://docs.pytorch.org/docs/stable/generated/torch.nn.LSTM.html)
   - [PyTorch LSTM Time Series Forecasting Tutorial by geeksforgeeks](https://www.geeksforgeeks.org/data-analysis/time-series-forecasting-using-pytorch/)

Other researched models were not chosen because:

- they are already implemented in the RTDIP repository, or

- the selected approaches are expected to perform better for our use cases.

# Selected Datasets

We agreed on 2 datasets we want to use for this project. If we feel like we need more datasets later on, we will add more to this list.

- **Kelmarsh Wind Farm SCADA Data**

   - Link: https://zenodo.org/record/5841834

   - Real wind farm data from 6 turbines over 5.5 years (2016-2021). Sampled every 10 minutes with 40+ variables including wind conditions, power output, temperatures, rotor speed, and equipment status. Includes event logs.
License: CC BY 4.0

- **EIA Open Data (U.S. Energy Information Administration)**
   - Link: https://www.eia.gov/opendata/
   - Large catalog of U.S. energy time series via API and bulk files: electricity load/generation & fuel mix, petroleum, natural gas, prices, plant-level stats. Free API key for API access (bulk download doesn’t require a key). Great for grid-scale demand/generation baselines, as well as feature engineering.
License: Public domain (U.S. Government data) — reuse allowed with attribution per EIA “Copyrights & Reuse.” (https://www.eia.gov/about/copyrights_reuse.php)

   - May be too big, we might only use a subset of this dataset

We chose these datasets because they are time series data from the energy sector, similar to the dataset from our industry partner. The fact that our industry partner is also familiar with and recommended both of these datasets was another important factor in our decision.

# Error measurement metrics procedure


### 1. **MAE (Mean Absolute Error)**
MAE measures the average absolute error between predicted and actual values.

**Formula:**
$`
MAE = \frac{1}{n} \sum_{i=1}^{n} |y_i - \hat{y}_i|
`$

---

### 2. **RMSE (Root Mean Squared Error)**
RMSE measures the square root of the average squared error and gives more weight to larger errors.

**Formula:**
$`
RMSE = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2}
`$

---

### 3. **MAPE (Mean Absolute Percentage Error)**
MAPE measures the average percentage error and gives accuracy in terms of percentage.

**Formula:**
$`
MAPE = \frac{1}{n} \sum_{i=1}^{n} \left| \frac{y_i - \hat{y}_i}{y_i} \right| \times 100
`$

---

### 4. **MASE (Mean Absolute Scaled Error)**
MASE normalizes the error and compares it against a simple benchmark forecast.

**Formula:**
$`
MASE = \frac{1}{n} \sum_{i=1}^{n} \left| \frac{y_i - \hat{y}_i}{\frac{1}{n-1} \sum_{i=2}^{n} |y_i - y_{i-1}|} \right|
`$

---

### 5. **SMAPE (Symmetric Mean Absolute Percentage Error)**
SMAPE is a symmetric version of MAPE, treating errors in both directions equally.

**Formula:**
$`
SMAPE = \frac{1}{n} \sum_{i=1}^{n} \frac{|y_i - \hat{y}_i|}{\frac{|y_i| + |\hat{y}_i|}{2}} \times 100
`$
---



These metrics are essential in time series forecasting because they help quantify the accuracy of predictions, which is crucial for evaluating forecasting models. 

- **MAE** and **RMSE** are helpful for understanding the magnitude of errors, with RMSE being more sensitive to large deviations.
- **MAPE** is useful for expressing error as a percentage, which can be more interpretable, especially for comparing models across different time series.
- **MASE** provides a normalized error metric that helps in comparing models across time series with different scales.
- **SMAPE** addresses the issues of MAPE by ensuring symmetry and handling extreme values more fairly.

Each metric provides different insights into the performance of the forecasting model, allowing for more informed decisions when choosing or improving models.

Each developer may also use other metrics, but we must all use these metrics to obtain comparable results.