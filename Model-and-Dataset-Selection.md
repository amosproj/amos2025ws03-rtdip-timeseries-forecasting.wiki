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

The main reason we chose these two datasets was that the industry partner was already familiar with them and had recommended them.

# Error measurement metrics procedure
