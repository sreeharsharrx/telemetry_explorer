# Problem Statement

Users often receive telemetry or time-series data in CSV format.

They need a quick and simple way to:
- upload the data
- visualize trends over time

Existing tools like Excel are slow or manual for quick exploration.

## Goal

Build a lightweight Streamlit app where a user can:
- upload a CSV file
- select a timestamp column
- select a numeric column
- view a time-series chart

This is intended for quick data exploration and workshop demonstration.

## Scope

### In Scope
- CSV upload
- Data preview
- Timestamp column selection
- Numeric column selection
- Single time-series chart

### Out of Scope
- Thresholds
- Insights
- KPIs
- Filters
- Multiple charts
- Real-time streaming
- Database connectivity
