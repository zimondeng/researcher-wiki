# Agent-Reach 证据附录

调研日期：2026-12-27（Asia/Shanghai）
目标仓库：https://github.com/Panniantong/Agent-Reach
本地克隆：/workspace/agent-reach-archeology/repo
提交哈希：af15a76c4a1debb6246e5d99cef1af0535bd56e3
提交时间：2026-12-24T21:38:02+08:00
版本：pyproject.toml 中 `agent-reach` 1.6.3；`git describe` 为 `v1.6.3-4-gaf15a76`
许可证：MIT（LICENSE）

本附录只给 agent 核对用。给人看的可视化不得超出本附录已核对内容。

## 调研范围

- 做了：竞品扫描（概念对比）、源码考古（入口、分层、通道、后端、存储、依赖）、与「让文章bot 读取小红书/B站/Reddit 完整内容」相关的能力与限制摘录。
- 未做：需求匹配（用户未给出逐条业务需求清单）；未登录任何平台；未实际调用需账号的接口；未修改文章bot；未对同类项目做完整源码考古。
- 外部工具源码不在本仓库：OpenCLI（`@jackwener/opencli`）、bili-cli（`bilibili-cli`）、yt-dlp、CloakBrowser、Jina Reader、Exa。对其内部实现一律标为未核实。

## 检索词（竞品扫描）

从 README 自称定位归纳，不作架构结论：
- Agent-Reach / 小红书 B站 Reddit YouTube AI agent
- GitHub Xiaohongshu Bilibili Reddit scraper API for AI agents
- MCP server Xiaohongshu Bilibili Reddit YouTube content fetch
- media-crawler 小红书 B站
- opencli site MCP

## 竞品与相近理念（仅可靠公开来源）

| 名称 | 链接 | 解决的问题 | 核心理念 | 与 Agent-Reach 异同 | 来源 |
| --- | --- | --- | --- | --- | --- |
| OpenCLI | https://github.com/zinan92/opencli ；npm `@jackwener/opencli` | 把网站/Electron 应用变成 CLI | 复用浏览器登录态，浏览器自动化 + 声明式适配器 | Agent-Reach 把 OpenCLI 当作可选通道后端之一并统一成 `agent-reach` CLI；OpenCLI 本身覆盖更多站点命令 | raw README 200 |
| cn-scraper-mcp | https://github.com/goesByhc/cn-scraper-mcp | 让 AI 经 MCP 搜中文互联网（含小红书、B站等） | MCP 服务形态对接 Agent | 产品形态偏 MCP 服务；Agent-Reach 偏本地 CLI + Skill | README / 搜索摘要 |
| everyinfra/xiaohongshu-mcp | https://github.com/everyinfra/xiaohongshu-mcp | 远程 MCP 读小红书笔记、评论、创作者等 | 托管 API + Bearer Key，按次计费 | Agent-Reach 本地安装、强调免 API Key；该项目是云端 MCP | raw README 200 |
| media-crawler-mcp-service | https://github.com/mcp-service/media-crawler-mcp-service | 多平台自媒体公开信息抓取 MCP | 爬虫 + MCP | 定位采集/爬虫；Agent-Reach 定位 Agent 可读的统一 CLI | README 片段 |
| bilibili-cli | https://github.com/hammershock/bilibili-cli | 只读 B站 CLI | 终端/Agent 友好的 B站读取 | Agent-Reach 的 B站默认后端就是安装该工具（`bili`） | README 200；tools.py 声明 |
| yt-dlp | https://github.com/yt-dlp/yt-dlp | 音视频元数据/字幕/下载 | 广泛站点提取器 | Agent-Reach YouTube 通道依赖它；B站通道已移除 yt-dlp | pyproject.toml；bilibili.py 模块注释 |
| MediaCrawler (NanmiCoder) | https://github.com/NanmiCoder/MediaCrawler | （历史）多平台社媒爬虫 | — | **不纳入对比**：仓库显示已永久停止维护且源码已删除 | WebFetch 页面正文 |

