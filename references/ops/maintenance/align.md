# 操作：align

深度校验 KB 的内容语义对齐，输出对齐报告。

align 是重型操作：需要读文档全文，派发 diff-agent 和 group-agent，适合周期性运行（而非每次写入后）。

与 validate 的区别：validate 回答"结构有没有问题"，align 回答"内容语义有没有对齐"。运行 align 之前建议先运行 validate 确保结构干净。

**执行前澄清：** 若用户未明确指定要对齐哪个知识库或哪个 Group，先向用户确认范围。

---

## 输入

无（全库检查），或用户指定某个 Group 的范围。

---

## 过程

### Step 1：读所有 INDEX（含关系图谱区）

了解 KB 当前声称的结构和关系图。

### Step 2：按优先级读文档全文

文档数量多时，优先顺序：
1. 最近有 ingest/merge 变更的文档（最可能出现 INDEX 未跟上的情况）
2. 有 `depends_on` 声明的文档（依赖关系变化时最容易产生语义漂移）
3. 长期未被任何操作触及的文档（evergreen 复审候选）
4. Archive 区文档（归档说明是否完整）

### Step 3：INDEX 内容对齐（派发 diff-agent）

对每篇需要检查的文档，派发 diff-agent 做对比：

**必须要求 subagent 先读 `agents/diff-agent.md`。**

```
请先阅读 agents/diff-agent.md，将其作为你的工作指引。
执行以下 diff：

方向：文档当前内容 > INDEX 现有摘要
（检查 INDEX 摘要是否准确反映了文档内容）

A（文档当前内容）：[全文]
B（INDEX 现有摘要）：[对应 INDEX 条目]
```

### Step 4：结构合理性（派发 group-agent）

对有明显聚合信号的 Group（文档数 > 10，或主题明显跨域），派发 group-agent 评估是否需要 regroup：

**必须要求 subagent 先读 `agents/group-agent.md`。**

```
请先阅读 agents/group-agent.md，将其作为你的工作指引。
对以下 Group 进行分组合理性评估：

当前 Group 名称：[Group 名]
Group 内文档：
[文档列表 + 摘要]

请评估：当前分组是否合理，是否有必要拆分或重组，如有建议请给出方案。
```

### Step 5：Evergreen 复审提示

标记长期未被任何操作触及的文档，提示人工确认是否仍然准确。不自动修改，只做提示。

---

## 输出格式

```
## Align 报告

### 概览
INDEX 不对齐：N 条  结构建议：N 条  Evergreen 复审：N 条
（结构问题不在此列，请先运行 validate）

---

### INDEX 内容不对齐

① [摘要过时] 战略洞见 INDEX · 增长飞轮条目
  现有摘要 ▸  「用户自增长为主要获客来源」
  实际内容 ▸  文档已于 2026-03 更新，第3点已修正为付费渠道主导
  建议  ▸  更新 INDEX 摘要

② [摘要缺失关键信息] 产品策略 INDEX · 北极星指标条目
  现有摘要 ▸  「核心指标定义」
  实际内容 ▸  文档包含指标定义、计算方式和历史演化，摘要信息量不足
  建议  ▸  扩充摘要至一句完整描述

---

### 结构建议

③ [可考虑 regroup] 产品策略 Group
  现有 14 篇，竞争相关 6 篇聚合明显（group-agent 分析结果）
  建议  ▸  单独成「竞争分析」Sub-Group

---

### Evergreen 复审

④ 战略洞见 · 用户心理模型（最后变更：2025-08，约8个月）
  建议  ▸  人工确认是否仍然准确，AI 不自动修改

---

### 你的决定

  ①  更新增长飞轮摘要          ___
  ②  扩充北极星指标摘要         ___
  ③  Regroup 产品策略           ___
  ④  Evergreen 复审（人工）     ___
```

---

## 注意

- align 不检查结构完整性（那是 validate 的职责）
- 建议在 align 之前先跑 validate，确保结构干净
- align 报告里的修复，执行后建议再跑一次 validate 确认没有引入新的结构问题
