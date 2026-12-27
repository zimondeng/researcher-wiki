# 证据附录：dnd kit（dnd-kit）

- 仓库：https://github.com/clauderic/dnd-kit
- 调研日期：2026-12-27
- 提交：5fb553acf8c1b76812db82f595290903ebd56508
- 提交时间：2026-12-18T18:38:22-05:00
- 版本：@dnd-kit/react 0.5.4（同期 abstract/dom/collision/geometry/state 0.5.4）
- 推文来源：https://x.com/awe0_io/status/2135953856253284813；未能公开读取正文（公开抓取遇到人机验证/拒绝），不编造原文；仅作选题来源。

## 竞品扫描
- Pragmatic drag and drop | https://github.com/atlassian/pragmatic-drag-and-drop | 问题：跨技术栈拖拽 | 理念：快速、可组合、不绑单一 UI 框架 | 同：底层拖拽原语 | 异：dnd-kit 本仓库更突出 React 绑定与 sortable 包结构
- SortableJS | https://github.com/SortableJS/Sortable | 问题：列表重排 | 理念：DOM 列表拖拽排序 | 同：排序场景 | 异：SortableJS 更偏直接操作 DOM；dnd-kit 分层更细

## 源码考古结论
### 代码已核实
- 一句话：模块化拖拽工具包：抽象管理器 + DOM 实现 + React/其他框架绑定，用于拖拽与排序。
- 分层：@dnd-kit/abstract 拖拽生命周期与实体；@dnd-kit/geometry / collision 几何与碰撞；@dnd-kit/dom DOM 传感器与可拖/可放；@dnd-kit/react 等框架层
- 入口：@dnd-kit/react 的核心导出, sortable 子路径, hooks 子路径
- 存储：未发现数据库。拖拽会话状态在管理器/状态包内存中；排序结果通常回写到应用自己的数据。
- 技术栈表与选型表见可视化 tables.md；具体文件引用见下方“关键源码位置”。

### 推断
- 选型「抽象/DOM/框架分层，而不是单一 React 包」有明文或强源码依据：packages 拆成 abstract、dom、react 等；react 依赖 dom/abstract（置信度：高）
- 选型「碰撞与几何独立成包」有明文或强源码依据：collision/geometry 独立版本（置信度：高）
- 选型「用 TLA+ 描述关键生命周期」有明文或强源码依据：abstract 的 test:model 脚本调用 TLA 模型（置信度：高）

## 与原型bot相关的能力与限制
- 看板/列表拖拽排序
- React 包需 React 18+
- 无样式，需自绘拖拽预览
- 注意：当前主线是 @dnd-kit/* 0.5.x 新架构，不是旧的 @dnd-kit/core 文档假设

## 关键源码位置（核对用）
- packages/abstract/package.json
- packages/abstract/src/core/**
- packages/dom/src/core/**
- packages/react/src/core/**
- packages/react/package.json

## 未能核实
- 推文原文未能公开读取。
- 未做运行时打包体积实测；仅记录 package 依赖面。
- 未在浏览器中做无障碍审计，只记录源码体现出的 a11y 相关依赖/模式。

## 分模块技术栈（模块拆分）

> 本次自给人看的项目页移出。模块名已对齐系统架构图。本节省略完整源码证据细节；完整源码引用仍见本文件其余章节。

| 模块 | 用到的技术 | 作用 |
| --- | --- | --- |
| 应用 / 原型界面 | 调用方（非本库实现） | 声明可拖可放项，接收排序结果 |
| 框架绑定 | React 绑定包 | 在界面里声明可拖、可放与排序项 |
| 页面层 | 指针传感器、页面几何与可拖可放实体 | 把指针事件落到页面坐标 |
| 几何与碰撞 | 几何与碰撞检测包 | 计算形状、距离与碰撞结果 |
| 抽象管理器 | 抽象拖拽生命周期管理器 | 驱动拖拽生命周期与实体注册 |
| 状态存放 | 管理器内存会话；结果回写应用列表；无数据库 | 拖拽会话状态 |

### 移出前项目页原表（归档，模块名可能未对齐架构图）

| 模块 | 用到的技术 | 作用 | 值得借鉴 |
| --- | --- | --- | --- |
| 抽象层 | 拖拽生命周期与实体注册 | 与渲染框架无关的会话模型 | 同一套模型可接多框架 |
| 几何与碰撞 | 形状、距离、碰撞策略 | 独立算法包 | 算法可单测 |
| 页面层 | 指针传感器与页面实体 | 接到真实页面 | 把抽象变成可拖可放 |
| 框架绑定 | React 等绑定与排序辅助 | 应用侧接入点 | 无样式，预览自绘 |
| 形式化辅助 | 关键生命周期有模型检查脚本 | 辅助校验复杂时序 | 不只靠单元测试 |
| 存储 | 内存会话；业务列表在应用侧 | 拖拽过程 | 库不替你持久化 |
