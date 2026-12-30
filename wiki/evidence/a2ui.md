# A2UI 证据附录

- 仓库：https://github.com/a2ui-project/a2ui
- 本地克隆路径：`/workspace/genui-archeology/a2ui`
- 核实提交：`93730e57acf2d653f9b572da1d2ed094840c03d7`
- 提交时间：`2026-12-29T13:19:15-08:00`（换算为 `2026-12-30 05:19:15 Asia/Shanghai`）
- 调研日期：2026-12-29
- GitHub 元数据（2026-12-29 查询）：Stars `20604`，Forks `1641`，License `Apache-2.0`，最近 Release `cli-v0.8.0`（2026-12-22），最近推送 `2026-12-30T00:06:02Z`，近 30 天提交 `50` 次。

## 1. 核实结论与源码依据

### 协议版本与消息模型（代码已核实）
- `specification/versions.json`：当前稳定规范为 `v1.0`，`v0.9.1` / `v0.9` 为历史版本，`v0.8` 已标记 `deprecated`。
- `specification/v1_0/json/agent_to_renderer.json`：定义 6 类 agent→renderer 消息（`oneOf`）：`CreateSurfaceMessage`、`UpdateComponentsMessage`、`UpdateDataModelMessage`、`DeleteSurfaceMessage`、`CallRendererFunctionMessage`、`AgentFunctionResponseMessage`，均要求 `version: "1.0"`。
- `specification/v1_0/json/renderer_to_agent.json`：定义 renderer→agent 事件消息：`action`（含 `name`、`userMessage`、`surfaceId`、`sourceComponentId`、`timestamp`、`context`、`metadata`）、`callAgentFunction`（禁止调用 `@` 前缀系统保留函数）、`rendererFunctionResponse`、`error`。
- `specification/v1_0/docs/a2ui_protocol.md:22-160`：明确声明传输无关，支持 JSONL、SSE + JSON-RPC、WebSocket、REST 等帧封装，并区分消息信封校验与目录组件校验。
- `catalogs/basic/v1/catalog.json`：基础目录 `https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json` 包含 18 个组件（`Text, Image, Icon, Video, AudioPlayer, Row, Column, List, Card, Tabs, Modal, Divider, Button, TextField, CheckBox, ChoicePicker, Slider, DateTimeInput`）和 14 个函数（`required, regex, length, numeric, email, formatString, formatNumber, formatCurrency, formatDate, pluralize, openUrl, and, or, not`）。

### 渲染器架构与核心实现（代码已核实）
- `typescript/core/web_core/package.json`：`@a2ui/web_core@0.19.1`，依赖 `@preact/signals-core`、`@lit/context`、`lit`、`zod`、`zod-to-json-schema`、`validate-color`。
- `typescript/core/web_core/src/processing/message-processor.ts:223`：`export class MessageProcessor` 负责多版本适配器分发（`processing/adapters/v0_8.ts`、`v0_9.ts`、`v1_0.ts`）和通过 `batchWrite` 批量提交更新。
- `typescript/core/web_core/src/state/surface-group-model.ts:26`、`surface-model.ts:165`、`data-model.ts:84`：`SurfaceGroupModel`、`SurfaceModel`、`DataModel` 实现多画布管理、平铺组件图与响应式数据模型分离。
- `typescript/core/web_core/src/validation/payload-validator.ts` 与 `integrity-checker.ts`：基于 Zod 和目录定义执行载荷与树完整性校验。
- `typescript/core/web_core/src/expressions/expression_parser.ts:53`：`ExpressionParser` 解析表达式绑定。
- `typescript/core/web_core/src/common/sanitize_media_url.ts:22`：`sanitizeMediaUrl` 过滤不安全媒体 URL。
- `typescript/core/web_core/src/rpc/rpc-handler.ts:114`：`RpcHandler` 处理双向函数调用（`callRendererFunction` / `callAgentFunction`）。
- `typescript/embed/README.md`：`@a2ui/embed/mcp/server` 提供 MCP Apps 嵌入（`ui://a2ui/app.html`、`a2ui_action` 工具）。

