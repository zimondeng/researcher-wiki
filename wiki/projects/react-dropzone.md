# react-dropzone（上传文件）

- 仓库：https://github.com/react-dropzone/react-dropzone
- 调研日期：2026-12-27
- 版本：近发布标签 v20.2.3；包装清单版本号为发布占位
- 一句话摘要：React 的文件拖放区：从拖放或点选得到文件列表，实际上传交给应用。

## 架构分层
- 拖放区钩子/组件：绑定根区域与隐藏文件选择框
- 拖放与点选事件：监听拖入、放下、点击、粘贴等
- 事件解析与类型过滤：从事件取出文件，再按接受规则过滤
- 交回应用：把接受/拒绝的文件通过回调交出
- 状态存放：未发现数据库。文件对象在浏览器内存中；不负责上传存储。

## 可视化报告
- [系统架构图](../assets/react-dropzone/architecture.png)
- [流程图](../assets/react-dropzone/flow.png)
- [时序图](../assets/react-dropzone/sequence.png)
- [分模块技术栈图](../assets/react-dropzone/tech-stack.png)

![系统架构图](../assets/react-dropzone/architecture.png)

![流程图](../assets/react-dropzone/flow.png)

![时序图](../assets/react-dropzone/sequence.png)

## 分模块技术栈

模块划分与[系统架构图](../assets/react-dropzone/architecture.png)一致。给人看的交付为技术栈图；文字拆分见[证据附录中的模块拆分](../evidence/react-dropzone.md)。

[分模块技术栈图](../assets/react-dropzone/tech-stack.png)

![分模块技术栈图](../assets/react-dropzone/tech-stack.png)


## 选型理由与可替代方案

| 选型 | 为什么这样选 | 可替代方案 | 值得借鉴 |
| --- | --- | --- | --- |
| 只做选择区，不做完整上传套件 | 实现围绕拖放/选择与回调；无完整上传核心 | 带上传管线的套件 | 上传策略留给应用 |
| 用小库解析事件与过滤类型 | 仅这两类运行时依赖 | 手写拖放数据解析 | 浏览器差异交给成熟小库 |
| 属性获取器拼页面结构 | 钩子返回根区域与输入框属性 | 强封装死 DOM 结构 | 可接入任意页面结构 |

## 能力与限制
- 拖放上传入口
- 依赖 React 18+ 与两个小库
- 不包含实际上传实现
- 发布版本以标签为准

证据附录（默认不展示给用户）：[evidence/react-dropzone.md](../evidence/react-dropzone.md)
