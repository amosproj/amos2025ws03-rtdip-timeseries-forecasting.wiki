# Dataset recap (what we’re modeling):
36 turbines across 3 wind farms (Portugal & Germany). 10-minute resolution. Farms expose 86 / 257 / 957 variables. Includes 44 fault cases and 51 normal cases (useful for filtering or scenario analysis). Target signals typically include ActivePower (kW/MW), sometimes ReactivePower or component temperatures.

**Goal: **short-term and day-ahead forecasting of ActivePower (and related signals) with uncertainty.

## 1) What we’re forecasting (use cases)


## 2) Data preparation specific to CARE
	1.	Operating regime filter: remove fault/curtailment windows for “normal-ops” training (use provided case flags where available; otherwise detect by power ≪ power-curve(wind_speed)).
	2.	Time grid: enforce strict 10-minute UTC index; resolve DST; drop/merge duplicates and out-of-order records.
	3.	Targets: ActivePower (kW/MW); optionally ReactivePower. Aggregate to farm when needed.
	4.	Static features: farm_id, turbine_id (one-hot or embedding).
	5.	Exogenous covariates:
		- Weather/physics: wind speed & gust, direction (sin/cos), ambient temp/pressure (→ air density), humidity.
		- State: rotor/gen speed, blade pitch, yaw error, nacelle/gearbox temps, alarms/substitutions.
	6.	Temporal features: lags (1…144), rollings (mean/min/max/std over 1 h, 3 h, 12 h), time-of-day/day-of-week.
	7.	CV protocol: rolling/blocked splits (train ≤ t, validate on t+Δ), no shuffling.
	8.	Metrics: MAE, RMSE, sMAPE, MASE; for probabilistic models add pinball loss (quantiles).

## 3) Baselines (must report)


## 4) Model catalogue (CARE-focused)

### 4.1 Classical statistical

**ETS / Holt-Winters**
	•	Concept: exponential smoothing for level/trend/seasonality.
	•	Fit here: simple farm-level cycles; quick baseline.
	•	Pros: fast, interpretable.
	•	Cons: univariate; no exogenous; sensitive to regime changes.

**SARIMA / SARIMAX (with exogenous)**
	•	Concept: ARIMA + seasonal terms; X allows external drivers.
	•	Fit here: per-turbine short-term with wind & state features as exogenous.
	•	Pros: handles autocorrelation; interpretable; uses exogenous inputs.
	•	Cons: heavy to tune for many turbines; less effective for long horizons.

**TBATS (multi-seasonal smoothing)**
	•	Pros: handles daily + weekly seasonalities.
	•	Cons: slower; fewer robust Python tools; still univariate.

**Prophet**
	•	Pros: quick hourly/day-ahead baseline; automatic seasonality & changepoints.
	•	Cons: weaker on raw 10-min data; not physics-aware.

⸻

### 4.2 Machine-learning regressors (feature-based)

Train globally across turbines; include turbine_id and farm_id.

**Linear (Ridge/Lasso/ElasticNet)**
	•	Pros: fast, robust, explainable coefficients.
	•	Cons: limited nonlinearity; relies on good features.

**XGBoost / LightGBM / CatBoost — Recommended primary**
	•	Concept: gradient-boosted trees on engineered features.
	•	Why it fits CARE: handles many variables (86/257/957), nonlinear power curve, missing values, and is fast to iterate.
	•	Pros: strong accuracy; feature importances; handles interactions; LightGBM trains very fast.
	•	Cons: not sequence-native; for multi-step horizons use direct (one model per horizon) or recursive strategy.

**Quantile-GBM (probabilistic)**
	•	Concept: same models trained with quantile loss (e.g., 0.1/0.5/0.9) for P10/P50/P90.
	•	Pros: practical uncertainty bands.
	•	Cons: multiple models/outputs; coverage calibration needed.

**GAM (power curve) + Residual model**
	•	Concept: fit wind→power via GAM/splines (optionally correct by air density), then model residuals with AR/GBM.
	•	Pros: physics-aware, interpretable; robust to regime shifts.
	•	Cons: two-stage complexity.

⸻

## 4.3 Deep-learning sequence models

Use global models; scale/normalise per turbine or per farm; add embeddings for IDs.

**LSTM / GRU (seq2seq)**
	•	Pros: captures nonlinear temporal dependencies; multivariate.
	•	Cons: slower; sensitive to tuning; can lag for very long horizons.

**TCN (Temporal Convolutional Network)**
	•	Pros: fast, stable training; long receptive field via dilated causal convs; excellent for ≤ 6 h.
	•	Cons: choose receptive field/dilations carefully.

**N-BEATS / N-HiTS (univariate DL)**
	•	Pros: strong for long-horizon univariate forecasts (turbine/farm series).
	•	Cons: vanilla versions don’t use exogenous inputs.

**TFT (Temporal Fusion Transformer)**
	•	Pros: mixes static + time-varying + exogenous features; outputs quantiles; attention-style interpretability.
	•	Cons: heavier compute; careful training required.

**PatchTST (long-horizon transformer for univariate)**
	•	Pros: very competitive for day-ahead after aggregation.
	•	Cons: expects long clean histories; univariate only.


## 5) How to pick (decision guide)

**We need something strong & fast now:**
 Global Quantile-LightGBM (engineered features).
**Short-term accuracy push (≤ 6 h):**
 add TCN (global).
**Day-ahead at farm level with weather forecasts:**
 PatchTST/N-BEATS (univariate) or TFT (multivariate with weather).
**Physics-aware robustness (curtailment/regime changes):**
 GAM power-curve + residual (AR/GBM).
**Always ship Naïve + Seasonal-Naïve as reference lines.**


## 6) RTDIP integration sketch

**Transformers (feature layer):**
ResampleTransformer → strict 10-min UTC.
StatusFilterTransformer → drop faults/curtailment for normal-ops models.
FeatureBuilder → lags (1…144), rollings (1h/3h/12h), sin/cos(direction), yaw error, pitch, rotor/gen speed, temps, static IDs, optional weather join.

**Forecasters:**
GBMRegressorTransformer (LightGBM/XGBoost; option: quantile).
SARIMAXTransformer (per-turbine short-term with exogenous).
DLTransformer (TCN/LSTM/TFT) for global sequence models.

**Destination (Delta schema):**
ForecastTime, SeriesId, Horizon, P50, P10, P90, Model, Version, TrainStart, TrainEnd.


## 7) Advantages & disadvantage


