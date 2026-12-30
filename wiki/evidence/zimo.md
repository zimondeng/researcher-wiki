# Zimo 证据附录（给 Agent 核对用）

- 仓库：https://github.com/zimondeng/zimo
- 仓库可见性：PUBLIC（经 `gh repo view zimondeng/zimo --json visibility` 核实）
- 调研日期：2026-12-29
- 调研版本：`0.2.0`（根 `package.json:3`、`packages/host-rust/Cargo.toml:3`）
- 调研提交：`3df6461e5d8c3a6271b79904897ae6a07b6e10dd`
- 提交时间：`2026-12-27 23:04:51 Asia/Shanghai`（`2026-12-27 23:04:51 +0800`）
- 只读分析副本：`/workspace/zimo-archeology/repo`（未改动用户本地 `/workspace/zimo` 或远端仓库）

---

## 分模块技术栈（模块拆分）

| 模块 | 对应源码目录 / 关键文件 | 核心技术栈与依赖 | 职责说明 |
| --- | --- | --- | --- |
| 交互入口与渠道网关 | `packages/runner/src/bin/zimo.ts`、`cli/entry.ts`、`cli/zimo.ts`、`cli/init-wizard.ts`、`tui/*`、`channels/*`、`update/*` | Node.js >=24、`@earendil-works/pi-tui`、`node:sqlite`（`ChannelStore`）、钉钉/QQ/Telegram 适配器、流式自更新 | 轻量 CLI 入口、交互式 TUI、初始化向导、自更新、远程渠道身份配对与审批卡片 |
| 主脑编排与会话层 | `packages/runner/src/superagent/*`、`agent/pi-runner.ts`、`agent/provider.ts`、`agent/model-routing.ts`、`agent/tools.ts`、`cli/direct-orchestrator.ts`、`config/*` | `@earendil-works/pi-agent-core`、`@earendil-works/pi-ai`（Anthropic/OpenAI Completions/Responses）、`node:sqlite`（`SuperagentSessionStore`） | 协调主脑循环、会话持久化、上下文压缩、注意力门控、历史用量路由建议、技能与扩展加载、工具绑定 |
| 协议与控制面客户端 | `packages/protocol/src/*`、`packages/runner/src/rpc/host-client.ts`、`packages/runner/src/rpc/worker-binaries.ts` | TypeScript 5.9、`zod` ^4.6.7、JSON-RPC 2.0 over stdio、`node:child_process` | 跨语言 RPC 契约、错误码、枚举、工作树合并与记忆 Schema；拉起原生 `zimo-host`，区分普通与 `--privileged-cli` 特权连接 |
| 原生控制面与任务调度 | `packages/host-rust/src/main.rs`、`tasks.rs`、`schema.rs`、`recovery.rs`、`process.rs`、`usage.rs`、`windows_job.rs`、`contract/contract.json` | Rust 2024（`rust-version = "1.100"`）、`serde_json`、`uuid`、`chrono`、`dunce`、`winapi` / `command-group` + `libc` | 单体原生 Host 控制面主循环、单层委派任务状态机、预算/防空转检测、最小契约校验、工作区白名单、存活进程核对与崩溃恢复 |
| 助手直连与权限守卫 | `packages/host-rust/src/acp.rs`、`worker.rs`、`packages/runner/src/rpc/worker-binaries.ts` | 自研 ACP JSON-RPC 客户端、`regex`、`sha2`、`@agentclientprotocol/claude-agent-acp`、`@agentclientprotocol/codex-acp` | ACP 握手/会话复用/流式进度、按 `read-only` / `workspace-write` 审核 `session/request_permission` 与 `fs/*`、shell/git/gh/curl 词法守卫 |
| 隔离工作区与合并交付 | `packages/host-rust/src/worktree.rs`、`merge.rs`、`delivery.rs`、`authorization.rs`、`drafts.rs`、`queue.rs`、`acceptance.rs` | 原生 Git CLI 封装、Git worktree、跨进程合并锁、`sha2` | 写入任务独立 worktree 分配、私有草稿快照保护、人工合并授权、串行合并队列、squash 候选重建与集成检查 |
| 本地状态与长期记忆 | `packages/host-rust/src/storage.rs`、`memory.rs`、`notes.rs`、`backfill.rs`、`contract/schema.json`、`contract/pragmas.sql`、`runner/src/superagent/session-store.ts`、`channels/channel-store.ts` | `rusqlite` 0.37（bundled SQLite + WAL + FTS5）、`icu_segmenter` 2.4、Node.js 内置 `node:sqlite` | 控制面 `state.sqlite`（16 张业务/元数据表 + 6 张 FTS5 虚表 + 4 张 pending/meta 表）与 Runner/Channel SQLite 库 |
| 评测与质量保障层 | `packages/evals/src/evals/*`、`packages/evals/src/harness/*`、`packages/*/src/__tests__/*`、`packages/host-rust/tests/*` | `vitest` ^5.1.2、`vitest-evals` ^0.19.0、Rust `#[test]`、脚本化 `streamFn`、`fixture-peer.cjs` | 13 组离线评测 + 6 组真实评测 + 协议/编排层单测 + Rust 契约与 stdio 测试 |
| 外部本地编码助手 | 本仓库外实现（由 `worker-binaries.ts` 与 `worker.rs` 探测并拉起） | 本机 `agy`、`codex`、`claude`、`grok` CLI 及其后端模型服务 | 实际执行代码阅读、编辑与命令运行的底层工作进程 |

