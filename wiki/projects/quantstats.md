# QuantStats

- 仓库：https://github.com/ranaroussi/quantstats
- 调研日期：2026-12-27
- 版本：0.0.86
- 一句话摘要：组合绩效分析库：输入收益序列，计算风险收益指标并生成 tearsheet（绩效体检报告）。

## 架构分层

调用方 → 指标 / 报告 / 绘图 / 工具；可选写入网页报告；无交易执行。

## 可视化报告

- [系统架构图](../assets/quantstats/architecture.png)
- [流程图](../assets/quantstats/flow.png)
- [时序图](../assets/quantstats/sequence.png)
- [分模块技术栈图](../assets/quantstats/tech-stack.png)

![系统架构图](../assets/quantstats/architecture.png)

![流程图](../assets/quantstats/flow.png)

![时序图](../assets/quantstats/sequence.png)

## 分模块技术栈

模块划分与[系统架构图](../assets/quantstats/architecture.png)一致。给人看的交付为技术栈图；文字拆分见[证据附录中的模块拆分](../evidence/quantstats.md)。

[分模块技术栈图](../assets/quantstats/tech-stack.png)

![分模块技术栈图](../assets/quantstats/tech-stack.png)


## 技术栈选型与可替代方案

| 选型 | 为什么这样选 | 可替代方案 | 值得借鉴 |
| --- | --- | --- | --- |
| 库而非平台 | 无服务、无数据库。项目没有写明理由，这里根据实现判断：便于嵌入分析流程 | 在线组合分析服务 | 易嵌入 |
| 指标、报告、绘图分开 | 入口分别导出 | 单一大函数 | 只要数字时可只算指标 |
| 可选基准对比 | 报告支持基准 | 只看绝对收益 | 看清有无超额 |
| 不执行交易 | 只消费收益序列 | 交易系统内嵌绩效 | 与回测 / 实盘解耦 |

表中写“项目没有写明理由，这里根据实现判断”的地方，不能当成项目明文给出的决定。


## 证据附录

核对用附录见 [证据附录](../evidence/quantstats.md)（默认不作为给人看的交付正文）。

## 说明

没有逐条业务需求清单，故未写采用 / 改造 / 放弃。与以后加到投资 bot 相关的能力与限制见证据附录对应章节；Freqtrade 明确含实盘下单能力，本次调研不接入实盘。
