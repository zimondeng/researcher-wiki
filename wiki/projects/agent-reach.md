# Agent-Reach

- 仓库：https://github.com/Panniantong/Agent-Reach
- 调研日期：2026-12-27
- 版本：1.6.3（提交 af15a76，2026-12-24 21:38 北京时间）
- 一句话摘要：给 AI Agent 用的本地统一命令行，把小红书、B站、Reddit、YouTube 等平台的搜索与阅读收成同一套动作和 JSON 结果。

## 架构分层

1. 入口：命令行 `agent-reach`、Skill（给 Agent 用的说明书）、按网址统一阅读
2. 调度器：校验参数 → 公开网页优先（若配置）→ 按后端顺序尝试并回退
3. 内容通道：小红书、B站、Reddit、YouTube、网页保底等
4. 读取后端：OpenCLI（把网站变成命令行）、bili-cli（B站只读命令行）、yt-dlp（音视频信息工具）、Jina / Exa（网页阅读与搜索）
5. 运行时与本地状态：专用浏览器、会话目录、`state.json` 账本、私有工具目录（未发现业务数据库）

## 可视化报告

- [系统架构图](../assets/agent-reach/architecture.png)
- [流程图](../assets/agent-reach/flow.png)
- [时序图](../assets/agent-reach/sequence.png)
- [分模块技术栈图](../assets/agent-reach/tech-stack.png)

![系统架构图](../assets/agent-reach/architecture.png)

![流程图](../assets/agent-reach/flow.png)

![时序图](../assets/agent-reach/sequence.png)

## 同类项目对比（概念）

| 项目 | 定位 | 核心理念 | 更适用的场景 |
| --- | --- | --- | --- |
| Agent-Reach（本项目） | 给 AI Agent 用的本地统一命令行 | 多平台同一套动作和 JSON；能公开读就先公开读 | 要在本地 Agent 里装「眼睛」，少申请各平台 API Key |
| OpenCLI | 通用网站/桌面应用 CLI 运行时 | 复用 Chrome 登录态做浏览器自动化 | 直接驱动很多站点命令，或作为底层运行时 |
| cn-scraper-mcp | 中文互联网 MCP（让 AI 接外部工具的一种接口）服务 | 用 MCP 接入小红书、B站等 | 已有 MCP 客户端、希望服务化接入 |
| everyinfra 小红书 MCP | 远程托管读取 | 云端 API + 密钥按次计费 | 不想维护浏览器登录态，接受托管与付费 |
| media-crawler-mcp-service | 多平台自媒体采集 MCP | 爬虫式公开信息抓取 | 偏数据采集管道 |

## 分模块技术栈

模块划分与[系统架构图](../assets/agent-reach/architecture.png)一致。给人看的交付为技术栈图；文字拆分见[证据附录中的模块拆分](../evidence/agent-reach.md)。

[分模块技术栈图](../assets/agent-reach/tech-stack.png)

![分模块技术栈图](../assets/agent-reach/tech-stack.png)


## 技术栈选型与可替代方案

| 选型 | 为什么这样选 | 可替代方案 | 值得借鉴 |
| --- | --- | --- | --- |
| 统一 CLI + 通道插件 | 主路径是本地命令与调度；云端版不在本仓库。更可能是为了本地安装即用 | 纯 MCP 服务器；各平台独立爬虫 | 先稳住 Agent 调用面 |
| 登录态站点交给 OpenCLI | 小红书、Reddit 等只挂 OpenCLI 并绑定专用浏览器 | 自研浏览器脚本；远程付费 API | 不在项目里存用户密码 |
| B站用 bili-cli，不用 yt-dlp | B站通道只走 bili-cli 与公开接口；项目写明通用下载器易被风控 | 只用公开接口；改走 OpenCLI | 按站点换后端 |
| YouTube 用 yt-dlp | 包装清单直接依赖，通道用它取简介与字幕 | 官方 Data API；其它字幕库 | 成熟提取器做脏活 |
| 网页保底用 Jina + Exa | 网页通道明确调用二者 | 自抓 HTML 再抽取 | 保底也要能认出验证码页 |
| 结果以文本字段为主 | 统一条目无图片/视频列表字段 | 富媒体对象模型 | 先保证 Agent 读到字 |
| 状态用 JSON 文件 | 只有用户目录账本与会话文件 | SQLite（轻量本地数据库） | 少运维面 |
| 工具装进私有目录 | 安装到用户目录，不强占全局环境 | 要求用户全局安装 | 少污染已有环境 |

## 与「读懂完整内容」相关的能力与限制（陈述，不是需求建议）

- 小红书：能搜、能读笔记正文（经 OpenCLI）、能读已加载评论（非全量）；图片/视频在本层未单独导出；需专用浏览器登录。
- B站：能搜、能读标题与简介、能取字幕（可能需登录）；未提供评论动作；未提供视频文件下载。
- Reddit：能搜、能读帖并拼接顶部评论；公开网页路径不保证全文或全部评论。
- OpenCLI、bili-cli 等外部工具的内部页面实现不在本仓库，未做联调登录核实。

没有逐条业务需求清单，故未做采用 / 改造 / 放弃。

## 其它

- [证据附录](../evidence/agent-reach.md)（默认不作为给人看的交付）
