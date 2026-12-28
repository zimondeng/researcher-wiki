# Confer 证据附录

仅供核对，不默认发给用户。

## 调研范围

- 仓库：https://github.com/samzong/confer
- 本地克隆：/workspace/confer-archeology/repo
- 分支：main
- 提交：3b70eb6a2869602cb0e7694202c5a18f048f7a5c
- 提交时间：2026-12-18 02:46:58（Asia/Shanghai）。提交自带时区为 2026-12-17 13:46:58 -0500。
- 提交说明：fix(mcp): preserve model and route choices for 0.4.0-rc.1 (#59)
- 版本：Cargo.toml 为 0.4.0-rc.1。git describe 为 v0.4.0-rc.1。
- 调研日期：2026-12-28
- 未安装、未构建、未运行测试。结论来自阅读源码、Cargo.toml 和 docs/SPEC.md。README 只用于提出检索方向，不作为架构结论。
- 业务需求：未提供。第三阶段需求匹配未做。
- 档案与 wiki 检索：已有 memvid、Agent-Reach、10 个前端组件、7 个投资项目、LayerFS。没有 Confer。TradingAgents 同属“多智能体”，但是投研终端，不是本地编码 Agent 房间，重叠弱。用户已指定仓库，因此没有另找主项目。
- raw/ 未写入：本次任务要求不要修改 raw/。

## 入口

- 代码已核实：src/main.rs:12-14 的 main 调用 cli::run。
- 代码已核实：src/cli.rs:13-33 定义命令 status、mcp、skill。src/cli.rs:85-104 将 status 转到 status::run；mcp 无子命令时转到 mcp::run；mcp capabilities 转到 mcp::run_capabilities；mcp install/uninstall 转到 mcp_host。
- 代码已核实：src/cli.rs:110 附近 skill install 转到 Kitup 安装流程，调用 kitup::run_bundled_skill_install。
- 代码已核实：src/mcp.rs:47-52 用 Tokio current_thread runtime 运行 serve。src/mcp.rs:64-72 通过 stdio 启动服务，并尝试登记 activity::Instance。
- 代码已核实：src/mcp.rs:92-291 注册 11 个工具：list_models、resolve_model、model_preferences、create_room、add_seat、retire_seat、list_rooms、send_message、clear_uncertain_delivery、cancel_delivery、wait_output。

## 架构与分层

- 代码已核实：src/main.rs:1-10 声明模块 adapters、cli、install_host、mcp、mcp_host、state、status、types。
- 代码已核实：src/mcp.rs:1-7 声明 activity、api、delivery、inline、input、models、rooms。
- 代码已核实：src/mcp.rs:41-45 的 ConferMcp 持有 StateStore、DeliveryRuntime 和 ToolRouter。
- 代码已核实：src/adapters.rs:1-17 声明 acp、bridge、cancellation、catalog、cli、codex、config、devin、native、pi、process、readiness、rx。
- 推断（高）：给人看的模块划分为调用方、命令行入口、MCP 工具层、房间管理、模型路由、投递运行时、席位适配层、本地编码 Agent、本地状态。依据是上述模块边界和调用关系。调用方和本地编码 Agent 不在本仓库内实现，但是调用链两端。

## 房间管理

- 代码已核实：src/mcp/rooms.rs:15-51 的 create_room_inner 调用 normalize_workspace，target_size 为 0 时报错，实际席位数取 target_size 与显式 seats 数量的较大值，两者都空则失败。随后 select_seats，生成 UUID，写入 store.mutate。
- 代码已核实：src/mcp/rooms.rs:53-86 的 add_seat_inner 用 canonical_workspace，不重新发现 Git 根，并拒绝重名。
- 代码已核实：src/mcp/rooms.rs:88-136 的 retire_seat_inner 先取得席位租约，把状态改为 Retired，停止该席位 worker，并尝试 archive_native_session。src/adapters.rs:66-75 显示只有 Codex 会真正归档，其他 Agent 直接返回成功。
- 代码已核实：src/mcp/rooms.rs:168-231 的 select_seats 只把 locally_ready 的 Agent 放入候选，并按是否等于宿主 Agent 排序，使宿主排在后面。未指定 Agent 时用 preferred[index % preferred.len()] 轮流选择。指定但未就绪则失败。
- 代码已核实：src/mcp/rooms.rs:247-266 的 detect_host_agent 根据环境变量识别宿主。
- 代码已核实：src/state.rs:209-243 要求工作区是绝对路径且为目录；normalize_workspace 用 git rev-parse --show-toplevel，并移除 GIT_DIR、GIT_WORK_TREE。
- 代码已核实：src/types.rs:7-19 列出 11 种 AgentKind。src/types.rs:118-147 的 SeatRecord 和 RoomRecord 保存席位、原生会话编号和状态。

## 投递运行时

- 代码已核实：src/mcp/delivery.rs:177-182 的 DeliveryRuntime 在内存中保存投递状态和每席位 worker 发送端。
- 代码已核实：src/mcp/delivery.rs:253-270 的 send_message_inner 拒绝空消息，解析收件席位，再逐个 enqueue_delivery。
- 代码已核实：src/mcp/delivery.rs:273-348 在 Agent 未就绪或存在不确定投递时把投递记为 Failed，不入队；否则记为 Queued 并发送到该席位队列。
- 代码已核实：src/mcp/delivery.rs:352-367 的 worker_sender 在没有可用 worker 时创建无界通道并 spawn run_seat_worker。键为 room_id:seat_id。
- 代码已核实：src/mcp/delivery.rs:477-513 的 resolve_recipients 支持单独的 * 表示全部 Active 席位，拒绝已退役席位，并去重。
- 代码已核实：src/mcp/delivery.rs:370-427 取消后最多等待 CANCEL_WAIT_MS=8000。超时仍未结束时标记 previous_delivery_uncertain。
- 代码已核实：src/mcp/delivery.rs:429-456 等待输出默认 DEFAULT_WAIT_MS=120000，上限 MAX_WAIT_MS=600000。
- 代码已核实：src/mcp/delivery/state.rs:8-16 的状态为 Queued、Running、Completed、Failed、Cancelled、AwaitingAnswer。
- 代码已核实：src/mcp/delivery/worker.rs:3-101 的 run_seat_worker 循环取队列。取消的排队项跳过。获取租约时若 seat_busy 则每 50 毫秒重试。租约上已有投递编号则失败。否则 mark_seat_dispatch 后执行。不确定时保留租约内容，否则清空。
- 代码已核实：src/mcp/delivery/worker.rs:103-196 加载房间和席位，拒绝退役席位，再次检查就绪，set_running，首次消息可 reserve_session，通过 SessionObserver 尽早持久化原生会话编号，然后 adapters::run。结束后核对会话编号并 persist_native_session。
- 代码已核实：src/adapters.rs:115-124 只有 Claude 和 Grok 在首次消息前预留 UUID 会话编号，其余返回 None。

## 席位适配层

- 代码已核实：src/adapters.rs:172-186 先 validate_invocation。Grok、Cursor、Copilot、Kimi、Opencode、Rx 走 native::run，其余走 bridge::run。
- 代码已核实：src/adapters/native.rs:8-36 启动子进程，用 ByteStreams 把标准输入输出接到 ACP，再 acp::run_connection，然后回收子进程。
- 代码已核实：src/adapters/native.rs:39-88 为各原生 ACP Agent 设置启动参数。
- 代码已核实：src/adapters/bridge.rs:17-29 建立进程内 duplex Channel，一侧 serve，一侧 acp::run_connection。
- 代码已核实：src/adapters/bridge.rs:128-131 桥接内部分派：Codex 走 codex::run，Pi 走 pi::run，Devin 走 devin::run，其余走 cli::run。
- 代码已核实：src/adapters.rs:209-220 的 PROMPT_PREAMBLE 要求席位不要调用 Confer MCP 工具，直接回复宿主。设计说明写明 Confer 不强制席位遵守。
- 代码已核实：src/adapters.rs:57-62 子进程工作目录为工作区，并移除 GIT_DIR、GIT_WORK_TREE。

## 模型路由

- 代码已核实：src/mcp/models.rs:61-64 的 update 通过 preferences::apply 写入偏好。
- 代码已核实：src/mcp/models.rs:93-101 的 list 读取偏好，include_quota 默认关闭。
- 代码已核实：src/mcp/models.rs:246-255 的 resolve 同样读取偏好，用于新席位，不在这里启动会话。
- 代码已核实：src/mcp/models/preferences.rs:99-105 偏好路径为 XDG_CONFIG_HOME/confer/model-preferences.json，否则 ~/.config/confer/model-preferences.json。
- 代码已核实：src/mcp/models/preferences.rs:141-201 更新偏好时加锁并 write_json_atomic。

## 本地状态

- 代码已核实：src/state.rs:18-25 状态根为绝对路径的 XDG_STATE_HOME，否则 ~/.local/state，文件为 confer/rooms.json。
- 代码已核实：src/state.rs:27-29 runtime 目录在状态目录下的 runtime。
- 代码已核实：src/state.rs:41-61 load 使用共享锁，mutate 使用排他锁，并把 schema_version 写成当前版本后原子写入。
- 代码已核实：src/state.rs:73-94 try_acquire_seat_lease 对 seat-locks/{room_id}-{seat_id}.lock 做 try_lock，占用时返回 seat_busy。
- 代码已核实：src/state.rs:97-105 uncertain_delivery_id 在能取得共享锁时读取租约中的投递编号。
- 代码已核实：src/state.rs:111-118 租约路径。
- 代码已核实：src/state.rs:164 接受 schema 1、2 和当前版本 3。src/types.rs:3 当前版本为 3。
- 代码已核实：src/state.rs:174-188 在租约文件中写入或读取投递编号。
- 代码已核实：src/state.rs:191-206 write_json_atomic 写临时文件、sync_all、persist 替换。
- 代码已核实：src/state.rs:1 使用 std::os::unix::fs::FileExt。推断（高）：当前实现面向 Unix 系，不是 Windows 文件锁。依据是无条件导入 Unix 扩展。
- 代码已核实：src/mcp/activity.rs:38-47 在 runtime 下登记实例 lease 和 seats.json。src/mcp/activity.rs:112-135 读取仍被锁住的实例快照。
- 代码已核实：src/status.rs:155-220 列出 MCP 进程和正在运行的席位。
- 文档陈述，并与源码字段一致：docs/SPEC.md 本地状态一节写明 rooms.json 不含消息正文、回复、排队内容和投递状态；投递跟踪只在 MCP 进程内。DeliveryTracker 使用 watch channel，见 src/mcp/delivery.rs:53-66。

## 依赖图摘要

- 代码已核实：Cargo.toml 版本 0.4.0-rc.1，edition 2024，license MIT。
- 直接依赖：agent-client-protocol 2.1.0、anyhow、chrono、clap、dirs、kitup、rmcp 3.9.0（server、macros、schemars、transport-io）、serde、serde_json、tempfile、tokio、tokio-util、toml、unicode-width、uuid。
- 未发现数据库依赖。
- kitup 通过 patch 指向 git 仓库，注释说明等待 crates.io 发布。

## 局限

- 代码已核实与文档一致：docs/SPEC.md 权限一节写明不创建文件系统隔离，席位以完整权限运行。native 参数中可见 Cursor --trust --force、Grok --always-approve、Copilot --allow-all、OpenCode 权限环境变量。
- 文档陈述：FIFO 只保证在一个存活 MCP 进程内；跨进程租约只保证串行。docs/SPEC.md 会话生命周期。
- 文档陈述：docs/features.md 写明当前提供进程内 FIFO 和最终回答收取，进度可见性和 steering 仍是探索项。
- 推断（中）：版本为 0.4.0-rc.1，属于候选版本，接口仍可能变化。依据是版本号后缀 rc。

## 选型与替代方案

- Rust 独立程序：docs/SPEC.md 产品定义写明 standalone Rust binary，无 daemon。替代：Go、Node.js。
- rmcp stdio：src/mcp.rs:12 与 serve 使用 stdio。理由未在源码写明，推断（中）。
- clap：src/cli.rs:5。理由未写明，推断（中）。
- ACP 统一：src/adapters.rs:172-186、bridge、native。设计说明适配器契约写明每次投递打开一次 ACP 连接。
- 每席位 FIFO：docs/features.md 明确比较了去掉队列、原生队列和返回 busy。
- JSON 房间记录：src/state.rs。为何不用数据库未写明，推断（中）：单机可丢弃元数据。
- 文件租约：src/state.rs:73-94。
- 内存投递状态：src/mcp/delivery.rs DeliveryTracker。
- 偏好文件：src/mcp/models/preferences.rs:99-105。
- Kitup：src/cli.rs skill install。

## 竞品来源

- Claude Squad：https://github.com/smtg-ai/claude-squad ，README 原文 https://raw.githubusercontent.com/smtg-ai/claude-squad/main/README.md 。终端应用，管理多个编码 Agent，每个任务隔离 Git 工作区。
- CCManager：https://github.com/kbwo/ccmanager ，README 原文 https://raw.githubusercontent.com/kbwo/ccmanager/main/README.md 。跨工作树管理多个编码助手会话。
- Agent Room：https://github.com/robinAKL/agent-room ，README 原文 https://raw.githubusercontent.com/robinAKL/agent-room/main/README.md 。MCP 共享实时房间，Agent 之间交谈和交接。
- opencode-mcp：https://github.com/alejandro-technology/opencode-mcp ，README 原文 https://raw.githubusercontent.com/alejandro-technology/opencode-mcp/main/README.md 。MCP 服务，把任务委托给 OpenCode 子 Agent。
- Vibe Kanban：https://github.com/BloopAI/vibe-kanban ，README 原文 https://raw.githubusercontent.com/BloopAI/vibe-kanban/main/README.md 。看板规划和审查；README 写明正在停止维护。
- Crystal：https://github.com/stravu/crystal ，README 原文 https://raw.githubusercontent.com/stravu/crystal/main/README.md 。README 写明已弃用并由 Nimbalyst 替代，原能力是并行 Git 工作树中的多会话。

竞品只比较公开产品说明，没有对这些仓库做源码考古。

## 未能核实

- 未运行程序，未验证各编码 Agent 的真实会话恢复行为。
- 未核对各宿主安装路径在本机是否可用。
- 额度检查的具体上游接口未逐个展开。
- Windows 是否完全不可用未通过编译验证；依据仅是 Unix 文件扩展导入。

## 分模块技术栈（模块拆分）

模块名与 architecture.png 一致。

| 模块 | 用到的技术 | 作用 |
| --- | --- | --- |
| 调用方 | 编码 Agent 或其他应用，经 MCP 接入。不由本项目实现。 | 拆分任务、选择席位、转发结果并验收。 |
| 命令行入口 | Rust；clap；Kitup | 启动服务、查看运行状态、注册宿主、安装使用说明。 |
| MCP 工具层 | rmcp；标准输入输出传输；JSON | 对外提供 11 个工具，并把结果整理成结构化回复。 |
| 房间管理 | UUID；Git 仓库根查询；本机就绪检查 | 创建房间、选座、加座、退役，并把房间限制在指定工作区。 |
| 模型路由 | 本机模型目录；用户配置目录中的偏好文件；可选的额度观察 | 列出模型、解析新席位路由、保存跨项目偏好。 |
| 投递运行时 | Tokio；每席位一条内存通道；状态变更通知 | 排队、并行执行不同席位、等待、取消和标记不确定投递。 |
| 席位适配层 | ACP；进程内桥接；子进程 | 把一次投递转成对应 Agent 的原生会话调用，并取回最终回答。 |
| 本地编码 Agent | 本机安装的 Claude Code、Codex、Cursor、Grok、Antigravity、Copilot、Kimi、Devin、OpenCode、Rx、Pi | 在房间工作区执行任务。会话历史留在各 Agent 自己的存储中。 |
| 本地状态 | JSON 文件；文件锁；临时文件原子替换；运行快照 | 保存房间元数据、席位租约、运行中的席位和模型偏好。不保存消息正文。 |
