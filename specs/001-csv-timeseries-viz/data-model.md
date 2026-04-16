# Data Model: CSV Time-Series Workshop Viewer

## Uploaded table

| Concept | Description |
|---------|-------------|
| **Source** | User-uploaded CSV file in the current browser session |
| **Shape** | Rows = observations; columns = raw CSV headers (strings) |
| **Lifecycle** | Created on successful parse; replaced when a new file is uploaded; cleared on parse failure |
| **Preview** | First *n* rows only shown in UI (not full table requirement) |

## Time axis selection

| Field | Description |
|-------|-------------|
| **Selected column** | Exactly one column name from the uploaded table |
| **Interpretation** | Values coerced to datetime for ordering on the horizontal axis |
| **Validation** | Coercion must yield at least one valid timestamp to plot; otherwise user message (FR-005, FR-009) |

## Measurement selection

| Field | Description |
|-------|-------------|
| **Selected column** | Exactly one column name from the uploaded table |
| **Interpretation** | Values coerced to numeric for the vertical axis |
| **Validation** | Coercion must yield at least one valid numeric point to plot; otherwise user message (FR-006, FR-009) |

## Chart view

| Field | Description |
|-------|-------------|
| **Input** | Aligned series: parsed time + coerced numeric (same index, rows with either axis invalid typically dropped for plotting) |
| **Output** | Single line series in one chart area; interactive zoom/pan/hover (FR-007, FR-008) |
| **Constraints** | No second chart; no derived KPIs (FR-010) |

## State transitions (conceptual)

1. **No file** → empty instructions; no preview/chart  
2. **File load success** → preview available; selectors populated  
3. **Selections incomplete** → message instead of chart  
4. **Selections invalid after coercion** → warning/error; no misleading chart  
5. **Selections valid** → chart rendered  
6. **New upload** → return to step 2 with new data  
