# 操作记录

- 2026-12-27：建立本地 wiki 草稿，并写入 memvid（memvid-core 2.0.140）的项目页和三张可视化图。随后已推送到 GitHub。
- 2026-12-27：新增 Agent-Reach（1.6.3，提交 af15a76）项目页与三张可视化图；追加证据附录与 raw 原始资料。
- 2026-12-27：新增 10 个前端组件项目页与可视化图（sonner、cmdk、input-otp、number-flow、embla-carousel、dnd-kit、react-day-picker、react-dropzone、tanstack-table、floating-ui）。推文 https://x.com/awe0_io/status/2135953856253284813 仅作选题来源，正文未能公开读取。
- 2026-12-27：新增 7 个投资相关项目页与可视化图（horizon、akshare、edgartools、backtesting-py、quantstats、freqtrade、tradingagents）。选题来源推文 https://x.com/lifumq/status/2136803772336861525（已保存摘录，不作架构结论）。
- 2026-12-27：修订 10 个前端组件可视化（去代码符号、按组件真实步骤重画流程图/时序图，收紧留白）。
- 2026-12-27：将 10 个前端组件与 7 个投资项目的项目页、可视化图、证据附录和原始资料一并推送到 GitHub。
- 2026-12-27：新增 LayerFS（2.0.1，提交 091db5058）项目页、三张可视化图、证据附录和 raw 原始资料。背景文章只作选题来源，不作架构结论。随后提交并推送到 GitHub。

## 2026-12-27（Asia/Shanghai）

- 统一各研究项目四张图的模块划分口径：以系统架构图模块为准，生成 `tech-stack.png`，并把项目页上的文字技术栈表移到 `wiki/evidence/<project>.md` 的「分模块技术栈（模块拆分）」。
- 前端 10 个组件、投资 7 个项目，以及 memvid / agent-reach / layerfs：共 20 个项目新增技术栈图；前端与投资类的流程图/时序图模块名对齐架构图后重渲。
- 未改 article-wiki、portfolio、portfolio-display。

- 投资 7 个项目的流程图已从原图恢复：保留原来的处理步骤、分支和顺序，只在步骤旁补上架构图模块名，没有改成模块清单。Horizon 的重画图没有完整保留原步骤（增加了正文抽取、编排器，并改了布局），因此同样恢复原流程图后再标注模块名。
- 投资 7 个项目的时序图已恢复原交互和消息顺序，只把参与者名称改成架构图上的对应模块名。QuantStats 的「文件系统」在架构图上没有对应模块，保留原名。

- 继续补齐模块口径差异（仅本地修改，未提交、未推送）：LayerFS 技术栈图与证据附录的模块拆分把「SQLite 存储文件」「PostgreSQL」两行合并为架构图底层模块「持久化：一份共享历史」一行；LayerFS 时序图最后一个参与者改为「持久化：一份共享历史」（副标题保留 SQLite / PostgreSQL），流程图第 8 步保留原文字并在左侧补该模块旁注。Freqtrade 技术栈图与证据附录的模块拆分在「交易核心」之后补上架构图红框模块「含实盘下单能力」（创建订单 → CCXT；本次调研不接入实盘）。memvid 与 Agent-Reach 流程图保留原处理步骤、分支和顺序，只在步骤旁补架构图模块名。Agent-Reach 时序图只把副标题改为架构模块名。cmdk 时序图参与者「输入框 / 列表 / 命令项 / 分组」改为两行均衡换行；QuantStats 时序图第一个参与者加宽标签框，使「调用方提供收益序列 / 价格」单行完整显示。架构图未改。

- 复核后补齐剩余口径：LayerFS 技术栈持久化合并为「持久化：一份共享历史」；Freqtrade 技术栈补上「含实盘下单能力」；memvid 与 Agent-Reach 流程图保留原步骤并旁注架构模块名。随后将 20 个项目的技术栈图，以及对应的项目页、证据附录和已对齐的流程图、时序图提交并推送到 GitHub。未改 AGENTS.md。

## 2026-12-28（Asia/Shanghai）

- 新增 Confer（0.4.0-rc.1，提交 3b70eb6a2869）项目页、四张可视化图和证据附录。没有业务需求，第三阶段未做。未改 AGENTS.md 和 raw/。

## 2026-12-29（Asia/Shanghai）

- 新增 Zimo（0.2.0，提交 3df6461e5d8c）项目页、四张可视化图（架构图、流程图、时序图、技术栈图，统一 9 大模块口径）和证据附录。核实主分支已完成 Rust-only Host 迁移并移除旧 TS Host；协议层与编排层离线单测已运行核验，依赖原生 Host 二进制的测试与 evals 因本机 Rust 版本低于 1.100 标为未验证。没有业务需求，第三阶段未做。未改 AGENTS.md、raw/、zimo 仓库和作品集配置。
- 补充 Zimo（0.2.0，提交 3df6461e5d8c）的 direct 模式（直接执行模式）：项目页新增 direct 模式一节，证据附录新增对应核验记录。origin/main 无新提交，仍以 3df6461 为准。架构图、流程图、技术栈图补充 direct 模式说明，流程图在第 1 步后加入 direct 分支；时序图在脚注说明 direct 模式不经过主脑。按源码确认 zimo 自有 SQLite 库为 3 个（控制面库、编排层会话库、渠道库），图与页面中的“双库”统一改为“三库”。依赖原生控制面二进制的 direct 模式测试与评测因本机 Rust 版本低于 1.100 标为未验证。未改 AGENTS.md、raw/、zimo 仓库和作品集配置。
- 新增 A2UI（v1.0，提交 93730e57acf2）与 Open Intelligent UI（v0.5.0，提交 a175c8747433）项目页、各自四张可视化图（模块口径与架构图一致）和证据附录；新增专题页 `wiki/topics/zimo-h5-generative-ui.md`（含同类项目 Vue 3 / H5 对比表、Zimo v0.2.0 桥接方案、推荐组合、风险清单与方案架构图）。同步追加研究档案 `/workspace/researcher-archive/`。未改 AGENTS.md、raw/、zimo 仓库和作品集配置。
