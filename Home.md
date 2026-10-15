# NEXUS — Industrial Intelligence Platform

NEXUS lives in **SaladinIART/IIoT-Telemetry-Stack**. This is the canonical repository; the aluminium demo repository remains preserved as a historical reference.

A software learning platform connecting simulated equipment through Modbus TCP or read-only OPC UA to MQTT, with existing TimescaleDB, FastAPI and Grafana components.

## Start here

- [Quick start](Quick-Start)
- [Architecture and protocol roles](Architecture)
- [OPC UA condition-assessment case](OPC-UA-Study-Case)
- [Evidence and limitations](Evidence-and-Limitations)
- [Repository README](https://github.com/SaladinIART/IIoT-Telemetry-Stack#readme)

## Evidence boundary

Equipment inputs are simulated. Local OPC UA and MQTT tests use real network protocol connections. Neither establishes physical commissioning, field measurements, production security or a calibrated digital twin. Check the dated repository evidence report for exactly what was run.

Wiki sources are maintained in `docs/wiki/` in the main repository.