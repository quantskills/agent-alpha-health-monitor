[简体中文](README.md) | English

> **LiangShuYuan (量枢院) Community Contribution** · Contributor: **Roland** · Program: Cohort 3 (LSY-03) (`TS-LSY03-022`)  
> [LiangShuYuan](https://lsy.quant789.com/) is an AI quantitative research co-creation community in the PandaAI ecosystem (independent of and not subordinate to QuantSkills). Full community showcase: [quantskills/LiangShuYuan](https://github.com/quantskills/LiangShuYuan).

# Alpha Factor Health Monitor Agent

An agent workflow that monitors deployed Alpha factor output rows for data freshness, completeness, schema validity, coverage, signal count, distribution drift, and version consistency. It tracks baselines, alert transitions, and recovery events in auditable records without fetching external market data or running backtests.

## Key Highlights

- Inspects staged Alpha factor outputs for mean drift, missingness, coverage drops, and schema anomalies.
- Persists baseline snapshots, alert states, and recovery trails for reproducible monitoring audits.
- Includes an offline runnable demo (`alpha_health_monitor/demo/run_demo.py`), test suite, and delivery schemas.

## Entrypoint & Repository Layout

- **Canonical Declaration**: [`AGENTS.md`](AGENTS.md)
- **Primary Chinese Documentation**: [`README.md`](README.md)

### Sub-module Entrypoints

- [`alpha_health_monitor/production/SKILL.md`](alpha_health_monitor/production/SKILL.md)
- [`alpha_health_monitor/SKILL.md`](alpha_health_monitor/SKILL.md)

### Top-Level Files & Directories

- `alpha_health_monitor/`
- `common/`
- `demo/`
- `evidence/`
- `tests/`
- `.gitignore`
- `AGENTS.md`
- `build.log`
- `demo.log`
- `LICENSE`
- `README.en.md`
- `README.md`
- `requirements.delivery.txt`
- `submission_manifest.json`
- `test.log`
- `verification.json`

## Multi-Runtime Compatibility

| Runtime | Entrypoint | Notes |
|---|---|---|
| Claude Code | `AGENTS.md` | Load the root declaration and inspect local docs/scripts |
| Codex | `AGENTS.md` | Use root declaration and scripts for reproducible execution |
| Cursor | `AGENTS.md` | Reference root declaration alongside repository workflows |
| Hermes | `AGENTS.md` | Portable root declaration with explicit risk boundaries |
| OpenClaw | `AGENTS.md` | Invoked by declared catalog category and workflow stage |

## Quant Risk & Methodological Boundaries

- **Data Source**: Caller-supplied Alpha factor output tables/Parquet files (local sample store included in `alpha_health_monitor/production/` and `alpha_health_monitor/demo/`).
- **Assumptions**: Input factor rows follow the documented schema, timestamps reflect delivery time, and historical baselines represent normal operating regimes.
- **Parameters**: Configurable drift thresholds, rolling window lengths, missing-value tolerances, and alert recovery counts in `alpha_health_monitor/scripts/`.
- **Limitations**: Does not ingest raw market data, compute new factors, evaluate IC/decay, or execute live trading actions.
- **Risk Boundary**: Alerts indicate statistical or structural anomalies in factor outputs for human review; they do not automatically halt live capital or certify factor profitability.

## Community Project Status & Disclaimer

- **Research & Education Only**: This repository is published strictly for quantitative research and education. It **does not constitute investment advice**, a solicitation, or a guarantee of future returns.
- **Community Project**: This is an independent community contribution from LiangShuYuan member **Roland** to the QuantSkills catalog (`maintainer_type: community`, `validation_level: listed`). It does not claim official QuantSkills verification or endorsement.
- **Third-Party Data**: Any external data accessed via PandaData or public sources remains subject to the respective provider's terms of use.

## License

This repository is licensed under the [GNU General Public License v3.0 only (GPL-3.0-only)](LICENSE).
