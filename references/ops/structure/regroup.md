# 操作：regroup

调整 KB 的 Group 结构。当页面之间具有非常鲜明的同级关联，或用户显式声明需要调整时触发。

**执行前澄清：** 若用户未明确说明操作范围，先向用户确认，不得自行扩展范围至上下文中能接触到的所有内容。

---

## 触发来源

**AI 主动建议（来自 diff 或 align）：** 某些页面聚合明显，或某个 Group 变得臃肿，用户 confirm 后进入本操作。

**用户显式声明（随时可触发）：**
```
"重新整理一下 KB 结构"
"把这三篇放进一个新 Group，叫竞争分析"
"把增长飞轮从营销移到战略洞见"
"产品策略太大了，帮我拆一下"
```

---

## 过程

### Step 1：判断规模与路径

| 声明类型 | 路径 |
|---------|------|
| 指定了具体文档的移动方向 | 主 agent 直接生成提案，跳过 group-agent |
| 范围模糊或需要 AI 探索方案，且涉及 Group 数 ≤ 3 | 单 group-agent 分析 |
| 涉及 Group 数 > 3，或跨越多个顶层 Group 的重组 | plan-review 模式（见下） |

### Step 2a：主 agent 直接提案（指令明确时）

生成 before/after 结构树，标注新建/移出/不变，列出影响的 INDEX，等用户 confirm。

### Step 2b：单 group-agent 分析

**必须要求 subagent 先读主 `SKILL.md`，再读 `agents/group-agent.md`。**

派发时传入完整材料（不只是摘要）：

```
请先阅读主 SKILL.md 了解整体框架，再阅读 agents/group-agent.md 作为工作指引。
对以下文档集进行分组分析：

ROOT INDEX 完整内容：
[ROOT INDEX]

涉及范围的 GROUP INDEX 完整内容（含关系图谱区）：
[所有相关 Group 的完整 INDEX]

文档集（含标题、摘要、frontmatter 关系声明）：
[文档列表]

用户意图：[用户说的话]
```

### Step 2c：plan-review 模式（大型 regroup）

适用条件：涉及 Group 数 > 3，或跨越多个顶层 Group 的重组。

**Phase 1：Plan**

派发第一个 group-agent（同 Step 2b 的材料要求），要求其输出完整的 regroup 提案。

**Phase 2：Review**

在向用户展示提案之前，派发第二个 group-agent 作为 review agent：

```
请先阅读主 SKILL.md，再阅读 agents/group-agent.md 作为工作指引。
你的角色是 review agent，对以下 regroup 提案进行审查。

原始材料（与 plan agent 相同）：
[ROOT INDEX + 相关 GROUP INDEX + 文档集]

待审查提案：
[plan agent 的完整输出]

请输出：
结论：Done / Block

Blocking Issues（存在则为 Block）：
- [MECE 违反：哪些文档归属模糊或无处安放]
- [同层分类轴不一致]
- [编号逻辑无法自洽]
- [会导致 validate 报错的结构问题]

Non-blocking Issues（建议，不影响 Done）：
- [可以更优的编号顺序]
- [Group 命名可以更准确]
- [其他建议]
```

**Phase 3：迭代**

- 若 review 结论为 **Done**：将提案和 non-blocking issues 一并呈现给用户 confirm
- 若 review 结论为 **Block**：将 blocking issues 反馈给 plan agent，要求其修订提案，重新进入 Phase 2
- 最多迭代 3 轮；3 轮后仍有 blocking issues，将问题清单提交给用户人工决策

### Step 3：等待用户 confirm

用户可以选择提案、要求调整、或完全否决。

### Step 4：执行

用户 confirm 后：
1. 创建新 Group 文件夹（如有）
2. **处理编号级联**：若现有 Group 使用 `01 -`、`02 -` 编号，插入新 Group 时需重排后续编号，确保序列连续且逻辑顺序正确
3. 对每篇需要迁移的文档，调用 `move`（读 `references/ops/structure/move.md`）执行迁移
4. 重建所有涉及 Group 的 INDEX 页（含关系图谱区）
5. 更新 ROOT INDEX

---

## 注意

- group-agent 的探索结果是建议，用户可以选择其中一个方案、要求混合、或完全否决
- 新建 Group 的 INDEX 从零写，基于被移入文档的实际内容
- 编号重排时，只重排受影响的层级，不改变未涉及的 Group 编号
