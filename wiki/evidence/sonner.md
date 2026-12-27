# 证据附录：Sonner（sonner）

- 仓库：https://github.com/emilkowalski/sonner
- 调研日期：2026-12-27
- 提交：0d32cb4cdab9bba16d373bd2b73450c1ae4a321b
- 提交时间：2026-12-21T15:51:35+01:00
- 版本：2.0.8
- 推文来源：https://x.com/awe0_io/status/2135953856253284813；未能公开读取正文（公开抓取遇到人机验证/拒绝），不编造原文；仅作选题来源。

## 竞品扫描
- react-hot-toast | https://github.com/timolins/react-hot-toast | 问题：React Toast 提示 | 理念：轻量、热更新友好的 toast | 同：命令式 toast() + 渲染器 | 异：Sonner 更强调默认观感和堆叠交互
- react-toastify | https://github.com/fkhadra/react-toastify | 问题：功能丰富的 React Toast | 理念：可配置的通知系统 | 同：容器组件 + API | 异：Sonner 依赖更少、默认更意见化

## 源码考古结论
### 代码已核实
- 一句话：面向 React 的意见化 Toast（临时消息提示）组件：任意处调用 toast()，由 Toaster 统一渲染。
- 分层：应用调用 toast()；状态中心 Observer/ToastState（内存）；Toaster 订阅并渲染列表；自带 CSS 样式与交互动画
- 入口：toast, Toaster, useSonner
- 存储：未发现数据库。活跃 toast 与历史保存在模块级 Observer 内存里；历史上限 100。
- 技术栈表与选型表见可视化 tables.md；具体文件引用见下方“关键源码位置”。

### 推断
- 选型「自研 Observer，而不是 Redux/Zustand」：源码用模块级 Observer + subscribe；无外部状态依赖。更可能是为了任意处调用且零依赖（置信度：中）
- 选型「意见化默认样式 + 可选 unstyled」：导出 styles.css，类型里有 unstyled。更可能是兼顾开箱即用与可定制（置信度：中）
- 选型「做成 React 库而非命令式 DOM 插件」有明文或强源码依据：peer 依赖 React；Toaster 是 React 组件（置信度：高）

## 与原型bot相关的能力与限制
- React Toast 提示能力
- 依赖 React 18+
- 自带样式也可去样式
- 状态仅在内存，刷新即失
- 无障碍相关能力需结合实际页面再验

## 关键源码位置（核对用）
- sonner/src/index.tsx (Toaster, toast list)
- sonner/src/state.ts (Observer/ToastState)
- sonner/src/types.ts
- sonner/src/styles.css
- sonner/package.json

## 未能核实
- 推文原文未能公开读取。
- 未做运行时打包体积实测；仅记录 package 依赖面。
- 未在浏览器中做无障碍审计，只记录源码体现出的 a11y 相关依赖/模式。
