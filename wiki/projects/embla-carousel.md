# Embla Carousel（轮播图）

- 仓库：https://github.com/davidjerleke/embla-carousel
- 调研日期：2026-12-27
- 版本：9.0.0-rc04
- 一句话摘要：轻量轮播引擎：无框架核心负责拖拽与滚动，再通过 React 等适配器接入。

## 架构分层
- 框架适配层：把页面节点与选项交给核心
- 轮播入口：创建实例、销毁与重初始化
- 滚动引擎：拖拽、对齐、循环、进度与选中格
- 可选插件：自动播放等能力按需挂上
- 状态存放：未发现数据库。滚动位置与选中格在引擎内存中，并作用于页面位移。

## 可视化报告
- [系统架构图](../assets/embla-carousel/architecture.png)
- [流程图](../assets/embla-carousel/flow.png)
- [时序图](../assets/embla-carousel/sequence.png)
- [分模块技术栈图](../assets/embla-carousel/tech-stack.png)

![系统架构图](../assets/embla-carousel/architecture.png)

![流程图](../assets/embla-carousel/flow.png)

![时序图](../assets/embla-carousel/sequence.png)

## 分模块技术栈

模块划分与[系统架构图](../assets/embla-carousel/architecture.png)一致。给人看的交付为技术栈图；文字拆分见[证据附录中的模块拆分](../evidence/embla-carousel.md)。

[分模块技术栈图](../assets/embla-carousel/tech-stack.png)

![分模块技术栈图](../assets/embla-carousel/tech-stack.png)


## 选型理由与可替代方案

| 选型 | 为什么这样选 | 可替代方案 | 值得借鉴 |
| --- | --- | --- | --- |
| 无依赖核心 + 框架适配 | 核心无依赖；框架包装另附 | 大而全、绑框架更紧的轮播 | 核心可多框架复用 |
| 插件分包 | 独立插件包 | 单体轮播库 | 按需安装 |
| 自研拖拽/滚动，而不是只靠系统吸附滚动 | 引擎含拖拽与滚动体 | 纯 CSS 吸附；其他轻量滑块 | 手势与接口可控 |

## 能力与限制
- 图片/内容轮播
- 核心可无 React；React 适配需 React
- 无样式皮肤，需自写布局
- 当前版本为预发布候选

证据附录（默认不展示给用户）：[evidence/embla-carousel.md](../evidence/embla-carousel.md)
