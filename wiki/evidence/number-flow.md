# 证据附录：Number Flow（number-flow）

- 仓库：https://github.com/barvian/number-flow
- 调研日期：2026-12-27
- 提交：41c1be83b2180b28a4e56c42a8fea37f4cdaad63
- 提交时间：2026-12-26T07:53:28-08:00
- 版本：number-flow 0.6.2 / @number-flow/react 0.6.2
- 推文来源：https://x.com/awe0_io/status/2135953856253284813；未能公开读取正文（公开抓取遇到人机验证/拒绝），不编造原文；仅作选题来源。

## 竞品扫描
- odometer | https://github.com/HubSpot/odometer | 问题：数字翻滚动画 | 理念：里程表式数字过渡 | 同：数字变化动效 | 异：Number Flow 更强调格式化与现代组件封装
- react-countup | https://github.com/glennreyes/react-countup | 问题：React 数字递增动画 | 理念：计数到目标值 | 同：数字动画 | 异：countup 偏计数；Number Flow 偏格式化过渡

## 源码考古结论
### 代码已核实
- 一句话：以 Web Component 为核心的数字过渡与格式化组件，并提供 React/Vue 等封装。
- 分层：number-flow 核心（自定义元素）；Intl.NumberFormat 格式化；过渡动画引擎；框架封装（React/Vue）
- 入口：NumberFlow 自定义元素, @number-flow/react 组件
- 存储：未发现数据库。显示值在元素属性/属性更新事件中。
- 技术栈表与选型表见可视化 tables.md；具体文件引用见下方“关键源码位置”。

### 推断
- 选型「Web Component 为核心，框架只做薄封装」有明文或强源码依据：packages/number-flow 导出自定义元素；react 包依赖 number-flow（置信度：高）
- 选型「Intl.NumberFormat 而不是自研格式化」有明文或强源码依据：formatter 围绕 NumberFormat（置信度：高）
- 选型「运行时几乎只有 esm-env」有明文或强源码依据：dependencies 仅 esm-env（置信度：高）

## 与原型bot相关的能力与限制
- 仪表盘数字动效
- 核心可不绑 React；React 封装需 React 18+
- 展示型，无数据存储

## 关键源码位置（核对用）
- packages/number-flow/src/index.ts
- packages/number-flow/src/formatter.ts
- packages/number-flow/src/lite.ts
- packages/react/package.json

## 未能核实
- 推文原文未能公开读取。
- 未做运行时打包体积实测；仅记录 package 依赖面。
- 未在浏览器中做无障碍审计，只记录源码体现出的 a11y 相关依赖/模式。

## 分模块技术栈（模块拆分）

> 本次自给人看的项目页移出。模块名已对齐系统架构图。本节省略完整源码证据细节；完整源码引用仍见本文件其余章节。

| 模块 | 用到的技术 | 作用 |
| --- | --- | --- |
| 应用 / 原型界面 | 调用方（非本库实现） | 更新要展示的数值 |
| 框架封装层 | React / Vue 等框架封装 | 把属性同步到核心元素 |
| 数字核心元素 | 网页自定义元素（Web Component） | 承载显示与动画 |
| 本地化格式化 | 浏览器 Intl 数字格式化 | 拆出各位数字 |
| 位级过渡动画 | 自研位级过渡 | 旧值到新值滚动/切换 |
| 状态存放 | 元素属性与更新过程；无数据库 | 当前显示值 |

### 移出前项目页原表（归档，模块名可能未对齐架构图）

| 模块 | 用到的技术 | 作用 | 值得借鉴 |
| --- | --- | --- | --- |
| 核心 | 网页自定义元素 + 环境探测小依赖 | 数字格式化与滚动过渡 | 框架无关的核心 |
| 格式化 | 浏览器本地化数字格式化 | 本地化数字样式 | 复用平台能力 |
| 框架层 | React / Vue 等封装 | 在框架里当组件用 | 核心与框架解耦 |
| 存储 | 元素属性/组件属性，无数据库 | 展示态 | 纯展示组件 |
