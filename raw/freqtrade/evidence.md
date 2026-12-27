# 证据附录：Freqtrade

- 仓库：https://github.com/freqtrade/freqtrade
- 调研日期：2026-12-27
- 提交：6649ba69cc8067b7ac8e1ce5091e3cf7a9ca2c34（2026-12-26 14:16:11 +0100）
- 版本：2026.11-dev（freqtrade/__init__.py）
- 克隆：/workspace/invest-projects-archeology/freqtrade

## 竞品扫描依据

检索词：freqtrade vs jesse vs hummingbot vs OctoBot。公开项目均存在。共同点：加密货币自动交易；不同点：Freqtrade 以策略回测+Hyperopt+dry_run/live 著称；Hummingbot 偏做市；Jesse 偏研究/回测框架风格；OctoBot 另一完整机器人。

## 源码证据

### 代码已核实
- 入口：`freqtrade/main.py` `main` 解析子命令 `args["func"]`。
- 交易：`freqtrade/commands/trade_commands.py` `start_trading` → `Worker`；`freqtrade/worker.py` 循环；`freqtrade/freqtradebot.py` `FreqtradeBot`，引用 `dry_run`、`init_db`、Exchange、Strategy。
- 下单：`freqtrade/exchange/exchange.py` `create_order` 调用 `self._api.create_order`（CCXT）。
- 持久化：`freqtrade/persistence/models.py` `init_db` SQLAlchemy；Trade/Order 等。
- 依赖：ccxt、SQLAlchemy、fastapi、TA-Lib 等（pyproject.toml）。
- 子命令目录：trade、optimize、data、hyperopt、webserver 等。

### 推断
- 默认 SQLite：置信度中。依据：文档与社区常见配置；`init_db` 接受通用 db_url，sqlite 有特殊分支。

## 与投资 bot 相关

- 能力：历史下载、回测、Hyperopt、dry_run 模拟、策略框架。
- **实盘：具备。** `trade` + 非 dry_run 会真实下单。本次要求不接入实盘、不安装、不登录交易所。
- 限制：偏加密货币现货/合约场景；股票券商不是主路径。

## 未能核实
- 未连接任何交易所；未跑 docker。