---

## 源码考古核验记录

### 1. 仓库形态与 Rust-only Host 迁移
- **代码已核实**：`git log -n 5` 显示 `7b01127d6100680e912324b0df597e3244f73555`（2026-12-27 22:26:57 +0800）提交 `feat(release): v0.2.0 Rust-only Host, remove TS Host and sync docs`；`packages/` 下仅存 `evals`、`host-rust`、`protocol`、`runner` 4 个包，不再存在 `packages/host`。
- **代码已核实**：`packages/host-rust/src/main.rs:221-223` 的 `host.info` 固定返回 `"hostImpl":"rust"`。`packages/runner/src/rpc/host-client.ts:210,301` 直接解析 `zimo-host` / `zimo-host.exe` 原生二进制，缺失时报错提示运行 `pnpm build:rust`。
- **代码已核实**：`8e822cd5160a254f5d3e777344545b7344794664` 提交说明用最小契约校验器（`packages/host-rust/src/schema.rs`，319 行）替代 `jsonschema`，称 RSS 降低 85%（85% 降幅数字来自提交信息，未在本机重新压测）。

### 2. 入口、架构分层与 RPC 边界
- **代码已核实**：`packages/runner/package.json:19` 定义 `bin.zimo = "./dist/bin/zimo.js"`；`packages/runner/src/cli/entry.ts` 承担轻量入口，帮助与参数错误路径不加载完整运行时（`docs/performance-handoff.md` 亦记录该拆分）。
- **代码已核实**：`packages/host-rust/src/main.rs:1-21` 声明 20 个模块（`acceptance`、`acp`、`authorization`、`backfill`、`delivery`、`drafts`、`memory`、`merge`、`notes`、`process`、`queue`、`recovery`、`schema`、`storage`、`tasks`、`usage`、`windows_job`、`worker`、`worktree`）。
- **代码已核实**：`packages/host-rust/src/main.rs:197-249` 实现 JSON-RPC 2.0 路由，共支持 24 个方法：`host.info`、`list_workers`、`cancel_task`、`recovery_status`、`usage_summary`、`worktree_manage`、`merge_authorize`、`merge_manage`、`create_task`、`query_task`、`dispatch_task`、`message_worker`、`read_result`、`complete_task`、`request_approval`、`decide_approval`、`memory_stats`、`memory_profile`、`memory_get_brief`、`memory_upsert_note`、`memory_read`、`memory_backfill`、`memory_search`、`memory_query_sql`。
- **代码已核实**：特权隔离机制在三处形成闭环：
  1. `packages/runner/src/agent/tools.ts`（846 行）暴露给协调 LLM 的工具仅 8 个：`list_workers`、`create_task`、`request_approval`、`dispatch_task`、`query_task`、`message_worker`、`cancel_task`、`read_result`，不包含 `decide_approval`、`merge_authorize`、`merge_manage`。
  2. `packages/runner/src/rpc/host-client.ts:81-86` 注释并实现 `privilegedCli` 参数控制 `--privileged-cli` 标志；`packages/runner/src/channels/channel-gateway.ts:52-56` 强制要求单独传入 `privilegedHostClient` 仅供已验权人类决策使用。
  3. `packages/host-rust/src/main.rs:208-218` 在 Host 侧检查 `!self.privileged && CONTRACT["privileged"]`，非特权连接调用特权方法直接返回 `APPROVAL_MISMATCH`。
