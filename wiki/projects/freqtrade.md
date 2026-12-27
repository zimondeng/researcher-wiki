# Freqtrade

- 仓库：https://github.com/freqtrade/freqtrade
- 调研日期：2026-12-27
- 版本：2026.11-dev
- 一句话摘要：加密货币交易机器人：回测、优化、模拟盘与实盘；经 CCXT（统一交易所接口库）下单。本次不接入实盘。

## 架构分层

命令行子命令 → 工作循环与交易核心，或优化子系统 → 策略 / 交易所 / 数据库 / 远程通知；含实盘能力。

## 可视化报告

- [系统架构图](../assets/freqtrade/architecture.png)
- [流程图](../assets/freqtrade/flow.png)
- [时序图](../assets/freqtrade/sequence.png)
- [分模块技术栈图](../assets/freqtrade/tech-stack.png)

![系统架构图](../assets/freqtrade/architecture.png)

![流程图](../assets/freqtrade/flow.png)

![时序图](../assets/freqtrade/sequence.png)

## 分模块技术栈

模块划分与[系统架构图](../assets/freqtrade/architecture.png)一致。给人看的交付为技术栈图；文字拆分见[证据附录中的模块拆分](../evidence/freqtrade.md)。

[分模块技术栈图](../assets/freqtrade/tech-stack.png)

![分模块技术栈图](../assets/freqtrade/tech-stack.png)


## 技术栈选型与可替代方案

| 选型 | 为什么这样选 | 可替代方案 | 值得借鉴 |
| --- | --- | --- | --- |
| CCXT | 一套代码对接多家交易所。项目没有写明理由，这里根据实现判断：减少逐家适配 | 各交易所官方开发包 | 扩展交易所成本较低 |
| 模拟运行开关（dry_run，模拟成交） | 配置可模拟成交，不真实下单 | 完全分离的模拟器进程 | 模拟与实盘共用交易循环 |
| SQLAlchemy | 交易状态需要保存。项目没有写明理由，这里根据实现判断：重启后仍能找回交易记录 | 只写日志文件 | 交易状态可持久保存 |
| 子命令拆分 | 入口按子命令分发 | 单一进程包办一切 | 回测不必启动交易循环 |

实盘限制：交易模式在未打开模拟运行时，会经交易所适配真实下单。含实盘下单，本次不接入。


## 证据附录

核对用附录见 [证据附录](../evidence/freqtrade.md)（默认不作为给人看的交付正文）。

## 说明

没有逐条业务需求清单，故未写采用 / 改造 / 放弃。与以后加到投资 bot 相关的能力与限制见证据附录对应章节；Freqtrade 明确含实盘下单能力，本次调研不接入实盘。
