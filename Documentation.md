# Build and Deploy Documentation

## Overview

This guide covers building the RTDIP Forecasting Components development environment and running the data pipeline. The process uses VS Code Dev Containers with micromamba for dependency management.

## Prerequisites

- Git
- Visual Studio Code
- Docker Desktop
- VS Code Dev Containers extension
- Azure Storage credentials (for data fetching)

## Build Process

### 1. Clone Repository
```bash
git clone https://github.com/amosproj/amos2025ws03-rtdip-timeseries-forecasting.git
cd amos2025ws03-rtdip-timeseries-forecasting
code .
```

### 2. Build Dev Container

The project uses a custom dev container configuration (updated in Sprint 5 due to dependency changes).

**Steps:**
1. VS Code will detect `.devcontainer` configuration
2. Click "Reopen in Container" when prompted
3. Container build takes 5-10 minutes
4. If extensions fail to load, reload the VS Code window

**Manual rebuild:**
- Open Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`)
- Run: `Dev Containers: Rebuild Container`

### 3. Activate Micromamba Environment

Once inside the dev container:
```bash
micromamba activate rtdip-sdk
```

## Running the Pipeline

### Stage 1: Data Fetching from Azure

**Setup credentials:**

Create `.env` file in project root:
```bash
AZURE_STORAGE_ACCOUNT=<your_account>
AZURE_STORAGE_KEY=<your_key>
AZURE_CONTAINER_NAME=<container_name>
```

**Run data fetch:**
```bash
python3 amos_team_resssources/shell/preprocessing/preprocess_shell_data.py
```

This downloads all parquet files from Azure Storage and aggregates them into a master training dataset (several GB).

**Run Training:**
```bash
python3 amos_team_resources/shell/training/train_comparison.py
```
**Run Visualization:**
```bash
jupyter notebook amos_team_resources/shell/visualisation/forecasting_visualization.ipynb
```

All visualizations are automatically saved to `output_images/`


## Testing

### Run Full Test Suite

From repository root:
```bash
pytest -v
```

**Expected results:**
- ~786 tests pass
- 2 tests skipped (EIA API key not provided, dependency issue)
- Runtime: ~15-20 minutes (one test takes ~10 minutes alone)

### Run Specific Tests
```bash
pytest tests/forecasting/ -v
```

## CI/CD Pipeline

**Current Status:** CI/CD workflows are outdated due to Sprint 5 dependency changes. Pipeline will be updated in Sprint 6.

## Troubleshooting

**VS Code extensions not loading:**
- Reload window: `Ctrl+Shift+P` → "Developer: Reload Window"

**Credential errors in logs:**
- The data fetch script has been patched to prevent credential leakage
- Ensure `.env` file is in `.gitignore`

**Memory issues:**
- Full pipeline requires a lot of RAM
- Consider running on cloud VM or limiting dataset size for testing


## Deployment

[TO BE ADDED: Production deployment steps will be documented after CI/CD pipeline is finalized in Sprint 6]

