# LayerFS

- 仓库：https://github.com/Ephemeral-AI-Lab/layerfs
- 调研日期：2026-12-27
- 版本：2.0.1（当前提交在 v2.0.1 之后）
- 一句话摘要：给 AI Agent（能自己调用工具干活的程序）用的版本化文件系统：直接文件写入每次形成一个提交，挂载工作区的改动要显式提交，历史共享在 SQLite（嵌入式数据库）或 PostgreSQL（可多台机器共用的数据库）里。

## 架构分层

调用方 → 命令行 / Node 开发包 / MCP（让 AI 连接外部工具的接口）→ 统一调用表 → 控制层按存储类型路由。直接文件调用在调用进程内进入存储引擎；挂载工作区经沙盒里的守护进程，改动先留在临时覆盖层，显式提交后进入同一套提交流水线。引擎之下是内容对象、物理存储和历史元数据，最终写入共享的 SQLite 或 PostgreSQL。

## 可视化报告

- [系统架构图](../assets/layerfs/architecture.png)
- [流程图](../assets/layerfs/flow.png)
- [时序图](../assets/layerfs/sequence.png)
- [分模块技术栈图](../assets/layerfs/tech-stack.png)

![系统架构图](../assets/layerfs/architecture.png)

![流程图](../assets/layerfs/flow.png)

![时序图](../assets/layerfs/sequence.png)

## 分模块技术栈

模块划分与[系统架构图](../assets/layerfs/architecture.png)一致。给人看的交付为技术栈图；文字拆分见[证据附录中的模块拆分](../evidence/layerfs.md)。

[分模块技术栈图](../assets/layerfs/tech-stack.png)

![分模块技术栈图](../assets/layerfs/tech-stack.png)


## 技术栈选型与可替代方案

| 选型 | 为什么这样选 | 可替代方案 | 值得借鉴 |
| --- | --- | --- | --- |
| Rust 实现核心与引擎 | 项目没有写明理由，这里根据实现判断：需要直接控制文件挂载、压缩和数据库访问，并保持较低开销 | Go、C++ | 系统层组件适合用能精细控制资源的语言 |
| 一张调用表服务多个入口 | 源码写明各入口都走同一个调用，因此结果和错误一致 | 每个入口各自实现命令 | 避免入口之间行为漂移 |
| 内容寻址加按内容切块 | 项目文档把按内容共享列为与按块快照的区别：整文件重写时仍只存新块 | 固定大小切块、整文件存储、Btrfs/ZFS（带快照的文件系统）快照 | 小改动只增加少量存储 |
| SQLite 与 PostgreSQL 两种后端 | 项目没有写明理由，这里根据实现判断：单机用文件即可，多机需要一个大家都能连的库 | 自研存储服务、对象存储加独立元数据服务 | 同一套历史模型覆盖单机和多机 |
| 直接文件调用与挂载工作区分开 | 源码写明存储调用在调用进程内执行，守护进程不处理这些调用；挂载留给需要真实文件夹的命令 | 所有读写都经过挂载 | 简单读写不必付出挂载成本 |
| 分支头条件更新加发布通道 | 发布时要求分支头仍是预期值，并让同一时刻只有一个发布者进入 | 乐观重试、全局大锁 | 并发提交要么成功，要么明确知道头已移动 |
| 三方按行合并，加“较新的写入胜出”规则 | 不同位置的改动自动合并；规则文件可指定某些路径按较新修改时间取舍 | 总是报冲突、总是后写覆盖 | 生成文件等路径可以少一些无意义冲突 |
| SQLite 默认同步级别 Normal | 源码写明更严格的 Durable 档被关闭；Normal 在进程崩溃后可恢复，但不承诺断电不丢 | Durable 档、每次提交都强制落盘 | 更快，但重要数据仍需备份 |

表中写“项目没有写明理由，这里根据实现判断”的地方，不能当成项目明文给出的决定。

## 竞品与相近理念

| 名称 | 链接 | 解决的问题 | 核心产品理念 | 与 LayerFS 的异同 |
| --- | --- | --- | --- | --- |
| AgentFS | https://github.com/tursodatabase/agentfs | 给 AI Agent 保存文件、状态和操作历史 | 一个 SQLite 文件装下 Agent 的文件和历史，可复制快照，并用 SQL 查询 | 同样面向 Agent、同样可用 SQLite；LayerFS 强调多分支、同一分支多 Agent 和共享历史 |
| BranchFS | https://github.com/multikernel/branchfs | 给 Agent 提供可推测执行的隔离工作区 | 在任意文件系统上用 FUSE 做轻量分支，可提交到父分支或丢弃 | 同样有分支和提交；LayerFS 把每次结果放进共享的持久历史，并支持多机共享存储 |
| Git worktree（同一仓库的另一份工作目录） | https://git-scm.com/docs/git-worktree | 同一仓库同时检出多份工作目录 | 多份工作目录共享 Git 历史，但各自是独立目录 | LayerFS 的对照对象。worktree 不共享依赖和构建产物，同步靠提交和推送 |
| lakeFS | https://github.com/treeverse/lakefs | 给数据湖做类似 Git 的版本管理 | 在对象存储上提供分支、提交和合并 | 同样是版本化存储；lakeFS 面向数据湖，不是给 Agent 挂载的项目文件系统 |
| JuiceFS | https://github.com/juicedata/juicefs | 把对象存储当成共享的 POSIX（一类标准文件接口）文件系统 | 数据放对象存储，元数据放 Redis 等数据库，多客户端共享 | 同样把内容和元数据分开、支持共享；JuiceFS 不提供按提交记录的分支历史 |
| try | https://github.com/binpash/try | 先运行命令，再决定是否把改动应用到系统 | 用命名空间和 overlayfs（叠加文件系统）观察命令改了什么 | 同样有临时改动层；try 面向单机一次命令，LayerFS 保留共享历史 |

## 证据附录

核对用附录见 [证据附录](../evidence/layerfs.md)（默认不作为给人看的交付正文）。

## 说明

没有业务需求，第三阶段需求匹配未做，因此没有采用、改造或放弃的建议。选题背景来自文章《通向 Agent Swarm：我们为什么这样设计 LayerFS》，文章只作背景，不作架构结论。
