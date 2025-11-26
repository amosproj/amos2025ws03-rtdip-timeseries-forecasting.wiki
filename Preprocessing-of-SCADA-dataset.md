# SCADA Dataset Preprocessing 

This document explains the preprocessing pipeline we used for the open wind farm SCADA data (Kelmarsh). It includes **what the script does**, **how to run it on HPC**, **outputs**, **limitations**, and how it meets the acceptance criteria.

---

## Quick Start (TL;DR)

```bash
# 1) Activate your Python env
micromamba activate kelmarsh    # or: conda activate kelmarsh

# 2) Make sure your raw/interim CSVs are present (Kelmarsh_SCADA_* folders)
echo "$PROJ_WORK"
ls -1 "$PROJ_WORK/data/kelmarsh/interim"

# 3) Run the preprocessor (merges + cleans + features)
python scripts/kelmarsh/gb_merge_prepare.py --base "$PROJ_WORK/data/kelmarsh/interim"

# 4) Check outputs
ls -lh "$PROJ_WORK/data/kelmarsh/processed"
cat "$PROJ_WORK/data/kelmarsh/processed/_reports/first_prepared_all_summary.txt"
```

**Result example (our run):**
- **Rows**: 485,401
- **Columns**: 280
- **Turbines** (`item_id`): 6
- **Time span**: 2019-01-01 00:00:00 to 2021-06-16 08:20:00
- Files created under: `data/kelmarsh/processed/`

---

## What the script does

Script: `scripts/kelmarsh/gb_merge_prepare.py`

1. **Find & Read all turbine CSVs**  
   Detects CSV delimiter & header line per file; reads with consistent columns.
2. **Make column names clean & unique**  
   Normalizes whitespace, fixes degree symbols, and adds suffixes for duplicates.
3. **Merge into one DataFrame**  
   Adds `item_id` based on turbine number parsed from file name.
4. **Drop rows with missing target**  
   Uses **`Power (kW)`** as the target; rows with missing target are removed.
5. **Timestamp parsing & sort**  
   Converts `Date and time` to `datetime` and sorts by timestamp + turbine.
6. **Remove non-informative columns**  
   Drops columns that are entirely null or constant.
7. **Remove sparse columns**  
   Drops columns where **≥ 70%** of values are missing.
8. **Time features**  
   Adds `year, month, dayofyear, week, dow, hour, minute`.
9. **Write outputs**  
   - Parquet: `data/kelmarsh/processed/first_prepared_all_scada.parquet`
   - Reports (for Git):  
     - `_reports/first_prepared_all_summary.txt`  
     - `_reports/first_prepared_all_stats.json`  
     - `_reports/first_prepared_all_schema.json`

> The `_reports/*` files are small and are what we **commit** to the repo to prove the work. The parquet stays on HPC.

---

## Reproduce on HPC (step-by-step)

```bash
# (A) Environment
micromamba activate kelmarsh  # or: conda activate kelmarsh

# (B) Ensure project path
export PROJ_WORK="${WORK:-$HOME}/amos_timeseries"
echo "export PROJ_WORK=\"$PROJ_WORK\"" >> ~/.bashrc

# (C) Verify raw/interim data exists
find "$PROJ_WORK/data/kelmarsh/interim" -type f -name 'Turbine_Data_Kelmarsh_*.csv' | head

# (D) Run
python scripts/kelmarsh/gb_merge_prepare.py --base "$PROJ_WORK/data/kelmarsh/interim"

# (E) Inspect outputs
ls -lh "$PROJ_WORK/data/kelmarsh/processed"
cat "$PROJ_WORK/data/kelmarsh/processed/_reports/first_prepared_all_summary.txt"
```

**Optional:** filter to a single year
```bash
python scripts/kelmarsh/gb_merge_prepare.py --base "$PROJ_WORK/data/kelmarsh/interim" --year 2020
```

---

## Outputs

- `data/kelmarsh/processed/first_prepared_all_scada.parquet` (~0.5GB in our run)
- `data/kelmarsh/processed/_reports/first_prepared_all_summary.txt`
- `data/kelmarsh/processed/_reports/first_prepared_all_stats.json`
- `data/kelmarsh/processed/_reports/first_prepared_all_schema.json`

`first_prepared_all_summary.txt` example:
```
Rows: 485401
Columns: 280
item_id turbines: 6
Time span: 2019-01-01 00:00:00 — 2021-06-16 08:20:00
Dropped empty/constant: 180
Dropped sparse(>=70% NaN): 12
```

---

## Limitations / Notes

- We drop rows where **`Power (kW)`** is missing (this removed ~1.30M rows in our run).
- We do **column quality-based removal** (all-null, constant, ≥70% missing) instead of semantic column auditing.
- Timestamp parsing uses pandas auto-detection; inconsistent formats become `NaT` and are sorted out.
- No physics validation: units are assumed as provided; no turbine-specific corrections.
- No timezone normalization beyond the CSV content.
- For large merges you may see a fragmentation warning; acceptable for now.

**Potential future improvements**
- Add a column dictionary for the most important sensors.
- Make the sparse threshold configurable.
- Validate/align timezones.
- Minimal schema/unit tests to catch accidental changes.

---