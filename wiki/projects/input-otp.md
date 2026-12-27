# input-otp（验证码输入）

- 仓库：https://github.com/guilhermerodz/input-otp
- 调研日期：2026-12-27
- 版本：1.5.0
- 一句话摘要：React 一次性验证码输入：真正承接输入的是一个隐藏输入框，界面再拆成各位插槽展示。

## 架构分层
- 验证码根组件：对外承接受控或非受控值
- 单个隐藏输入框：真正接收键盘、粘贴与读屏焦点
- 各位插槽展示：把完整字符串拆到每位格子
- 可选密码管理器提示处理：减少桌面密码插件挡住输入
- 状态存放：未发现数据库。当前值在组件状态或外部受控值中。

## 可视化报告
- [系统架构图](../assets/input-otp/architecture.png)
- [流程图](../assets/input-otp/flow.png)
- [时序图](../assets/input-otp/sequence.png)
- [分模块技术栈图](../assets/input-otp/tech-stack.png)

![系统架构图](../assets/input-otp/architecture.png)

![流程图](../assets/input-otp/flow.png)

![时序图](../assets/input-otp/sequence.png)

## 分模块技术栈

模块划分与[系统架构图](../assets/input-otp/architecture.png)一致。给人看的交付为技术栈图；文字拆分见[证据附录中的模块拆分](../evidence/input-otp.md)。

[分模块技术栈图](../assets/input-otp/tech-stack.png)

![分模块技术栈图](../assets/input-otp/tech-stack.png)


## 选型理由与可替代方案

| 选型 | 为什么这样选 | 可替代方案 | 值得借鉴 |
| --- | --- | --- | --- |
| 单输入框 + 插槽，而不是多个输入框 | 实现以单个原生输入为核心。更可能为了粘贴、移动端与读屏更稳 | 每位一个输入框 | 输入语义集中在一个控件 |
| 无运行时依赖 | 包装清单无额外运行时依赖 | 再包一层表单库 | 体积与耦合更低 |
| 无样式 + 插槽自定义 | 暴露插槽属性给外层画格子 | 自带皮肤 | 易接入设计系统 |

## 能力与限制
- 登录/验证场景的验证码输入
- 依赖 React
- 无样式需自绘
- 无额外运行时依赖

证据附录（默认不展示给用户）：[evidence/input-otp.md](../evidence/input-otp.md)
