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
