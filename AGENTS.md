---
name: agent-alpha-health-monitor
description: Monitor live-exported Alpha factor outputs for timeliness, completeness, schema integrity, distribution drift, coverage, and recovery with auditable state logs. Use when checking deployed Alpha factor health or auditing factor output stability.
quantSkills:
  schema_version: "2.0.0"
  organization: quantskills
  organization_url: https://github.com/quantskills
  repository: agent-alpha-health-monitor
  repository_url: https://github.com/quantskills/agent-alpha-health-monitor
  project_type: agent
  license: GPL-3.0-only
  maintainer: LiangShuYuan / Roland
  catalog:
    category: "09"
    subcategory: 09.monitor-risk-agent
  workflow:
    primary_stage: monitoring
    workflow_stages:
    - monitoring
    - data-quality
    - reporting
  tags:
  - alpha-monitoring
  - data-quality
  - drift-detection
  - audit-log
  requires: []
  summary_zh: 持续检查 Alpha 因子输出时效、完整性、分布漂移与恢复状态，并留存基线与审计记录。
  summary_en: Monitors Alpha factor outputs for timeliness, schema integrity, distribution drift, and recovery with auditable state logs.
  status: active
  validation_level: listed
  maintainer_type: community
  platforms:
  - cursor
  - claude-code
  - codex
  - hermes
  - openclaw
  interface:
    mode: not-applicable
    reason: orchestration-only
---

# 生产环境 Alpha 因子漂移与健康监控 Agent (`agent-alpha-health-monitor`)

> **量枢院（LiangShuYuan）社区共创项目** · 期次：`LSY-03` · 任务编号：`TS-LSY03-022` · 成员作者：**Roland**

## 定位与适用场景

- **中文简介**：持续检查 Alpha 因子输出时效、完整性、分布漂移与恢复状态，并留存基线与审计记录。
- **English Summary**: Monitors Alpha factor outputs for timeliness, schema integrity, distribution drift, and recovery with auditable state logs.
- **触发与适用场景**：Monitor live-exported Alpha factor outputs for timeliness, completeness, schema integrity, distribution drift, coverage, and recovery with auditable state logs. Use when checking deployed Alpha factor health or auditing factor output stability.

## 仓库入口与结构

本仓库包含以下子模块/执行说明，运行时请以本根目录声明为统一入口并按需加载对应子说明：

- [`alpha_health_monitor/production/SKILL.md`](alpha_health_monitor/production/SKILL.md)
- [`alpha_health_monitor/SKILL.md`](alpha_health_monitor/SKILL.md)

核心文档与证据入口：

- [`README.md`](README.md)
- [`README.en.md`](README.en.md)

主要目录：`alpha_health_monitor/`、`common/`、`demo/`、`evidence/`、`tests/`

## 多端运行时兼容（5 Runtimes）

| 运行时 | 加载入口 | 说明 |
|---|---|---|
| Claude Code | 根目录 `AGENTS.md` | 直接读取声明、仓库文档与脚本目录 |
| Codex | 根目录 `AGENTS.md` | 作为规范入口指导任务执行与复现 |
| Cursor | 根目录 `AGENTS.md` | 结合仓库规则与脚本运行研究流程 |
| Hermes | 根目录 `AGENTS.md` | 便携加载并遵守下方风险边界约束 |
| OpenClaw | 根目录 `AGENTS.md` | 按声明的分类与工作流阶段调用 |

## 风险边界、社区声明与开源协议

- **数据来源（Data Source）**：Caller-supplied Alpha factor output tables/Parquet files (local sample store included in `alpha_health_monitor/production/` and `alpha_health_monitor/demo/`).
- **核心假设（Assumptions）**：Input factor rows follow the documented schema, timestamps reflect delivery time, and historical baselines represent normal operating regimes.
- **关键参数（Parameters）**：Configurable drift thresholds, rolling window lengths, missing-value tolerances, and alert recovery counts in `alpha_health_monitor/scripts/`.
- **适用限制（Limitations）**：Does not ingest raw market data, compute new factors, evaluate IC/decay, or execute live trading actions.
- **风险边界（Risk Boundary）**：Alerts indicate statistical or structural anomalies in factor outputs for human review; they do not automatically halt live capital or certify factor profitability.
- **研究与教育用途 / 非投资建议**：本项目仅用于量化研究与教育学习，**不构成任何投资建议**、交易推荐或收益承诺；历史回测与样本分析不代表未来表现。
- **社区项目声明**：本项目为量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **Roland** 贡献的 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：[GNU GPL-3.0-only](LICENSE)
