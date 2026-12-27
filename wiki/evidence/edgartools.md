# 证据附录：EdgarTools

- 仓库：https://github.com/dgunning/edgartools
- 调研日期：2026-12-27
- 提交：5358cd4954229c9c53265455898c3b9008ef3f21（2026-12-26 19:16:19 +0000）
- 版本：6.8.0（edgar/__about__.py）
- 克隆：/workspace/invest-projects-archeology/edgartools

## 竞品扫描依据

检索词：edgartools vs sec-edgar-downloader vs secedgar。公开项目：sec-edgar-downloader、secedgar。共同点：访问 SEC EDGAR；不同点：EdgarTools 强调解析财务/实体对象/MCP，不仅是下载器。

## 源码证据

### 代码已核实
- 入口延迟加载：`edgar/__init__.py` `_EXPORTS_BY_MODULE` + `__getattr__`，注释说明多线程导入死锁（GH #1325）。
- 脚本：`pyproject.toml` `edgartools`、`edgartools-mcp`。
- 实体：`edgar/entity/core.py` `Company`/`Entity`/`get_company`。
- 披露：`edgar/_filings.py` `Filing`/`Filings`/`get_filings`。
- 网络：`edgar/httpclient.py` httpx2 + 限速缓存相关。
- 存储：`edgar/storage/_local.py` `use_local_storage`、`download_filings`、`get_edgar_data_directory` 等。
- MCP：`edgar/ai/mcp/server.py` 意图型工具列表（edgar_company、edgar_filing、edgar_read…）。
- 依赖：pandas、pyarrow、lxml、pydantic、rank_bm25、rapidfuzz、httpx2 等。

### 推断
- 适合美股基本面 bot：置信度高。依据：Company/Filing/XBRL/MCP 工具齐全。
- 云存储可选：置信度中。依据：optional-dependencies 含 s3/gcs/azure，未逐项读实现。

## 与投资 bot 相关

- 能力：SEC 披露、财务、13F/内部人、MCP。
- 限制：需设置 SEC 身份；主要服务美国市场；本地缓存占磁盘。
- 实盘：无交易执行。

## 未能核实
- XBRL 解析对所有表格类型的覆盖率未实测。

## 分模块技术栈（模块拆分）

> 本次自给人看的项目页移出。模块名已对齐系统架构图。本节省略完整源码证据细节；完整源码引用仍见本文件其余章节。

| 模块 | 用到的技术 | 作用 |
| --- | --- | --- |
| Python 调用 | Python 库调用 | 公司与披露查询 |
| 命令行入口 | 命令行 | 终端使用 |
| MCP 服务 | MCP（让 AI 连接外部工具的接口） | 给 AI 查财报 |
| 延迟加载的包入口 | 延迟导出（按名称再导入） | 降低导入死锁与启动成本 |
| 实体层 | 公司 / 申报主体 | 按股票代码找公司 |
| 披露层 | 披露文件集合；年报/季报/临时报告；13F（机构持仓披露） | 列出、下载、打开披露 |
| 解析层 | XBRL（财务标记语言）/ 网页 / 原始报文 | 财务报表与章节 |
| 检索层 | 关键词相关度 / 模糊匹配 | 全文检索、公司搜索 |
| 网络层 | 网络请求 + 限速缓存；SEC 身份标识 | 访问 SEC |
| AI 工具 | MCP 意图型工具 | 公司 / 披露 / 对比 |
| 本地披露缓存 / 压缩 | 本地 EDGAR 数据目录、可选压缩 | 缓存披露 |
| 公司申报记录 / 财务事实 | 本地归档 | 可重复分析 |
| 可选云存储扩展 | 可选云存储 | 扩展归档来源 |

### 移出前项目页原表（归档，模块名可能未对齐架构图）

| 模块 | 用到的技术 | 作用 | 值得借鉴 |
| --- | --- | --- | --- |
| 包入口 | 延迟导出（按名称再导入） | 降低导入死锁与启动成本 | 大包的正确性手段 |
| 实体 | 公司 / 申报主体 | 用代码或名称定位公司 | 统一公司查找体验 |
| 披露 | 披露文件与披露集合 | 列出、下载、打开披露 | 与实体分层 |
| 解析 | XBRL（财务标记语言）/ 网页 / 原始报文 | 报表与章节 | 结构化优先 |
| 网络 | 网络请求库、限速缓存 | 访问 SEC（美国证监会） | 遵守限速与身份 |
| 存储 | 本地数据目录、可选压缩 | 缓存披露 | 可重复分析 |
| AI | MCP（让 AI 连接外部工具的接口）意图型工具 | 给 AI 查公司 / 章节 | 工具按意图而非裸接口 |
| 检索 | 关键词相关度、模糊匹配等 | 公司与全文搜索 | 辅助发现 |
