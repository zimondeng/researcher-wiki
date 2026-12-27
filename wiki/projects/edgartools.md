# EdgarTools

- 仓库：https://github.com/dgunning/edgartools
- 调研日期：2026-12-27
- 版本：6.8.0
- 一句话摘要：读美国 SEC（美国证监会）EDGAR 披露的 Python 库，含实体/披露解析、本地缓存与 MCP（让 AI 连接外部工具的接口）工具。

## 架构分层

调用方 / 命令行 / MCP → 延迟加载入口 → 实体 / 披露 / 解析 / 网络 → 本地缓存或 SEC。

## 可视化报告

- [系统架构图](../assets/edgartools/architecture.png)
- [流程图](../assets/edgartools/flow.png)
- [时序图](../assets/edgartools/sequence.png)
- [分模块技术栈图](../assets/edgartools/tech-stack.png)

![系统架构图](../assets/edgartools/architecture.png)

![流程图](../assets/edgartools/flow.png)

![时序图](../assets/edgartools/sequence.png)

## 分模块技术栈

模块划分与[系统架构图](../assets/edgartools/architecture.png)一致。给人看的交付为技术栈图；文字拆分见[证据附录中的模块拆分](../evidence/edgartools.md)。

[分模块技术栈图](../assets/edgartools/tech-stack.png)

![分模块技术栈图](../assets/edgartools/tech-stack.png)


## 技术栈选型与可替代方案

| 选型 | 为什么这样选 | 可替代方案 | 值得借鉴 |
| --- | --- | --- | --- |
| 延迟加载入口 | 项目写明是为了避免多线程导入互相卡住 | 启动时导入全部子模块 | 大包要注意导入顺序 |
| 本地缓存 + 网络回退 | 提供本地存储开关与路径。项目没有写明理由，这里根据实现判断：重复分析同一份披露不必每次下载 | 每次只访问 SEC | 基本面研究可复用本地副本 |
| MCP 意图工具 | 工具说明写明按用户目标设计 | 只暴露底层函数 | 更贴近查公司、读章节、做对比 |
| pandas / pyarrow | 表格与列式处理。项目没有写明理由，这里根据实现判断：便于后续分析 | 纯字典 | 与分析工具衔接 |

表中写“项目没有写明理由，这里根据实现判断”的地方，不能当成项目明文给出的决定。


## 证据附录

核对用附录见 [证据附录](../evidence/edgartools.md)（默认不作为给人看的交付正文）。

## 说明

没有逐条业务需求清单，故未写采用 / 改造 / 放弃。与以后加到投资 bot 相关的能力与限制见证据附录对应章节；Freqtrade 明确含实盘下单能力，本次调研不接入实盘。
