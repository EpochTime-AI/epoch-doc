# KB 结构定义

## 三种基本元素

**Document**
最基本单元。有内容，有位置，可以 ref 其他 Document（单向即可，不强制双向）。正文以独立文档口吻书写，不隐性依赖上下文。

有关系时在顶部加 frontmatter：
```yaml
---
depends_on:
  - 文档名A
  - 文档名B
extracted_from: 来源文档名
supersedes: 被取代文档名
---
```
只写有值的字段。完整关系规范见 `references/relations.md`。

**Group**
Document 的容器，可嵌套。分类方式不固定：按主题、按阶段、按产出类型均可，由知识域实际特征决定。同一 KB 建议只用一种分类主轴，混用会导致结构腐烂。

**INDEX 页**

INDEX 不是目录，是**理解**。它告诉你"这个 Group 在讨论什么、各文档之间的关系是什么、现在的认知状态是什么"。ROOT INDEX 是整个 KB 的认知地图。

AI 导航 KB 时永远从 INDEX 开始，读完所有 INDEX ≈ 理解了整个 KB。**INDEX 的质量直接决定系统的整体智能水平。**

一个好的 INDEX 能回答：
- 这个 Group 覆盖什么认知范围，不覆盖什么
- 现在最重要的文档是哪几篇，为什么
- 文档之间有什么关联和依赖
- 这个 Group 目前在什么演化阶段

**INDEX 是否必要：** 文档数 < 4 且主题单一时，INDEX 的维护成本高于导航价值，可以不建。改为在 ROOT INDEX 里直接描述这几篇文档即可。

**INDEX 的准确性是整个系统的唯一质量指标。**

---

## 完整结构

```
KB（由 $epochdoc:kb 声明）
├── [KB 简介 / metadata]
├── ROOT INDEX
├── [Group]
│   ├── INDEX                  ← 非必须，见上
│   ├── Document
│   ├── [Sub-Group]
│   │   └── INDEX
│   └── [Archive]              ← 每个 Group 局部，历史就在对应内容旁边
└── [Inbox]                    ← 全局唯一，无 INDEX，定期清空
```

---

## INDEX 格式

```markdown
# [Group 名] INDEX
_由 AI 维护，最后更新：YYYY-MM-DD_

## 当前有效
- 文档名 — 一句话摘要 + 状态信号（背景性，稳定 / 需复审等）

## 草稿/进行中
- 文档名 — 当前进度说明

## Archive
- 文档名-v1 — 被《xxx》取代（YYYY-MM）

## 关系图谱
被依赖文档  ←(depends_on)  依赖方文档（所在 Group）
```

---

## 文章演化

文章没有固定生命周期，状态由新输入决定：推翻 → 归档，需修改 → 原地更新，不受影响 → 不动，长期未被触及 → 自然成为 evergreen。

Evergreen 是涌现结果，不是标签。长期上下文也需要维护，只是周期更长。

被归档的文档顶部加：
```
本文已被《xxx》取代（YYYY-MM）→ [新文档链接]
```

---

## KB 级 Metadata

每个 KB 有一个简介，描述这个知识库是干什么的、覆盖哪些内容域。这是整个 KB 的自我声明，也是 `$epochdoc:kb` 标识符的落脚点（见主 SKILL.md）。
