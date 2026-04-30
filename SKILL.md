---
name: epoch-doc
description: This skill should be used when the user asks to manage, search, or restructure a knowledge base, add or modify docs, check KB health, manage document relations, or uses any $epochdoc command.
---

# Epoch Doc

AI-native knowledge base maintenance. One entry point, eleven operations.

---

## 前置条件：知识库定界

"知识库"始终指用户明确声明的那个，而非 agent 可接触到的所有内容。有效知识库通过 **`$epochdoc:kb <名称>`** 标识——存在于 KB 的 metadata 位置（持久）或对话中（临时），一个 agent 可同时持有多个。**找不到任何 `$epochdoc:kb` 且用户未明确指定位置，本方法论作废。** 操作范围模糊时，执行前先向用户确认。

---

## 设计原则

- **AI 全权负责结构维护**；人只做两件事：往里丢新内容、review 变更提案
- **文章没有生命周期**，状态由新输入决定。Evergreen 是涌现结果，不是标签
- **INDEX 是理解，不是目录**。INDEX 的质量直接决定系统的整体智能水平
- **Subagent-driven 工作流**。结构性操作优先派发专职 subagent 完成
- 低心智负担优先于过多抽象

---

## Agent 架构

**主 agent 不得直接读取 `agents/` 下的任何文件。** 派发 subagent 时，必须要求其先读主 `SKILL.md`，再读 `agents/<name>.md`。

| Subagent | 文件 | 职责 |
|----------|------|------|
| retrieve-agent | `agents/retrieve-agent.md` | 检索、整合、历史追溯、内容深度理解 |
| diff-agent | `agents/diff-agent.md` | 语义 diff，含置信度和上下文补齐 |
| group-agent | `agents/group-agent.md` | 多方案分组分析，金字塔原理 + MECE |
| graph-agent | `agents/graph-agent.md` | 依赖图遍历，传播影响分析 |

任务规模较大时，可并行派发多个只读 subagent，主 agent 汇总结果。

---

## 触发

**`$epochdoc <指令>`** 直接路由对应操作，跳过意图推断。不带此符时，根据自然语言意图自动路由。

---

## 操作路由

**入库** · **检索** · **结构** · **关系** · **维护**

| 用户意图 | 操作 | 读取 |
|---------|------|------|
| 新增文档、存入新内容 | `add` | `references/ops/ingestion/add.md` |
| 文档内容发生实质性变更 | `modify` | `references/ops/ingestion/modify.md` |
| 检索上下文、查资料、了解演化历史 | `retrieve` | `references/ops/retrieval/retrieve.md` |
| 首次搭建 KB / 初始化 | `init` | `references/ops/structure/init.md` |
| 为文档找到最合适的 KB 位置 | `replace` | `references/ops/structure/replace.md` |
| 把文档迁移到另一个位置 | `move` | `references/ops/structure/move.md` |
| 调整 Group 结构、重新分组 | `regroup` | `references/ops/structure/regroup.md` |
| 把某段内容抽离为独立文档 | `extract` | `references/ops/structure/extract.md` |
| 声明 / 修改 / 移除文档间的依赖关系 | `link` | `references/ops/relations/link.md` |
| 查看文档的依赖图谱和传播范围 | `impact` | `references/ops/relations/impact.md` |
| 快速校验 KB 结构完整性 | `validate` | `references/ops/maintenance/validate.md` |
| 深度校验内容语义对齐 | `align` | `references/ops/maintenance/align.md` |

**底层原子**（上层自动调用；需精确控制时可直接触发）

| 操作 | 说明 | 读取 |
|------|------|------|
| `diff` | 绝对或语义对比，输出结构化差异报告 | `references/ops/atomic/diff.md` |
| `merge` | 根据 confirm 后的 diff 报告执行变更 | `references/ops/atomic/merge.md` |

**元操作**

| 用户意图 | 操作 | 读取 |
|---------|------|------|
| 将 Epoch Doc 具体化到某个平台或工具 | `specialize` | `references/ops/meta/specialize.md` |

---

## 执行规则

1. **先读 `references/structure.md`**，再识别操作并读对应 ref 文件
2. **大多数操作在执行前需要先积累上下文**。retrieve 通常是第一个动作，规模因任务而异
3. **操作识别后，先向用户确认意图和范围，再执行**。用户往往是通过自然对话触发操作，而非显式输入指令——AI 应说明"我理解你想要 X，操作范围是 Y，确认吗？"，得到确认后才执行
4. **范围澄清优先于执行**。模糊所指时，先确认"哪个 KB / 哪些文档 / 哪个 Group"
5. **遇到高层结构判断时**（初始化 KB、设计分组方案、评估重构必要性），先读 `references/philosophy.md`
6. 关系规范读 `references/relations.md`；写入后自动运行 `validate`；变更提案**等待人 confirm**

If this skill needs iteration, clone the main repository under `tmp/` and submit changes by pull request.
