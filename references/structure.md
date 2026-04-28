# KB 结构定义

## 文档格式

每个 Document 由两部分组成：

**frontmatter（可选，有关系时写）：**
```yaml
---
depends_on:
  - 文档名A
  - 文档名B
extracted_from: 来源文档名
supersedes: 被取代文档名
---
```
只写有值的字段。无关系的文档可以没有 frontmatter。
完整关系规范见 `references/relations.md`。

**正文：** 文档内容本体，以独立文档口吻书写，不隐性依赖上下文。

## 三种基本元素

**Document**
最基本单元。有内容，有位置，可以 ref 其他 Document（单向即可，不强制双向）。

**Group**
Document 的容器，可嵌套。每个 Group 有且只有一个 INDEX 页。
Group 的分类方式不固定：可以按主题，可以按阶段，可以按产出类型，由知识域实际特征决定。
同一个 KB 建议只用一种主轴，混用会导致结构腐烂。

**INDEX 页（MOC）**

INDEX 不是目录，是**理解**。

目录只告诉你"这里有什么文档"；INDEX 告诉你"这个 Group 在讨论什么、各文档之间的关系是什么、现在的认知状态是什么"。ROOT INDEX 是整个 KB 的认知地图，Group INDEX 是这个 Group 当前最完整的自我描述。

AI 导航 KB 时永远从 INDEX 开始，读完所有 INDEX ≈ 理解了整个 KB。**INDEX 的质量直接决定了系统的整体智能水平。**

一个好的 INDEX 应该能回答：
- 这个 Group 覆盖什么认知范围，不覆盖什么
- 现在最重要的文档是哪几篇，为什么
- 文档之间有什么关联和依赖
- 这个 Group 目前在什么演化阶段（稳定 / 活跃更新 / 有待整理）

**INDEX 是否必要：**
当一个 Group 的文档数量少（< 4 篇）且主题单一时，INDEX 的维护成本可能高于其导航价值。此时可以不建 INDEX，改为在 ROOT INDEX 里直接描述这几篇文档。判断标准：如果 AI 读了文档名就能理解这个 Group 在讲什么，那 INDEX 是多余的。

**INDEX 的准确性是整个系统的唯一质量指标。**

## Metadata

**KB 级 metadata：** KB 本身的简介，描述这个知识库是干什么的、覆盖哪些内容域。飞书对应知识库简介字段。

**Group 级 metadata：** 即 INDEX 页本身。既是目录（列出 Group 内所有 Document），也是这个 Group 的语义描述。

## 完整结构

```
KB
├── [KB 简介 / metadata]
├── ROOT INDEX
├── [Group A]
│   ├── INDEX
│   ├── Document 1
│   ├── Document 2
│   ├── [Sub-Group]
│   │   ├── INDEX
│   │   └── Document 3
│   └── [Archive]
│       └── Document 1-v1（旧版）
├── [Group B]
│   ├── INDEX
│   └── ...
└── [Inbox]
```

**Archive**：每个 Group 局部的，不是全局归档区。历史就在对应内容旁边。
**Inbox**：全局唯一，无 INDEX，只进不出，定期清空。是人丢新内容的地方。

## INDEX 页格式

AI 负责写和维护，人不需要手动碰。

```markdown
# [Group 名] INDEX
_由 AI 维护，最后更新：YYYY-MM-DD_

## 当前有效
- 文档名 — 一句话摘要 + 状态信号（如：背景性，稳定 / Q3 前需复审）

## 草稿/进行中
- 文档名 — 当前进度说明

## Archive
- 文档名-v1 — 被《xxx》取代（YYYY-MM）
```

每一行：文档名 + 一句话摘要 + 状态信号。读完所有 INDEX ≈ 读完整个 KB 地图，token 成本极低。

## 文章演化的本质

文章没有固定的生命周期，状态由新输入决定：

```
新输入进来
  ↓
→ 某些文章被推翻     → 归档
→ 某些文章需要修改   → 原地更新
→ 某些文章不受影响   → 不动
→ 长期不被任何输入碰 → 自然成为 evergreen（背景 / 上下文）
```

**Evergreen 是涌现结果，不是贴上去的标签。**

长期上下文（evergreen）也需要维护，只是维护周期更长。不是不变，是变得慢。

时效性内容（如当前阶段战略思考）：在当前阶段 active，等下一阶段新输入进来推翻它，自然进归档。不需要提前标注。

## 归档语义

被归档的文档顶部加：
```
本文已被《xxx》取代（YYYY-MM）→ [新文档链接]
```

新文档里加反向链接（可选）：
```
本文于 YYYY-MM 根据《xxx》更新，旧版见 → [归档链接]
```

## 飞书落地映射

| 抽象 | 飞书实现 |
|------|---------|
| KB | 一个飞书 wiki |
| Group | wiki 内的文件夹 |
| INDEX 页 | 文件夹下第一个页面，命名 `INDEX` |
| Sub-Group | 文件夹内的子文件夹 |
| Archive | 每个文件夹内的 `归档` 子文件夹 |
| Inbox | 根目录下的 `📥 Inbox` 文件夹 |
| KB metadata | 飞书知识库简介字段 |
