# 研究目录

研究员bot 研究过的项目。先看这里，再进入项目页。

## 项目

| 项目 | 调研日期 | 一句话 |
| --- | --- | --- |
| [memvid](projects/memvid.md) | 2026-12-27 | 把 AI 记忆存成一个可拷贝的 .mv2 文件的 Rust（一种编程语言）嵌入式库，不另套传统数据库。 |
| [Agent-Reach](projects/agent-reach.md) | 2026-12-27 | 给 AI Agent 用的本地统一命令行，把小红书、B站、Reddit、YouTube 等平台的搜索与阅读收成同一套动作和 JSON 结果。 |
| [Sonner](projects/sonner.md) | 2026-12-27 | 面向 React（一种界面库）的意见化临时消息提示组件：应用任意处发起提示，由统一渲染出口集中显示。 |
| [cmdk](projects/cmdk.md) | 2026-12-27 | React 命令面板（用键盘快速找并执行动作的面板）：用组合式子组件声明命令，输入时过滤列表。 |
| [input-otp](projects/input-otp.md) | 2026-12-27 | React 一次性验证码输入：真正承接输入的是一个隐藏输入框，界面再拆成各位插槽展示。 |
| [Number Flow](projects/number-flow.md) | 2026-12-27 | 以网页自定义元素为核心的数字过渡与格式化组件，并提供 React / Vue 等封装。 |
| [Embla Carousel](projects/embla-carousel.md) | 2026-12-27 | 轻量轮播引擎：无框架核心负责拖拽与滚动，再通过 React 等适配器接入。 |
| [dnd kit](projects/dnd-kit.md) | 2026-12-27 | 模块化拖拽工具包：抽象生命周期 + 页面实现 + 框架绑定，用于拖拽与排序。 |
| [React DayPicker](projects/react-day-picker.md) | 2026-12-27 | 可定制的 React 日期选择与日历：日期计算建立在日期工具库上，并有多历法扩展包。 |
| [react-dropzone](projects/react-dropzone.md) | 2026-12-27 | React 的文件拖放区：从拖放或点选得到文件列表，实际上传交给应用。 |
| [TanStack Table](projects/tanstack-table.md) | 2026-12-27 | 无头表格引擎：核心负责行/列/排序/分页等模型，框架适配只做绑定，单元格长相由应用画。 |
| [Floating UI](projects/floating-ui.md) | 2026-12-27 | 浮层定位库：计算气泡/弹出层相对参考元素的坐标，用中间件处理翻转、平移、箭头等。 |
| [Horizon](projects/horizon.md) | 2026-12-27 | 本地命令行的 AI 信息聚合系统：多源采集、去重打分、生成日报并推送；可用 MCP（让 AI 连接外部工具的接口）接入。 |
| [AKShare](projects/akshare.md) | 2026-12-27 | 免费开源的 Python 金融数据函数库，按资产类别请求公开上游并返回表格，不自建数据库。 |
| [EdgarTools](projects/edgartools.md) | 2026-12-27 | 读美国 SEC（美国证监会）EDGAR 披露的 Python 库，含实体/披露解析、本地缓存与 MCP（让 AI 连接外部工具的接口）工具。 |
| [Backtesting.py](projects/backtesting-py.md) | 2026-12-27 | 轻量 Python 策略回测库：自备行情，事件驱动运行策略，输出统计与交互图；不接下单。 |
| [QuantStats](projects/quantstats.md) | 2026-12-27 | 组合绩效分析库：输入收益序列，计算风险收益指标并生成 tearsheet（绩效体检报告）。 |
| [Freqtrade](projects/freqtrade.md) | 2026-12-27 | 加密货币交易机器人：回测、优化、模拟盘与实盘；经 CCXT（统一交易所接口库）下单。本次不接入实盘。 |
| [TradingAgents](projects/tradingagents.md) | 2026-12-27 | TypeScript 多智能体投研终端：股票/宏观/量化/风控等角色经工具取数并本地计算；源码未见交易所下单。 |

| [LayerFS](projects/layerfs.md) | 2026-12-27 | 给 AI Agent（能自己调用工具干活的程序）用的版本化文件系统：直接文件写入每次形成一个提交，挂载工作区的改动要显式提交，历史共享在 SQLite（嵌入式数据库）或 PostgreSQL（可多台机器共用的数据库）里。 |

| [Confer](projects/confer.md) | 2026-12-28 | 本地多 Agent（能自己调用工具干活的程序）房间：宿主通过 MCP（让 AI 连接外部工具的接口）把任务交给本机编码 Agent，按席位排队执行并收回最终回答。 |

| [Zimo](projects/zimo.md) | 2026-12-29 | 个人 AI 工程编排器：TypeScript（带类型检查的脚本语言）主脑编排层 + 原生 Rust（高性能系统编程语言）控制面，经 ACP（编码助手会话协议）直连本地多款编码助手，配合 Git（版本管理工具）工作树隔离、人工特权审批与 SQLite（嵌入式数据库）长期记忆。 |
| [A2UI](projects/a2ui.md) | 2026-12-29 | 面向多端应用的声明式生成式界面协议与框架：智能体流式下发组件与数据描述，客户端按组件目录白名单用原生组件渲染，不执行模型脚本。 |
| [Open Intelligent UI](projects/open-intelligent-ui.md) | 2026-12-29 | 无固定组件目录的生成式界面框架：大模型按界面开发套件与 DESIGN.md 流式输出类标记语言页面，经容错解析与受限安全表达式引擎后由官方 Vue 3 / React / Web 渲染器原生绘制。 |

## 其他

- [操作记录](log.md)
- [前端组件总览图](assets/frontend-components-overview/overview.png)
- [投资七项目总览图](assets/invest-projects-overview/overview.png)
- [Zimo 手机端 Vue 3 H5 生成式界面调研与接入方案](topics/zimo-h5-generative-ui.md)