### 官方与社区 Vue / Web 渲染器（代码已核实）
- `typescript/renderers/`：官方仅包含 `angular`、`lit`（`@a2ui/lit@0.17.3`）、`react`（`@a2ui/react@0.17.3`）、`markdown-it`，以及 `dart/`（Flutter）和 `swift/`（SwiftUI）；**无官方 Vue 渲染器**。
- `docs/site/src/content/docs/ecosystem/renderers.mdx:36,77,85`：官方生态文档列出社区 Vue 渲染器 `shawnwang15/a2ui-vue`（经 GitHub API 核实 `package.json` 版本 `1.0.0`，面向 A2UI 1.0，116 Stars，MIT），以及 `AgnosticUI`、`vercel-labs/json-render`。
- **推断（高置信度）**：由于 `@a2ui/lit` 输出标准 Web Components（Custom Elements），Vue 3 可通过 `compilerOptions.isCustomElement` 挂载 Lit 渲染器，但样式与双向表单事件桥接不如原生 Vue 渲染器顺手（未在 Vue 3 工程内做端到端实测，标记部分未验证）。

### 安全模型（代码已核实）
- 组件白名单 + Zod 载荷校验（`payload-validator.ts`）、树引用完整性检查（`integrity-checker.ts`）、媒体地址净化（`sanitize_media_url.ts`）、禁止远端调用 `@` 保留系统函数（`renderer_to_agent.json`）。
- MCP Apps 外部 HTML 嵌入通过 `@a2ui/sandbox` 同源外层中继与 CSP 白名单（`docs/site/src/content/docs/guides/mcp-apps-in-a2ui.mdx:32-118`）隔离。

## 2. 分模块技术栈（模块拆分）

| 模块 | 核心技术与实现 | 职责与源码位置 |
| --- | --- | --- |
| 智能体与生成端 | Python (`a2ui_agent`, `a2ui_adk`, `a2ui_a2a`) / TypeScript (`typescript/agents/a2ui_agent`) | 生成符合协议与目录 Schema 的流式消息 |
| 协议与目录规范 | JSON Schema Draft 2020-12 | `specification/v1_0/json/*.json`、`catalogs/basic/v1/catalog.json` |
| 传输与嵌入层 | JSONL / SSE / WebSocket、`@a2ui/embed` + `@modelcontextprotocol/sdk` | `specification/v1_0/docs/a2ui_protocol.md`、`typescript/embed/` |
| 消息处理器 | TypeScript、Zod | `typescript/core/web_core/src/processing/message-processor.ts` 及 `adapters/` |
| 状态与数据模型 | `@preact/signals-core` | `typescript/core/web_core/src/state/surface-group-model.ts`、`surface-model.ts`、`data-model.ts` |
| 校验与表达式引擎 | Zod、自研表达式解析器、URL 净化 | `validation/payload-validator.ts`、`integrity-checker.ts`、`expressions/expression_parser.ts`、`common/sanitize_media_url.ts` |
| 跨框架通用核心 | `@a2ui/web_core`、`@lit/context` | `resolution/`、`rpc/rpc-handler.ts`、`universal/` |
| 多端原生渲染器 | 官方：`@a2ui/react`、`@a2ui/lit`、`@a2ui/angular`、`dart/`、`swift/`；社区：`shawnwang15/a2ui-vue` | `typescript/renderers/`、`docs/site/src/content/docs/ecosystem/renderers.mdx` |
| 交互回传与安全沙箱 | `renderer_to_agent.json`、`@a2ui/sandbox` + CSP | `specification/v1_0/json/renderer_to_agent.json`、`guides/mcp-apps-in-a2ui.mdx` |

## 3. 未能核实的事项
- 未运行 `a2ui` 的全量单测与 e2e 测试。
- 未在真实移动端 H5（iOS Safari / 微信内置浏览器）中实测 `@a2ui/lit` 或 `shawnwang15/a2ui-vue` 的触控交互与包体积。
