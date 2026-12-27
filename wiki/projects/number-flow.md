# Number Flow（数字滚动）

- 仓库：https://github.com/barvian/number-flow
- 调研日期：2026-12-27
- 版本：number-flow 0.6.2 / React 封装 0.6.2
- 一句话摘要：以网页自定义元素为核心的数字过渡与格式化组件，并提供 React / Vue 等封装。

## 架构分层
- 框架封装层：把属性同步到核心元素
- 数字核心元素：网页自定义元素承载显示与动画
- 本地化格式化：用浏览器数字格式化能力拆出各位
- 位级过渡动画：旧值到新值做滚动/切换过渡
- 状态存放：未发现数据库。显示值在元素属性与更新过程中。

## 可视化报告
- [系统架构图](../assets/number-flow/architecture.png)
- [流程图](../assets/number-flow/flow.png)
- [时序图](../assets/number-flow/sequence.png)
- [分模块技术栈图](../assets/number-flow/tech-stack.png)

![系统架构图](../assets/number-flow/architecture.png)

![流程图](../assets/number-flow/flow.png)

![时序图](../assets/number-flow/sequence.png)

## 分模块技术栈

模块划分与[系统架构图](../assets/number-flow/architecture.png)一致。给人看的交付为技术栈图；文字拆分见[证据附录中的模块拆分](../evidence/number-flow.md)。

[分模块技术栈图](../assets/number-flow/tech-stack.png)

![分模块技术栈图](../assets/number-flow/tech-stack.png)


## 选型理由与可替代方案

| 选型 | 为什么这样选 | 可替代方案 | 值得借鉴 |
| --- | --- | --- | --- |
| 自定义元素为核心，框架只做薄封装 | 核心包导出自定义元素；框架包装依赖核心 | 纯 React 实现 | 一套动画核心多框架复用 |
| 用浏览器数字格式化，而不是自研字符串规则 | 格式化模块围绕标准接口 | 第三方数字格式库 | 本地化交给平台 |
| 几乎不引入动画大库 | 运行时依赖面很小 | 引入重量级动画库 | 动画自研，依赖面小 |

## 能力与限制
- 仪表盘数字动效
- 核心可不绑 React；React 封装需 React 18+
- 展示型，无数据存储

证据附录（默认不展示给用户）：[evidence/number-flow.md](../evidence/number-flow.md)
