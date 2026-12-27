# Backtesting.py

- 仓库：https://github.com/kernc/backtesting.py
- 调研日期：2026-12-27
- 版本：约 0.6.6
- 一句话摘要：轻量 Python 策略回测库：自备行情，事件驱动运行策略，输出统计与交互图；不接下单。

## 架构分层

调用方 → 回测引擎 → 策略 / 模拟经纪商 / 统计 / 交互图；内存数据，无数据库。

## 可视化报告

- [系统架构图](../assets/backtesting-py/architecture.png)
- [流程图](../assets/backtesting-py/flow.png)
- [时序图](../assets/backtesting-py/sequence.png)
- [分模块技术栈图](../assets/backtesting-py/tech-stack.png)

![系统架构图](../assets/backtesting-py/architecture.png)

![流程图](../assets/backtesting-py/flow.png)

![时序图](../assets/backtesting-py/sequence.png)

## 分模块技术栈

模块划分与[系统架构图](../assets/backtesting-py/architecture.png)一致。给人看的交付为技术栈图；文字拆分见[证据附录中的模块拆分](../evidence/backtesting-py.md)。

[分模块技术栈图](../assets/backtesting-py/tech-stack.png)

![分模块技术栈图](../assets/backtesting-py/tech-stack.png)


## 技术栈选型与可替代方案

| 选型 | 为什么这样选 | 可替代方案 | 值得借鉴 |
| --- | --- | --- | --- |
| 纯库、无交易所 | 架构里没有交易所适配或下单。项目没有写明理由，这里根据实现判断：职责限定在历史回测 | 带实盘的框架（如 Freqtrade） | 回测职责单一 |
| 策略两阶段 | 先初始化，再逐根推进 | 向量化整表计算（如 vectorbt） | 事件驱动好懂 |
| Bokeh 绘图 | 用于交互回测图。项目没有写明理由，这里根据实现判断：方便检查买卖点 | matplotlib 静态图 | 适合检查交易点 |
| 自备 OHLCV | 引擎不捆绑数据源 | 内置下载器 | 可与 AKShare 等组合 |

表中写“项目没有写明理由，这里根据实现判断”的地方，不能当成项目明文给出的决定。


## 证据附录

核对用附录见 [证据附录](../evidence/backtesting-py.md)（默认不作为给人看的交付正文）。

## 说明

没有逐条业务需求清单，故未写采用 / 改造 / 放弃。与以后加到投资 bot 相关的能力与限制见证据附录对应章节；Freqtrade 明确含实盘下单能力，本次调研不接入实盘。
