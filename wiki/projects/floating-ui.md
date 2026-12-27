# Floating UI（气泡提示定位）

- 仓库：https://github.com/floating-ui/floating-ui
- 调研日期：2026-12-27
- 版本：核心 1.8.1 / 网页层 1.8.1 / React 层 0.27.20
- 一句话摘要：浮层定位库：计算气泡/弹出层相对参考元素的坐标，用中间件处理翻转、平移、箭头等。

## 架构分层
- 交互绑定层：打开/关闭、焦点与点外面关闭等交互
- 网页平台层：读取元素矩形、滚动裁剪与自动重算
- 纯计算核心：根据方位算出候选坐标
- 中间件管道（可插拔的定位策略）：偏移、翻转、平移、限高、箭头等
- 状态存放：未发现数据库。坐标是每次计算的返回值；网页层可在滚动/缩放时自动重算。

## 可视化报告
- [系统架构图](../assets/floating-ui/architecture.png)
- [流程图](../assets/floating-ui/flow.png)
- [时序图](../assets/floating-ui/sequence.png)
- [分模块技术栈图](../assets/floating-ui/tech-stack.png)

![系统架构图](../assets/floating-ui/architecture.png)

![流程图](../assets/floating-ui/flow.png)

![时序图](../assets/floating-ui/sequence.png)

## 分模块技术栈

模块划分与[系统架构图](../assets/floating-ui/architecture.png)一致。给人看的交付为技术栈图；文字拆分见[证据附录中的模块拆分](../evidence/floating-ui.md)。

[分模块技术栈图](../assets/floating-ui/tech-stack.png)

![分模块技术栈图](../assets/floating-ui/tech-stack.png)


## 选型理由与可替代方案

| 选型 | 为什么这样选 | 可替代方案 | 值得借鉴 |
| --- | --- | --- | --- |
| 核心 / 网页 / 交互分层 | 依赖方向从交互到网页再到核心 | 单一仅浏览器包 | 计算可复用 |
| 中间件管道，而不是写死策略 | 计算循环执行中间件，可重置 | 固定翻转逻辑的定位器 | 按场景组合策略 |
| 定位内核与完整气泡产品拆开 | 本身不提供气泡皮肤 | 开箱即用的完整提示组件 | 皮肤留给设计系统 |

## 能力与限制
- 气泡/弹出层/下拉定位
- 纯网页可用核心+网页层；React 交互另需 React
- 本身不提供气泡皮肤
- 适合做原型里的浮层底座

证据附录（默认不展示给用户）：[evidence/floating-ui.md](../evidence/floating-ui.md)
