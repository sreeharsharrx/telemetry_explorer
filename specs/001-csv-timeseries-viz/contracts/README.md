# Contracts (UI behavior)

This feature is a self-contained Streamlit app with **no external HTTP API**. Contracts describe **user-visible behavior** for acceptance testing.

## Upload

- **Input**: One file via file uploader; CSV type expected.
- **Success**: Parsed table available for preview and column lists; prior chart state cleared or recomputed.
- **Failure**: User-visible error; no stale preview implying success.

## Preview

- **Output**: Tabular display of a **prefix** of rows only (not required to show entire file).

## Column selectors

- **Input**: Two independent choices: timestamp column, numeric column.
- **Options**: All column names from the loaded table (no hidden filtering).
- **Incomplete**: If either selection missing, chart area explains what is missing.

## Chart

- **Input**: Valid coerced time series + numeric series from selected columns.
- **Output**: Exactly **one** interactive line chart; time on horizontal axis, measurement on vertical axis.
- **Failure**: Validation messages; chart not shown or placeholder message (no uncaught exception).
