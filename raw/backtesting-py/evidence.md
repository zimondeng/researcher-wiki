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