- **代码已核实**：`packages/host-rust/src/main.rs:253-273` 的 `frame` 函数在集成检查期间（`during_check`）仍放行只读查询、`cancel_task`、`merge_authorize` 与 `merge_manage(status)`，其余写入帧进入 `self.deferred` 队列延迟处理，避免长测试卡死控制面响应。

### 3. 任务状态机、预算与崩溃恢复
- **代码已核实**：`packages/host-rust/src/tasks.rs:50-58` 在 `create_task` 中检查 `parent["parentTaskId"]`，非空即返回 `INVALID_STATE_TRANSITION`，从控制面强制单层委派。
- **代码已核实**：`packages/host-rust/src/tasks.rs:17-39` 的 `budget` 默认限制 `maxAttempts: 12`、`maxConsecutiveNoProgress: 4`，并结合 `executions` 与 `artifacts.sha256` 统计连续无进展次数、活跃耗时与已知费用。
- **代码已核实**：`packages/host-rust/src/recovery.rs:4-80` 启动时执行 `recover`：通过 Windows `OpenProcess`/`WaitForSingleObject` 或 Unix `libc::kill(pid, 0)` 检测 `STARTING`/`RUNNING` 执行对应的 `hostPid` 是否存活；已失活则标为 `UNKNOWN`（`host_restarted_before_completion`）；同时核对 `merge_queue` 中 `stage='MERGING'` 记录，用 `git merge-base --is-ancestor` 判断候提交是否已合入目标分支并修正状态。

### 4. ACP 直连与权限守卫
- **代码已核实**：`packages/host-rust/src/acp.rs`（1102 行）直接基于标准输入输出实现 ACP JSON-RPC 2.0 客户端：`initialize`（`protocolVersion: 1`，按 `mode=="workspace-write"` 宣告 `fs.writeTextFile` 能力）→ `session/new` 或 `session/resume` / `session/load`（会话复用）→ `session/set_mode` → `session/prompt`，取消时发送 `session/cancel`。
- **代码已核实**：`packages/host-rust/src/acp.rs:277-649` 实现路径边界校验 `scoped` 以及 shell 命令词法拆解与守卫（`extract_primary_command`、`strip_single_shell_wrapper`、`tokenize_segment`、`is_safe_ps_expr`、`is_safe_curl_args`、`is_safe_git_args`、`is_safe_gh_args`、`scan_and_split_shell_segments`）。
- **代码已核实**：`packages/runner/package.json:33-34` 引入官方 `@agentclientprotocol/claude-agent-acp` 与 `@agentclientprotocol/codex-acp`，由 `packages/runner/src/rpc/worker-binaries.ts` 解析可执行路径。

### 5. SQLite 持久化与长期记忆
- **代码已核实**：`packages/host-rust/contract/pragmas.sql` 设置 `journal_mode = WAL`、`synchronous = NORMAL`、`busy_timeout = 15000`、`foreign_keys = ON`。
- **代码已核实**：`packages/host-rust/src/storage.rs:6-75` 打开 `state.sqlite` 并以 `contract/schema.json` 建表/补列/建索引；`schema.json` 共定义 26 个表对象（含业务表 `runs`、`tasks`、`sessions`、`artifacts`、`approvals`、`executions`、`events`、`task_acceptance`、`task_worktrees`、`merge_authorizations`、`task_deliveries`、`merge_queue`、`memory_entries`、`memory_notes`、`memory_profiles`、`memory_brief_cache`，以及面向 `memory_entries` 和 `memory_notes` 的三套 FTS5 表 `*_fts_u61`、`*_fts_tri`、`*_fts_zh` 及 `*_pending` / `*_meta`）与不可变触发器 `trg_memory_entries_bu_immutable`。
- **代码已核实**：`packages/host-rust/Cargo.toml:19` 引入 `icu_segmenter = "2.4"`（`compiled_data`），结合 commit `d1b0621` 核实中文 FTS 分词与 bigram 索引。
- **代码已核实**：编排层与渠道层另有独立 SQLite 存储：`packages/runner/src/superagent/session-store.ts:5` 使用 `node:sqlite`（`DatabaseSync`）管理 `conversation_turns`、`outbox_events`、`task_bindings`、`unattributed_events` 等表；`packages/runner/src/channels/channel-store.ts:4` 同样使用 `node:sqlite` 保存渠道绑定、配对码与审计日志。

