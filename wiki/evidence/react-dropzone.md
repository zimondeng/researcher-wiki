# 证据附录：react-dropzone（react-dropzone）

- 仓库：https://github.com/react-dropzone/react-dropzone
- 调研日期：2026-12-27
- 提交：bbc17647f06d61102584530ba21f66bd29c6f0e0
- 提交时间：2026-12-23T05:52:42Z
- 版本：仓库 package.json 为 0.0.0-development（semantic-release 占位）；最近 git tag v20.2.3；本次调研提交晚于该 tag
- 推文来源：https://x.com/awe0_io/status/2135953856253284813；未能公开读取正文（公开抓取遇到人机验证/拒绝），不编造原文；仅作选题来源。

## 竞品扫描
- Uppy | https://github.com/transloadit/uppy | 问题：完整文件上传套件 | 理念：选择、预览、插件化上传到多后端 | 同：选文件 | 异：Uppy 覆盖上传管线；dropzone 停在选择层
- FilePond | https://github.com/pqina/filepond | 问题：可动画的文件上传 UI | 理念：优雅上传控件 | 同：文件选择/上传体验 | 异：FilePond 带 UI 与上传；dropzone 更无头

## 源码考古结论
### 代码已核实
- 一句话：React 的 HTML5 文件拖放区 hooks/组件：从拖放或选择事件得到文件列表，上传本身交给应用。
- 分层：useDropzone / Dropzone；拖放与点击选择事件；file-selector / attr-accept 解析与过滤；把文件交回 onDrop 回调
- 入口：useDropzone, Dropzone, getRootProps/getInputProps
- 存储：未发现数据库。文件对象在浏览器内存/File API 中；不负责上传存储。
- 技术栈表与选型表见可视化 tables.md；具体文件引用见下方“关键源码位置”。

### 推断
- 选型「只做选择区，不做完整上传套件」有明文或强源码依据：源码围绕 drop/input 与 onDrop；无 S3/XHR 上传核心（置信度：高）
- 选型「file-selector + attr-accept」有明文或强源码依据：dependencies 仅这两项（置信度：高）
- 选型「prop getters（getRootProps/getInputProps）」有明文或强源码依据：导出 hook 组合 props（置信度：高）

## 与原型bot相关的能力与限制
- 拖放上传入口
- 依赖 React 18+、file-selector、attr-accept
- 不包含实际上传实现
- 版本号以 git tag/发布流程为准

## 关键源码位置（核对用）
- src/index.tsx (useDropzone/fromEvent)
- src/utils/index.ts (attr-accept)
- package.json
- git tag v20.2.3

## 未能核实
- 推文原文未能公开读取。
- 未做运行时打包体积实测；仅记录 package 依赖面。
- 未在浏览器中做无障碍审计，只记录源码体现出的 a11y 相关依赖/模式。
- package.json version 为 0.0.0-development，发布版本以 git tag/发布流水线为准。
