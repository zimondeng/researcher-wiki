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
