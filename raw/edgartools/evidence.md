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
