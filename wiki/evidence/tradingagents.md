# 证据附录：TradingAgents

- 仓库：https://github.com/TauricResearch/TradingAgents
- 调研日期：2026-12-27
- 提交：d25ed9596a620534371509bad36966af32d732e0（2026-12-23 13:03:10 -0800）
- 版本：1.0.4（package.json；tag v1.0.4）
- 克隆：/workspace/invest-projects-archeology/tradingagents

## 竞品扫描依据

检索词：TradingAgents Tauric vs FinRobot vs FinMem multi-agent trading AI。公开资料含 arXiv 2412.20138、FinRobot 等列表。共同点：多角色 AI 做金融研究；不同点：本仓库是 TS CLI 产品化终端+工具/计算分层；部分竞品偏论文或 Python 编排。

## 源码证据

### 代码已核实
- `package.json` bin `tradingagents`，依赖 ai SDK、ink、yahoo-finance2、zod 等；无 ccxt/券商 SDK。
- Agent：`src/agents/loop.ts` 工具循环与 caps；`src/agents/catalog.ts` 内置+用户 agents/skills；`specs/agents/*.md` equity/macro/quant/risk。
- 引擎：`src/engine/engine.ts`、`session.ts`、`delegation.ts`。
- 工具：`src/tools/registry.ts` `ToolRegistry`；company/filings/indicators 等。
- 数据：`src/data/router.ts`；`src/data/yahoo/provider.ts`；`src/data/tauric/`。
- 计算：`src/compute/indicators.ts` 等。
- 存储：`src/store/` 本地文件锁/日志。

### 推断
- 无实盘下单：置信度高。依据：依赖与 src 未见交易所 create_order；README 投研导向。仍可能通过外部 Skill 扩展，但本仓库未实现。
- 需 Tauric API Key：置信度高。依据：README Quick start。

## 与投资 bot 相关

- 能力：多角色投研、工具取数、本地指标、报告/PDF。
- 限制：API 费用与配额；数据路由依赖外部服务。
- 实盘：本仓库未发现下单实现。

## 未能核实
- 未登录 Tauric；未跑 `npm` 安装（任务禁止安装运行这些项目）。
- builtin.generated.ts 全量 Agent 列表未逐条展开（已用 specs/agents 核对四类角色）。

## 分模块技术栈（模块拆分）

> 本次自给人看的项目页移出。模块名已对齐系统架构图。本节省略完整源码证据细节；完整源码引用仍见本文件其余章节。

| 模块 | 用到的技术 | 作用 |
| --- | --- | --- |
| 终端界面（Ink） | Ink（终端界面库）+ React | 交互对话 |
| 无界面运行 | 无界面运行模式 | 批跑研究 |
| 内置角色 / 技能 | 股票、宏观、量化、风控等角色/技能 | 可替换的代理规格 |
| 引擎 / 会话 | 会话、委派、记忆、结算与事件 | 编排主代理与委派 |
| 代理循环 | 模型步骤 + 工具调用；步数/时间/用量上限 | 成本可控的迭代 |
| 工具注册表 | 行情、财报、指标、估值、组合、新闻等工具 | 代理取证 |
| 计算层 | 本地指标 / 风险 / 筛选 | 少让模型手算 |
| 数据路由 | Tauric 接口；Yahoo Finance 等 | 统一路由外部数据 |
| 模型提供方 | OpenAI / Anthropic 等多家模型适配 | 调用大模型 |
| 本地存储 | 会话、锁、日志等私有文件 | 状态与审计 |
| Tauric 应用 / 市场接口 | Tauric 远程接口 | 研究数据 |
| Yahoo 行情库 | Yahoo Finance 等 | 行情 |
| 证据库（工具结果） | 工具结果本地证据 | 取证留存 |
| 用户自定义角色与技能 | 自定义角色与技能文件 | 扩展代理规格 |

### 移出前项目页原表（归档，模块名可能未对齐架构图）

| 模块 | 用到的技术 | 作用 | 值得借鉴 |
| --- | --- | --- | --- |
| 界面 | Ink（终端界面库）+ React | 对话式投研 | 人机协作 |
| 引擎 | 会话、委派、记忆 | 编排多个代理 | 可恢复会话 |
| 代理循环 | 步数 / 时间 / 用量上限 | 模型与工具迭代 | 成本可控 |
| 工具 | 行情、财报、指标、估值等 | 代理取证 | 工具可注册 |
| 计算 | 本地指标 / 风险 / 筛选 | 少让模型手算 | 数值可靠 |
| 数据 | Tauric 接口、Yahoo Finance 等 | 外部数据 | 路由统一 |
| 模型 | 多家模型适配 | 调用大模型 | 可换模型 |
| 存储 | 本地会话 / 锁 / 日志文件 | 状态与审计 | 不是交易数据库 |
