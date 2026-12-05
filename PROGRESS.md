
# Project Progress

## Current Status

Phase 1 — Industrial IoT Telemetry Simulator (active).

## Completed

- Phase 0 — Environment and Design.
- Basic Databricks environment verification.
- Local Python, pip and venv verification.
- VS Code verification.
- Power BI Desktop verification.
- Git installation: 2.56.1.windows.1.
- MVP scope definition.
- Long Format selection.
- Data contract v1.0.
- Local Git repository initialization.
- First commit: bb4dc73.
- GitHub synchronization previously confirmed by the project owner. The read-only inspection verified only the locally known `origin/main` reference.
- Task 1.1 — Codex repository onboarding and read-only inspection, reviewed and accepted by the project owner and technical mentor.

## Technical Decisions

- Simulate three centrifugal slurry pumps with two sensors per pump, one for temperature and one for vibration.
- Use UTF-8 NDJSON (JSON Lines) for telemetry files.
- Use Long Format for ingestion.
- Sample each sensor every 60 seconds for seven days, with 60,480 nominal measurements before data defects.
- Use UTC timestamps.
- Use sensor_id + event_time as the business key.
- Validate records before deduplication.
- Quarantine conflicting measurements.
- Preserve original records for traceability.

## Pending Validation

- Unity Catalog Volume creation and permissions.
- Auto Loader incremental ingestion.
- Delta Bronze, Silver and Gold transformations.
- Checkpoint recovery.
- Data quality rules.
- Deterministic event ID generation.
- Power BI connectivity.

## Next Actions

- Next task: 1.2 — Python virtual environment.
- Complete repository documentation.
- Define acceptance criteria for the Python telemetry simulator.

## Implementation Status

The Python telemetry simulator, Unity Catalog Volume setup and permissions,
Auto Loader ingestion, Delta Bronze/Silver/Gold transformations and Power BI
connectivity are pending implementation and validation. The Power BI dashboard
is also pending implementation.
