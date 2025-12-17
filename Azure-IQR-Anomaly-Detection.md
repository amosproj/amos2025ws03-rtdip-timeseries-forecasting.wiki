<html><head></head><body><h1>Azure IQR Anomaly Detection</h1>
<p>A pipeline component that detects anomalies in Shell TagMeasurements data stored in Azure Blob Storage using the Interquartile Range (IQR) method.</p>
<p><strong>Location:</strong> <code>src/sdk/python/rtdip_sdk/pipelines/anomaly_detection/spark/azure_iqr_anomaly_detection.py</code></p>
<h2>Quick Start</h2>
<pre><code class="language-python">from rtdip_sdk.pipelines.anomaly_detection.spark.azure_iqr_anomaly_detection import AzureIqrAnomalyDetection
from pyspark.sql import SparkSession

# Initialize Spark
spark = SparkSession.builder.appName("AnomalyDetection").getOrCreate()

# Create detector
detector = AzureIqrAnomalyDetection(
    account_url="azassaexdseq00039ewduni.blob.core.windows.net",
    container_name="rtimedata",
    credential="?sv=...",
    threshold=1.5
)

# Read and convert data
lazy_df = detector.read_batch()
df = spark.createDataFrame(lazy_df.collect().to_pandas())

# Detect anomalies
anomalies = detector.detect(df)
print(f"Found {anomalies.count()} anomalies")
</code></pre>
<h2>Parameters</h2>

Parameter | Default | Description
-- | -- | --
account_url | Required | Azure Storage URL (without https://)
container_name | Required | Blob container name
credential | Required | SAS token or access key
threshold | 1.5 | IQR multiplier (higher = fewer anomalies)
use_rolling_window | False | Enable rolling window detection
window_size | 30 | Rolling window size in data points


<h2>How It Works</h2>
<p><strong>Static IQR:</strong> Calculates global Q1 and Q3, flags values outside <code>[Q1 - 1.5×IQR, Q3 + 1.5×IQR]</code></p>
<p><strong>Rolling IQR:</strong> Adapts to trends by computing quartiles over a sliding window</p>
<p><strong>Threshold guide:</strong></p>
<ul>
<li>1.5 = Standard (default, ~0.7% anomalies)</li>
<li>2.0 = Conservative (~0.14% anomalies)</li>
<li>3.0 = Very conservative (~0.003% anomalies)</li>
</ul>
<h2>Working with Large Datasets</h2>
<p>For Shell's 214M rows, use one of these strategies:</p>
<p><strong>1. Sampling</strong> (fastest for exploration)</p>
<pre><code class="language-python">df_sample = df.sample(fraction=0.001)  # 0.1% sample
anomalies = detector.detect(df_sample)
</code></pre>
<p><strong>2. Process by tag</strong> (recommended for production)</p>
<pre><code class="language-python">tags = ["TAG_001", "TAG_002"]
for tag in tags:
    df_tag = df.filter(df.TagName == tag)
    anomalies = detector.detect(df_tag)
    anomalies.write.parquet(f"/outputs/anomalies_{tag}.parquet")
</code></pre>
<p><strong>3. Time-based chunks</strong></p>
<pre><code class="language-python">df_jan = df.filter((col("timestamp") &gt;= "2024-01-01") &amp; (col("timestamp") &lt; "2024-02-01"))
anomalies = detector.detect(df_jan)
</code></pre>
<h2>Common Issues</h2>
<p><strong>LazyFrame error:</strong> The Azure source returns Polars LazyFrame, not PySpark DataFrame</p>
<pre><code class="language-python"># Fix: Convert to PySpark
lazy_df = detector.read_batch()
df = spark.createDataFrame(lazy_df.collect().to_pandas())
</code></pre>
<p><strong>Memory error:</strong> Dataset too large for driver memory</p>
<pre><code class="language-python"># Fix: Use sampling
df_sample = df.sample(fraction=0.01)
</code></pre>
<p><strong>Slow performance:</strong> Usually network speed related (Azure download)</p>
<pre><code class="language-python"># Fix: Use smaller samples or run on cloud compute
df_sample = df.sample(fraction=0.001)
</code></pre>
<p><strong>Import errors:</strong> Ensure correct import paths</p>
<pre><code class="language-python"># Correct:
from rtdip_sdk.pipelines._pipeline_utils.models import Libraries
# Wrong:
from src.sdk.python.rtdip_sdk.pipelines._pipeline_utils.models import Libraries
</code></pre>
<h2>Output Format</h2>
<p>Returns only anomaly rows with:</p>
<ul>
<li>All original columns preserved</li>
<li><code>is_anomaly</code>: Boolean (always True)</li>
<li><code>lower_bound</code>: Lower threshold</li>
<li><code>upper_bound</code>: Upper threshold</li>
</ul>
<h2>Data Preprocessing</h2>
<p>Automatically handles Shell conventions:</p>
<ul>
<li><code>EventTime</code> → <code>timestamp</code></li>
<li><code>Value</code> → <code>value</code></li>
<li>Removes null values in critical columns</li>
</ul>
<h2>Example: Production Workflow</h2>
<pre><code class="language-python">from rtdip_sdk.pipelines.anomaly_detection.spark.azure_iqr_anomaly_detection import AzureIqrAnomalyDetection
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("AnomalyDetection").getOrCreate()

detector = AzureIqrAnomalyDetection(
    account_url="azassaexdseq00039ewduni.blob.core.windows.net",
    container_name="rtimedata",
    credential="?sv=...",
    threshold=1.5
)

# Read data
lazy_df = detector.read_batch()
df = spark.createDataFrame(lazy_df.collect().to_pandas())

# Get tags
tags = [row.TagName for row in df.select("TagName").distinct().collect()]

# Process each tag
for tag in tags:
    df_tag = df.filter(df.TagName == tag)
    anomalies = detector.detect(df_tag)
    
    # Save results
    anomalies.write.mode("overwrite").parquet(f"/outputs/anomalies_{tag}.parquet")
    print(f"{tag}: {anomalies.count()} anomalies detected")
</code></pre>
<h2>Dependencies</h2>
<p>Reuses existing components:</p>
<ul>
<li><code>IqrAnomalyDetection</code> - Base static IQR</li>
<li><code>IqrAnomalyDetectionRollingWindow</code> - Rolling window IQR</li>
<li><code>PythonAzureBlobSource</code> - Azure data ingestion</li>
</ul></body></html>