### 6. 测试、Evals 与 CI 核验
- **代码已核实**：仓库共 15 个测试文件（`protocol` 2、`runner` 11、`host-rust` 2）与 19 个 eval 文件（13 离线 + 6 真实 `*.live.eval.ts`）。
- **代码已核实（本次实际运行）**：使用 `npx -y pnpm@8.15.9 install --frozen-lockfile && npx -y pnpm@8.15.9 build` 在 `/workspace/zimo-archeology/repo` 构建 TS 成功；`@zimo/protocol` 运行 2 文件 14 用例全部通过；`@zimo/runner` 运行 11 文件 127 用例，118 通过、9 失败，9 项失败均报错 `Rust Host binary not found (.../packages/host-rust/target/release/zimo-host)`。
- **未验证（环境工具链限制）**：本机 `rustc 1.85.1` 低于 `packages/host-rust/Cargo.toml:5` 要求的 `rust-version = "1.100"`（`.github/workflows/release.yml:29` 使用 `1.101.0`），故未能在当前机器编译 `zimo-host`，`cargo test`、`stdio-contract.test.ts`、9 项依赖 Host 的 runner 测试与 13 组离线 evals 的运行时执行结果标为未验证；6 组 `*.live.eval.ts` 涉及真实模型与密钥，按约束未执行，标为未验证。
- **代码已核实**：`.github/workflows/` 下仅有 `release.yml`，触发条件为 `push: tags: ["v*"]` 与 `workflow_dispatch`，无 `push: branches: [main]` 或 `pull_request` 常规 CI。

### 7. 风险与改进建议的源码依据
- **工具链门槛高（P0）**：`packages/host-rust/Cargo.toml:5`（`rust-version = "1.100"`）、`.github/workflows/release.yml:23,29`（`pnpm 8.15.9`、`rust 1.101.0`）、本机 `pnpm 10.34.10` 报 `ERR_PNPM_LOCKFILE_BREAKING_CHANGE`。
- **缺少主分支 CI（P0）**：`.github/workflows/` 仅 `release.yml`，无 PR/push 校验。
- **核心文件偏大（P1）**：代码已核实文件行数：`superagent-runner.ts` 1977 行、`zimo-tui.ts` 1568 行、`session-store.ts` 1229 行、`direct-orchestrator.ts` 1166 行、`acp.rs` 1102 行、`agent/tools.ts` 846 行、`worker.rs` 766 行。
- **多 SQLite 库跨库关联（P1）**：`state.sqlite`（Rust Host）、`SuperagentSessionStore`（Runner）、`ChannelStore`（Channels）三处分库，跨库关联由 `task_bindings` 与应用层事件补偿维护（推断，置信度：高）。
- **单层委派限制（P2）**：`packages/host-rust/src/tasks.rs:51-54` 硬性拒绝嵌套子任务。

---

## 8. direct 模式（直接执行模式）补充核验（2026-12-29）

- 版本基线：`3df6461e5d8c3a6271b79904897ae6a07b6e10dd`（v0.2.0）。`git fetch origin` 后 `origin/main` 仍为该提交，无新提交。
- 只读分析副本 `/workspace/zimo-archeology/repo`，`git status --short` 为空。

### 8.1 入口
- 代码已核实：`packages/runner/src/cli/zimo.ts:1702` 读取 `parsed.booleans.has("direct")`。
- 代码已核实：`packages/runner/src/cli/zimo.ts:1862-1866` `useDirect = direct || Boolean(continueTaskId) || Boolean(workflow) || (!loadedConfig.runner && Boolean(worker))`。
- 代码已核实：`packages/runner/src/cli/zimo.ts:1871-1896` `useDirect` 为真时动态导入并调用 `runDirectTask`；否则 `:1906` 构造 `PiRunner`。
- 代码已核实：`packages/runner/src/cli/zimo.ts:1758-1817` `workflow === "parallel"` 分支要求 `--plan-file`，以 `makeHostClient(false)` 调用 `runParallelDirectWorkflow`，不检查 `direct` 标志。
- 代码已核实：`packages/runner/src/cli/entry.ts:132-133` 帮助文本列出 `[--direct]` 与 `zimo run --direct --continue-task <taskId> --approval <approvalId>`。
- 代码已核实：`packages/runner/src/cli/zimo.ts:1422` 批准成功后提示下一步 `zimo run --direct --continue-task ...`；`zimo.ts:1229`、`zimo.ts:2720`、`packages/runner/src/agent/pi-runner.ts:207` 在主脑模型未配置时提示可用 `zimo run --direct`。
- 代码已核实：在 `packages/`、`docs/` 中检索 direct 相关斜杠命令与环境变量，未发现 `/direct` 或 `ZIMO_DIRECT` 之类开关。
- 代码已核实：`packages/protocol/src/config.ts:111` `runner` 为可选配置，对应上述“未配置主脑模型”条件。

