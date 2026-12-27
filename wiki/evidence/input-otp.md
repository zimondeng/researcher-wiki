# 证据附录：input-otp（input-otp）

- 仓库：https://github.com/guilhermerodz/input-otp
- 调研日期：2026-12-27
- 提交：cf81845e59ff43c5885c66b4755085a36f071cc1
- 提交时间：2026-09-10T13:15:59-03:00
- 版本：1.5.0
- 推文来源：https://x.com/awe0_io/status/2135953856253284813；未能公开读取正文（公开抓取遇到人机验证/拒绝），不编造原文；仅作选题来源。

## 竞品扫描
- react-verification-input | https://github.com/andreaswilli/react-verification-input | 问题：验证码/掩码输入 | 理念：可定制的验证输入 | 同：分段展示验证码 | 异：input-otp 强调单 input 与无样式组合
- react-otp-input | https://github.com/devfolioco/react-otp-input | 问题：OTP 输入 | 理念：多框 OTP | 同：OTP 场景 | 异：常见多 input；本项目走单 input

## 源码考古结论
### 代码已核实
- 一句话：React 一次性验证码（OTP）输入组件：单隐藏输入 + 插槽渲染，默认无样式。
- 分层：OTPInput 根组件；隐藏 input 承接输入；插槽/Context 渲染各位；可选密码管理器徽章处理
- 入口：OTPInput, OTPInputContext, REGEXP_ONLY_DIGITS 等
- 存储：未发现数据库。当前值在 React 受控/非受控状态中。
- 技术栈表与选型表见可视化 tables.md；具体文件引用见下方“关键源码位置”。

### 推断
- 选型「单 input + 插槽，而不是多个 input」：源码 OTPInput 以单个 HTMLInputElement 为核心。更可能是为了粘贴、移动端与读屏更稳（置信度：中）
- 选型「无运行时依赖」有明文或强源码依据：package 无 dependencies（置信度：高）
- 选型「无样式 + render/context」有明文或强源码依据：类型暴露 SlotProps/RenderProps（置信度：高）

## 与原型bot相关的能力与限制
- 登录/验证 OTP 输入
- 依赖 React
- 无样式需自绘
- 无额外运行时依赖

## 关键源码位置（核对用）
- packages/input-otp/src/input.tsx (OTPInput)
- packages/input-otp/src/types.ts
- packages/input-otp/src/regexp.ts
- packages/input-otp/package.json

## 未能核实
- 推文原文未能公开读取。
- 未做运行时打包体积实测；仅记录 package 依赖面。
- 未在浏览器中做无障碍审计，只记录源码体现出的 a11y 相关依赖/模式。

## 分模块技术栈（模块拆分）

> 本次自给人看的项目页移出。模块名已对齐系统架构图。本节省略完整源码证据细节；完整源码引用仍见本文件其余章节。

| 模块 | 用到的技术 | 作用 |
| --- | --- | --- |
| 应用 / 原型界面 | 调用方（非本库实现） | 受控或非受控绑定验证码值 |
| 验证码根组件 | React 根组件（受控/非受控） | 对外承接受控或非受控值 |
| 单个隐藏输入框 | 隐藏 input 承接键盘、粘贴与读屏焦点 | 真正接收输入 |
| 各位插槽展示 | 插槽渲染完整字符串各位 | 一位一格展示 |
| 可选密码管理器提示处理 | 可选密码管理器提示处理 | 减少桌面密码插件挡住输入 |
| 状态存放 | 组件状态或外部受控值；无数据库 | 当前验证码字符串 |

### 移出前项目页原表（归档，模块名可能未对齐架构图）

| 模块 | 用到的技术 | 作用 | 值得借鉴 |
| --- | --- | --- | --- |
| 对外接口 | React 组件（同级依赖 React） | 验证码输入 | 嵌入登录/校验表单 |
| 输入模型 | 单个隐藏输入 + 多插槽展示 | 键盘、粘贴、焦点 | 输入语义集中，利于移动端与读屏 |
| 渲染 | 插槽上下文 / 自定义渲染 | 自定义每位外观 | 无样式，视觉自管 |
| 校验辅助 | 内置数字/字母模式常量 | 限制可输入字符 | 模式用常量表达 |
| 存储 | 仅组件或表单状态 | 表单值 | 无持久化 |
