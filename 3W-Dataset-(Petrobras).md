## General Information

The 3W Dataset consists of 1.984 CSV files. Each file is a Independent time series. It does not make sense to merge these files into one dataframe as they are independent of each other. The different time series are all rather short (according to my observations) which makes it hard to apply TS forecasting here.

## Overview

The **3W Dataset** is a real industrial time-series dataset collected from **Petrobras offshore oil wells**.  
It is used as a benchmark dataset for **fault/anomaly detection** in industrial systems.

- **Data type**: Multivariate time series
- **Domain**: Oil &amp; Gas production
- **Sampling rate**: 1 Hz (typical in the dataset files)
- **License**: MIT
- **Source**: https://github.com/ricardovvargas/3w_dataset


## Dataset Structure

The dataset is organized into **folders labeled from `0` to `8`** (as provided in the repository structure). Each folder holds a different type of anomaly.

```text
data/
├── 0/ -> Normal, no anomalies
├── 1/ -> Abrupt Increase of BSW
├── 2/ -> Spurious Closure of DHSV
├── 3/ -> Severe Slugging
├── 4/ -> Flow Instability
├── 5/ -> Rapid Productivity Loss
├── 6/ -> Quick Restriction in PCK
├── 7/ -> Scaling in PCK
└── 8/ -> Hydrate in Production Line
```

Each folder contains multiple CSV files.
Each CSV file corresponds to <strong>one well recording over time</strong> (a single time series segment).

<h2>What Is a "Class" in This Dataset?</h2>
<p>The label is stored in the <code>class</code> column <strong>per timestamp</strong>:</p>
<ul>
<li><code>class = 0</code> → <strong>Normal</strong></li>
<li><code>class = 10(1-8)</code> → <strong>Transition from normal to fault. Last number depends on the kind of anomaly</strong></li>
<li><code>class = (1-8)</code> → <strong>Fault. The exact number depends on the kind of anomaly</strong></li>
</ul>
<p>Important:</p>
<ul>
<li>This label is <strong>ground truth</strong> from the dataset authors.</li>
<li>It is not inferred by the preprocessing step.</li>
</ul>

<h2>CSV File Format</h2>
<p>Each CSV file contains time-indexed sensor measurements.</p>
<h3>Columns</h3>

Column | Meaning (as interpreted from dataset naming) | Type
-- | -- | --
timestamp | Measurement time | datetime
P-PDG | Pressure variable (sensor tag) | Pressure
P-TPT | Pressure variable (sensor tag) | Pressure
T-TPT | Temperature variable (sensor tag) | Temperature
P-MON-CKP | Pressure variable (sensor tag) | Pressure
T-JUS-CKP | Temperature variable (sensor tag) | Temperature
P-JUS-CKGL | Pressure variable (sensor tag) | Pressure
T-JUS-CKGL | Temperature variable (sensor tag) | Temperature
QGL | Flow-rate variable (sensor tag) | Flow
class | Ground truth label | 0 / 1


<blockquote>
<p>Note: The dataset uses Petrobras-style tag naming. The preprocessing keeps the original names unchanged.</p>
</blockquote>


<h2>Missing Values</h2>
<p>Some sensors may contain missing values depending on instrumentation availability in a file (example: <code>T-JUS-CKGL</code> can be entirely missing in some CSVs).</p>
<p>Missing values are expected and must be handled during preprocessing.</p>


<h2>Preprocessing Goals in AMOS</h2>
<p>The preprocessing pipeline must:</p>
<ul>
<li>Load the dataset and perform <strong>initial inspection</strong> (schema, dtypes, missing values)</li>
<li>Standardize timestamps and ensure data is <strong>sorted chronologically</strong></li>
<li>Handle missing/invalid values consistently</li>
<li>Preserve labels and physical variable names</li>
<li>Produce a unified dataset that can be reused by later pipeline steps</li>
<li>Provide reusable utilities (high-level functions) for future datasets</li>
<li>Be documented in the Wiki and validated locally</li>
</ul>


<h2>Preprocessing Implementation</h2>
<h3>RTDIP Component</h3>
<p>A dedicated preprocessing component is implemented:</p>
<pre><code class="language-text">src/sdk/python/rtdip_sdk/pipelines/preprocessing/three_w/
├── three_w_preprocessing.py
├── preprocess_utils.py
└── __init__.py
</code></pre>
<h3>Component Responsibilities</h3>
<ul>
<li>Load all CSV files from selected dataset folders</li>
<li>Add metadata columns:
<ul>
<li><code>scenario_id</code> (folder id as string)</li>
<li><code>well_file</code> (source filename)</li>
</ul>
</li>
<li>Convert <code>timestamp</code> → <code>datetime</code></li>
<li>Sort by <code>timestamp</code></li>
<li>Handle missing values using a configurable strategy</li>
<li>Optimize numeric dtypes (e.g., float32) to reduce memory usage</li>
<li>Validate the final schema (required columns, dtype consistency)</li>
</ul>


