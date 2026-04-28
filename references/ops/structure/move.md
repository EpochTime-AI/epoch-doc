# 操作：move

把一篇文档从当前位置迁移到另一个位置，并处理所有因迁移产生的引用更新。

move 是纯结构性操作，不修改文档内容本身。

---

## 触发时机

- 用户显式声明"把 X 移到 Y"
- align 报告发现某文档语义上更适合另一个 Group
- replace 对已有文档重新评估后建议移动

---

## 过程

### Step 1：理解源和目标的上下文

**派发 retrieve-agent 做双向理解。**

同时理解两件事：
1. 源文档当前所在 Group 的认知地图（移走后，这个 Group 的 INDEX 需要怎么调整）
2. 目标位置的认知地图（移入后，是否真的平级匹配）

**必须要求 subagent 先读 `agents/retrieve-agent.md`。**

```
请先阅读 agents/retrieve-agent.md，将其作为你的工作指引。
执行以下范围检索任务：

用户问题：请分别理解以下两个 Group 的内容和认知范围，
以及待迁移文档在源 Group 中的位置和作用。

待迁移文档：[文档名 + 摘要]
源 Group INDEX：[INDEX 内容]
目标 Group INDEX（如已存在）：[INDEX 内容]
```

### Step 2：确定目标位置

如果用户已经指定了具体位置，直接进行。

如果用户只是说"帮我找个更合适的地方"，调用 replace（读 `references/ops/structure/replace.md`）找到最优目标位置。replace 会处理目标位置不存在时的新建 Group 逻辑。

### Step 3：扫描引用

**派发 graph-agent 找出所有指向此文档的引用。**

**必须要求 subagent 先读 `agents/graph-agent.md`。**

```
请先阅读 agents/graph-agent.md，将其作为你的工作指引。
执行以下依赖图分析：

目标文档：[文档名]
传播方向：backward（找出所有依赖此文档的文档）

关系图数据：[相关 Group 的 INDEX 关系图谱]
```

引用来源包括：
- 其他文档 frontmatter 里的 `depends_on` 声明
- INDEX 关系图谱里的入向关系记录
- 其他文档正文里的文字 ref（`→ 详见 [文档名]`）

### Step 4：输出迁移提案

```
## Move 提案

迁移：竞争定位框架
  从：产品策略 / 竞争定位框架
  到：竞争分析 / 竞争定位框架

引用更新（N 处）：
  ① Q2产品优先级（frontmatter depends_on）→ 路径不变，文档名不变，无需更新
  ② 产品策略 INDEX 关系图谱 → 需要移除入向关系记录
  ③ 战略洞见 / 增长飞轮（正文 ref）→ 链接路径需要更新

INDEX 影响：
  产品策略 INDEX → 移除「竞争定位框架」条目
  竞争分析 INDEX → 新增「竞争定位框架」条目
  竞争分析 INDEX 关系图谱 → 继承原有入向关系

confirm 或调整：___
```

### Step 5：执行

用户 confirm 后：

1. 将文档移动到目标位置
2. 更新正文 ref（路径变更的）
3. 更新源 Group 的 INDEX（移除条目）和关系图谱（移除入向关系）
4. 更新目标 Group 的 INDEX（新增条目）和关系图谱（继承入向关系）
5. 更新 ROOT INDEX 中对源 Group 和目标 Group 的描述（二者认知内容均已变化，无论是否涉及 Group 创建/删除，都需要更新）
6. **检查源 Group 是否已空**：若移动后源 Group 内没有任何文档，提示用户确认是否删除该 Group 及其 INDEX，并同步更新 ROOT INDEX
7. **重新评估源 Group 的 INDEX 必要性**：若移动后源 Group 文档数 < 4 且主题单一，提示 INDEX 可能已无必要，建议人工确认是否移除
8. 自动运行 validate 确认结构完整性

---

## 注意

- frontmatter 里的 `depends_on` 使用文档名，不包含路径，迁移后通常不需要更新
- 正文里的文字 ref 如果写的是文档名（而非路径），迁移后也不需要更新——这是推荐的 ref 写法
- 如果目标位置是新建的 Group，replace 会处理 Group 创建，move 只负责文档迁移本身
