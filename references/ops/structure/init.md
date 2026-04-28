# 操作：init

建立 KB 的初始骨架。一次性操作，或对混乱 KB 做彻底重构时使用。

---

## 输入

- KB 名称
- 初始描述（几句话：这个 KB 是干什么的，大致覆盖哪些内容域）
- 存量内容（如有）

如果用户没有给足够信息，先问清楚再进行。

---

## 过程

### Step 1：理解存量内容（如有）

如果 KB 已有存量文档，**先派发 retrieve-agent 做深入理解**，再进行结构设计。不能直接跳到分组——对内容的理解质量直接决定了初始结构的合理性。

**必须要求 subagent 先读 `agents/retrieve-agent.md`。**

```
请先阅读 agents/retrieve-agent.md，将其作为你的工作指引。
执行以下范围检索任务：

用户问题：请深入理解以下所有文档，总结：各文档的核心主题、认知用途、相互关系、以及整体上这批内容在讨论什么。

文档集：
[存量文档列表 + 全文或摘要]
```

retrieve-agent 的理解结果作为后续分组的输入。

### Step 2：提议 Group 划分

**路径 A：从零开始（无存量内容）**

根据用户对 KB 用途的描述，主 agent 直接提议 Group 划分：
- Group 数量和命名
- 分类主轴（按主题 / 按阶段 / 按产出类型）——说清楚为什么选这个主轴
- 是否需要 Sub-Group（初始阶段保守，宁可少不要多）

输出提议，等用户 confirm 或调整。

**路径 B：有存量内容**

在 retrieve-agent 的理解基础上，派发 group-agent 做分组分析：

**必须要求 subagent 先读 `agents/group-agent.md`。**

```
请先阅读 agents/group-agent.md，将其作为你的工作指引。
对以下文档集进行分组分析，目标是为新建 KB 提议初始 Group 结构：

KB 用途描述：[用户提供的描述]
内容理解（来自 retrieve-agent）：[retrieve-agent 的总结]

存量文档：
[文档列表 + 摘要]
```

group-agent 的推荐方案呈现给用户 confirm。

### Step 3：评估 INDEX 必要性

结构确定后，对每个 Group 评估是否需要 INDEX：

- 文档数 < 4 篇且主题单一 → 可以不建 INDEX，在 ROOT INDEX 里直接描述这几篇文档
- 文档之间有明显关系或层次 → 需要 INDEX
- 文档数 ≥ 4 篇 → 需要 INDEX

INDEX 不是目录，是**这个 Group 的认知地图**——只有当它能提供超越"列出文件名"的理解价值时，才有必要存在。

### Step 4：搭骨架

用户 confirm 后，创建：
- 每个 Group 的文件夹
- 需要 INDEX 的 Group：创建 INDEX 页，内容基于对存量文档的理解写出（不留空）
- ROOT INDEX 页：基于整体理解写出，描述 KB 的认知地图
- 📥 Inbox 文件夹（无 INDEX）
- KB metadata / 简介

**INDEX 从一开始就要有实质内容**，不能只写"待填充"——init 时已经通过 retrieve-agent 理解了内容，没有理由留空。

### Step 5：输出结构摘要

展示创建好的结构 + INDEX 内容预览，告知用户：存量内容现在需要通过 add 正式放置到对应位置。

---

## 注意

- init 只建结构，存量内容的正式放置走 add（replace 会找最优位置）
- Inbox 默认内置，不需要用户声明
- Group 数量初始保守，后续可以通过 regroup 扩展
- 存量内容较多时，retrieve-agent 可以分批理解，不需要一次全部传入