### 8.2 工作流
- 代码已核实：`packages/runner/src/cli/direct-orchestrator.ts:97-101` 注释：“Deterministic direct orchestrator that drives Host stdio RPCs without requiring an external Runner LLM API key. Supports single bounded tasks and the P0 `AGY plan -> WAITING_USER -> CLI approve -> Codex execute` workflow.”
- 代码已核实：`:107-109` 有 `continueTaskId` 时进入 `continueApprovedDirectTask`。
- 代码已核实：`:118-127` `shouldPlanThenCode = workflow === "plan-then-code" || (!noPlan && workflow !== "single" && !worker && (!role || role === "developer"))`。
- 代码已核实：`:209-313` `runPlanThenCodePhase1` 以 planner 角色、`mode: "read-only"` 派发（`:266-276`），成功后 `:308-313` `requestApproval(..., action: "approve_plan")` 并返回审批结果（状态为等待用户）。
- 代码已核实：`:129-181` 单步路径：角色默认 `inferRoleFromWorker` 或 `developer`；`:161` `mode = options.mode ?? defaultModeForRole(role)`；`:93-95` developer 默认 `workspace-write`，其他角色 `read-only`。单步派发未设置 `requireApproval`。
- 代码已核实：`:332-420` `continueApprovedDirectTask` 查询任务与审批记录，`:399` 默认 `workspace-write`，`:408-410` 传 `approvalId`、`planVersion`、`requireApproval: true`，`:411-418` 附带 handoff（目标、约束、验收、方案正文或摘要）。
- 代码已核实：`:604-607` 注释：并行分支在同一 `runId` 下并发，可选汇总任务；`:620-623` 分支默认角色 researcher；`:655-715` 并发派发并透传 worktree/依赖/排队参数；`:765-777` 默认 `requireAllBranches` 为真，汇总默认 `read-only`。
- 代码已核实：direct-orchestrator 对 Host 的调用只有 `listWorkers`、`createTask`、`dispatchTask`、`waitForDispatch`、`requestApproval`、`queryTask`（`:116,151,162,183,235,266,278,308,337,370,392,422,616,641,683,697,717,779,805,813,824`），没有 `decideApproval`、`completeTask`、`mergeAuthorize`、`mergeManage` 或 memory 调用。

### 8.3 与默认模式逐项对比
- 主脑：代码已核实，direct 路径不构造 `PiRunner`（`zimo.ts:1871-1906`）。
- 审批：代码已核实，`packages/host-rust/src/worker.rs:172-177` 仅当 `mode == "workspace-write" && (version > 0 || p["requireApproval"] == true)` 才要求已批准方案；`packages/host-rust/contract/schema.json` 中 tasks 表 `plan_version INTEGER NOT NULL DEFAULT 0`；`tasks.rs:205` 在 `request_approval` 时把 `plan_version` 设为方案版本。因此新建任务的单步/并行写入不强制审批。推断（置信度高）：先规划后编码因已产生方案版本，续跑时受审批约束，且续跑显式 `requireApproval: true`。
- 默认模式审批：代码已核实，`packages/runner/src/agent/coordination-prompt.ts:13` 要求在用户或 Host 要求、或高风险/不可逆改动前调用 `request_approval`。推断（置信度中）：默认模式写入是否先审批取决于主脑遵循提示，不是每次写入都强制。
- 特权边界：代码已核实，`zimo.ts:1868-1869` 注释 “NEVER pass privilegedCli=true for run sessions!” 并以 `makeHostClient(false)` 创建；`zimo.ts:1387-1388` 批准命令使用 `makeHostClient(true)`。
- 工作树：代码已核实，`packages/host-rust/src/queue.rs:12-16` `isolated` 在写入且（已有记录或 `useWorktree != false` 且位于 Git 仓库）时为真；`zimo.ts:1703-1707` `--no-worktree` 传 false，`--worktree` 传 true。
- 合并队列：代码已核实，direct 不调用合并相关方法；`entry.ts:138-140` 列出 `complete`、`merge status`、`merge authorize` 为独立命令。
- 权限守卫与预算：代码已核实，二者位于 Host 派发与 ACP 处理内（`worker.rs:215-236` 预算检查；`acp.rs` 权限守卫），与调用方是 direct 还是主脑无关。推断（置信度高）：direct 不绕过。
- 记忆：代码已核实，direct 不调用 memory 方法，也不实例化 `SuperagentSessionStore`；Host 在 `tasks.rs:87`、`worker.rs:373,538,702` 等处调用 `self.remember` 记录事件。推断（置信度高）：direct 不加载记忆摘要，但事件仍写入控制面记忆。
- 渠道：代码已核实，`packages/runner/src/channels/channel-gateway.ts:8,20` 渠道网关依赖 `SuperagentRunner`；direct 为命令行一次性运行。推断（置信度高）：direct 不经过渠道。

