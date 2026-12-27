# 证据附录：AKShare

- 仓库：https://github.com/akfamily/akshare
- 调研日期：2026-12-27
- 提交：6772b8db175e81a6f9071624bb85eecf1ad7d4a4（2026-12-26 14:35:31 +0800）
- 版本：1.20.97（akshare/_version.py；tag v1.20.97）
- 克隆：/workspace/invest-projects-archeology/akshare

## 竞品扫描依据

检索词：AKShare vs tushare vs baostock。公开对比文与仓库：Tushare、Baostock。共同点：中国市场金融数据 Python 接口；不同点：AKShare 强调免费/开源函数库，Tushare 有积分/token 体系，Baostock 偏证券数据服务接口。

## 源码证据

### 代码已核实
- 包结构：`akshare/` 下 stock、fund、futures、macro、bond、fx、crypto 等目录；`__init__.py` 大量 re-export。
- 请求：`akshare/request.py` `_get_checked` / `make_request_with_retry_json`，经 `akshare.utils.http.request_with_retry`，映射 RateLimitError/APIError/NetworkError。
- 注册表：`akshare/registry.py` 懒加载接口元数据与改名表。
- 示例接口：`akshare/stock/quote/stock_hist_em.py` `stock_zh_a_hist_em` 等。
- 存储：未发现项目内数据库；函数返回解析后的数据结构（DataFrame 惯例）。

### 推断
- 无自建数仓：置信度高。依据：无 persistence 模块，请求直打上游。
- 上游稳定性风险：置信度高。依据：依赖公开网站接口，非官方稳定契约。

## 与投资 bot 相关

- 能力：A 股/港美股/基金/宏观等取数；适合作为数据层。
- 限制：接口可能变更；需注意限流与合规；不负责存储与交易。
- 实盘：无。

## 未能核实
- 未实际请求上游验证当前可用性。

## 分模块技术栈（模块拆分）

> 本次自给人看的项目页移出。模块名已对齐系统架构图。本节省略完整源码证据细节；完整源码引用仍见本文件其余章节。

| 模块 | 用到的技术 | 作用 |
| --- | --- | --- |
| 调用方：脚本 / 笔记本 / AI 工具 | 调用方（非本库实现） | 以 Python 库方式调用 |
| 公共接口面 | 大量按资产划分的 Python 函数 | 一个函数对应一类数据 |
| 股票 | A股 / 港股 / 美股接口实现 | 行情、财务、榜单 |
| 基金/债券/期货 | 公募、国债、商品等接口实现 | 对应资产数据 |
| 宏观/利率/外汇 | 经济指标与汇率接口实现 | 宏观与汇率数据 |
| 加密/另类 | 部分加密与另类数据接口 | 另类数据 |
| 工具层 | 重试请求、代理、日历、异常类型 | 统一网络与工具 |
| 注册表 | JSON 元数据 | 接口发现与改名提示 |
| 网络请求库 + 重试 | requests（网络请求库）+ 重试 | 统一网络与限流异常 |
| 上游公开接口（如东方财富等） | 上游公开 HTTP 接口 | 实际数据来源 |
| 可选全局代理设置 | 可选全局代理 | 网络访问配置 |

### 移出前项目页原表（归档，模块名可能未对齐架构图）

| 模块 | 用到的技术 | 作用 | 值得借鉴 |
| --- | --- | --- | --- |
| 接口面 | 大量按资产划分的 Python 函数 | 一个函数对应一类数据 | 发现成本可用注册表降低 |
| 股票等资产包 | 分目录实现 | A 股 / 港美股 / 基金等 | 按领域拆分，避免单个文件过大 |
| 请求层 | requests（网络请求库）+ 重试 | 统一网络与限流异常 | 业务函数不重复写重试 |
| 注册表 | JSON 元数据 | 接口发现与改名提示 | 海量接口的可发现性 |
| 输出 | pandas 的 DataFrame（表格数据） | 表格结果 | 与量化生态衔接 |
