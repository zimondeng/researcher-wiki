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
