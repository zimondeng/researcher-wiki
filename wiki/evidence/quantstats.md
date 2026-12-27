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

## 分模块技术栈（模块拆分）

> 本次自给人看的项目页移出。模块名已对齐系统架构图。本节省略完整源码证据细节；完整源码引用仍见本文件其余章节。

| 模块 | 用到的技术 | 作用 |
| --- | --- | --- |
| 调用方提供收益序列 / 价格 | 调用方（非本库实现） | 可选基准 |
| 包入口：指标、报告、绘图、工具 | 包入口；可选把指标挂到表格对象方法上 | 统一导出能力 |
| 指标 | numpy / pandas / scipy | 夏普、回撤、胜率等 |
| 报告 | 网页模板 + 指标表 | tearsheet（绩效体检报告） |
| 绘图 | matplotlib 等 | 收益、回撤、热力等图 |
| 工具 | 下载基准 / 收益对齐等 | 数据预处理 |
| 兼容层 | 笔记本内联显示 / 表格方法扩展 | 使用便捷 |
| 存储（内存，无数据库） | 计算在内存完成；报告可写网页文件 | 未发现数据库 |

### 移出前项目页原表（归档，模块名可能未对齐架构图）

| 模块 | 用到的技术 | 作用 | 值得借鉴 |
| --- | --- | --- | --- |
| 指标 | numpy / pandas / scipy | 指标计算 | 可单独使用 |
| 报告 | 网页模板 + 指标表 | tearsheet（绩效体检报告） | 一次生成体检报告 |
| 绘图 | matplotlib 等 | 可视化 | 与报告可组合 |
| 工具 | 对齐、下载辅助 | 数据预处理 | 基准对比 |
| 表格扩展 | 把指标挂到表格方法 | 在表格上直接算指标 | 使用便捷 |
