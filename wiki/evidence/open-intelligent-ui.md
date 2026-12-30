# Open Intelligent UI 证据附录

- 仓库：https://github.com/wzc520pyfm/open-intelligent-ui
- 本地克隆路径：`/workspace/genui-archeology/open-intelligent-ui`
- 核实提交：`a175c874743375c5f75e4182818557b971fd0f5a`
- 提交时间：`2026-12-30T11:01:50+08:00`（Asia/Shanghai）
- 调研日期：2026-12-29
- GitHub 元数据（2026-12-29 查询）：Stars `1740`，Forks `18`，License `MIT`，Tag `v0.5.0`，最近推送 `2026-12-30T03:01:50Z`，近 30 天提交 `3` 次（含 PR #65 移动端工具栏、#67 DESIGN.md 生成、#69 读写工具工作台脚手架）。

## 1. 核实结论与源码依据

### 定位与包结构（代码已核实）
- 根 `package.json`：版本 `0.5.0`，`engines.node >= 22`，monorepo 包含 `packages/core`、`packages/web`、`packages/vue`、`packages/react`、`packages/solid`、`packages/svelte`、`packages/open-intelligent-ui`、`packages/create-open-intelligent-ui`，以及 `apps/vue-demo`、`apps/web-demo`、`apps/playground` 等。
- `packages/core/package.json`：`@open-intelligent-ui/core@0.5.0`，仅依赖 `marked` 与 `yaml`，完全无前端框架依赖。

### 流式标记解析与自动修复（代码已核实）
- `packages/core/src/markup/scan.ts:36-45`：`ParseOptions.streaming?: boolean` 在流式到达时把未闭合元素保持打开，并暂存半截标签或表达式，不视为错误。
- `packages/core/src/markup/elements.ts:1-155`：定义 `PRIMITIVE_TAGS`（15 个布局/内容原语）、`DECLARATION_TAGS`（`state, derive, query, define, slot, style`）、`HTML_TAGS`、`SVG_TAGS`、`BLOCKED_TAGS`（16 个危险标签：`script, iframe, object, embed, meta, base, frame, frameset, applet, noscript, template, animate, animateTransform, animateMotion, set, foreignObject`）。
- `packages/core/src/check/check.ts` 与 `repair.ts`：执行标签、图标与属性规范检查及自动修复。
- `packages/core/src/design/design.ts` 与 `css.ts` / `variables.ts`：解析 `DESIGN.md` 并输出 CSS 变量与明暗主题样式。

### 安全表达式引擎与防护（代码已核实）
- `packages/core/src/expr/evaluate.ts:5-38`：自研 AST 解释器，硬编码限制 `MAX_STEPS = 200_000`、`MAX_DEPTH = 96`、`MAX_STRING = 200_000`、`MAX_ARRAY = 100_000`；`FORBIDDEN_KEYS = new Set(["__proto__", "constructor", "prototype"])`；通过 `WeakSet` `callables` 与 `registerCallable` 控制可调用函数白名单；`createNamespace` 使用 `Object.create(null)` + `Object.freeze`。
- `packages/web/test/safety.test.ts` 与 `render.test.ts`：核实测试覆盖了 `javascript:` / `data:text/html` 链接拦截、`innerHTML/outerHTML/v-html/srcdoc` 属性注入拦截以及宿主 `allowUrl` 白名单过滤。

### 运行时画布与交互回传（代码已核实）
- `packages/core/src/runtime/surface.ts:11-56`：
  - `SurfaceAction` 联合类型定义 4 类宿主动作：`{ type: "send", text, data?, state }`、`{ type: "open", url }`、`{ type: "copy", text }`、`{ type: "toast", message, tone? }`。
  - `ToolEvent` 明确区分 `kind: "read"`（由 `<query>` 触发）与 `kind: "write"`（由事件处理器 `call()` 触发）。
  - `SurfaceOptions` 暴露 `tools`、`callTool`、`onAction`、`onTool`、`onWarning`、`storage` 等宿主钩子。

### Vue 3 与 Web 渲染器（代码已核实）
- `packages/vue/package.json`：`@open-intelligent-ui/vue@0.5.0`，依赖 `@lucide/vue` 与 `@open-intelligent-ui/core`，`peerDependencies` 为 `vue >= 3.5`、`@ui-sdk/core@^0.1.0-beta.13`、`@ui-sdk/vue@^0.1.0-beta.13`。
- `packages/vue/src/IntelligentUI.ts:44-90`：导出 Vue 3 组件 `IntelligentUI`（支持 `source`、`streaming`、`design`、`scheme`、`components`、`library`、`tools`、`callTool` 等 props）及 `IntelligentUIHandle`（`getState/setState/reset/refetch/surface`）。
- `packages/web/src/element.ts:46-66`：导出 `<intelligent-ui>` 自定义元素（Light DOM 渲染），支持属性与自定义事件（`action/tool/warning/diagnostics/statechange`）。
- `apps/vue-demo/src/App.vue`：完整的 Vue 3 演示应用，演示流式回放、主题切换、事件监听与工具调用。

## 2. 分模块技术栈（模块拆分）

| 模块 | 核心技术与实现 | 职责与源码位置 |
| --- | --- | --- |
| 智能体与提示词层 | TypeScript 提示词生成器 | `packages/core/src/prompt/`（`prompt.ts`, `guide.ts`, `recipes.ts`, `ui-sdk-catalog.generated.ts`） |
| 设计规范层 | `yaml`、CSS 变量生成 | `packages/core/src/design/`（`design.ts`, `css.ts`, `variables.ts`, `color.ts`） |
| 流式标记解析器 | 纯 TS 扫描器、`marked` | `packages/core/src/markup/`（`scan.ts`, `elements.ts`, `ast.ts`, `markdown.ts`） |
| 校验与自动修复层 | 规范校验器、图标白名单 | `packages/core/src/check/`（`check.ts`, `repair.ts`, `specs.ts`, `icons.generated.ts`） |
| 安全表达式引擎 | 自研词法/语法/求值器 | `packages/core/src/expr/`（`tokenizer.ts`, `parser.ts`, `evaluate.ts`, `builtins.ts`） |
| 运行时画布引擎 | 纯 TS 状态与查询引擎 | `packages/core/src/runtime/surface.ts` |
| 跨框架渲染层 | `@open-intelligent-ui/vue`（Vue 3.5+ + `@ui-sdk/vue`）、`web`、`react`、`solid`、`svelte`、ECharts / G2 | `packages/vue/src/`、`packages/web/src/`、`packages/core/src/charts/` |
| 宿主应用与工具桥 | `onAction` / `tools` / `callTool` / `allowUrl` | `packages/core/src/runtime/surface.ts`、`packages/vue/src/IntelligentUI.ts` |

## 3. 未能核实的事项
- `@ui-sdk/vue` 当前处于 `0.1.0-beta.13`，未在手机端浏览器实测其触控体验、键盘弹起适配及打包体积。
- 未运行仓库全量 Vitest 单测与 Playwright 测试。
