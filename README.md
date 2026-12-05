
# Industrial IoT & Equipment Condition Monitoring

## Overview

An end-to-end data engineering and analytics project
focused on industrial equipment condition monitoring
in the mining industry.

The project simulates sensor telemetry from slurry pumps
and processes it through a Lakehouse architecture to
support operational monitoring and data quality analysis.

## Business Objectives

- Monitor equipment condition.
- Identify abnormal temperature and vibration readings.
- Detect missing sensor measurements.
- Ensure data quality and traceability.
- Provide actionable insights for maintenance teams.

## Technology Stack

- Python
- Databricks Free Edition
- Apache Spark / PySpark
- Auto Loader
- Delta Lake
- Unity Catalog
- Power BI Desktop
- Git & GitHub

## Target Architecture

Python Simulator
→ JSON Lines
→ Unity Catalog Volumes
→ Auto Loader
→ Bronze
→ Silver
→ Gold
→ Power BI

## MVP Scope

- 3 centrifugal slurry pumps.
- 6 sensors, 2 per pump.
- Bearing temperature and RMS vibration velocity.
- One measurement per sensor per minute.
- 7 days of synthetic telemetry.
- 60,480 expected measurements before data quality issues.
- Data validation, deduplication and quarantine.

## Data Contract

See [Telemetry Data Contract](docs/data_contract_v1.md).

## Project Status

- Phase 0 — Environment and Design (completed).
- Phase 1 — Industrial IoT Telemetry Simulator (active).
- Task 1.1 — Codex repository onboarding and read-only inspection (completed).
- Next task: 1.2 — Python virtual environment.

## Disclaimer

This project uses synthetic industrial data.
Operational thresholds are simulation assumptions
and should not be interpreted as certified equipment
operating limits or predictive maintenance capabilities.
