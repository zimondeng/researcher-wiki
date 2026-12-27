# AKShare

- 仓库：https://github.com/akfamily/akshare
- 调研日期：2026-12-27
- 版本：1.20.97
- 一句话摘要：免费开源的 Python 金融数据函数库，按资产类别请求公开上游并返回表格，不自建数据库。

## 架构分层

调用方 → 接口函数 → 统一请求 / 重试 → 上游网站 → DataFrame（表格数据）；旁路有接口注册表。

## 可视化报告

- [系统架构图](../assets/akshare/architecture.png)
- [流程图](../assets/akshare/flow.png)
- [时序图](../assets/akshare/sequence.png)
- [分模块技术栈图](../assets/akshare/tech-stack.png)

![系统架构图](../assets/akshare/architecture.png)

![流程图](../assets/akshare/flow.png)

![时序图](../assets/akshare/sequence.png)

## 分模块技术栈

模块划分与[系统架构图](../assets/akshare/architecture.png)一致。给人看的交付为技术栈图；文字拆分见[证据附录中的模块拆分](../evidence/akshare.md)。

[分模块技术栈图](../assets/akshare/tech-stack.png)

![分模块技术栈图](../assets/akshare/tech-stack.png)


## 技术栈选型与可替代方案

| 选型 | 为什么这样选 | 可替代方案 | 值得借鉴 |
| --- | --- | --- | --- |
| 函数库而非数据仓库 | 每次现场请求上游；未发现自建库。项目没有写明理由，这里根据实现判断：调用方直接拿结果，不必先建库 | 自建采集入库，或付费数据接口 | 少运维，但上游稳定性不由本库保证 |
| pandas 作为返回类型 | 项目没有写明理由，这里根据实现判断：量化用户习惯用表格 | Polars、原始字典 | 降低接入摩擦 |
| 统一重试与异常类型 | 请求工具集中处理限流等失败 | 各函数自行处理异常 | 失败类型可预期 |
| 接口注册表 | 提供按名检索与改名信息 | 只靠文档 | 适合 AI 自动选接口 |

表中写“项目没有写明理由，这里根据实现判断”的地方，不能当成项目明文给出的决定。


## 证据附录

核对用附录见 [证据附录](../evidence/akshare.md)（默认不作为给人看的交付正文）。

## 说明

没有逐条业务需求清单，故未写采用 / 改造 / 放弃。与以后加到投资 bot 相关的能力与限制见证据附录对应章节；Freqtrade 明确含实盘下单能力，本次调研不接入实盘。
