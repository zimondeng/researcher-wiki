# 证据附录：cmdk（cmdk）

- 仓库：https://github.com/pacocoursey/cmdk
- 调研日期：2026-12-27
- 提交：dd2250ed608443e8f32bafc5fa2d1d07a3746aa3
- 提交时间：2025-10-28T21:13:58-07:00
- 版本：1.1.1
- 推文来源：https://x.com/awe0_io/status/2135953856253284813；未能公开读取正文（公开抓取遇到人机验证/拒绝），不编造原文；仅作选题来源。

## 竞品扫描
- kbar | https://github.com/timc1/kbar | 问题：React 命令面板 | 理念：注册 actions 的命令菜单 | 同：键盘驱动命令入口 | 异：cmdk 更强调组合式子组件与 DOM 权威
- Downshift | https://github.com/downshift-js/downshift | 问题：无样式自动完成/选择 | 理念：prop getters 构建可访问选择控件 | 同：筛选列表交互 | 异：Downshift 更通用，不是命令面板专用

## 源码考古结论
### 代码已核实
- 一句话：React 命令面板（Command Palette）组件，用组合式子组件渲染可筛选的命令列表。
- 分层：Command 根组件与 Context；Input / List / Item / Group 等子组件；commandScore 模糊匹配；可选 Radix Dialog 包裹
- 入口：Command, Command.Input, Command.List, Command.Item, useCommandState
- 存储：未发现数据库。筛选与选中状态在 React Context/组件状态中。
- 技术栈表与选型表见可视化 tables.md；具体文件引用见下方“关键源码位置”。

### 推断
- 选型「组合式子组件，而不是 items 数组 API」有明文或强源码依据：ARCHITECTURE.md 与源码都按 Item 自注册到 DOM。作者明确拒绝 Children 遍历和 render prop 作为主路径（置信度：高）
- 选型「依赖 Radix Primitive/Dialog」有明文或强源码依据：package.json 依赖 @radix-ui/*（置信度：高）
- 选型「自研 commandScore，而不是 Fuse.js」有明文或强源码依据：源码内嵌 command-score.ts（置信度：高）

## 与原型bot相关的能力与限制
- 命令面板 / 快速搜索 UI
- 依赖 React 与 Radix 相关包
- 无样式，需自行设计
- 适合产品内快捷操作入口

## 关键源码位置（核对用）
- cmdk/cmdk/src/index.tsx
- cmdk/cmdk/src/command-score.ts
- cmdk/ARCHITECTURE.md
- cmdk/cmdk/package.json

## 未能核实
- 推文原文未能公开读取。
- 未做运行时打包体积实测；仅记录 package 依赖面。
- 未在浏览器中做无障碍审计，只记录源码体现出的 a11y 相关依赖/模式。
