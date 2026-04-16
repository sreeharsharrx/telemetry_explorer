# Quickstart: CSV Time-Series Workshop Viewer

## Prerequisites

- Python 3.11+ installed
- This repository checked out on branch `001-csv-timeseries-viz` (or `main` once merged)

## Install

From the repository root:

```bash
python -m venv .venv
```

Activate the virtual environment (Windows PowerShell):

```powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

(Create `requirements.txt` during implementation with `streamlit`, `pandas`, and `plotly` pinned loosely, e.g. `>=` minimum versions suitable for the workshop.)

## Run

```bash
streamlit run app.py
```

Open the URL shown in the terminal (default `http://localhost:8501`).

## Workshop check (manual)

1. Upload a valid CSV with a time-like column and a numeric column.
2. Confirm preview shows expected headers and first rows.
3. Pick timestamp and numeric columns; confirm a single line chart appears.
4. Try zoom/hover on the chart.
5. Upload a non-CSV or broken file; confirm a clear error and no crash.
6. Pick columns that fail coercion; confirm a clear message and no blank crash.
