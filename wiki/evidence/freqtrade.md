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

## 分模块技术栈（模块拆分）

> 本次自给人看的项目页移出。模块名已对齐系统架构图。本节省略完整源码证据细节；完整源码引用仍见本文件其余章节。

| 模块 | 用到的技术 | 作用 |
| --- | --- | --- |
| 命令行 / 按子命令进入 | 命令行子命令 | 交易、回测、下载数据等 |
| 工作循环（交易模式） | 交易模式工作循环 | 实时循环 |
| 优化 / 回溯 / 子命令 | 回测与优化相关子命令入口 | 实验室入口 |
| 接口 / RPC（远程调用） / Telegram 等 | Telegram / RPC / 接口 | 远程查看与通知 |
| 交易核心 | 交易核心（策略信号 → 风控/钱包 → 交易所下单；dry_run 可模拟） | 按状态运行；含实盘下单能力 |
| 含实盘下单能力 | 创建订单 → CCXT | 实盘下单能力；本次调研不接入实盘 |
| 策略层 | 策略接口 / 用户策略代码 | 回测与实盘共用 |
| 交易所适配 | CCXT（统一交易所接口库）封装 | 行情与下单 |
| 数据层 | 历史下载 / 行情提供 | 行情数据 |
| 持久化 | SQLAlchemy，常见 SQLite | 交易、订单、锁仓等 |
| 优化 / 回溯 / Hyperopt（参数搜索） | 回测、Hyperopt（参数搜索） | 参数搜索 |
| 插件 | 交易对列表 / 保护机制等插件 | 扩展交易行为 |
| FreqAI | FreqAI（可选机器学习） | 特征与模型；非最小依赖 |
| 交易 / 订单记录 | 数据库表 | 交易与订单 |
| 交易对锁 / 自定义数据 | 数据库表 | 锁仓与自定义数据 |
| 行情数据文件（下载缓存） | 行情数据文件 | 下载缓存 |
| 配置文件 | 配置文件 | 运行配置 |

### 移出前项目页原表（归档，模块名可能未对齐架构图）

| 模块 | 用到的技术 | 作用 | 值得借鉴 |
| --- | --- | --- | --- |
| 入口 | 命令行子命令 | 交易、回测、下载数据等 | 场景拆分清晰 |
| 交易核心 | 交易核心 + 工作循环 | 实时循环 | 按状态运行 |
| 策略 | 策略接口 | 用户策略 | 回测与实盘共用 |
| 交易所 | CCXT（统一交易所接口库） | 行情与下单 | 含实盘下单 |
| 持久化 | SQLAlchemy，常见 SQLite | 交易与订单等 | 可换数据库 |
| 优化 | 回测、Hyperopt（参数搜索） | 参数搜索 | 实验室能力 |
| 通知 | Telegram / RPC（远程调用）/ 接口 | 远程查看 | 运维向 |
| 可选 | FreqAI（可选机器学习） | 机器学习辅助 | 不是最小依赖 |
