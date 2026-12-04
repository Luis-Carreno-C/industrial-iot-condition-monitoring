
# Industrial IoT — Development Instructions

## Project objective
Build a reproducible industrial equipment condition
monitoring data pipeline using synthetic telemetry.

## Architecture
- Python telemetry simulator.
- JSON Lines (NDJSON).
- Databricks Auto Loader.
- Delta Lake: Bronze, Silver and Gold.
- Power BI Desktop.

## Development rules
- Work on one task at a time.
- Prefer simple and readable implementations.
- Explain relevant technical decisions.
- Follow the data contract in docs/data_contract_v1.md.
- Propose changes before modifying the architecture.
- Do not introduce unnecessary dependencies.
- Do not use paid cloud resources without approval.
- Never expose credentials or confidential information.

## Testing rules
- Include normal and edge cases.
- Use reproducible synthetic data.
- Report actual test results.
- Never claim that unexecuted tests passed.

## Git workflow
- Keep commits small and meaningful.
- Review changes before committing.
- Do not commit or push without user approval.