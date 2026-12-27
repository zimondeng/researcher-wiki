# dnd kit（拖拽排序）

- 仓库：https://github.com/clauderic/dnd-kit
- 调研日期：2026-12-27
- 版本：React 绑定 0.5.4（抽象层/页面层等同期 0.5.4）
- 一句话摘要：模块化拖拽工具包：抽象生命周期 + 页面实现 + 框架绑定，用于拖拽与排序。

## 架构分层
- 框架绑定：在界面里声明可拖、可放与排序项
- 页面层：指针传感器、页面几何与可拖可放实体
- 几何与碰撞：计算形状、距离与碰撞结果
- 抽象管理器：驱动拖拽生命周期与实体注册
- 状态存放：未发现数据库。拖拽会话在管理器内存中；排序结果通常回写应用自己的列表数据。

## 可视化报告
- [系统架构图](../assets/dnd-kit/architecture.png)
- [流程图](../assets/dnd-kit/flow.png)
- [时序图](../assets/dnd-kit/sequence.png)
- [分模块技术栈图](../assets/dnd-kit/tech-stack.png)

![系统架构图](../assets/dnd-kit/architecture.png)

![流程图](../assets/dnd-kit/flow.png)

![时序图](../assets/dnd-kit/sequence.png)

## 分模块技术栈

模块划分与[系统架构图](../assets/dnd-kit/architecture.png)一致。给人看的交付为技术栈图；文字拆分见[证据附录中的模块拆分](../evidence/dnd-kit.md)。

[分模块技术栈图](../assets/dnd-kit/tech-stack.png)

![分模块技术栈图](../assets/dnd-kit/tech-stack.png)


## 选型理由与可替代方案

| 选型 | 为什么这样选 | 可替代方案 | 值得借鉴 |
| --- | --- | --- | --- |
| 抽象 / 页面 / 框架分层 | 包拆成抽象、页面、框架等；框架依赖页面与抽象 | 强绑单一框架的拖拽库 | 一套模型多框架 |
| 碰撞与几何独立 | 独立版本包 | 全塞进一个核心 | 算法可替换 |
| 用形式化模型辅助生命周期 | 抽象包装有模型检查脚本 | 只靠单元测试 | 时序敏感逻辑多一层保障 |

## 能力与限制
- 看板/列表拖拽排序
- React 绑定需 React 18+
- 无样式，需自绘拖拽预览
- 注意当前是新分层架构，不是旧文档里的单核心假设

证据附录（默认不展示给用户）：[evidence/dnd-kit.md](../evidence/dnd-kit.md)
