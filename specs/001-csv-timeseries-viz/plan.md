# Implementation Plan: CSV Time-Series Workshop Viewer

**Branch**: `001-csv-timeseries-viz` | **Date**: 2026-04-16 | **Spec**: [spec.md](./spec.md)  
**Input**: Feature specification from `/specs/001-csv-timeseries-viz/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/plan-template.md` for the execution workflow.

## Summary

Deliver a single-session **Streamlit** app that lets a workshop presenter **upload a CSV**, **preview the first rows**, **choose one timestamp column and one numeric column**, **validate/coerce those columns**, and **render one interactive Plotly time-series line chart** (pan/zoom/hover). Implementation follows five vertical steps aligned with the spec: upload → preview → column selectors → validation → chart. The codebase stays **minimal** (one primary module plus a tiny helper module, or a single file if preferred during implementation) with **no** filters, KPIs, thresholds, insights, or extra charts.

## Technical Context

**Language/Version**: Python 3.11+ (3.12 acceptable)  
**Primary Dependencies**: `streamlit`, `pandas`, `plotly` (constitution: pandas for tables, Plotly for charts)  
**Storage**: N/A — data held in memory for the browser session (`st.session_state`); no database  
**Testing**: Optional manual workshop validation; automated tests not required for v1 demo unless explicitly added later  
**Target Platform**: Local or hosted Streamlit (desktop browser)  
**Project Type**: single-page web app (Streamlit)  
**Performance Goals**: Responsive for typical workshop CSVs (thousands to low tens of thousands of rows); show feedback if load is slow  
**Constraints**: No auth; single-user session; graceful handling of bad CSV and bad column picks per FR-009  
**Scale/Scope**: One upload widget, one preview table, two selectors, one chart  

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

Verify alignment with `.specify/memory/constitution.md` (Telemetry Explorer: Streamlit CSV visualization demo):

- **Simplicity & readability**: The plan avoids extra layers, frameworks, or abstractions unless the feature spec requires them.
- **Data stack**: Tabular work uses **pandas**; charts use **Plotly**. Any exception MUST be justified in **Complexity Tracking** below.
- **Column selection UX**: User flows expose which columns are used and make changing them obvious (no hidden or implicit selection).
- **CSV resilience**: Upload/parse failures are handled with clear user-facing outcomes (no silent crashes).
- **Demo velocity**: Schedule and design favor a working demo over production-grade depth unless the spec explicitly demands otherwise.
- **No over-engineering**: New dependencies or patterns need a short justification; otherwise prefer the simpler approach.

**Gate result**: **PASS** — Stack matches constitution; structure is two small modules or one file; no extra services or patterns.

Violations MUST be listed in **Complexity Tracking** with rationale.

## Implementation steps (workshop-fast path)

1. **CSV upload** — `st.file_uploader` (CSV only); on success, parse bytes with `pandas.read_csv` inside `try/except`; on failure, `st.error` with a plain message and stop.
2. **Data preview** — After successful load, `st.dataframe` (or `st.table`) for `head(n)` only (e.g. 10–20 rows) in the main area per wireframe.
3. **Column selection UI** — Sidebar: `st.selectbox` for timestamp column, `st.selectbox` for numeric column, options = `df.columns` (both lists show all columns; user explicitly picks—no auto-filtering per simplicity).
4. **Data type validation** — Before plotting: `pd.to_datetime(..., errors="coerce")` for time; `pd.to_numeric(..., errors="coerce")` for measurement; require both columns selected; if all time or all numeric coerce to NaN, show `st.warning`/`st.error` and skip chart.
5. **Chart rendering** — Build a single Plotly line figure (`plotly.express.line` or equivalent), x = parsed time, y = numeric series; `st.plotly_chart(..., use_container_width=True)` for zoom/pan/hover.

Re-check **Constitution Check** after design: still **PASS**.

## Project Structure

### Documentation (this feature)

```text
specs/001-csv-timeseries-viz/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)

```text
app.py                 # Streamlit entry: layout, upload, selectors, messages, chart
csv_timeseries.py      # Optional: load_csv, coerce_time_series, coerce_numeric, build_line_figure
requirements.txt       # streamlit, pandas, plotly
```

**Structure Decision**: **Two Python files** for readability: `app.py` holds all Streamlit UI; `csv_timeseries.py` holds small pure helpers (pandas/plotly) so the demo can be skimmed quickly. If the team prefers absolute minimal file count, fold `csv_timeseries.py` into `app.py` without changing behavior.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

No violations — table not used.
