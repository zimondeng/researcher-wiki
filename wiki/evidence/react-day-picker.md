# 证据附录：React DayPicker（react-day-picker）

- 仓库：https://github.com/gpbl/react-day-picker
- 调研日期：2026-12-27
- 提交：a555a010b250f1f72a669e2553a863755c1626f8
- 提交时间：2026-12-15T11:24:28+01:00
- 版本：react-day-picker 10.0.3
- 推文来源：https://x.com/awe0_io/status/2135953856253284813；未能公开读取正文（公开抓取遇到人机验证/拒绝），不编造原文；仅作选题来源。

## 竞品扫描
- react-datepicker | https://github.com/Hacker0x01/react-datepicker | 问题：React 日期选择 | 理念：偏开箱即用的 datepicker | 同：选日期 | 异：DayPicker 更偏可组合日历头组件
- Flatpickr | https://github.com/flatpickr/flatpickr | 问题：轻量日期选择 | 理念：无依赖的日期时间选择 | 同：日期选择 | 异：Flatpickr 不绑 React；DayPicker 是 React 组件

## 源码考古结论
### 代码已核实
- 一句话：可定制的 React 日期选择与日历组件，日期计算建立在 date-fns 上，并有多历法扩展包。
- 分层：DayPicker 组件；选中模式/匹配器/格式化与标签；date-fns 日期计算；可选其他历法包
- 入口：DayPicker, 各类 formatters/labels/helpers
- 存储：未发现数据库。选中日期由 props/回调交给应用；组件内部是 UI 状态。
- 技术栈表与选型表见可视化 tables.md；具体文件引用见下方“关键源码位置”。

### 推断
- 选型「date-fns 而不是 Moment/Day.js 作为核心依赖」有明文或强源码依据：package 依赖 date-fns/^4 与 @date-fns/tz（置信度：高）
- 选型「核心公历 + 历法扩展包」有明文或强源码依据：多 packages/* 历法实现（置信度：高）
- 选型「头组件可定制，而不是固定皮肤日历」有明文或强源码依据：导出格式化、标签、类名定制面（置信度：高）

## 与原型bot相关的能力与限制
- 日期/区间选择
- 依赖 React 与 date-fns
- 需要自管样式或使用文档样式方案
- 有多历法扩展可选

## 关键源码位置（核对用）
- packages/react-day-picker/src/DayPicker.tsx
- packages/react-day-picker/src/index.ts
- packages/react-day-picker/package.json
- packages/*/src (历法扩展)

## 未能核实
- 推文原文未能公开读取。
- 未做运行时打包体积实测；仅记录 package 依赖面。
- 未在浏览器中做无障碍审计，只记录源码体现出的 a11y 相关依赖/模式。