未做完整源码考古的项目不写入研究档案为「已完成调研」。

## 入口（代码已核实）

- 控制台脚本：`pyproject.toml` `[project.scripts] agent-reach = "agent_reach.cli:main"`
- `agent_reach/cli.py`：`main` 转调 `agent_reach.runtime.cli.main`
- `agent_reach/runtime/cli.py`：`main(argv)` 分发 `help|channels|check|read|login|logout|browser|doctor|skill|...`，或以通道名执行 `_cmd_action`
- 库式调度：`agent_reach/runtime/dispatch.py` `run_action(channel, action_name, params, ...)`
- 通道注册：`agent_reach/channels/__init__.py` `ALL_CHANNELS`

## 架构分层（代码已核实）

调用关系（非目录名）：

1. CLI / Skill 入口（`cli.py`、`runtime/cli.py`、`agent_reach/skill/`）
2. 通道注册与契约（`channels/base.py` `Channel`/`Action`/`Param`；各 `channels/*.py`）
3. 调度器（`runtime/dispatch.py`）：校验参数 → 可选 public-web 优先 → 按 `Action.backends` 顺序尝试 → 可重试错误时回退 → 特定条件下再试 public-web
4. 后端适配：
   - `backends/opencli.py`：`opencli_call` / `opencli_items`
   - 通道内嵌：bili-cli 子进程、B站 HTTP API、yt-dlp 子进程、Whisper 转写
   - `channels/web.py`：Exa 搜索 + Jina Reader 读页（Exa 回退）
5. 运行时支撑：`runtime/browser.py`、`browser_binding.py`、`bridge.py`、`sessions.py`、`tools.py`、`state.py`、`run.py`、`result.py`
6. 配置与路径：`config.py`（YAML）、`utils/paths.py`、`~/.agent-reach/`

## 存储（代码已核实）

- **未发现** SQL/NoSQL 业务数据库。
- 状态账本：`~/.agent-reach/state.json`（`runtime/state.py`），记录已添加通道、已装工具版本、检查结果、skill 链接。
- 会话目录：`~/.agent-reach/sessions/<session>/`（`Channel.session`，如 bili-cli）。
- 私有工具安装：`~/.agent-reach/tools/`（`runtime/tools.py`）。
- 配置：YAML（`config.py`），原子写入、拒绝符号链接劫持。

## 统一结果模型（代码已核实）

`runtime/result.py` `make_item` 字段：`title`, `url`, `author`, `published_at`, `text`, `raw`。
**没有** 一等字段表示图片列表、视频文件、字幕轨或评论树；额外数据只能进 `raw` 或拼进 `text`。

## 分平台能力（代码已核实 / 外部未核实）

### 小红书 `channels/xiaohongshu.py`

| 项 | 结论 | 证据 | 状态 |
| --- | --- | --- | --- |
| level | optional | L19 | 已核实 |
| tools / prereqs | opencli；node, chrome | L21-22 | 已核实 |
| login | 需要 Reach 专用浏览器登录；提示 `agent-reach login xiaohongshu` | L9-12, L20, setup_problems | 已核实 |
| search | `opencli xiaohongshu search <q> --limit` | `_opencli_search` L66-77 | 已核实调用；**OpenCLI 返回字段未核实** |
| read | `opencli xiaohongshu note <url>`；要求带 xsec_token 的完整链接 | `_opencli_read` L79-96；tests/test_xiaohongshu_read.py | 已核实映射 title/author/content→text；测试样例含 likes |
| comments | `opencli ... comments ... --limit --with-replies true`；非穷尽导出 | L48-56, L119-130；test_xiaohongshu_comments.py | 已核实 scope=loaded_comments, exhaustive=False |
| 图片/视频文件 | 通道**未**声明 download/image 动作；统一 item **无**图片字段 | 全文件 actions；make_item | 已核实「本仓库未暴露」；OpenCLI README 有 `download` 命令但 **未核实** Agent-Reach 是否使用、返回何物 |
| public_web | search/read 有 public_web 作用域回退 | Action.public_web | 已核实存在路径；完整度标注见 public_web.py |

