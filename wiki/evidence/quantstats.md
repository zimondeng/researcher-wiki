# 证据附录：QuantStats

- 仓库：https://github.com/ranaroussi/quantstats
- 调研日期：2026-12-27
- 提交：d1a214fb906e76f974f45cdccf923b601c67a756（2026-11-02 14:00:34 +0000）
- 版本：0.0.86（quantstats/version.py）
- 克隆：/workspace/invest-projects-archeology/quantstats

## 竞品扫描依据

检索词：quantstats vs empyrical vs pyfolio。公开仓库：empyrical、pyfolio。共同点：收益风险指标；不同点：QuantStats 仍活跃维护并强调 HTML tearsheet；pyfolio/empyrical 与 Quantopian 生态关联更强、维护状态需各看仓库。

## 源码证据

### 代码已核实
- `quantstats/__init__.py` 导出 stats、plots、reports、utils、`extend_pandas`。
- `quantstats/stats.py` 文档说明绩效/风险指标；使用 numpy/pandas/scipy。
- `quantstats/reports.py` `html(...)` 生成 tearsheet。
- 无交易执行、无交易所依赖。

### 推断
- 与回测库互补：置信度高。依据：输入为 returns，不生成交易。

## 与投资 bot 相关

- 能力：夏普、回撤、报告、基准对比。
- 限制：输入收益质量由调用方保证。
- 实盘：无。

## 未能核实
- 未复现 CHANGELOG 中统计修正用例。
