# 研究员bot 项目研究档案

每次完成一个项目的调研后，在这里追加或更新一条。接到新主题或新需求时，先在这份档案里找有重叠的旧研究，再决定是否去 GitHub 做新的发现。

## memvid

- 仓库：https://github.com/memvid/memvid
- 调研日期：2026-12-27
- 版本：memvid-core 2.0.140
- 一句话：把 AI 记忆存成一个可拷贝的 .mv2 文件的 Rust 嵌入式库，不另套传统数据库。
- 相关主题：AI 记忆、长期记忆、agent memory、单文件存储、向量检索、全文检索、RAG
- 架构要点：对外是库，不是独立记忆服务。持久化是单个 .mv2 文件，内部有 WAL（先记下改动、崩溃后可恢复的日志）和 TOC（记录文件里各段位置的目录）。写入先追加日志，提交时再整理成目录和索引。
- 技术栈要点：Rust（一种编程语言）；Tantivy（可嵌入程序的全文搜索库）；小规模逐条比较、规模上来后用 HNSW（一种近似最近邻的向量索引）；本地向量可用 ONNX Runtime（在本机运行模型的引擎）；zstd（一种压缩算法）压缩。
- 可视化报告：
  - /workspace/memvid-visual/architecture.png
  - /workspace/memvid-visual/flow.png
  - /workspace/memvid-visual/sequence.png
  - /workspace/memvid-visual/tables.md
- 证据附录（不默认发给用户）：/workspace/memvid-report-evidence.md
