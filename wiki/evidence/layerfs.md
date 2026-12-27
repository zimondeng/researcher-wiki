# LayerFS 证据附录

仅供核对，不默认发给用户。

## 调研范围

- 仓库：https://github.com/Ephemeral-AI-Lab/layerfs
- 本地克隆：/workspace/layerfs-archeology/repo
- 分支：main
- 提交：091db5058c31a16a57a100061ff62664b6aac27a
- 提交时间：2026-12-27 21:18:20（Asia/Shanghai，提交自带 +08:00）
- 提交说明：fix(workspace): one project's folder counts no longer answer for another's (#1678)
- 版本：工作区 Cargo.toml 为 2.0.1。git describe 为 v2.0.1-31-g091db5058，即该提交在标签 v2.0.1 之后 31 个提交。v2.0.1 指向 55f2f59f06e53a1b86b1828aaf352ad904d6f15e，时间 2026-12-26 20:20:50（Asia/Shanghai）。
- 调研日期：2026-12-27
- 未安装、未构建、未运行测试或基准。结论来自阅读源码、清单和 SQL。
- 业务需求：未提供。第三阶段需求匹配未做。
- 背景文章：《通向 Agent Swarm：我们为什么这样设计 LayerFS》，作者 Yifan Xu。解读 /workspace/article-wiki/wiki/articles/2137105307126092045.md，原文 /workspace/article-wiki/raw/links/2137105307126092045/。只作选题背景。
- 档案与 wiki 检索：已有 memvid、Agent-Reach、10 个前端组件、7 个投资项目。没有 LayerFS，也没有文件系统或 Agent Swarm 的直接重叠。用户已指定仓库，因此没有另找主项目。

## 入口

- 代码已核实：命令行入口是 api/crates/layerfs-cli/src/main.rs:17 的 main，转到 layerfs_cli::run。文件头说明 layerfs <family> <call> 对应库的一次调用，结果是一行 JSON。
- 代码已核实：库的统一入口是 api/crates/layerfs-api/src/dispatch/run/entry.rs:18 的 call。api/crates/layerfs-api/src/dispatch/run/call.rs:1-6 写明命令行和 Node 都走这一个调用。
- 代码已核实：每次调用需要 caller，否则拒绝。api/crates/layerfs-api/src/dispatch/run/call.rs:331-342。
- 代码已核实：十个家族在 api/crates/layerfs-api/src/families/mod.rs 的 families()。families 下 const CALL 共 92 个，与 api/node/package.json 所说 92 calls 一致。
- 代码已核实：Node 入口是 api/crates/layerfs-node，crate-type cdylib，依赖 napi。MCP 入口是 api/mcp/src/server.js:1-6，说明它是调用表上的薄适配，不额外提交或卸载。

## 架构与分层

- 代码已核实：Cargo.toml 工作区成员为 core/crates/*、engine/crates/*、control/crates/*、api/crates/*。共 23 个 crate。
- 代码已核实：依赖方向由各 Cargo.toml 的 path 依赖得出。
  - api/layerfs-cli 依赖 layerfs-api。
  - layerfs-api 依赖 protocol、inspect、home、machine、store、sandbox、workspace、store-service。
  - control 的 layerfs-store 依赖 content、history、persistence、storage、project、store-service、home、machine。
  - engine 的 store-service 依赖 overlay、vfs、protocol、content、storage、history、persistence。
  - daemon 依赖 overlay、store-service、vfs、fuse、nfs、persistence。
  - core 的 content 只依赖 blake3 与 telemetry；history 依赖 content；storage 依赖 content、blake3、sha2、zstd-sys。
- 代码已核实：file.write 的 API 入口调用 layerfs_store::data::file::write。api/crates/layerfs-api/src/families/file/write.rs:9。
- 代码已核实：control 层把 file.write 转成 Store 方法 file.write。control/crates/layerfs-store/src/data/file/write.rs:150-166。同文件第 2 行写明每次 file.* 写入在分支上形成一个 Commit，且不能写 main。
- 代码已核实：执行位置由存储类型决定。control/crates/layerfs-store/src/admin/route/executor.rs:1-6：PostgreSQL Store 的调用在本进程执行；sqlite Store 在能本地执行的机器上于本进程执行，否则交给该机器的 worker。
- 代码已核实：存储引擎说明 Store 调用在 SDK 进程内执行，这是唯一路径。engine/crates/layerfs-store-service/src/lib.rs:1-8。daemon 说明 Store 调用不在守护进程里处理。engine/crates/layerfs-daemon/src/lib.rs:1-3。
- 代码已核实：workspace.commit 经 layerfs_workspace 路由。api/crates/layerfs-api/src/families/workspace/commit.rs:10。control/crates/layerfs-workspace/src/route/send.rs:556-565 把它变成 Call::Commit，发往沙盒所在机器或直连的守护进程。
- 代码已核实：守护进程收到提交后调用 commit_captured。engine/crates/layerfs-daemon/src/workspace/route/dispatch.rs:150。

## 直接文件写入与提交

- 代码已核实：engine/crates/layerfs-store-service/src/families/file/write.rs:10 调用 commit，一次写入作为一个变更列表提交。
- 代码已核实：engine/crates/layerfs-store-service/src/filesystem/change/mod.rs:1-2 写明每次文件调用使用一个私有 Workspace，改完提交一次并关闭。
- 代码已核实：main 不能直接写，返回 ReadOnly，说明 main changes only through publish。engine/crates/layerfs-store-service/src/filesystem/change/run.rs:322。
- 代码已核实：私有工作区随后调用 commit_captured_via(..., CommitVia::Files)。同文件 :169。
- 代码已核实：若分支头在绑定后移动且同一路径冲突，不发布，返回 Conflict 和冲突路径。同文件 :236-254。
- 代码已核实：提交结果区分 Committed 与 UpToDate。同文件约 :262-290。

## 提交流水线与合并

- 代码已核实：engine/crates/layerfs-store-service/src/workspace/commit/run.rs:137-145 说明：分支头在工作区绑定后移动时，除非 force，候选结果会在同一次保存中与新头合并。干净合并针对该头发布；冲突不发布，带冲突标记的合并结果成为工作区本地基线，历史绑定移到新头。
- 代码已核实：两阶段合并。同文件 :284 起：先在发布通道外读取并合并新头，进入通道后再读一次头，若又移动则在内存中再合并。
- 代码已核实：冲突合并不进入发布通道。同文件约 :543-545。
- 代码已核实：发布调用 history.commit_branch。同文件 :777。
- 代码已核实：分支头更新是条件更新。engine/crates/layerfs-persistence/sql/sqlite/history/commit/advance_branch.sql:1：UPDATE branch SET head_commit_id = $1 WHERE branch_id = $2 AND base_layer_id = $3 AND head 仍等于预期值。
- 代码已核实：PostgreSQL 发布通道用一行 FOR UPDATE 锁住 store_lane。engine/crates/layerfs-persistence/src/backend/postgresql/lane.rs:1-6。SQLite 发布通道用跨进程写锁。engine/crates/layerfs-persistence/src/backend/sqlite/lane/publication.rs:1-3。
- 代码已核实：三方按行合并，冲突块写成标记。core/crates/layerfs-content/src/merge/decide/text.rs:1-8。
- 代码已核实：冲突种类包括 content、add/add、modify/delete、delete/modify、type、binary、markers、mode、too_large、attribute。core/crates/layerfs-content/src/merge/outcome.rs:14-42。
- 代码已核实：/.lww 用类似 gitignore 的规则指定路径，两边都改时取修改时间较新的一侧，平局取 ours。core/crates/layerfs-content/src/merge/rule/lww.rs:1-12。

## 分支、发布、分叉

- 代码已核实：branch.fork 是 metadata only。engine/crates/layerfs-store-service/src/families/branch/fork.rs:8。
- 代码已核实：branch.publish 把分支的头或指定提交发布为 main 的下一层；main 不在 expected，或自该分支分叉后已移动且未 force，则 HeadMoved。engine/crates/layerfs-store-service/src/families/branch/publish.rs:6-9。
- 代码已核实：历史记录包括 LayerStack、Branch、Commit、Layer。core/crates/layerfs-history/src/records.rs:23-51、:72-90、:213-232。Commit 记录 caller，且 caller 是调用者自称的标签，不做校验。同文件 :140-142。
- 代码已核实：CommitVia 区分 Workspace、直接文件操作、分支合并。同文件 :91-98。

## 挂载工作区

- 代码已核实：workspace.mount 在沙盒或本机挂载项目分支，必要时启动该存储的守护进程。api/crates/layerfs-api/src/families/workspace/mount.rs:1-2。
- 代码已核实：workspace.exec 没有隐式超时、提交或卸载。control/crates/layerfs-workspace/src/exec/mod.rs 文件头。
- 代码已核实：普通卸载在仍有未提交改动时可以拒绝。control/crates/layerfs-workspace/src/route/send.rs:568-584 把 Dirty 的修复指向 workspace commit。
- 代码已核实：覆盖层是每个工作区一个可丢弃的 SQLite 文件。engine/crates/layerfs-overlay/src/lib.rs:1-2；backing/connection.rs:1。
- 代码已核实：内核路线按后端选择。control/crates/layerfs-sandbox/src/lifecycle/boot.rs:224-230：Linux 宿主机进程用 FUSE 用户态挂载，其他宿主机进程用 NFS，其余用 FUSE。daemon 启动处拒绝在 macOS 上使用 FUSE。engine/crates/layerfs-daemon/src/application/startup/serving.rs:24-33。
- 代码已核实：NFS 路线是本机回环 NFSv3。engine/crates/layerfs-nfs/src/lib.rs:1-4。

## 存储

- 代码已核实：持久化是嵌入式 SQLite 或 PostgreSQL。engine/crates/layerfs-persistence/src/lib.rs:1-2。
- 代码已核实：SQLite 使用 WAL。Normal 的 synchronous 为 1，Durable 为 2。engine/crates/layerfs-persistence/src/backend/sqlite/session/profile.rs:8-22。lib.rs 写明 Durable 被关闭，使用 Normal。
- 代码已核实：PostgreSQL schema_version 为 8。engine/crates/layerfs-persistence/sql/postgresql/schema/store.sql 的 store_policy。
- 代码已核实：表包括 pack、object_location、layer_stack、layer、commit、branch。pack 有不可变触发器。SQLite 见 sql/sqlite/schema/objects.sql:9-12；PostgreSQL 见 sql/postgresql/schema/store.sql:30-32。
- 代码已核实：commit 表保存 root、parent、base layer、second parent、branch、via、message、caller、时间等。sql/postgresql/schema/store.sql:157-184。
- 代码已核实：对象身份是 BLAKE3 对域分隔符加规范对象字节的摘要。core/crates/layerfs-content/src/object/id.rs:1-5。
- 代码已核实：按内容切块使用 two-byte rolling GEAR。最小 8192、目标 16384、最大 32768 字节。core/crates/layerfs-content/src/file/cdc.rs:1-17。
- 代码已核实：物理编码使用 zstd，并有 delta 选择。core/crates/layerfs-storage/src/encoding/codec.rs；encoding/delta/select.rs:1-8。
- 代码已核实：备份驱动包括本地目录、S3、R2。control/crates/layerfs-store/src/backup/providers/。
- 未发现：独立的 LayerFS 中心服务进程作为多机共享的必要条件。多机共享由 PostgreSQL 承担。这是对“没有单独服务”的观察，不是对部署方式的完整验证。

## 查询能力与尚未实现的部分

- 代码已核实：file.blame 返回每一行最后由哪次提交改变。engine/crates/layerfs-store-service/src/families/file/blame.rs:11。
- 代码已核实：file.history 读取路径历史。engine/crates/layerfs-store-service/src/families/file/history.rs:1。
- 代码已核实：commit.diff 比较两个提交或分支的路径差异。engine/crates/layerfs-store-service/src/families/commit/diff.rs:1-3。
- 未发现：跨所有分支的提问接口，以及改动发生时主动通知 Agent 的订阅机制。在 api、store-service、core 的源码中检索 notify、subscription、watch，没有对应的产品调用。文章也说 Context Awareness Layer 尚未实现。

## 依赖图摘要

运行时内部依赖：

- layerfs-cli → layerfs-api → control crates + layerfs-store-service
- layerfs-node → layerfs-api
- layerfs-store → store-service、persistence、project、history、storage、content
- layerfs-workspace → sandbox、store、machine、home
- layerfs-daemon → vfs、overlay、fuse、nfs、store-service、persistence
- layerfs-persistence → storage、history、content、rusqlite、postgres、tokio-postgres
- layerfs-storage → content、zstd-sys、blake3、sha2
- layerfs-protocol → content、history、snow（进程间通道的 Noise 握手）

外部运行时依赖包括 rusqlite、postgres、blake3、sha2、zstd-sys、nix、snow、napi。开发依赖未逐项展开。

## 选型与替代方案

| 选型 | 替代 | 胜出理由 | 分类 |
| --- | --- | --- | --- |
| Rust | Go、C++ | 源码和 README 没有给出语言选择理由。依据是实现直接使用 FUSE、NFS、SQLite、PostgreSQL 和 zstd C 接口 | 推断，中 |
| 一张调用表 | 各入口分别实现 | call.rs 写明各入口走同一个调用，结果和错误因此一致 | 代码已核实 |
| 内容寻址与按内容切块 | 固定切块、整文件、文件系统快照 | docs/prior-art.md 写明按内容共享，整文件重写仍只存新块。文档是理由来源，切块实现已在 cdc.rs 核实 | 代码已核实实现；理由来自项目文档 |
| SQLite 与 PostgreSQL | 自研服务、对象存储 | 源码没有写选择理由。依据是两种后端共用同一套历史表，单机用文件，多机用共享库 | 推断，中 |
| 文件调用不经守护进程 | 全部经过挂载 | store-service 与 daemon 的模块说明写明 Store 调用在 SDK 进程内，守护进程不处理它们 | 代码已核实其分工；“为了省挂载成本”是推断，中 |
| 条件更新分支头 | 无条件覆盖、全局锁 | advance_branch.sql 只在头仍是预期值时更新 | 代码已核实 |
| 三方合并加 .lww | 一律冲突或一律覆盖 | 合并实现区分自动合并、规则覆盖和冲突 | 代码已核实行为；规则动机未单独说明 |
| SQLite Normal | Durable | lib.rs 写明 Durable 被所有者关闭 | 代码已核实配置；性能动机未在该处展开 |

## 竞品来源

- AgentFS：https://raw.githubusercontent.com/tursodatabase/agentfs/main/README.md ，2026-12-27 读取。面向 Agent 的文件系统，SQLite 单文件，记录操作历史，可复制快照。
- BranchFS：https://raw.githubusercontent.com/multikernel/branchfs/main/README.md 。FUSE 推测分支，提交到父分支或丢弃。
- Git worktree：https://git-scm.com/docs/git-worktree 。文章把它作为对照。
- lakeFS：https://raw.githubusercontent.com/treeverse/lakefs/master/README.md 。对象存储上的类 Git 数据版本控制。
- JuiceFS：https://raw.githubusercontent.com/juicedata/juicefs/main/README.md 。对象存储加元数据引擎的共享 POSIX 文件系统。
- try：https://raw.githubusercontent.com/binpash/try/master/README.md 。用命名空间和 overlayfs 先试运行命令。
- 检索词：versioned filesystem for AI agents；agent workspace snapshot fork copy-on-write；AgentFS；BranchFS；lakeFS；JuiceFS。
- 竞品只比较公开说明中的定位和理念，没有阅读它们的源码。

## 文章与源码的差异

1. 文章说“每次写入都是一个 Commit”。源码中，file.write、file.edit 等直接文件调用确实一次形成一个提交。挂载工作区里的修改先进入临时覆盖层，要等显式的 workspace.commit；workspace.exec 没有隐式提交。文章后文也写了挂载工作区“跑完提交”，因此这是粒度上的区分，不是完全相反。README 配图说明里“each Bash call mounts a Workspace, runs, commits and unmounts”更接近插件行为。plugins/pi-layerfs/README.md 写明该插件在 Bash 完成后提交，但它针对 LayerFS 1.1.0，不能当作当前核心的行为。
2. 文章说改了同一行，后提交的当场被拒绝。源码是三方按行合并：两边改动落在不同位置可以自动合并；同一段被改得不同才冲突。冲突不只发生在“同一行”，还包括增增、改删、类型、二进制等。另外 /.lww 规则可以让某些路径按较新修改时间覆盖，而不是拒绝。
3. 文章说分叉只多一行元数据。源码说明 fork 是 metadata only，与此一致。没有测量分叉成本。
4. 文章说单机是 SQLite，多机是共享 PostgreSQL，提交后别人就能读到。源码确认两种后端和条件发布。没有复现四台云主机、0.8 秒可见等性能数字。
5. 文章说第六条 Context Awareness Layer 尚未实现。源码未发现跨分支提问或主动通知，与文章一致。已有的是文件历史、逐行来源和提交差异。
6. 文章中的性能对比、存储倍数和实验描述没有在本次调研中运行验证。

## 未能核实

- 没有构建或运行 LayerFS，因此没有验证挂载、冲突返回和多机可见性的实际行为。
- 文章和 README 中的基准数字未复现。
- 没有逐文件读完约 3400 个 Rust 文件。重点沿调用表、文件写入、工作区提交、合并、历史和持久化追踪。
- 备份、垃圾回收、机器平台适配只确认了模块存在和依赖，没有深入每条路径。
- 竞品没有做源码考古。

## 与现有 bot 的关系

- 最接近的是编程 bot：LayerFS 提供给编码 Agent 的分支、提交、文件读写、挂载工作区和冲突处理，并有 MCP 入口。依据是调用家族 file、branch、commit、workspace，以及 api/mcp。
- 限制：本次没有安装；默认 SQLite 档不承诺断电持久；挂载需要 FUSE 或 NFS；上下文查询和通知层尚未实现；没有业务需求，因此不给出采用、改造或放弃。
- 原型 bot 若需要保存原型的多个尝试分支，可以参考分叉和提交，但匹配弱于编程场景。
- 文章 bot、投资 bot、口语教练、主管 bot 与版本化项目文件系统没有直接对应的已核实能力。文章 bot 的来源文章只是选题背景。

## 分模块技术栈（模块拆分）

> 本次自给人看的项目页移出。模块名已对齐系统架构图。本节省略完整源码证据细节；完整源码引用仍见本文件其余章节。

| 模块 | 用到的技术 | 作用 |
| --- | --- | --- |
| 调用方 | AI Agent、脚本、编程工具（非本库实现） | 发起版本化文件操作 |
| 统一入口层 | 命令行 · Node 开发包 · MCP（让 AI 连接外部工具的接口）；Rust 调用表（十个调用家族） | 参数检查、要求写明调用者、统一 JSON 结果 |
| 控制层 | 本地目录记录、按存储类型路由；工作区/沙盒/机器管理；检查与备份 | 决定在本进程还是工作进程执行 |
| 挂载路径 | 守护进程；Linux FUSE（用户态文件系统接口）；macOS 本机 NFS；临时覆盖层 SQLite | 挂出真实文件夹供编译测试 |
| 存储引擎 | 私有工作区、提交流水线、三方合并、历史查询 | 文件改动、分支历史、工作区提交 |
| 核心算法层 | BLAKE3（内容指纹）；按内容切块；增量编码；zstd（压缩）；项目/分支/提交/主干发布层元数据 | 相同内容只存一份；分叉只新增元数据 |
| 持久化：一份共享历史 | SQLite 存储文件（SQLite + WAL，默认同步级别 Normal）；PostgreSQL（可多台机器共用） | SQLite 存储文件：单机一份共享历史；PostgreSQL：多机共享同一库，提交后他人可读 |

### 移出前项目页原表（归档，模块名可能未对齐架构图）

| 模块 | 用到的技术 | 作用 | 值得借鉴 |
| --- | --- | --- | --- |
| 入口 | 命令行、Node 开发包、MCP 服务 | 三种入口共用一张调用表，共十个调用家族 | 一张表生成多个入口，行为和结果一致 |
| 统一调用 | Rust（一种编程语言）调用表与调度 | 检查参数、要求写明调用者、统一结果格式并记录调用日志 | 每次调用都带调用者，提交能追到是谁改的 |
| 控制层 | 本地目录记录、按存储类型路由 | 登记存储、项目、机器、沙盒，决定调用在本进程还是机器上的工作进程执行 | 路由由记录决定，调用方不用关心存储放在哪 |
| 存储引擎 | 私有工作区、提交流水线、三方合并 | 直接文件调用一次形成一个提交；分支头前进时先合并 | 提交粒度细，冲突当场返回 |
| 挂载路径 | 守护进程、Linux 的 FUSE（用户态文件系统接口）、macOS 的本机 NFS（网络文件系统）、临时覆盖层 SQLite | 给编译、测试等命令挂出真实文件夹 | 平时直接读写历史，只有跑命令时才挂载 |
| 核心算法 | BLAKE3（一种内容指纹算法）、按内容切块、增量编码、zstd（一种压缩算法） | 相同内容只存一份，改动只新增变化的块 | 依赖和构建产物也能放进历史 |
| 历史元数据 | 项目、分支、提交、主干发布层 | 分叉只新增元数据；分支头只在仍是预期值时前进 | 分叉成本低，发布不会悄悄覆盖 |
| 持久化 | SQLite 文件，或 PostgreSQL | 单机一个文件，多机共享一个库 | 提交后其他机器即可读到，没有推送这一步 |
| 备份 | 本地目录、S3（亚马逊对象存储接口）、R2（Cloudflare 的对象存储） | 把存储备份到对象存储或本地目录 | 历史可以另行留底 |