### 8.4 适用场景
- 代码已核实：`direct-orchestrator.ts:97-101` 注释；`docs/superagent-runner.md:24` “Use `--direct --workflow single` for deterministic selection.”
- 推断（置信度中）：脚本化、可重复派发及未配置主脑模型时适用；需要动态拆解和自动返工时不适用。

### 8.5 测试与 evals
- 代码已核实：相关用例包括 `runner.test.ts:1082`（direct 规划 → 批准 → 续跑）、`runner.test.ts:1469`（并行 + plan-file + prompt-file）、`worktree-runner-cli.test.ts:86`（工具与 direct 默认工作树一致性）、`worktree-runner-cli.test.ts:164`（CLI 并行写入到授权合并）、`model-routing.test.ts:73,99`（direct 单步路由、并行 direct 路由）、`resilience-reliability.eval.ts:48,257`、`worker-input.eval.ts:20`。
- 本次运行（`vitest run` runner/model-routing/worktree-runner-cli）：`runner.test.ts:1082` 与 `runner.test.ts:1469` 通过；`worktree-runner-cli.test.ts:86`、`worktree-runner-cli.test.ts:164`、`model-routing.test.ts` 两个用例失败，错误均为 `Rust Host binary not found`，标未验证。
- 本次运行 evals（resilience-reliability、worker-input）：`worker-input.eval.ts:20` 及 resilience 中 direct 相关用例失败，错误为找不到或无法启动 `zimo-host`，标未验证。本机 `rustc 1.85.1`，低于 `packages/host-rust/Cargo.toml` 要求的 1.100。

### 8.6 SQLite 库数量
- 代码已核实：`packages/host-rust/src/storage.rs:7` 打开 `state.sqlite`；`packages/runner/src/superagent/session-store.ts:1226-1227` `resolveRunnerDbPath` 返回 `runner.sqlite`；`packages/runner/src/channels/channel-store.ts:70-71` `resolveChannelsDbPath` 返回 `channels.sqlite`。
- 代码已核实：`packages/runner/src/config/cc-switch.ts:84` 的 `cc-switch.db` 属于外部工具 CC Switch，且 `:248` 以只读方式打开，不计入 zimo 自有库。
- 结论：zimo 自有 SQLite 数据库为 3 个。此前架构图与部分页面写“双库”，风险条目写“双库”但正文列举了三个库，现统一为“三库”。

## 竞品来源核对

- **Orca**：https://github.com/stablyai/orca 、https://www.onorca.dev/ （已访问核实：支持用自有订阅并行运行 Claude Code / Codex / Grok / Agy 等，每个工作区独立 Git worktree，支持桌面/移动/远端与 Bots）
- **Confer**：https://github.com/samzong/confer （直接复用本 wiki 已核实调研 `wiki/projects/confer.md` 与 `wiki/evidence/confer.md`）
- **Alma**：https://github.com/yetone/alma 、https://alma.now/ （已访问核实：全功能 agent harness 及 herdr 跨平台 GUI 客户端，面向 macOS/Windows/Linux/iOS/Android，强调把需要人工决策的助手置顶）
- **Vibe Kanban**：https://github.com/BloopAI/vibe-kanban （复用已核实来源及公开检索确认：基于看板与 Git worktree 的多编码助手编排，已转入社区维护）
- **Conductor**：https://www.conductor.build/ （公开检索核实：macOS 并行编码助手工作台，强调 diff 与 PR 审查流）
