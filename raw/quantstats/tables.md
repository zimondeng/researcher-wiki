# QuantStats 分模块技术栈与选型

## 分模块技术栈

| 模块 | 用到的技术 | 作用 | 值得借鉴 |
| --- | --- | --- | --- |
| stats | numpy / pandas / scipy | 指标计算 | 可单用 |
| reports | HTML 模板 + 指标表 | tearsheet 报告 | 一键体检 |
| plots | matplotlib 等 | 可视化 | 与报告可组合 |
| utils | 对齐、下载辅助 | 数据预处理 | 基准对比 |
| pandas 扩展 | extend_pandas | 把指标挂到 DataFrame | 使用便捷 |

## 技术栈选型与可替代方案

| 选型 | 为什么这样选 | 可替代方案 | 值得借鉴 |
| --- | --- | --- | --- |
| 库而非平台 | 无服务、无数据库 | 在线组合分析 SaaS | 易嵌入投资 bot |
| 模块三分：stats/reports/plots | 入口分别导出 | 单一巨函数 | 只要数字可只调 stats |
| 可选基准对比 | html/metrics 支持 benchmark | 只看绝对收益 | 看清有无超额 |
| 不执行交易 | 只消费收益序列 | 交易系统内嵌绩效 | 与回测/实盘解耦 |

无明文理由处为推断。
