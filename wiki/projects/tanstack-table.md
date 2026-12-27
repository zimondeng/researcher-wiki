# TanStack Table（表格）

- 仓库：https://github.com/TanStack/table
- 调研日期：2026-12-27
- 版本：核心 9.3.8 / React 适配 9.3.8
- 一句话摘要：无头表格引擎：核心负责行/列/排序/分页等模型，框架适配只做绑定，单元格长相由应用画。

## 架构分层
- 框架适配：在界面框架里创建表格实例
- 表格核心：列定义、状态与功能特性组合
- 行模型管道：基础行 → 过滤 → 排序 → 分页等
- 可选开发者工具：调试表格状态
- 状态存放：未发现数据库。排序/筛选/分页等状态在表格实例中；行数据数组由应用提供。

## 可视化报告
- [系统架构图](../assets/tanstack-table/architecture.png)
- [流程图](../assets/tanstack-table/flow.png)
- [时序图](../assets/tanstack-table/sequence.png)
- [分模块技术栈图](../assets/tanstack-table/tech-stack.png)

![系统架构图](../assets/tanstack-table/architecture.png)

![流程图](../assets/tanstack-table/flow.png)

![时序图](../assets/tanstack-table/sequence.png)

## 分模块技术栈

模块划分与[系统架构图](../assets/tanstack-table/architecture.png)一致。给人看的交付为技术栈图；文字拆分见[证据附录中的模块拆分](../evidence/tanstack-table.md)。

[分模块技术栈图](../assets/tanstack-table/tech-stack.png)

![分模块技术栈图](../assets/tanstack-table/tech-stack.png)


## 选型理由与可替代方案

| 选型 | 为什么这样选 | 可替代方案 | 值得借鉴 |
| --- | --- | --- | --- |
| 无头，而不是带界面的数据网格 | 导出的是模型与功能，不含单元格皮肤 | 带完整网格界面的方案 | 视觉与行为分离 |
| 核心 + 框架适配分层 | 核心不依赖 React；适配层再依赖核心 | 只发某一框架包 | 核心可测且可复用 |
| 用内部状态原语管理实例状态 | 核心依赖状态原语 | 把框架状态塞进核心 | 框架无关的状态 |

## 能力与限制
- 数据表/后台列表
- React 适配需 React 18+
- 完全无样式，需自写单元格与表头
- 核心可在非 React 使用

证据附录（默认不展示给用户）：[evidence/tanstack-table.md](../evidence/tanstack-table.md)
