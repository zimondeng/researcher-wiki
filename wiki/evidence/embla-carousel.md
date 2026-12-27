# 证据附录：Embla Carousel（embla-carousel）

- 仓库：https://github.com/davidjerleke/embla-carousel
- 调研日期：2026-12-27
- 提交：c543bb7d557d5b5ddc4d781e8d3f3d4785e602bd
- 提交时间：2026-12-25T09:54:40+01:00
- 版本：9.0.0-rc04
- 推文来源：https://x.com/awe0_io/status/2135953856253284813；未能公开读取正文（公开抓取遇到人机验证/拒绝），不编造原文；仅作选题来源。

## 竞品扫描
- Swiper | https://github.com/nolimits4web/swiper | 问题：功能丰富的轮播/滑块 | 理念：开箱模块很多的滑动组件 | 同：轮播与手势 | 异：Embla 更轻、更偏无头引擎
- keen-slider | https://github.com/rcbyr/keen-slider | 问题：轻量触摸滑块 | 理念：高性能、库体积小 | 同：轻量轮播 | 异：都偏轻量；选型看 API 与插件生态

## 源码考古结论
### 代码已核实
- 一句话：轻量轮播引擎：无框架核心负责拖拽与滚动，再通过 React 等适配器接入。
- 分层：EmblaCarousel 入口；Engine 滚动/拖拽内核；插件系统；框架适配（react 等）
- 入口：EmblaCarousel(), useEmblaCarousel, plugins
- 存储：未发现数据库。滚动位置与选中 snap 在 Engine 内存状态中，作用于 DOM transform。
- 技术栈表与选型表见可视化 tables.md；具体文件引用见下方“关键源码位置”。

### 推断
- 选型「无依赖的原生核心 + 框架适配」有明文或强源码依据：embla-carousel 无 dependencies；react 包另附（置信度：高）
- 选型「插件分包而不是全打进核心」有明文或强源码依据：独立 plugin packages（置信度：高）
- 选型「自研拖拽/滚动物理，而不是 CSS scroll-snap 唯一方案」有明文或强源码依据：Engine 含 DragHandler/ScrollBody/Animations（置信度：高）

## 与原型bot相关的能力与限制
- 图片/内容轮播
- 核心可无 React；React 适配需 React
- 无样式皮肤，需自写布局 CSS
- 当前调研提交对应 9.0.0-rc04

## 关键源码位置（核对用）
- packages/embla-carousel/src/components/EmblaCarousel.ts
- packages/embla-carousel/src/components/Engine.ts
- packages/embla-carousel-react/src/components/useEmblaCarousel.ts
- packages/embla-carousel/package.json

## 未能核实
- 推文原文未能公开读取。
- 未做运行时打包体积实测；仅记录 package 依赖面。
- 未在浏览器中做无障碍审计，只记录源码体现出的 a11y 相关依赖/模式。
- 当前锁定版本为 9.0.0-rc04（预发布候选），稳定版号需对照正式 release。

## 分模块技术栈（模块拆分）

> 本次自给人看的项目页移出。模块名已对齐系统架构图。本节省略完整源码证据细节；完整源码引用仍见本文件其余章节。

| 模块 | 用到的技术 | 作用 |
| --- | --- | --- |
| 应用 / 原型界面 | 调用方（非本库实现） | 提供轮播 DOM 结构与选项 |
| 框架适配层 | React 等框架适配器 | 把页面节点与选项交给核心 |
| 轮播入口 | 引擎入口（创建 / 销毁 / 重初始化） | 管理实例生命周期 |
| 滚动引擎 | 无框架核心引擎 | 拖拽、对齐、循环、进度与选中格 |
| 可选插件 | 自动播放等插件分包 | 按需挂载能力 |
| 状态存放 | 引擎内存中的滚动位置与选中格；无数据库 | 作用于页面位移 |

### 移出前项目页原表（归档，模块名可能未对齐架构图）

| 模块 | 用到的技术 | 作用 | 值得借鉴 |
| --- | --- | --- | --- |
| 核心引擎 | 纯 TypeScript，无运行时依赖 | 拖拽、对齐、循环、进度 | 与框架解耦 |
| 引擎模块 | 拖拽、滚动体、动画、插件管理等 | 拆分滚动职责 | 内核可测、可扩展 |
| 插件 | 自动播放等独立包 | 按需增强 | 核心保持精简 |
| 框架适配 | React 等适配包 | 用钩子接入框架 | 界面仍由用户渲染 |
| 存储 | 引擎内存 + 页面位移，无数据库 | 轮播瞬时状态 | 不持久化滑动位置 |
