# Azure Blob Storage Data Ingestion

## What is the Azure Blob Ingestion Component?

The Azure Blob ingestion component (`PythonAzureBlobSource`) is a Python-based data source that reads time series data from Azure Blob Storage directly into Polars DataFrames without requiring Apache Spark.

## Key Features

- **Spark-Free Operation**: Pure Python implementation, no Spark infrastructure required
- **Flexible Authentication**: Supports both SAS token and account key authentication
- **Pattern Matching**: Use glob patterns or specify exact blob names
- **Batch Processing**: Combine multiple files into a single DataFrame or process individually
- **Lazy Evaluation**: Returns Polars LazyFrames for memory-efficient processing

## How It Works

The component follows these steps:

1. **Authentication**: Connects to Azure Blob Storage using SAS token or account key
2. **Discovery**: Lists blobs matching the specified pattern or names
3. **Download**: Retrieves blob data into memory as BytesIO streams
4. **Parsing**: Reads parquet data into Polars DataFrames
5. **Combination**: Optionally concatenates multiple files into a single DataFrame

## Usage Examples

### Basic Usage with SAS Token

```python
from rtdip_sdk.pipelines.sources import PythonAzureBlobSource

source = PythonAzureBlobSource(
    account_url="https://{ACCOUNT-NAME}.blob.core.windows.net",
    container_name="your-container",
    credential="?sv=2020-10-02&ss=btqf...",  # SAS token
    file_pattern="*.parquet",
    combine_blobs=True
)

df = source.read_batch()
```

### Using Account Key Authentication

```python
source = PythonAzureBlobSource(
    account_url="https://{ACCOUNT-NAME}.blob.core.windows.net",
    container_name="your-container",
    credential="{ACCOUNT-KEY}",
    file_pattern="data/*.parquet"
)

df = source.read_batch()
```

### Reading Specific Files

```python
source = PythonAzureBlobSource(
    account_url="https://{ACCOUNT-NAME}.blob.core.windows.net",
    container_name="your-container",
    credential="{CREDENTIAL}",
    blob_names=["file1.parquet", "file2.parquet", "file3.parquet"]
)

df = source.read_batch()
```

## Configuration Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `account_url` | str | Required | Azure Storage account URL |
| `container_name` | str | Required | Blob container name |
| `credential` | str | Required | SAS token (with `?`) or account key |
| `file_pattern` | str | `"*.parquet"` | Glob pattern for matching blobs |
| `blob_names` | List[str] | `None` | Specific blob names (overrides pattern) |
| `combine_blobs` | bool | `True` | Combine files into single DataFrame |
| `eager` | bool | `False` | Return DataFrame vs. LazyFrame |

## Authentication Methods

### SAS Token
Recommended for time-limited access with specific permissions.

```bash
export AZURE_SAS_TOKEN="?sv=2020-10-02&ss=btqf..."
```

### Account Key
Recommended for internal services requiring full access.

```bash
export AZURE_ACCOUNT_KEY="your-account-key"
```

## Requirements

- Python package: `azure-storage-blob`
- Data format: Parquet files
- Python 3.8+

## See Also

- Implementation: [azure_blob.py](src/sdk/python/rtdip_sdk/pipelines/sources/python/azure_blob.py)
