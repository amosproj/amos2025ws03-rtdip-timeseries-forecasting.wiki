## Quick Start
- Place ShellData.csv in the same directory as the notebook
- Run all cells sequentially

## What It Does
### 1. Value Column Separation
Separates numeric sensor readings from error messages:
- Valid numbers stay in Value column
- Error messages moved to Value_str column
- Errors marked with Value = -1

### 2. Timestamp Conversion
Converts string timestamps to datetime objects:
- Handles multiple timestamp formats
- Creates EventTime_DT column
- Invalid timestamps become NaT

### 3. Status One-Hot Encoding
Converts categorical status into binary flags:
- Status_Bad
- Status_Good
- Status_Questionable
- Status_Substituted, Good

### 4. Time Feature Engineering
Extracts temporal features for modeling:
- EventTime_day: Day of month (1-31)
- EventTime_week: Week number (1-52)
- EventTime_seconds: Seconds since midnight (0-86,399)
- EventTime_month: Month name (categorical)
- EventTime_weekday: Day name (categorical)

### 5. Missing Value Handling
- Removes rows with invalid timestamps
- Drops rows with missing values
- Retains 99.97% of original data

### 6. Chronological Sorting
- Sorts all records by timestamp

### 7. Outlier Detection
- Identifies extreme values (beyond 10 sigma)
- Marks corrupted data as errors
- Uses median + MAD

## Output Files
- ShellData_preprocessed_final.parquet - Final preprocessed dataset
- ShellData_preprocessed_sample.csv - 100k row sample for inspection
- ShellData_preprocessed_metadata.json - Dataset statistics and metadata
- (optional) checkpoint_*.parquet - notebook checkpoints  