### B站 `channels/bilibili.py`

| 项 | 结论 | 证据 | 状态 |
| --- | --- | --- | --- |
| level | default | L174 | 已核实 |
| tools | bili-cli（pip `bilibili-cli`，命令 `bili`，tested 0.6.2） | L178；tools.py L61 | 已核实 |
| search/hot/read | bili-cli JSON；read/hot 另有 `api.bilibili.com` HTTP 回退 | actions L188-211；`_cli_*`/`_api_*` | 已核实 |
| read 内容 | 标题、UP 主、简介 description/desc、统计等进 raw | `_cli_video_item`/`_api_video_item` | 已核实；**不是**视频文件本身 |
| subtitle | `bili video <bvid> --subtitle`；可能需要登录；无登录且无字幕时 NEED_LOGIN | `_cli_subtitle` L248-264；模块注释 L1-10 | 已核实 |
| comments | **未发现** comments Action | actions 元组 | 已核实缺失 |
| yt-dlp | 已从 B站通道移除（风控 412） | 模块 docstring L3-10 | 已核实（注释+无 yt-dlp backend） |
| bili-cli / bilibili_api 内部 | 不在本仓库 | tools 安装外部包 | **未核实外部实现** |

### Reddit `channels/reddit.py`

| 项 | 结论 | 证据 | 状态 |
| --- | --- | --- | --- |
| level | optional | L31 | 已核实 |
| tools | opencli；node, chrome | L33-34 | 已核实 |
| search / subreddit / read | 均 `opencli reddit ...` | `_opencli_*` | 已核实调用 |
| read 与评论 | `read <t> --limit 20`；第一项帖子，其余评论拼进 `text` | L84-94 | 已核实「顶部评论合并进正文」，非完整评论树 API |
| public_web | search/read 可走公开网页（Jina/Exa），`completeness_verified: False` | Action.public_web；public_web.py | 已核实 |
| 登录 | OpenCLI 浏览器路径可能要登录；模块注释称公开帖可用现有 web 工具 | L1-8；login_url L32 | 部分已核实；何时必须登录依赖上游 **未核实** |
| 图片 | 无专门字段/动作 | make_item / actions | 已核实本仓库未暴露 |

### YouTube `channels/youtube.py`（对照用）

| 项 | 结论 | 证据 |
| --- | --- | --- |
| backends | yt-dlp：read/search/subtitle；whisper：transcribe | actions L201-236 |
| 内容 | 标题、频道、描述、字幕文本；转写需 ffmpeg + Whisper 配额 | `_ytdlp_*`、`_whisper_transcribe` |
| comments | 未发现 | actions |

### Web 保底 `channels/web.py`

- search：Exa MCP HTTP（`_EXA_MCP`）
- read：Jina Reader，失败可 Exa；识别 Cloudflare/Reddit 拦截页
- 文档自称 Agent 自带网页工具不可用时的保底（L1-5）

## 调度行为（代码已核实）

`dispatch.run_action`（`runtime/dispatch.py`）：
- 若 action 配置了 `public_web` 且未指定 `only_backend`，可先 `public_web.attempt`（public-first）。
- 再按 backends 顺序调用通道方法；可重试错误则试下一后端。
- 站点后端均以短暂错误失败时，可能再试一次 public-web。
- `FINAL_CODES`（坏输入、需登录、限流、平台封锁等）不回退。

## 依赖图（代码已核实）

运行时（`pyproject.toml` dependencies）：
- requests, loguru, pyyaml, yt-dlp[default]==2026.8.19

按需安装（`runtime/tools.py` TOOLS，非 wheel 必装依赖）：
- cloakbrowser（pip，tested 0.6.3）
- bili-cli / bilibili-cli（pip，tested 0.6.2）
- opencli npm `@jackwener/opencli`（singleton，tested 2.0.3，floor 1.8.7，exclude 1.8.8）
- ffmpeg、node、uv、chrome 等前置

