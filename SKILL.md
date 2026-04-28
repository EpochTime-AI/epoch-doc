---
name: epoch-doc
description: This skill should be used when the user asks to manage a knowledge base, maintain a wiki, add or modify documents in a KB, retrieve KB context, archive articles, reorganize wiki structure, move documents, check KB health, manage document relations, or mentions /kb, /init, /add, /modify, /retrieve, /regroup, /validate, /align.
---

# Epoch Doc

AI-native knowledge base maintenance. One entry point, eleven operations.

## Design Principles

- **AI 全权负责结构维护**；人只做两件事：往里丢新内容、review 变更提案
- **文章没有生命周期**，状态由新输入决定。Evergreen 是涌现结果，不是贴上去的标签
- **INDEX 是理解，不是目录**。INDEX 的质量直接决定系统的整体智能水平
- **Subagent-driven 工作流**。KB 是大量上下文，结构性操作优先派发专职 subagent 完成
- 低心智负担优先于过多抽象

## KB 结构（速查）

```
KB
├── [KB 简介 / metadata]
├── ROOT INDEX                ← 整个 KB 的认知地图，AI 维护
├── [Group]
│   ├── INDEX                 ← 这个 Group 的认知地图（非必须，见注）
│   ├── Document              ← frontmatter 可含关系声明
│   ├── [Sub-Group] / INDEX
│   └── [Archive]
└── [Inbox]                   ← 全局唯一，无 INDEX，定期清空
```

INDEX 非必须：文档数 < 4 且主题单一时，可以不建 INDEX。
完整结构定义见 `references/structure.md`。关系系统见 `references/relations.md`。

## Agent 架构

**主 agent 规则：不得直接读取 `agents/` 目录下的任何文件。**

派发 subagent 时，**必须强制要求 subagent 先读 `agents/<name>.md` 作为系统提示。**

| Subagent | 文件 | 职责 |
|----------|------|------|
| retrieve-agent | `agents/retrieve-agent.md` | 检索、整合、历史追溯、内容深度理解 |
| diff-agent | `agents/diff-agent.md` | 语义 diff，含置信度和上下文补齐 |
| group-agent | `agents/group-agent.md` | 多方案分组分析，金字塔原理 + 分类学 |
| graph-agent | `agents/graph-agent.md` | 依赖图遍历，传播影响分析 |

**规模与并行：** 可以视任务规模决定 subagent 的派发方式。任务规模较大时，可以并行派发多个只读 subagent，每个关注不同的子任务（例如：同时派发多个 retrieve-agent 分别理解不同 Group，或同时派发 diff-agent 和 graph-agent 做独立分析），再由主 agent 汇总结果。

## 触发

**`$epochdoc`** 是强指令符。用户输入 `$epochdoc <指令>` 时，直接路由到对应操作，跳过意图推断。

示例：
```
$epochdoc add          → 执行 add
$epochdoc diff A B     → 执行 diff，A > B
$epochdoc align        → 执行 align
$epochdoc validate     → 执行 validate
```

不带 `$epochdoc` 时，根据自然语言意图自动路由。

---

## 操作路由

读取用户意图，选择对应操作。多数由 AI 自动路由，不需要用户显式指定操作名。

**入库**

| 用户意图 | 操作 | 读取 |
|---------|------|------|
| 新增文档、存入新内容 | `add` | `references/ops/ingestion/add.md` |
| 文档内容发生实质性变更 | `modify` | `references/ops/ingestion/modify.md` |

**检索**

| 用户意图 | 操作 | 读取 |
|---------|------|------|
| 检索上下文、查资料、了解演化历史 | `retrieve` | `references/ops/retrieval/retrieve.md` |

**结构**

| 用户意图 | 操作 | 读取 |
|---------|------|------|
| 首次搭建 KB / 初始化 | `init` | `references/ops/structure/init.md` |
| 为文档找到最合适的 KB 位置 | `replace` | `references/ops/structure/replace.md` |
| 把文档迁移到另一个位置 | `move` | `references/ops/structure/move.md` |
| 调整 Group 结构、重新分组 | `regroup` | `references/ops/structure/regroup.md` |
| 把某段内容抽离为独立文档 | `extract` | `references/ops/structure/extract.md` |

**关系**

| 用户意图 | 操作 | 读取 |
|---------|------|------|
| 声明 / 修改 / 移除文档间的依赖关系 | `link` | `references/ops/relations/link.md` |
| 查看文档的依赖图谱和传播范围 | `impact` | `references/ops/relations/impact.md` |

**维护**

| 用户意图 | 操作 | 读取 |
|---------|------|------|
| 快速校验 KB 结构完整性 | `validate` | `references/ops/maintenance/validate.md` |
| 深度校验内容语义对齐 | `align` | `references/ops/maintenance/align.md` |

**底层原子操作**（通常由上层操作自动调用；需要单独调试或精确控制时可直接使用）

| 操作 | 说明 | 读取 |
|------|------|------|
| `diff` | 语义对比，输出结构化影响报告 | `references/ops/atomic/diff.md` |
| `merge` | 根据 confirm 后的 diff 报告执行变更 | `references/ops/atomic/merge.md` |

---

## 执行规则

1. 识别操作后，**先读对应的 ref 文件**，再执行
2. **大多数操作在执行前需要先积累上下文**。retrieve 通常是第一个被触发的动作，只是规模因任务而异：读 INDEX 摘要是最轻量的 retrieve，派发 retrieve-agent 做深度理解是最重的。具体由各 op 的描述决定
3. 需要结构定义时读 `references/structure.md`，关系规范读 `references/relations.md`
4. 所有写入操作完成后自动运行 `validate`
5. 变更提案输出后**等待人 confirm**，不自动执行
6. 涉及飞书时，通过 feishu-mcp 工具读写页面

If this skill needs iteration, clone the main repository under `tmp/` and submit changes by pull request.
