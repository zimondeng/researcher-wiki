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
