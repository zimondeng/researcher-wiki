# 证据附录：Backtesting.py

- 仓库：https://github.com/kernc/backtesting.py
- 调研日期：2026-12-27
- 提交：ca2e2611621e472542ba90f7243a1fa06a7d7108（2026-08-05 14:39:16 +0200）
- 版本：CHANGELOG 顶部 0.6.6（2026-07-22）；浅克隆未安装，`__version__` 占位 `?.?.?`；setup 使用 setuptools_scm
- 克隆：/workspace/invest-projects-archeology/backtesting-py

## 竞品扫描依据

检索词：backtesting.py vs vectorbt vs backtrader vs zipline。公开对比与仓库存在。共同点：Python 策略回测；不同点：Backtesting.py 轻量事件驱动+ Bokeh；vectorbt 偏向量化；backtrader 生态老；zipline 偏管道/历史 Quantopian 栈。

## 源码证据

### 代码已核实
- `backtesting/backtesting.py` `class Strategy`（init/next）、`class Backtest`（run/optimize，要求 OHLCV 列）。
- `backtesting/_stats.py` `compute_stats`。
- `backtesting/_plotting.py` 使用 bokeh。
- 无 CCXT/交易所；无 SQL 持久化模块。

### 推断
- 不做实盘：置信度高。依据：无交易所适配代码。
- 版本号精确 pin：置信度中。依据：scm 版本，浅克隆无完整 tag 历史时 describe 可能不准；以 CHANGELOG 0.6.6 为准并注明。

## 与投资 bot 相关

- 能力：快速回测、参数优化、可视化。
- 限制：需自备行情；未来函数需用户自查。
- 实盘：无。

## 未能核实
- 未运行示例策略。

## 分模块技术栈（模块拆分）

> 本次自给人看的项目页移出。模块名已对齐系统架构图。本节省略完整源码证据细节；完整源码引用仍见本文件其余章节。

| 模块 | 用到的技术 | 作用 |
| --- | --- | --- |
| 调用方提供 OHLCV 行情表 + 策略 | 调用方自备 pandas 的 OHLCV（开高低收量）行情表与策略 | 输入行情与策略逻辑 |
| 回测引擎 | 回测引擎 | 运行回测 / 参数优化；驱动策略与模拟经纪商 |
| 策略 | 策略基类 | 初始化指标，再逐根行情决定买卖 |
| 模拟经纪商 | 内部模拟经纪商 | 模拟现金、持仓、下单与成交 |
| 指标与数据 | 包装行情；指标序列对齐 | 行情与指标对齐 |
| 统计 | 统计计算 | 收益、回撤、交易列表 |
| 绘图 | Bokeh（交互图库） | 权益与买卖点 |
| 存储（内存，无数据库） | 内存中的 pandas 行情表；可选多进程优化参数；不包含实盘下单 | 输出统计结果、交易表和网页图 |

### 移出前项目页原表（归档，模块名可能未对齐架构图）

| 模块 | 用到的技术 | 作用 | 值得借鉴 |
| --- | --- | --- | --- |
| 引擎 | 回测引擎 | 运行回测 / 参数优化 | 一个对象跑完整回测 |
| 策略 | 策略基类 | 初始化指标，再逐根行情决定买卖 | 使用者只填逻辑 |
| 经纪商 | 内部模拟经纪商 | 现金、持仓、撮合 | 与策略解耦 |
| 统计 | 统计计算 | 回撤、收益等 | 跑完再算 |
| 绘图 | Bokeh（交互图库） | 权益与买卖点 | 可交互检查 |
| 数据 | pandas 的 OHLCV（开高低收量）行情表 | 输入行情 | 自备数据 |
