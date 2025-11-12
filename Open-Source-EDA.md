[EDA Branch](https://github.com/amosproj/amos2025ws03-rtdip-timeseries-forecasting/tree/dataset_eda)

## Exploratory Data Analysis (EDA) – SCADA 2020 Subset

### Goal
Pre-assessment of data quality, temporal structure, and forecast suitability of the SCADA 2020 turbine dataset.

### 1. Data Structure
- ~52 k records and 299 numerical or derived sensor features.  
- Consistent types: `float64` for sensor values, `object` only for timestamps.  

### 2. Missing Values

| Column | Missing Count | Missing % |
|----------------------------------------------|---------------:|-------------:|
| Potential power met mast anemometer MPC (kW) | 52 704 | 100.000000 |
| Lost Production (Contractual Global) (kWh)   | 52 704 | 100.000000 |
| Potential power met mast anemometer (kW)     | 52 704 | 100.000000 |
| Production-based Contractual Avail. (Global) | 52 704 | 100.000000 |
| Production-based Contractual Avail. (Custom) | 52 704 | 100.000000 |
| Time-based Contractual Avail. (Custom)       | 52 704 | 100.000000 |
| Equivalent Full Load Hours counter (s)       | 52 704 | 100.000000 |
| Lost Production (Contractual Custom) (kWh)   | 52 704 | 100.000000 |
| Time-based Contractual Avail. (Global)       | 52 704 | 100.000000 |
| Reactive Energy Export counter (kvarh)       | 52 631 | 99.861491 |
| Potential power estimated (kW)               | 52 236 | 99.112022 |
| Energy Import counter (kWh)                  | 50 668 | 96.136916 |
| Production-based IEC B.2.3 (Users View)       | 6 641 | 12.600562 |
| Lost Production (Production-based IEC B.2.3) (kWh) | 6 532 | 12.393746 |
| Energy Export counter (kWh)                   | 5 896 | 11.187007 |
| Reactive Energy Import counter (kvarh)        | 5 316 | 10.086521 |
| Reactive Energy Export (kvarh)                | 5 292 | 10.040984 |
| Drive train acceleration, Min (mm/ss)         | 4 396 | 8.340923 |
| Drive train acceleration, Max (mm/ss)         | 4 396 | 8.340923 |
| Drive train acceleration, StdDev (mm/ss)      | 4 396 | 8.340923 |

### 3. Temporal Consistency
- Regular sampling interval of ≈ 10 minutes.  
- No timestamp duplicates or large gaps detected.  
- Dataset represents a continuous operational period suitable for forecasting.

### 4. Outlier Analysis 
- Overall data integrity: **high**, no sensor failures visible.  
- Daily aggregation of zero-power periods revealed only three brief downtime peaks (June, July, October 2020), each below 0.7 % of total operating time → overall turbine availability remains high.  
- Anomaly screening identified 258 records where wind speed > 6 m/s but power < 100 kW → likely short curtailment or sensor irregularities rather than mechanical faults. 

<img width="1018" height="409" alt="image" src="https://github.com/user-attachments/assets/a672bc31-d213-4967-a64f-a01b386e03c9" />


### 6. Automated Trend / Seasonality Index
| Metric | Interpretation |
|---------|----------------|
| `trend_strength ≈ 1` | High mean variation (often cumulative counters or strong seasonality) |
| `seasonal_strength ≈ 1` | Pronounced periodic behavior (daily / annual cycles) |
| `≈ 0` | Stationary or noisy signals |

→ `trend≈1, seasonality≈1` → cumulative, non-forecastable.  

These variables are cumulative meters that only ever increase over time.
Their steady growth produces a perfect trend, while recurring daily or weekly production cycles add a strong seasonal pattern.
Because the next value can be derived almost directly from the previous one (value(t+1) ≈ value(t) + Δ), they contain no new predictive information — they simply reflect the integrated sum of past power output, not a dynamic process to be forecast.

→ Physical signals like *Hub temperature (°C)* show strong seasonality → relevant for forecasting.

### 7. TS w/ Seasonality - Example: Power (kW)

| column     | trend_strength | seasonal_strength |
|-------------|----------------|-------------------|
| Power (kW)  | 0.680761       | 0.765009          |

<img width="1390" height="490" alt="image" src="https://github.com/user-attachments/assets/db84bcbe-7e5a-4c88-a852-398717eb16dc" />

It is very likely that the following features show seasonality since `Power (kW)` is strongly correlated to them:

<img width="790" height="590" alt="image" src="https://github.com/user-attachments/assets/e03e07b9-8f15-428a-a911-09643c094731" />

### 7. Status 2020 Subset (Event Logs)
- 8 737 records, 8 columns (`Timestamp start`, `end`, `Duration`, `Status`, `Code`, `Message`, …).  
- `Comment` 100 % NaN 
- `Service contract category` ≈ 74 % NaN
- Core operational fields: complete and consistent → usable for downtime correlation.


## EIA Dataset EDA

The U.S. Energy Information Administration (EIA) provides a comprehensive set of open datasets covering all major aspects of the global energy system.  
These datasets are available through the **EIA Open Data API**, which organizes data into high-level categories and numerous subroutes.

### Query Builder

`scripts/eia_query_builder.py` contains a query builder to request datasets via the EIA API. Since the API only supplies 5000 rows / API call it might be tedious to do this by hand. The script takes a generated [API URL](https://www.eia.gov/opendata/browser) and polls it year by year.

*Note: You need to create an account and provide you own API key to query new data!*

*Also Note: There already implemented unit / integration tests for the query builder.*

### Main Categories (EIA API Root Endpoints)

| Main Category | Description |
|----------------|-------------|
| **Electricity** | Covers generation, consumption, transmission networks, and capacity statistics. |
| **Natural Gas** | Includes production, consumption, storage, and pricing data for natural gas. |
| **Petroleum** | Provides detailed data on refining, product output, inventories, and utilization. |
| **Crude Oil Imports** | Tracks imported crude volumes by origin, port, and transport method. |
| **Coal** | Reports production, exports, prices, and stock levels for coal and derivatives. |
| **Densified Biomass** | Contains data on pellet and biomass production and storage. |
| **Nuclear Plant Outages** | Lists generation outages, reactor capacity, and downtime. |
| **Outlook & Projections** | Provides energy market forecasts, fuel price projections, and CO₂ demand outlooks. |
| **Total Energy** | Aggregated statistics on total energy production and consumption across all sectors. |
| **State Energy Data System (SEDS)** | State-level energy production, consumption, and emissions breakdown. |
| **CO₂ Emissions** | Tracks emissions by source type, energy carrier, and sector. |
| **International Energy** | Global datasets on production, trade flows, and consumption by country. |

### Context for Shell-Related Analysis

Relevant main EIA categories for Shell refinery and energy forecasting:

- Petroleum  
- Crude Oil Imports  
- Natural Gas  
- Electricity  
- CO₂ Emissions  
- Total Energy

### EDA

Since the whole dataset is far too big for exploration the following subset is analyzed:

#### Rafinery Yield

*Dataset Structure*

| # | Column              | Non-Null Count | Dtype  |
|--:|----------------------|---------------:|:-------|
| 0 | period              | 120 186 | object |
| 1 | duoarea             | 120 186 | object |
| 2 | area-name           | 120 186 | object |
| 3 | product             | 120 186 | object |
| 4 | product-name        | 120 186 | object |
| 5 | process             | 120 186 | object |
| 6 | process-name        | 120 186 | object |
| 7 | series              | 120 186 | object |
| 8 | series-description  | 120 186 | object |
| 9 | value               | 116 668 | object |
|10 | units               | 120 186 | object |

**Total columns:** 11  
**Dtypes:** all `object`

*Dataset Overview*

| Column              | Count  | Unique | Top                                      | Freq  |
|----------------------|-------:|-------:|------------------------------------------|------:|
| period               | 120 186 | 229   | 2010-03                                 | 1 408 |
| duoarea              | 120 186 | 16    | NUS                                     | 9 457 |
| area-name            | 120 186 | 7     | NA                                      | 70 551 |
| product              | 120 186 | 56    | EPJKC                                   | 6 527 |
| product-name         | 120 186 | 56    | Commercial Kerosene-Type Jet Fuel       | 6 527 |
| process              | 120 186 | 1     | YPY                                     | 120 186 |
| process-name         | 120 186 | 1     | Refinery Net Production                 | 120 186 |
| series               | 120 186 | 1 575 | M_EPJKM_YPY_R50_MBBL                    | 227 |
| series-description   | 120 186 | 1 575 | West Coast (PADD 5) Refinery Net Production of… | 227 |
| value                | 116 668 | 13 794 | 0                                       | 5 951 |
| units                | 120 186 | 2     | MBBL                                    | 60 909 |

*Missing Values:*

| Column       | Missing Count | Missing % |
|---------------|---------------:|-----------:|
| value         | 3 518          | 2.93 %     |

Not every month from query is in the actual dataset `1992 - 2025`:

| Metric                | Value |
|------------------------|-------:|
| Unique periods (months) | 229 |

*Example plots*

<img width="989" height="790" alt="image" src="https://github.com/user-attachments/assets/5e6766f9-ade4-4feb-9baa-a5afaf5b384f" />

*Data Cleanup is needed to asses missing values when using not aggregated data!*

*Seasonality:*

<img width="989" height="590" alt="image" src="https://github.com/user-attachments/assets/c941cb0c-9156-4a43-9e51-535ccedca8f5" />

| duoarea | trend_strength | seasonal_strength | n_points |
|----------|----------------|------------------|-----------|
| NUS      | 0.886752       | 0.933713         | 228       |
| R30      | 0.856845       | 0.902187         | 229       |
| R3B      | 0.856639       | 0.913179         | 228       |

<img width="1190" height="590" alt="image" src="https://github.com/user-attachments/assets/84f58e84-146f-4349-82d4-b54304c2fa04" />

| duoarea | trend_strength | seasonal_strength | n_points |
|----------|----------------|------------------|-----------|
| NUS      | 0.410395       | 0.796275         | 80        |
| R30      | 0.342718       | 0.762639         | 80        |
| R3B      | 0.224469       | 0.765235         | 80        |

- **Before 2006:**  
  - Significantly higher *trend_strength* and *seasonal_strength* values (~0.85–0.9).  
  - Likely **distorted by outliers or structural changes** (e.g., unit, measurement, or reporting adjustments).  
  - Metrics **do not represent actual time-series behavior** but reflect historical inconsistencies.  

- **After 2006:**  
  - Values decrease to more realistic levels (*trend_strength* ≈ 0.2–0.4, *seasonal_strength* ≈ 0.75–0.8).  
  - Indicates **stable, consistent annual cycles** with limited long-term drift.  
  - Data are **more homogeneous and suitable for forecasting**.  

**Conclusion:**  
Historical data can provide broader coverage and longer time horizons, but **older records may distort time-series characteristics** due to structural changes, inconsistent measurement, or reporting differences.  
Such effects need to be **evaluated carefully** (e.g., variance or outlier analysis), and the **relevant modeling period should be selected based on data stability** rather than maximum historical length.

### Lookout

Further evaluation of **different data subsets** is required to verify whether similar issues (e.g., structural shifts, outliers, or inconsistent reporting) occur in other parts of the dataset.  
Each subset should be **assessed individually** to ensure data stability and reliability before inclusion in forecasting models.
