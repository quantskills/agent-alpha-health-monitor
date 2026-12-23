<!-- LIANGSHUYUAN:BADGE:START -->
<div align="center">

[![量枢院](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2&message=Quant+Pivot+Academy&color=0f172a&style=for-the-badge)](https://lsy.quant789.com/)
[![期次](https://img.shields.io/static/v1?label=%E6%9C%9F%E6%AC%A1&message=%E9%87%8F%E6%9E%A2%E9%99%A2%E4%B8%89%E6%9C%9F&color=0e6ba8&style=for-the-badge)](https://github.com/quantskills/LiangShuYuan)
[![成员](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2%E6%88%90%E5%91%98&message=Roland&color=d97706&style=for-the-badge)](https://lsy.quant789.com/honors)

**🏛️ 量枢院（Quant Pivot Academy）共创成果** · **量枢院三期（2026年8月）** · 编号 `TS-LSY03-022` · 作者：**Roland**

量枢院是 PandaAI 生态中的 AI 量化研究共建社区 · [🏛️ 量枢院官网](https://lsy.quant789.com/) · [🏆 公开荣誉榜](https://lsy.quant789.com/honors) · [📚 全部往期成果](https://github.com/quantskills/LiangShuYuan) · [🌐 三平台策略展厅](https://quantskills.github.io/LiangShuYuan/)

</div>

---
<!-- LIANGSHUYUAN:BADGE:END -->

简体中文 | [English](README.en.md)

# Alpha 健康监控

用于监控 Alpha 数据质量和状态变化，并记录基线、告警与恢复过程。比如先用一组日频因子结果运行 demo，查看均值漂移和持续异常如何进入审计记录。

核心功能：

- 按阶段检查输入数据，识别均值漂移、异常状态和恢复。
- 保存基线、告警状态与审计记录，支持重复运行和结果追踪。
- 输出生产格式的健康结果，便于接入后续研究或监控流程。
- 提供离线 demo、示例数据、视频和完整测试。

当前 demo 使用合成数据。接入实际环境时，请提供生产结果和对应基线，再按 `alpha_health_monitor/SKILL.md` 配置输入。
输出可直接用于人工检查，也可作为后续监控任务的输入。

## 快速开始

安装 Python 3.11，在本文件所在目录打开 PowerShell：

```powershell
python -m venv .venv
$py = '.\.venv\Scripts\python.exe'
& $py -m pip install -r requirements.delivery.txt
& $py alpha_health_monitor\scripts\build.py
& $py demo\alpha_delivery.py --output artifacts\alpha-delivery
```

测试：

```powershell
& $py -m pytest -q tests alpha_health_monitor\scripts
```

结果在 `artifacts/alpha-delivery/` 和 `evidence/alpha/`；验证记录见 `verification.json`，测试输出见 `test.log`。演示视频：`alpha_health_monitor/demo.mp4`（演示视频未随仓库入库，可本地运行 `alpha_health_monitor/demo/run_demo.py` 复现）。

使用说明：[SKILL.md](alpha_health_monitor/SKILL.md)；生产接口：[production/SKILL.md](alpha_health_monitor/production/SKILL.md)；API 说明：[api_guide.md](alpha_health_monitor/references/api_guide.md)。

提交包中的 `common/` 提供共享依赖，和 Skill、demo、测试及 evidence 一起使用。

## 风险边界、社区声明与开源协议

- **数据来源**：Caller-supplied Alpha factor output tables/Parquet files (local sample store included in `alpha_health_monitor/production/` and `alpha_health_monitor/demo/`).
- **核心假设**：Input factor rows follow the documented schema, timestamps reflect delivery time, and historical baselines represent normal operating regimes.
- **关键参数**：Configurable drift thresholds, rolling window lengths, missing-value tolerances, and alert recovery counts in `alpha_health_monitor/scripts/`.
- **适用限制**：Does not ingest raw market data, compute new factors, evaluate IC/decay, or execute live trading actions.
- **风险边界**：Alerts indicate statistical or structural anomalies in factor outputs for human review; they do not automatically halt live capital or certify factor profitability.
- **非投资建议声明**：本仓库内容仅用于量化研究与教育学习，**不构成任何投资建议**、交易要约或收益承诺；历史回测与样本研究不代表未来表现。
- **社区项目状态**：本项目由量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **Roland** 共创贡献，属于 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：本项目采用 [GNU GPL-3.0-only](LICENSE) 开源协议。
