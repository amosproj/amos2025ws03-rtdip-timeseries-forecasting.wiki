## Quick Start
- Paste the path to your SCADA folder in the second cell
- Run all cells sequentially

## What it does
### 1. Merge CSV files into a single Dataframe
Each turbine has its own CSV file. All files are read and merged into one consolidated DataFrame.
An additional column, item_id, is created to distinguish between turbines.

### 2. Remove Rows Where the Target is Missing
The "Power (kW)" column is used as the target variable.
Out of 316,224 rows, 2,784 contain no power value. These rows are removed from the DataFrame.

### 3. Timestamp Conversion
String-based timestamps are converted into proper datetime objects.

### 4. Chronological Sorting
Sorts all records by timestamp and item_id

### 5. Removal of Empty or Non-Informative Columns
Columns containing only missing values or a single constant value are removed

### 6. Removal of Sparse Columns
Columns with at least 70% missing values are removed, as they provide insufficient information

### 7. Time Feature Engineering
Imported from the Shell Preprocessing

## Output Files
first_prepared_2020_scada.parquet - Preprocessed dataset

## Limitations
- The SCADA dataset contains 299 columns. A full semantic evaluation of all sensor fields was not feasible. Instead, columns were removed based on clear quality issues (e.g., all missing values, only a single value, or extremely sparse data).