# 原子操作：diff

对两份内容进行对比，输出结构化差异报告。

diff 由 `add` 在检测到冲突时自动调用，也可以单独触发。

---

## 两种模式

### 绝对 diff

用于双方在结构上大体同构的情况：内容可以逐行或逐文件对齐，差异是字面上的增删改。

**适用场景：**
- 两个版本的知识库结构对比（A 版本 vs B 版本）
- 两个版本的 skill 文件对比
- 同一文档的新旧版本对比

**执行前澄清：** 若用户未明确指定对比的两个对象（A 和 B 分别是什么、路径在哪里），先向用户确认，不得自行假设。

**执行方式：两段式，先目录再内容。**

```bash
# 第一段：目录结构变化（快速定位有哪些文件发生了变化）
diff -rq A/ B/

# 第二段：对有变化的文件，逐一看内容差异
diff -u A/path/to/file.md B/path/to/file.md
```

输出示例：

```
## 绝对 Diff：skill-v1/ > skill-v2/

### 目录结构变化
新增：references/ops/structure/move.md
删除：references/ops/core/retrieve.md
变更：SKILL.md, references/ops/atomic/diff.md

### 文件内容变化

SKILL.md
  − | `retrieve` | `references/ops/core/retrieve.md` |
  + | `retrieve` | `references/ops/retrieval/retrieve.md` |
  + **底层原子操作** 节新增 diff / merge 条目

references/ops/atomic/diff.md
  − diff 是 ingest 的第一步
  + diff 由 add 在检测到冲突时自动调用
```

**注意：** 如果绝对 diff 结果比较复杂（大量文件变更、变更内容语义不明显），对涉及实质内容变化的文件启动语义 diff，做进一步分析。

---

### 语义 diff

用于双方不具有结构同构性的情况：无法逐行对齐，需要理解语义才能判断影响。

**适用场景：**
- 新的输入内容（讨论结果、外部文档）vs 现有知识库（最常见的情况）
- 总括型输入 vs KB 分散的原有内容
- 两篇主题相关但结构不同的文档

**由 diff-agent 在干净上下文中执行。** 见下方派发说明。

---

## 如何选择模式

```
双方结构同构？（可以逐文件/逐行对齐）
  是 → 绝对 diff
        ↓ 结果复杂或涉及实质内容变化？
        是 → 对相关文件追加语义 diff
  否 → 语义 diff
```

---

## 语义 diff：主 agent 的职责

### Step 1：收集材料

- 读取新内容（Inbox 条目或传入文本）
- 读取所有 Group 的 INDEX，确定对比范围
- 如果 KB 体量大，判断新内容与哪些 Group 语义相关，缩小范围

### Step 2：明确 diff 方向

以 `A > B` 格式声明方向：
```
《战略复盘 Q1》> KB（产品策略 + 战略洞见 Group）
```
`A > B` 表示：以 A 为新版本，对照 B 的现有内容做分析。

### Step 3：派发 diff-agent

**必须要求 subagent 先读 `agents/diff-agent.md` 作为其系统提示。**

```
请先阅读 agents/diff-agent.md，将其作为你的工作指引。
然后执行以下 diff 任务：

方向：《战略复盘 Q1》> KB（产品策略 + 战略洞见 Group）

A（新内容）：
[新内容全文]

B（KB 内容）：
[相关 Group 的 INDEX + 需要深入对比的文档全文]
```

### Step 4：回收结果

subagent 输出影响报告后，主 agent 将报告呈现给用户。**等待用户 review 和 confirm，不自动进入 merge。**

---

## 语义 diff 输出格式

报告分三层：**总览 → 逐条提案 → 决策脚手架**。完整格式规范见 `agents/diff-agent.md` 第四节。

```
## Diff：《战略复盘 Q1》> KB（产品策略 + 战略洞见）

### 上下文补齐记录
无需补齐

### 概览
影响范围：3 篇文档，2 个 Group
推翻 ×1  修改 ×1  新建 ×1  结构建议 ×1
不受影响：4 篇

### 变更提案

① [推翻 · 高置信度] 产品策略 · 竞争定位框架
冲突：
  现有  ▸  竞争象限按「价格 × 功能」划分
  新内容 ▸  价格已非核心维度，应改为「生态整合度 × 响应速度」
建议  ▸  归档原文，新建「竞争定位框架 v2」

...

### 你的决定
直接说「全部」，或逐条指定：
「①approve ②adjust:不归档直接修改 ③skip」

  ①  ___
  ②  ...
```

## 传播影响分析

语义 diff-agent 输出报告后，主 agent 追加派发 graph-agent 分析传播影响：

**必须要求 subagent 先读 `agents/graph-agent.md`。**

```
请先阅读 agents/graph-agent.md，将其作为你的工作指引。
基于以下 diff 结果，分析传播影响：

直接受影响文档：[diff 报告中推翻/修改的文档列表]
传播方向：forward

关系图数据（相关 Group 的 INDEX 关系图谱区）：
[INDEX 关系图谱内容]
```

如果 KB 关系图为空，跳过此步，注明"关系图为空，无传播分析"。

---

## 注意

- 主 agent 只做材料收集和派发，不自行执行语义分析
- 绝对 diff 由主 agent 直接执行（shell 指令），不需要派发 subagent
- 语义 diff 派发时必须传入足够的原始内容，不能只传摘要
- diff 完成后结果由主 agent 回收呈现，merge 仍由主 agent 负责执行
