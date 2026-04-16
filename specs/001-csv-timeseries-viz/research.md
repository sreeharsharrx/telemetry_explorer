# Research: CSV Time-Series Workshop Viewer

## CSV loading from upload

**Decision**: Use `pandas.read_csv` on the uploaded file object or `io.BytesIO` buffer; wrap in `try/except` to catch parse failures and show a user-facing message.

**Rationale**: Constitution requires pandas for tabular data; `read_csv` is the standard path for workshop CSVs.

**Alternatives considered**: Manual CSV parsing (rejected — duplicates pandas and violates principle II).

---

## Timestamp parsing

**Decision**: `pd.to_datetime(series, errors="coerce", utc=False)` then drop or mask rows where time is `NaT` for plotting; if the entire column is `NaT`, show an error that the column is not usable as time.

**Rationale**: Tolerates mixed formats in demo files while failing visibly when nothing parses.

**Alternatives considered**: Strict format string (rejected — too brittle for varied workshop files).

---

## Numeric column validation

**Decision**: `pd.to_numeric(series, errors="coerce")`; if all values are `NaN` after coercion, treat as invalid measurement column.

**Rationale**: Matches FR-006; keeps logic one line plus a check.

**Alternatives considered**: Restrict dropdown to “numeric-looking” columns only (rejected — spec favors explicit user choice from all columns; validation at plot time).

---

## Chart library and interactivity

**Decision**: `plotly.express.line` (or `graph_objects.Scatter` mode lines) + `st.plotly_chart` with default Plotly toolbar for zoom/pan and hover tooltips.

**Rationale**: Constitution principle III; built-in interactions suit FR-008.

**Alternatives considered**: Matplotlib/Altair (rejected — not Plotly per constitution).

---

## Session state

**Decision**: Store the loaded `DataFrame` in `st.session_state` after successful load so reruns on widget changes do not re-parse unless the file changes.

**Rationale**: Smooth demo when toggling column selectors; avoids redundant I/O.

**Alternatives considered**: Reload from upload on every run (rejected — janky for workshops).
