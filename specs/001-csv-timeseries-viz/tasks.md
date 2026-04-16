---
description: "Task list for CSV Time-Series Workshop Viewer (Streamlit)"
---

# Tasks: CSV Time-Series Workshop Viewer

**Input**: Design documents from `C:\Harsha\Testappsdd\telemetry_explorer\specs\001-csv-timeseries-viz\`  
**Prerequisites**: [plan.md](./plan.md), [spec.md](./spec.md), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/README.md](./contracts/README.md)

**Tests**: Not requested in spec — no automated test tasks.

**Organization**: Phases follow user story priority (P1 → P2 → P3), with small tasks aligned to: setup → upload → preview → column typing → dropdowns → datetime/numeric coercion → Plotly chart → errors.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: User story from [spec.md](./spec.md) (`US1`, `US2`, `US3`)
- Paths are relative to repository root `C:\Harsha\Testappsdd\telemetry_explorer\`

## Phase 1: Setup (project and dependencies)

**Purpose**: Initialize Python project files and dependencies (user list items **1**).

- [ ] T001 Create `requirements.txt` at repository root listing `streamlit`, `pandas`, and `plotly` with minimum versions suitable for Python 3.11+
- [ ] T002 Create `app.py` with `st.set_page_config`, application title, and sidebar vs main layout matching `designbriefs/designbriefs/telemetry-explorer/03-ui-wireframe.md`
- [ ] T003 [P] Create empty `csv_timeseries.py` at repository root with module docstring (pandas/plotly helpers will live here per [plan.md](./plan.md))

---

## Phase 2: Foundational (session wiring)

**Purpose**: Shared session state before any user story work.

**Checkpoint**: Session keys stable — upload flow can store data consistently.

- [ ] T004 Define and document `st.session_state` keys used for the loaded `pandas.DataFrame` and upload identity in `app.py` (initialize on first run)

---

## Phase 3: User Story 1 — Upload and preview (Priority: P1)

**Goal**: User uploads a CSV and sees a first-rows preview (spec US1; user list **2**, **3**).

**Independent Test**: Upload a valid CSV; preview appears with expected columns/rows without configuring the chart.

### Implementation

- [ ] T005 [US1] Implement `load_csv_from_upload(file) -> tuple[pandas.DataFrame | None, str | None]` in `csv_timeseries.py` using `pandas.read_csv` with exception handling; return DataFrame or error message
- [ ] T006 [US1] Add `st.file_uploader` (CSV) in sidebar of `app.py`, call `load_csv_from_upload`, store successful `DataFrame` in `st.session_state`, and show `st.error` when load fails

---

## Phase 4: User Story 2 — Column selection and chart (Priority: P2)

**Goal**: Timestamp and numeric dropdowns, coercion, single Plotly time-series line chart (spec US2; user list **4**–**9**).

**Independent Test**: With data loaded, pick time + numeric columns; one interactive line chart appears (zoom/hover).

### Implementation

- [ ] T007 [US2] After preview in `app.py`, display each column’s dtype (e.g. `st.dataframe(df.dtypes.to_frame("dtype"))` or `st.text`) so users can see detected column types (**detect column types**)
- [ ] T008 [US2] Add `st.selectbox` in `app.py` sidebar for **timestamp column** with `options=list(df.columns)` and clear label
- [ ] T009 [US2] Add `st.selectbox` in `app.py` sidebar for **numeric column** with `options=list(df.columns)` and clear label
- [ ] T010 [US2] Implement `coerce_time_series(series: pandas.Series) -> pandas.Series` in `csv_timeseries.py` using `pandas.to_datetime(..., errors="coerce")` (**convert timestamp to datetime**)
- [ ] T011 [US2] Implement `coerce_numeric_series(series: pandas.Series) -> pandas.Series` in `csv_timeseries.py` using `pandas.to_numeric(..., errors="coerce")` (**validate numeric column**)
- [ ] T012 [US2] In `app.py`, when both columns are chosen, align coerced series, drop rows with missing time or numeric values, build one `plotly.express.line` figure (time on x, numeric on y), and render with `streamlit.plotly_chart(..., use_container_width=True)` (**Plotly time-series chart**)

---

## Phase 5: User Story 3 — Error handling (Priority: P3)

**Goal**: Friendly messages for bad files and bad selections; no silent failures (spec US3; user list **10**).

**Independent Test**: Invalid CSV, empty data, bad timestamp column, bad numeric column, missing selection — each shows a clear message; app still usable.

### Implementation

- [ ] T013 [US3] Handle empty file, parse failure, or dataframe with no data rows in `app.py` using `st.error` / `st.warning` and avoid showing a misleading preview or chart
- [ ] T014 [US3] When selections are incomplete, identical, or coercion yields no plottable points, show `st.warning` or `st.error` in `app.py` and skip chart rendering

---

## Phase 6: Polish & workshop readiness

**Purpose**: Instructions and scope sanity check (single chart, no filters/KPIs per FR-010).

- [ ] T015 Add brief instructional copy in main area of `app.py` and confirm only one chart and one preview table are present

---

## Dependencies & execution order

### Phase dependencies

- **Setup (Phase 1)** → **Foundational (Phase 2)** → **US1 (Phase 3)** → **US2 (Phase 4)** → **US3 (Phase 5)** → **Polish (Phase 6)**
- **US2** depends on a loaded `DataFrame` from **US1**
- **US3** layers on the same `app.py` paths as US1/US2; complete after US2 logic exists

### User story dependencies

- **US1**: Depends on Phase 2 only
- **US2**: Depends on US1 (needs preview/data in session)
- **US3**: Depends on US2 (validation messaging around the same code paths)

### Parallel opportunities

- **T003** can proceed in parallel with **T002** (different files)
- After **T005** exists, **T006** wires it (sequential)

---

## Parallel example (early setup)

```text
# After T001:
Task T002: Edit app.py for layout
Task T003: Create csv_timeseries.py shell
```

---

## Implementation strategy

### MVP (workshop minimum)

1. Complete Phase 1–3 (T001–T006): upload + preview works
2. Demo checkpoint: show file loading
3. Complete Phase 4–5 (T007–T014): full chart + errors
4. Phase 6 (T015): polish

### Task counts

| Area | Task IDs | Count |
|------|-----------|-------|
| Setup & deps | T001–T003 | 3 |
| Foundational | T004 | 1 |
| US1 Upload + preview | T005–T006 | 2 |
| US2 Chart path | T007–T012 | 6 |
| US3 Errors | T013–T014 | 2 |
| Polish | T015 | 1 |
| **Total** | **T001–T015** | **15** |

### User list mapping (1–10)

| # | Request | Task IDs |
|---|---------|----------|
| 1 | Setup project and dependencies | T001–T003 |
| 2 | CSV upload | T005–T006 |
| 3 | Data preview | T006 |
| 4 | Detect column types | T007 |
| 5 | Timestamp dropdown | T008 |
| 6 | Numeric dropdown | T009 |
| 7 | Timestamp → datetime | T010, T012 |
| 8 | Validate numeric | T011, T012 |
| 9 | Plotly time-series chart | T012 |
| 10 | Basic error handling | T006, T013–T014 |

---

## Notes

- Keep helpers small in `csv_timeseries.py`; keep `app.py` readable for workshop walkthroughs.
- If merging to one file later, move helper functions from `csv_timeseries.py` into `app.py` without behavior change ([plan.md](./plan.md)).
