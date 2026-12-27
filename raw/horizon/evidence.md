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
