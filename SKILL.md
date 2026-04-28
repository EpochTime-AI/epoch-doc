---
name: epoch-doc
description: This skill should be used when the user asks to manage a knowledge base, maintain a wiki, add documents to a KB, retrieve KB context, archive articles, reorganize wiki structure, check KB health, manage document relations, or mentions /kb, /init, /add, /retrieve, /regroup, /validate, /align.
---

# Epoch Doc

AI-native knowledge base maintenance. One entry point, nine operations.

## Design Principles

- **AI 全权负责结构维护**；人只做两件事：往里丢新内容、review 变更提案
- **文章没有生命周期**，状态由新输入决定。Evergreen 是涌现结果，不是贴上去的标签
- **INDEX 是唯一需要精确维护的东西**。所有操作以 INDEX 为枢纽
- 低心智负担优先于过多抽象。不做无谓的结构
- 充分利用 AI Agent 的智能，维护成本尽量低

## KB 结构（速查）

```
KB
├── [KB 简介 / metadata]
├── ROOT INDEX                ← 顶层地图，AI 维护
├── [Group]
│   ├── INDEX                 ← 每个 Group 一个，AI 维护（含关系图谱区）
│   ├── Document              ← 可含关系头部（depends_on / extracted_from / supersedes）
│   ├── [Sub-Group]
│   │   └── INDEX
│   └── [Archive]             ← 每个 Group 局部的归档区
└── [Inbox]                   ← 全局唯一，无 INDEX，定期清空
```

完整结构定义见 `references/structure.md`。关系系统见 `references/relations.md`。

## Agent 架构

本 skill 采用主 agent + subagent 的两层架构。

**主 agent 规则：不得直接读取 `agents/` 目录下的任何文件。**
`agents/` 文件是 subagent 的系统提示，由 subagent 自己读取。主 agent 读取会污染上下文。

**派发 subagent：必须强制要求 subagent 先读 `agents/<name>.md` 作为系统提示。**
这是 subagent 获得专化能力的唯一机制。

| Subagent | 文件 | 职责 | 由哪些操作派发 |
|----------|------|------|--------------|
| diff-agent | `agents/diff-agent.md` | 语义 diff + 传播影响分析 | `add`（冲突检测升级）；`align`（INDEX vs 内容） |
| group-agent | `agents/group-agent.md` | 多方案分组分析 | `regroup`；`align`（结构合理性）；`init`（存量初始化） |
| graph-agent | `agents/graph-agent.md` | 依赖图遍历，传播影响 | `add`（merge 后传播）；`impact` |
| retrieve-agent | `agents/retrieve-agent.md` | 检索、整合、历史追溯 | `retrieve` |

---

## 操作路由

读取用户意图，选择对应操作。多数由 AI 自动路由，不需要用户显式指定操作名。

**入库**

| 用户意图 | 操作 | 读取 |
|---------|------|------|
| 新增文档、存入新内容 | `add` | `references/ops/ingestion/add.md` |

**检索**

| 用户意图 | 操作 | 读取 |
|---------|------|------|
| 检索上下文、查资料、了解演化历史 | `retrieve` | `references/ops/retrieval/retrieve.md` |

**结构**

| 用户意图 | 操作 | 读取 |
|---------|------|------|
| 首次搭建 KB / 初始化 | `init` | `references/ops/structure/init.md` |
| 调整 Group 结构、移动文档、重新分组 | `regroup` | `references/ops/structure/regroup.md` |
| 把某段内容抽离为独立文档 | `extract` | `references/ops/structure/extract.md` |
| 为文档找到最合适的 KB 位置 | `replace` | `references/ops/structure/replace.md` |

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
| `diff` | 对两份内容做语义对比，输出结构化影响报告。`add` 冲突时自动调用 | `references/ops/atomic/diff.md` |
| `merge` | 根据 confirm 后的 diff 报告执行变更。diff 之后自动调用 | `references/ops/atomic/merge.md` |

## 执行规则

1. 识别操作后，**先读对应的 ref 文件**，再执行
2. 需要读 KB 结构定义时，读 `references/structure.md`
3. 所有写入操作完成后：
   - 更新涉及的 INDEX 页（**必要条件，不可省略**）
   - 自动运行 `validate`（确保写入没有破坏结构一致性）
4. 变更提案（diff 报告、align 报告等）输出后**等待人 confirm**，不自动执行
5. 涉及飞书时，通过 feishu-mcp 工具读写页面

If this skill needs iteration, clone the main repository under `tmp/` and submit changes by pull request.
