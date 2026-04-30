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

如果 KB 已有存量文档，**先执行 `retrieve`**（读 `references/ops/retrieval/retrieve.md`），对所有存量文档做范围检索，深入理解各文档的核心主题、认知用途、相互关系。

不能直接跳到分组——对内容的理解质量直接决定了初始结构的合理性。retrieve 的输出作为下一步分组的输入。

### Step 2：提议 Group 划分

**路径 A：从零开始（无存量内容）**

根据用户对 KB 用途的描述，主 agent 直接提议 Group 划分：
- Group 数量和命名
- 分类主轴（按主题 / 按阶段 / 按产出类型）——说清楚为什么选这个主轴
- 是否需要 Sub-Group（初始阶段保守，宁可少不要多）

输出提议，等用户 confirm 或调整。

**路径 B：有存量内容**

在 retrieve 理解的基础上，**执行 `regroup`**（读 `references/ops/structure/regroup.md`），对存量文档集做分组分析，提议初始 Group 结构。

regroup 的推荐方案呈现给用户 confirm。

### Step 3：评估 INDEX 必要性

结构确定后，对每个 Group 评估是否需要 INDEX：

- 文档数 < 4 篇且主题单一 → 可以不建 INDEX，在 ROOT INDEX 里直接描述这几篇文档
- 文档之间有明显关系或层次 → 需要 INDEX
- 文档数 ≥ 4 篇 → 需要 INDEX

INDEX 不是目录，是**这个 Group 的认知地图**——只有当它能提供超越"列出文件名"的理解价值时，才有必要存在。

### Step 4：搭骨架

用户 confirm 后，创建：
- 每个 Group 的文件夹
- 需要 INDEX 的 Group：创建 INDEX 页，内容基于 retrieve 的理解写出（不留空）
- ROOT INDEX 页：基于整体理解写出，描述 KB 的认知地图
- 📥 Inbox 文件夹（无 INDEX）
- KB metadata / 简介（包含 `$epochdoc:kb <名称>` 标识）

**INDEX 从一开始就要有实质内容**，不能只写"待填充"。

### Step 5：输出结构摘要

展示创建好的结构 + INDEX 内容预览，告知用户：存量内容现在需要通过 add 正式放置到对应位置。

---

## 注意

- init 只建结构，存量内容的正式放置走 add
- Inbox 默认内置，不需要用户声明
- Group 数量初始保守，后续可以通过 regroup 扩展
