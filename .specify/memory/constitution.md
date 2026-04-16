<!--
Sync Impact Report
Version change: (unversioned template) → 1.0.0
Modified principles: N/A (initial adoption; template placeholders replaced)
Added sections: Core Principles (I–VII); Scope & Non-Goals; Lightweight Review Expectations
Removed sections: N/A
Templates requiring updates:
  - .specify/templates/plan-template.md — ✅ updated (Constitution Check gates)
  - .specify/templates/spec-template.md — ✅ updated (Edge Cases hint for tabular/CSV features)
  - .specify/templates/tasks-template.md — ✅ updated (demo/data-viz task examples)
  - .specify/templates/commands/*.md — ⚠ not present (no command templates in repo)
Follow-up TODOs: None
-->

# Telemetry Explorer Constitution

## Core Principles

### I. Simplicity and Readability

Code MUST stay easy to follow: short functions, clear names, minimal indirection. Prefer
straightforward Streamlit layouts and pandas pipelines over clever abstractions. Rationale:
a demo app is maintained by humans skimming the file—not by a large team owning layers of
infrastructure.

### II. Pandas for Tabular Data

All loading, cleaning, filtering, typing, and aggregation of CSV and table-shaped data
MUST use **pandas**. Rationale: one consistent tool reduces bugs and keeps examples copy-paste
friendly for workshops.

### III. Plotly for Visualization

Interactive charts and plots MUST use **Plotly** (e.g. `plotly.express` or `graph_objects`)
as integrated with Streamlit. Rationale: aligns with quick, interactive exploration of CSV
columns without building a custom rendering stack.

### IV. Clear Column Selection in the UI

Users MUST be able to see which columns drive charts and tables, and change that selection
without guesswork (labels, defaults, and obvious controls). Rationale: telemetry CSVs have
many columns; unclear selection wastes demo time and erodes trust in the visualization.

### V. Resilient CSV Ingestion

Invalid, empty, mis-encoded, or schema-surprising CSV uploads MUST be handled gracefully:
no uncaught exceptions to the user, actionable messages, and safe fallback (e.g. empty
state with guidance). Rationale: workshop files vary; failures are expected and must not
derail the demo.

### VI. Demo Velocity Over Architectural Complexity

Optimize for a **fast, convincing demo**: small vertical slices, minimal ceremony, and
shipping working UI over theoretical completeness. Production-grade concerns (full test
pyramids, multi-env deployment, exhaustive edge cases) are out of scope unless explicitly
requested. Rationale: the primary success measure is clarity and speed to insight.

### VII. YAGNI — No Over-Engineering

Avoid new dependencies, design patterns, micro-packages, or configuration layers unless they
clearly pay for themselves in this codebase. When in doubt, choose the simpler path and
document the rare exception. Rationale: complexity is the main risk to readability and demo
reliability.

## Scope & Non-Goals

This project is a **Python Streamlit** application for **visualizing uploaded CSV telemetry
data**. Features outside that core—authentication services, long-running ETL pipelines,
custom charting engines, or generic BI dashboards—are out of scope unless the feature spec
explicitly expands scope.

## Lightweight Review Expectations

Change reviews SHOULD verify: (1) principles I–VII still hold, (2) pandas/Plotly boundaries
are respected, (3) CSV failure paths were considered for any ingest change, (4) new
complexity is justified or rejected. Automated checks are optional; human judgment aligned
with this constitution is sufficient for demo work.

## Governance

This constitution supersedes ad-hoc style debates for Telemetry Explorer. Amendments MUST be
recorded in this file with an updated version and **Last Amended** date. **Semantic
versioning**: MAJOR for incompatible principle removals or redefinitions; MINOR for new
principles or materially expanded guidance; PATCH for clarifications and non-semantic edits.
Compliance: implementation plans and significant PRs SHOULD cite how they satisfy the
principles; unjustified violations MUST be documented (e.g. in plan Complexity Tracking)
before merge.

**Version**: 1.0.0 | **Ratified**: 2026-04-16 | **Last Amended**: 2026-04-16
