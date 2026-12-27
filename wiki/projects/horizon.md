# Horizon

- 仓库：https://github.com/Thysrael/Horizon
- 调研日期：2026-12-27
- 版本：2.0.0
- 一句话摘要：本地命令行的 AI 信息聚合系统：多源采集、去重打分、生成日报并推送；可用 MCP（让 AI 连接外部工具的接口）接入。

## 架构分层

入口（命令行 / MCP）→ 编排器 → 采集 / 处理 / AI / 发布 → 本地文件存储（无传统数据库）。

## 可视化报告

- [系统架构图](../assets/horizon/architecture.png)
- [流程图](../assets/horizon/flow.png)
- [时序图](../assets/horizon/sequence.png)
- [分模块技术栈图](../assets/horizon/tech-stack.png)

![系统架构图](../assets/horizon/architecture.png)

![流程图](../assets/horizon/flow.png)

![时序图](../assets/horizon/sequence.png)

## 分模块技术栈

模块划分与[系统架构图](../assets/horizon/architecture.png)一致。给人看的交付为技术栈图；文字拆分见[证据附录中的模块拆分](../evidence/horizon.md)。

[分模块技术栈图](../assets/horizon/tech-stack.png)

![分模块技术栈图](../assets/horizon/tech-stack.png)


## 技术栈选型与可替代方案

| 选型 | 为什么这样选 | 可替代方案 | 值得借鉴 |
| --- | --- | --- | --- |
| 文件存储而非数据库 | 实现只读写数据目录文件；未发现 SQL 库。项目没有写明理由，这里根据实现判断：个人情报站要轻、可拷贝 | SQLite（轻量本地数据库） | 个人工具先文件后数据库 |
| 多模型客户端 | 依赖里同时有多家模型客户端 | 只绑一家，或统一经 LiteLLM（统一多家模型接口的库） | 编排层不绑死一家模型 |
| MCP 入口 | 单独提供 MCP 服务入口 | 只做命令行 | 方便接入已有 AI 代理 |
| Trafilatura 抽正文 | 作为抽取器之一接入 | 只靠摘要字段，或 Firecrawl 等 | 正文质量决定 AI 打分上限 |

表中写“项目没有写明理由，这里根据实现判断”的地方，不能当成项目明文给出的决定。


## 证据附录

核对用附录见 [证据附录](../evidence/horizon.md)（默认不作为给人看的交付正文）。

## 说明

没有逐条业务需求清单，故未写采用 / 改造 / 放弃。与以后加到投资 bot 相关的能力与限制见证据附录对应章节；Freqtrade 明确含实盘下单能力，本次调研不接入实盘。
