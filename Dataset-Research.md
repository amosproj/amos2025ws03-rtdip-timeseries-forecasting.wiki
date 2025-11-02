## Oil and Gas Industry Datasets
### 3W Dataset (Petrobras Oil Wells)
Link: https://github.com/ricardovvargas/3w_dataset <br>
Real oil well data from Petrobras offshore operations. Contains 1,984 instances with 8 key variables (pressure, temperature, flow rates). Includes normal operations plus 8 types of faults across 21 scenarios. Data in CSV format. <br>
License: MIT 

## Energy Sector and Renewable Generation
### Kelmarsh Wind Farm SCADA Data
Link: https://zenodo.org/record/5841834 <br>
Real wind farm data from 6 turbines over 5.5 years (2016-2021). Sampled every 10 minutes with 40+ variables including wind conditions, power output, temperatures, rotor speed, and equipment status. Includes event logs. <br>
License: CC BY 4.0
### PSML (Power System Machine Learning) Dataset
Link: https://zenodo.org/record/5130612 <br>
Massive power grid dataset combining slow (minute-level) and fast (240 Hz) data. Covers 66 U.S. zones with 91 grid measurements plus 12 weather variables per zone. Includes 1000+ disturbance scenarios. Simulated but (allegedly) highly realistic. <br>
License: CC BY 4.0
### Open Power System Data (OPSD) Time Series
Link: https://data.open-power-system-data.org/time_series/ <br>
European electricity data updated regularly from 2015 onwards. Covers 35+ countries with 15-minute to hourly intervals. Includes 200+ time series: load, solar/wind generation, prices, and cross-border flows. Includes both actual values and forecasts. <br>
License: CC BY 4.0
### Wind Turbine CARE Dataset
Link: https://zenodo.org/records/10958775 <br>
Large-scale wind turbine data from 36 turbines across three farms (Portugal and Germany) with 89 years total. Features vary by farm: 86, 257, or 957 variables at 10-minute intervals. Includes 44 fault cases and 51 normal operation cases. <br>
License: CC BY 4.0

## Chemical and Manufacturing Process Monitoring
### Tennessee Eastman Process (TEP)
Link: https://www.kaggle.com/datasets/averkij/tennessee-eastman-process-simulation-dataset <br>
Simulated chemical plant data with 52 variables sampled every 3 minutes. Includes reactor, condenser, separator, compressor, and stripper operations. Datasets cover 25-48 hours with 21 different fault types plus normal operation. <br>
License: Custom (https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/6C3JR1&version=1.0&selectTab=termsTab)
### Microsoft Azure Predictive Maintenance Dataset
Link: https://www.kaggle.com/datasets/arnabbiswas1/microsoft-azure-predictive-maintenance <br>
Synthetic data from 100 machines over one year. Hourly readings from 4 sensors (voltage, rotation, pressure, vibration). Includes maintenance logs, error codes, and 761 component failures across 5 failure types. <br>
License: CC BY 4.0

## Weather Data 
### ERA5 Reanalysis Dataset
Link: https://cds.climate.copernicus.eu/cdsapp#!/dataset/reanalysis-era5-single-levels <br>
Global hourly weather and climate data from 1940–present. Provides hundreds of variables including temperature, pressure, humidity, wind speed and direction, precipitation, radiation, and sea-surface conditions at surface and multiple pressure levels. Data can be extracted for any location worldwide or regional/global grids. <br>
License: CC BY 4.0

### Open-Meteo Historical and Forecast Weather
Link: https://open-meteo.com <br>
Global historical and forecast weather data, with hourly and daily resolution. Variables include temperature, precipitation, wind speed/direction, humidity, cloud cover, and solar radiation. Data can be extracted for any location worldwide, or for small regional bounding boxes.  <br>
License: CC BY 4.0


## Energy & Markets
### EIA Open Data (U.S. Energy Information Administration)
Link: https://www.eia.gov/opendata/ <br>
Large catalog of U.S. energy time series via API and bulk files: electricity load/generation & fuel mix, petroleum, natural gas, prices, plant-level stats. Free API key for API access (bulk download doesn’t require a key). Great for grid-scale demand/generation baselines, as well as feature engineering.  <br>
License: Public domain (U.S. Government data) — reuse allowed with attribution per EIA “Copyrights & Reuse.” (https://www.eia.gov/about/copyrights_reuse.php)

## Weather Data
### NOAA Integrated Surface Database (ISD)
Link: https://www.ncei.noaa.gov/products/land-based-station/integrated-surface-database (AWS mirror: s3://noaa-isd-pds) <br>
Global hourly & synoptic station observations from 35k+ stations (many back to 1901): temperature, wind, pressure, precipitation, cloud data, etc. Actively updated and ideal as exogenous regressors complementary to reanalysis (e.g., ERA5).  ￼<br>
License: Open to the public; attribution requested; no endorsement implied (per NOAA Open Data dissemination on AWS). https://registry.opendata.aws/noaa-isd/ ￼
