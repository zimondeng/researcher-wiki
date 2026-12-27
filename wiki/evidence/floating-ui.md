# 证据附录：Floating UI（floating-ui）

- 仓库：https://github.com/floating-ui/floating-ui
- 调研日期：2026-12-27
- 提交：267c995f139f2beabf9d38a2e3c5fa2f02ddaddd
- 提交时间：2026-12-27T19:44:23+11:00
- 版本：@floating-ui/core 1.8.1 / @floating-ui/dom 1.8.1 / @floating-ui/react 0.27.20
- 推文来源：https://x.com/awe0_io/status/2135953856253284813；未能公开读取正文（公开抓取遇到人机验证/拒绝），不编造原文；仅作选题来源。

## 竞品扫描
- Popper | https://github.com/popperjs/popper-core | 问题：浮层定位 | 理念：经典 popper 定位引擎 | 同：算浮层坐标 | 异：Floating UI 是其后续演进方向，middleware API 不同
- Tippy.js | https://github.com/atomiks/tippyjs | 问题：Tooltip 组件 | 理念：开箱即用的 tip/popover（历史上基于 Popper） | 同：气泡场景 | 异：Tippy 更偏完整 tooltip 产品；Floating UI 更偏定位与头less 交互原语

## 源码考古结论
### 代码已核实
- 一句话：浮层定位库：计算 tooltip/popover 等相对参考元素的坐标，通过 middleware 处理翻转、平移、箭头等。
- 分层：@floating-ui/core 纯计算与 middleware；@floating-ui/dom 浏览器 platform + autoUpdate；@floating-ui/react 交互 hooks；utils
- 入口：computePosition, autoUpdate, offset/flip/shift/size/arrow 等 middleware, React hooks（useFloating 等）
- 存储：未发现数据库。坐标结果是计算返回值；DOM 层可随滚动/缩放 autoUpdate。
- 技术栈表与选型表见可视化 tables.md；具体文件引用见下方“关键源码位置”。

### 推断
- 选型「core/dom/react 分层」有明文或强源码依据：包结构与依赖方向：react → react-dom/utils，dom → core（置信度：高）
- 选型「middleware 管道，而不是写死策略」有明文或强源码依据：computePosition 循环执行 middleware，可 reset（置信度：高）
- 选型「从 Popper 演进到 Floating UI 的定位模型」有明文或强源码依据：文档/迁移语境与包定位一致；源码是 computePosition+middleware（置信度：高）

## 与原型bot相关的能力与限制
- Tooltip/Popover/Dropdown 定位
- 纯 DOM 可用 core+dom；React 交互需 React 17+
- 本身不提供气泡皮肤
- 适合做原型里的浮层底座

## 关键源码位置（核对用）
- packages/core/src/computePosition.ts
- packages/core/src/middleware/*
- packages/dom/src/index.ts
- packages/react/src/index.ts

## 未能核实
- 推文原文未能公开读取。
- 未做运行时打包体积实测；仅记录 package 依赖面。
- 未在浏览器中做无障碍审计，只记录源码体现出的 a11y 相关依赖/模式。

## 分模块技术栈（模块拆分）

> 本次自给人看的项目页移出。模块名已对齐系统架构图。本节省略完整源码证据细节；完整源码引用仍见本文件其余章节。

| 模块 | 用到的技术 | 作用 |
| --- | --- | --- |
| 应用 / 原型界面 | 调用方（非本库实现） | 提供参考元素与浮层节点 |
| 交互绑定层 | React 交互层（打开/关闭、焦点、点外面关闭） | 管理浮层交互 |
| 网页平台层 | DOM 平台适配 | 读取元素矩形、滚动裁剪与自动重算 |
| 纯计算核心 | 纯坐标计算核心 | 根据方位算出候选坐标 |
| 中间件管道（可插拔的定位策略） | 偏移、翻转、平移、限高、箭头等中间件 | 可插拔定位策略 |
| 状态存放 | 坐标是每次计算的返回值；无数据库 | 可在滚动/缩放时自动重算 |

### 移出前项目页原表（归档，模块名可能未对齐架构图）

| 模块 | 用到的技术 | 作用 | 值得借鉴 |
| --- | --- | --- | --- |
| 核心计算 | 平台无关坐标计算 | 按方位与中间件算位置 | 可在非网页平台复用 |
| 中间件 | 偏移、翻转、平移、尺寸、隐藏、箭头等 | 翻转到可见区、避让、箭头对齐 | 定位策略可组合 |
| 网页平台 | 读矩形、溢出、自动更新 | 接到浏览器布局 | 滚动/缩放时重算 |
| React 交互 | 交互钩子与焦点辅助 | 浮层打开关闭与解散 | 定位与交互可分开选 |
| 存储 | 无；每次计算产出坐标 | 瞬时定位 | 不持久化 |