开发依赖：pytest, ruff, mypy, types-*

## 技术选型与替代（含推断）

| 选型 | 胜出理由 | 替代 | 分类 |
| --- | --- | --- | --- |
| 统一 CLI + Channel/Action 契约 | 各平台同一套参数校验、JSON envelope、后端回退 | 每平台独立脚本；或纯 MCP server | 已核实结构；「为 Agent 统一接口」——推断，置信度高，依据 README 定位与 dispatch 设计 |
| OpenCLI 驱动登录态站点 | 小红书/Reddit 等通道只声明 opencli，并绑定 Reach 浏览器环境 | 自研 Playwright；直连非官方 HTTP；远程付费 API | 已核实选用；内部页面选择器 **未核实** |
| B站用 bili-cli + 官方 API 回退，不用 yt-dlp | 模块注释写明 yt-dlp 被 412；bili-cli 可 search/hot/detail | 仅 HTTP API；仅 OpenCLI bilibili；恢复 yt-dlp | 注释为项目自述；代码确无 yt-dlp backend——已核实「已移除」；412 原因置信度中（依赖作者 live-verified 陈述） |
| YouTube 用 yt-dlp | pyproject 固定依赖；通道唯 yt-dlp/whisper | youtube-transcript-api；官方 Data API | 已核实 |
| 网页保底 Jina + Exa | web.py 实现 | 仅 requests+可读性抽取；Browserless | 已核实 |
| 状态用 JSON 文件而非 DB | state.py 只写 state.json | SQLite | 已核实；理由推断中：本地 CLI 工具够用 |
| 工具装到 ~/.agent-reach 私有目录 | tools.py 文档与实现 | 要求用户全局 npm/pip | 已核实；避免污染用户环境——推断高 |

## 与文章bot相关的能力与限制（非采用/改造/放弃）

能力（源码侧实际具备的相关能力）：
1. 统一命令：`agent-reach <channel> <action>` 或 `agent-reach read <url>`（URL 路由 `can_handle`）。
2. 小红书：搜索、读笔记正文（经 OpenCLI）、读已加载评论（非穷尽）；需浏览器登录链路。
3. B站：搜索、热门、读标题/简介/统计；字幕（可能需登录）。**无评论动作**。
4. Reddit：搜索、读帖并拼接顶部评论、subreddit 列表；可有公开网页保底（不保证全文/全部评论）。
5. 输出 JSON 友好字段，便于 Agent 消费。
6. Skill 文件可链到 Claude Code 等（state.skill.links）。

限制：
1. 小红书/Reddit 的正文/评论实际抽取逻辑在 OpenCLI 内，**本仓库未核实**图片 URL、视频 URL、完整评论分页。
2. 统一 `make_item` 无图片/视频一等字段；「完整多媒体」不能从本仓库证明。
3. B站不提供评论；不提供视频文件下载（通道层）。
4. 小红书、Reddit 为 optional，依赖 Node、Chrome、OpenCLI、Reach 专用浏览器；需用户在专用浏览器登录，Agent 被要求永不代填密码。
5. 公开网页路径明确 `completeness_verified: False`。
6. 平台 ToS/风控：代码有 PLATFORM_BLOCKED、RATE_LIMITED、验证码类映射；合规与账号风险需使用方自行评估（本调研不给出操作建议）。
7. 未在本环境安装或登录，故无联调实证。

## 未能核实事项

- OpenCLI 对小红书 `note`/`comments`/`search` 的页面实现、是否返回图片/视频列表。
- OpenCLI README 内置命令表与 Agent-Reach 调用的 `note`/`comments` 不完全一致（README 列 search/notifications/feed/me/user/download）；以 Agent-Reach 测试与调用为准，上游完整命令表未核实。
- bili-cli 字幕与凭证写入的完整上游行为。
- Jina/Exa 对小红书/B站登录墙页面的实际可读比例。
- 云端版 https://agent-reach.ai 实现（非本仓库）。
- README 性能/成功率类宣传未复现。

