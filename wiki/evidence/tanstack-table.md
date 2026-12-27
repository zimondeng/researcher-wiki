# 证据附录：TanStack Table（tanstack-table）

- 仓库：https://github.com/TanStack/table
- 调研日期：2026-12-27
- 提交：1c9b27536fba1a39c809392a47a0554dbcabbf9e
- 提交时间：2026-12-24T21:44:53-06:00
- 版本：@tanstack/table-core 9.3.8 / @tanstack/react-table 9.3.8
- 推文来源：https://x.com/awe0_io/status/2135953856253284813；未能公开读取正文（公开抓取遇到人机验证/拒绝），不编造原文；仅作选题来源。

## 竞品扫描
- AG Grid | https://github.com/ag-grid/ag-grid | 问题：功能完整的数据网格 | 理念：企业级表格，含 UI 与大量功能 | 同：大数据表格场景 | 异：TanStack Table 无头；AG Grid 带完整网格体验与商业许可选项
- MUI X Data Grid | https://github.com/mui/mui-x | 问题：Material UI 生态数据网格 | 理念：与 MUI 深度集成的表格 | 同：React 表格 | 异：强绑 MUI 视觉；TanStack 不绑 UI 库

## 源码考古结论
### 代码已核实
- 一句话：无头表格引擎：table-core 负责行/列/排序/分页等模型，React 等适配器只做框架绑定。
- 分层：@tanstack/table-core 功能插件式模型；行模型（core/sorted/filtered 等）；框架适配（react-table 等）；可选 devtools
- 入口：createTable 相关核心 API, useReactTable, getCoreRowModel 等
- 存储：未发现数据库。表格状态（排序、筛选、分页、选中）在 table 实例/适配器 store 中，数据数组由应用提供。
- 技术栈表与选型表见可视化 tables.md；具体文件引用见下方“关键源码位置”。

### 推断
- 选型「无头（headless）而不是带 UI 的数据网格」有明文或强源码依据：包描述与导出都是模型/feature，不含单元格皮肤（置信度：高）
- 选型「core + 框架适配分层」有明文或强源码依据：table-core 无 React peer；react-table 再依赖 core（置信度：高）
- 选型「用 @tanstack/store 管理实例状态」有明文或强源码依据：dependencies 含 store（置信度：高）

## 与原型bot相关的能力与限制
- 数据表/后台列表
- React 适配需 React >=18
- 完全无样式，需自写单元格与表头
- 核心可在非 React 使用

## 关键源码位置（核对用）
- packages/table-core/src/index.ts
- packages/table-core/package.json
- packages/react-table/src/index.tsx
- packages/react-table/package.json

## 未能核实
- 推文原文未能公开读取。
- 未做运行时打包体积实测；仅记录 package 依赖面。
- 未在浏览器中做无障碍审计，只记录源码体现出的 a11y 相关依赖/模式。

## 分模块技术栈（模块拆分）

> 本次自给人看的项目页移出。模块名已对齐系统架构图。本节省略完整源码证据细节；完整源码引用仍见本文件其余章节。

| 模块 | 用到的技术 | 作用 |
| --- | --- | --- |
| 应用 / 原型界面 | 调用方（非本库实现） | 提供行数据与单元格渲染 |
| 框架适配 | React 等框架适配；另有其他框架适配 | 在界面框架里创建表格实例 |
| 表格核心 | 无头表格核心 + 功能特性组合 | 列定义、状态与排序/筛选/分页等特性 |
| 行模型管道 | 基础行 → 过滤 → 排序 → 分页等管道 | 可组合的行变换 |
| 可选开发者工具 | 可选开发者工具 | 调试表格状态 |
| 状态存放 | 表格实例中的 UI 状态；行数据由应用提供；无数据库 | 排序/筛选/分页等 |

### 移出前项目页原表（归档，模块名可能未对齐架构图）

| 模块 | 用到的技术 | 作用 | 值得借鉴 |
| --- | --- | --- | --- |
| 核心 | 无头表格核心 + 内部状态原语 | 列、行模型、功能特性 | 与界面框架无关 |
| 功能特性 | 表头/行/列及排序、筛选、分页等模块 | 按功能组合 | 功能可组合 |
| 框架适配 | React 等适配 | 在框架中创建实例 | 渲染完全自管 |
| 其他框架 | Vue / Solid 等包 | 多框架复用核心 | 一套模型多端 |
| 存储 | 无数据库；状态在内存，数据在应用 | 表格界面状态 | 服务端数据需应用自接 |
