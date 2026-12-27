# Sonner（消息弹窗）

- 仓库：https://github.com/emilkowalski/sonner
- 调研日期：2026-12-27
- 版本：2.0.8
- 一句话摘要：面向 React（一种界面库）的意见化临时消息提示组件：应用任意处发起提示，由统一渲染出口集中显示。

## 架构分层
- 应用发起提示：任意业务代码请求显示一条临时消息
- 内存状态中心：发布订阅保存活跃提示与有限历史，无数据库
- 统一渲染出口：订阅状态变化，维护可见列表与堆叠
- 样式与交互动画：自带样式；可滑动关闭、自动消失
- 状态存放：未发现数据库。活跃提示与历史保存在模块级内存状态里；历史上限约 100 条。

## 可视化报告
- [系统架构图](../assets/sonner/architecture.png)
- [流程图](../assets/sonner/flow.png)
- [时序图](../assets/sonner/sequence.png)
- [分模块技术栈图](../assets/sonner/tech-stack.png)

![系统架构图](../assets/sonner/architecture.png)

![流程图](../assets/sonner/flow.png)

![时序图](../assets/sonner/sequence.png)

## 分模块技术栈

模块划分与[系统架构图](../assets/sonner/architecture.png)一致。给人看的交付为技术栈图；文字拆分见[证据附录中的模块拆分](../evidence/sonner.md)。

[分模块技术栈图](../assets/sonner/tech-stack.png)

![分模块技术栈图](../assets/sonner/tech-stack.png)


## 选型理由与可替代方案

| 选型 | 为什么这样选 | 可替代方案 | 值得借鉴 |
| --- | --- | --- | --- |
| 自研发布订阅，而不是大型状态库 | 源码是模块级观察者；无外部状态依赖。更可能是为了任意处发起且零依赖 | Redux、Zustand 等全局状态库 | 临时 UI 状态用轻量发布订阅即可 |
| 意见化默认样式 + 可选无样式 | 随包提供样式，类型支持去样式。更可能是兼顾开箱即用与可定制 | 完全无样式；或强依赖 CSS-in-JS | 默认好看，需要时再去样式 |
| 做成 React 库而非命令式 DOM 插件 | 同级依赖 React；渲染出口是 React 组件 | 不依赖框架的纯 DOM 提示库 | 与 React 应用生命周期对齐 |

## 能力与限制
- 可用于原型里的临时成功/失败提示
- 依赖 React 18+
- 自带样式也可去样式
- 状态仅在内存，刷新即失
- 无障碍表现需结合实际页面再验

证据附录（默认不展示给用户）：[evidence/sonner.md](../evidence/sonner.md)