## 给人看可视化的约束映射

架构图/流程图/时序图/表格仅陈述：CLI→通道→调度→后端（OpenCLI/bili-cli/yt-dlp/Web）→专用浏览器或 HTTP；四平台能读到的文本类字段与登录依赖；不出现路径行号；不写采用/改造/放弃。

## 分模块技术栈（模块拆分）

> 本次自给人看的项目页移出。模块名已对齐系统架构图。本节省略完整源码证据细节；完整源码引用仍见本文件其余章节。

| 模块 | 用到的技术 | 作用 |
| --- | --- | --- |
| AI Agent / 技能包 | Skill（给 Agent 用的说明书） | 链到常见 Agent 产品 |
| 命令行入口 | Python 命令行 agent-reach | 提供本地命令 |
| 统一读链接 | 按网址选通道 | 一条命令读多平台链接 |
| 调度器 | 有序后端尝试 + 错误分类回退 | 公开页与站点工具接力；区分要登录与可重试 |
| 小红书 | OpenCLI + 专用浏览器（通道动作） | 搜索、读笔记、已加载评论 |
| B站 | bili-cli；公开 HTTP 回退（通道动作） | 搜索、简介、热门、字幕 |
| Reddit | OpenCLI；可选公开网页保底（通道动作） | 搜索、读帖+顶评、版块列表 |
| YouTube | yt-dlp；可选 Whisper（语音转文字）（通道动作） | 简介、搜索、字幕、转写 |
| 网页保底 | Jina Reader；Exa（通道动作） | 通用搜索与读页 |
| OpenCLI（把网站变成命令行） | 浏览器自动化；复用登录态 | 小红书、Reddit 等读取后端 |
| bili-cli（B站只读命令行） | 子进程 JSON；公开接口回退 | B站读取后端 |
| yt-dlp（音视频信息工具） | 元数据与字幕提取 | YouTube 读取后端 |
| Jina / Exa（网页阅读与搜索） | 公开页文本；不保证站内全文 | 网页保底读取后端 |
| 专用浏览器 | CloakBrowser 或系统 Chrome；浏览器桥接 | 登录态与桥接 |
| 会话目录 | 各工具登录文件；互相隔离 | 隔离各站登录 |
| state.json | 本地账本文件 | 已装通道与工具、检查结果 |
| 私有工具目录 | opencli / bili-cli 等装在用户目录 | 工具安装位置 |

### 移出前项目页原表（归档，模块名可能未对齐架构图）

| 模块 | 用到的技术 | 作用 | 值得借鉴 |
| --- | --- | --- | --- |
| 对外入口 | Python（一种编程语言）命令行；Skill | 提供命令，并链到常见 Agent 产品 | CLI 与 Skill 一起交付 |
| 通道层 | 通道 / 动作 / 参数契约 | 声明平台能力与后端列表 | 新平台按同一模板扩展 |
| 调度器 | 有序后端尝试 + 错误分类回退 | 公开页与站点工具接力 | 区分「要登录」和「可重试」 |
| 小红书通道 | OpenCLI + 专用浏览器 | 搜索、读笔记、已加载评论 | 复用浏览器登录态 |
| B站通道 | bili-cli；公开 HTTP 回退 | 搜索、简介、热门、字幕 | 按站点换专用后端 |
| Reddit 通道 | OpenCLI；可选公开网页保底 | 搜索、读帖+顶评、版块列表 | 公开路径与站内路径并存 |
| YouTube 通道 | yt-dlp；可选 Whisper（语音转文字） | 简介、搜索、字幕、转写 | 字幕与转写拆开 |
| 网页保底 | Jina Reader；Exa | 通用搜索与读页 | 识别拦截页，避免假正文 |
| 本地状态 | state.json；会话目录；私有工具目录 | 账本与登录隔离 | 本地 CLI 不必上业务库 |
| 结果模型 | 统一 JSON 条目 | 标题、链接、作者、时间、正文、原始字段 | 先稳住可读文本 |
