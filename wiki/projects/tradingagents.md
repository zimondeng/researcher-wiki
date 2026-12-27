# TradingAgents

- 仓库：https://github.com/TauricResearch/TradingAgents
- 调研日期：2026-12-27
- 版本：1.0.4
- 一句话摘要：TypeScript 多智能体投研终端：股票/宏观/量化/风控等角色经工具取数并本地计算；源码未见交易所下单。

## 架构分层

命令行 / 引擎 → 代理循环 → 工具表 / 计算层 / 数据路由 / 模型 → 本地会话存储。

## 可视化报告

- [系统架构图](../assets/tradingagents/architecture.png)
- [流程图](../assets/tradingagents/flow.png)
- [时序图](../assets/tradingagents/sequence.png)
- [分模块技术栈图](../assets/tradingagents/tech-stack.png)

![系统架构图](../assets/tradingagents/architecture.png)

![流程图](../assets/tradingagents/flow.png)

![时序图](../assets/tradingagents/sequence.png)

## 分模块技术栈

模块划分与[系统架构图](../assets/tradingagents/architecture.png)一致。给人看的交付为技术栈图；文字拆分见[证据附录中的模块拆分](../evidence/tradingagents.md)。

[分模块技术栈图](../assets/tradingagents/tech-stack.png)

![分模块技术栈图](../assets/tradingagents/tech-stack.png)


## 技术栈选型与可替代方案

| 选型 | 为什么这样选 | 可替代方案 | 值得借鉴 |
| --- | --- | --- | --- |
| 多角色规格（股票 / 宏观 / 量化 / 风控） | 内置角色规格与技能目录 | 单一万能提示词 | 角色边界清晰 |
| 工具经注册表 | 循环只通过工具名调用 | 模型直接访问网络 | 可审计、可限流 |
| 本地计算层 | 指标等在本地计算 | 全部交给模型计算 | 减少不可靠的手算数字 |
| TypeScript + 终端 | 命令行产品形态 | Python 笔记本工作流 | 产品化命令行 |
| 未见下单模块 | 依赖与源码面向研究数据 | 接券商接口 | 偏投研，不是交易执行 |

需要 Tauric 等接口密钥；不是免费的全本地数据方案。


## 证据附录

核对用附录见 [证据附录](../evidence/tradingagents.md)（默认不作为给人看的交付正文）。

## 说明

没有逐条业务需求清单，故未写采用 / 改造 / 放弃。与以后加到投资 bot 相关的能力与限制见证据附录对应章节；Freqtrade 明确含实盘下单能力，本次调研不接入实盘。
