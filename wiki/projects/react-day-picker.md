# React DayPicker（日历）

- 仓库：https://github.com/gpbl/react-day-picker
- 调研日期：2026-12-27
- 版本：10.0.3
- 一句话摘要：可定制的 React 日期选择与日历：日期计算建立在日期工具库上，并有多历法扩展包。

## 架构分层
- 日历根组件：渲染月视图并处理点选
- 选中模式与匹配器：单日、区间等多种选择规则
- 日期计算与时区辅助：生成月份网格、判断是否选中
- 可选其他历法包：公历之外的历法扩展
- 状态存放：未发现数据库。选中日期由属性与回调交给应用；组件内部是界面状态。

## 可视化报告
- [系统架构图](../assets/react-day-picker/architecture.png)
- [流程图](../assets/react-day-picker/flow.png)
- [时序图](../assets/react-day-picker/sequence.png)
- [分模块技术栈图](../assets/react-day-picker/tech-stack.png)

![系统架构图](../assets/react-day-picker/architecture.png)

![流程图](../assets/react-day-picker/flow.png)

![时序图](../assets/react-day-picker/sequence.png)

## 分模块技术栈

模块划分与[系统架构图](../assets/react-day-picker/architecture.png)一致。给人看的交付为技术栈图；文字拆分见[证据附录中的模块拆分](../evidence/react-day-picker.md)。

[分模块技术栈图](../assets/react-day-picker/tech-stack.png)

![分模块技术栈图](../assets/react-day-picker/tech-stack.png)


## 选型理由与可替代方案

| 选型 | 为什么这样选 | 可替代方案 | 值得借鉴 |
| --- | --- | --- | --- |
| 用现代日期工具库，而不是老牌大而全日期库 | 依赖日期工具库与时区辅助 | Moment 等更重的方案 | 更利树摇与函数式组合 |
| 核心公历 + 历法扩展包 | 多个历法扩展包 | 一个包装所有历法 | 默认安装不被少用历法拖大 |
| 可定制头组件，而不是固定皮肤 | 可换格式化、文案、类名 | 带完整主题的日期库 | 易接入设计系统 |

## 能力与限制
- 日期/区间选择
- 依赖 React 与日期工具库
- 需自管样式或使用文档样式方案
- 有多历法扩展可选

证据附录（默认不展示给用户）：[evidence/react-day-picker.md](../evidence/react-day-picker.md)
