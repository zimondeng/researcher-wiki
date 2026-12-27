# 证据附录：Horizon

- 仓库：https://github.com/Thysrael/Horizon
- 调研日期：2026-12-27
- 提交：adff6117df6539c257cfd2233d6a3477e657a52d（2026-12-27 10:41:12 +0800）
- 版本：2.0.0（pyproject.toml）
- 克隆：/workspace/invest-projects-archeology/horizon（浅克隆）

## 竞品扫描依据

检索词：open source financial news aggregator AI digest RSS Horizon。
纳入：FreshRSS（自托管 RSS 阅读，无 AI 日报编排）、Huginn（自动化 Agent 抓取，偏工作流）、RSSHub（路由生成 RSS，不是情报站）。均有公开仓库/站点。与 Horizon 共同点：聚合网络信息；不同点：Horizon 有编排器+AI 打分+多通道发布+MCP。

## 源码证据（架构）

### 代码已核实
- 入口：`src/main.py` `main()` 加载 dotenv、`StorageManager`、`HorizonOrchestrator`；`pyproject.toml` scripts：`horizon = src.main:main`，`horizon-mcp = src.mcp.server:main`。
- 编排：`src/orchestrator.py` `HorizonOrchestrator.run`：时间窗 → `collect_for_digest` → 选择/过滤 → AI analyze/enrich → `publisher.publish`。
- 采集：`src/scrapers/collector.py` `SourceCollector`；同目录含 rss、reddit、twitter、github、gdelt、google_news 等。
- 存储：`src/storage/manager.py` 读写 `config.json`、`summaries_dir` Markdown、`subscribers.json`；`atomic_write_text`。对 src 检索 sqlite/postgres/mongodb/sqlalchemy：仅 tag_aliases 中的词表，无数据库客户端。
- 模型：`src/models.py` Pydantic `Config`、`ContentItem`、`SourceType`。
- AI：`src/ai/` analyzer、enricher、client；依赖 anthropic/openai/google-genai。
- 发布：`src/services/publisher.py` `DigestPublisher` 邮件/webhook/微信等。

### 推断
- 选文件存储而非 DB：置信度中。依据：StorageManager 仅文件 API，依赖无 DB 驱动。
- 产品定位“私人财经情报站”：置信度中。依据：README/推文宣传；源码证实通用信息聚合，财经是配置/画像问题。

## 与投资 bot 相关的能力与限制（非采用/改造/放弃清单）

- 能力：定时聚合多源资讯、AI 摘要打分、MCP 暴露、多通道推送。
- 限制：不提供行情/下单；依赖外部 AI Key；社交源部分需可选依赖（playwright）。
- 实盘：未发现交易执行。

## 未能核实
- 各 scraper 对反爬的长期成功率未实测。
- 浅克隆未跑集成测试。

## 分模块技术栈（模块拆分）

> 本次自给人看的项目页移出。模块名已对齐系统架构图。本节省略完整源码证据细节；完整源码引用仍见本文件其余章节。

| 模块 | 用到的技术 | 作用 |
| --- | --- | --- |
| 命令行入口 | 命令行 | 启动聚合 |
| MCP 服务 | MCP（让 AI 连接外部工具的接口） | 给其他 AI 当工具 |
| 配置向导 / 订阅通道 | 配置向导与订阅通道 | 初始化配置与订阅 |
| 编排器 | 自研编排器 | 串起采集、处理、AI、发布 |
| 采集器 | httpx、feedparser、各源爬虫 | 拉 RSS（订阅源）、新闻、社交等 |
| 处理层 | 去重、过滤、兴趣画像 | 降噪与选题 |
| AI 层 | Anthropic / OpenAI / Google 等客户端 | 打分、摘要、背景补充 |
| 发布层 | 邮件、Webhook（向指定网址推送）、微信等 | 推送日报 |
| 正文抽取 | Trafilatura（抽网页正文的库）等 | 从链接取正文 |
| 配置文件 | 本地 JSON / 配置文件 | 运行配置 |
| 日报 Markdown | Markdown 文件 | 按语言保存摘要 |
| 订阅名单 | 本地文件 | 邮件订阅者 |
| 历史日报 | 本地文件 | 供检索正文回看 |

### 移出前项目页原表（归档，模块名可能未对齐架构图）

| 模块 | 用到的技术 | 作用 | 值得借鉴 |
| --- | --- | --- | --- |
| 入口 | 命令行；MCP（让 AI 连接外部工具的接口） | 启动聚合或给其他 AI 当工具 | 同一核心可挂多种入口 |
| 编排 | 自研编排器 | 串起采集、处理、AI、发布 | 编排与业务模块分开 |
| 采集 | httpx、feedparser、各源爬虫 | 拉 RSS（订阅源）、新闻、社交等 | 源实现可插拔 |
| 正文抽取 | Trafilatura（抽网页正文的库）等 | 从链接取正文 | 与采集分开 |
| AI | Anthropic / OpenAI / Google 等客户端 | 打分、摘要、背景补充 | 多提供方可切换 |
| 处理 | 去重、过滤、兴趣画像 | 降噪与选题 | 画像配置化 |
| 发布 | 邮件、Webhook（向指定网址推送消息）、微信等 | 推送日报 | 发布通道可开关 |
| 存储 | 本地 JSON / Markdown 文件 | 配置、日报、订阅名单 | 个人场景不必上数据库 |