<h2>Output Dataset (Unified DataFrame)</h2>
<p>After preprocessing, the dataset is returned as a single DataFrame with the following structure:</p>
<pre><code class="language-text">timestamp      datetime64[ns]
P-PDG                 float32
P-TPT                 float32
T-TPT                 float32
P-MON-CKP             float32
T-JUS-CKP             float32
P-JUS-CKGL            float32
QGL                   float32
class                   int64
scenario_id            object
well_file              object
</code></pre>
<h3>Guarantees</h3>
<ul>
<li>Timestamps are standardized (<code>datetime64[ns]</code>)</li>
<li>Data is sorted chronologically</li>
<li>No missing values remain in required numeric columns (depending on chosen strategy)</li>
<li><code>class</code> values are preserved from source data</li>
<li>Metadata columns are added for traceability</li>
</ul>


<h2>Output Export Format (CSV / Parquet)</h2>
<p>To support downstream usage (decomposition, anomaly detection, training), the preprocessed dataset can be exported as:</p>
<h3>1) Parquet</h3>
<p><strong>Why</strong>: Faster I/O, smaller size, preserves schema and types, better for large datasets.</p>
<pre><code class="language-text">amos_team_resources/3w/preprocessing/outputs/
└── three_w_preprocessed.parquet
</code></pre>
<h3>2) CSV</h3>
<p><strong>Why</strong>: Easy to inspect manually, but slower and larger.</p>
<pre><code class="language-text">amos_team_resources/3w/preprocessing/outputs/
└── three_w_preprocessed.csv
</code></pre>

<h2>Notebook Demonstration</h2>
<p>A Jupyter notebook is provided in the <code>amos_team_ressources/3w/preprocessing/</code> folder to:</p>
<ul>
<li>Run preprocessing on all folders</li>
<li>Inspect missing values and dtypes</li>
<li>Visualize signals and class distribution</li>
<li>Confirm the exported output format (Parquet/CSV)</li>
</ul>


<h2>Figures</h2>

<blockquote>
<img width="829" height="332" alt="Screenshot 2026-01-12 at 6 47 22 PM" src="https://github.com/user-attachments/assets/197ed29b-5760-411a-b551-04c8da1de75d" />
<p><strong>Figure 1 — 
</strong>
<em>dataset analysis after preprocessing</em></p>
</blockquote>

<blockquote>
<img width="383" height="705" alt="Screenshot 2026-01-12 at 6 48 53 PM" src="https://github.com/user-attachments/assets/0cf75ba0-e44c-4597-9acc-2df8a9304566" />
<p><strong>Figure 2 — 
</strong>
<em>Basic Dataset Overview</em></p>
</blockquote>




<blockquote>
<img width="495" height="154" alt="Screenshot 2026-01-12 at 6 50 24 PM" src="https://github.com/user-attachments/assets/5ebc4ff0-c130-4e40-8280-800426d94496" />
<p><strong>Figure 3 — 
</strong>
<em>Timestamp inspection</em></p>
</blockquote>

<blockquote>
<img width="835" height="234" alt="Screenshot 2026-01-12 at 6 52 12 PM" src="https://github.com/user-attachments/assets/307e81ea-d792-4c3d-8622-270d2b0174a4" />
<p><strong>Figure 4 — 
</strong>
<em>dataset signal visualization (P-TPP) pressure</em></p>
</blockquote>


<blockquote>
<img width="835" height="234" alt="Screenshot 2026-01-12 at 6 53 39 PM" src="https://github.com/user-attachments/assets/45c45ecb-e5de-41e4-9195-04dedb396aac" />

<p><strong>Figure 5 —
</strong>
<em>class distribution / fault vs normal comparison plot</em></p>
</blockquote>


<h2>Testing (Local)</h2>
<p>A functional test script is provided:</p>
<pre><code class="language-text">amos_team_resources/3w/preprocessing/test_three_w_preprocessing.py
</code></pre>
<p>This test validates:</p>
<ul>
<li>component import</li>
<li>successful run</li>
<li>output schema correctness</li>
</ul>

<h2>References</h2>
<ul>
<li>Dataset repository:
<a href="https://github.com/ricardovvargas/3w_dataset">https://github.com/ricardovvargas/3w_dataset</a></li>
</ul>
<pre><code></code></pre>
</body></html>