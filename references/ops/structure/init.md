# 操作：init

建立 KB 的初始骨架。一次性操作，或对混乱 KB 做彻底重构时使用。

## 输入

- KB 名称
- 初始描述（几句话：这个 KB 是干什么的，大致覆盖哪些内容域）

如果用户没有给足够信息，先问清楚再进行。

## 过程

### Step 1：提议 Group 划分

根据用户提供的信息，走不同路径：

**路径 A：从零开始（无存量内容）**

根据用户对 KB 用途的描述，主 agent 直接提议 Group 划分：
- Group 数量和命名
- 分类主轴（按主题 / 按阶段 / 按产出类型）——说清楚为什么选这个主轴
- 是否需要 Sub-Group（初始阶段保守，宁可少不要多）

输出提议，等用户 confirm 或调整。

**路径 B：有存量内容需要整理**

如果用户有一批现有文档需要纳入 KB，派发 group-agent 对存量内容做分组分析，再提议初始结构。

```
请先阅读 agents/group-agent.md，将其作为你的工作指引。
对以下存量文档进行分组分析，目标是为新建 KB 提议初始 Group 结构：

KB 用途描述：[用户提供的描述]

存量文档：
[文档列表 + 摘要或标题]
```

group-agent 的推荐方案作为初始 Group 提案，呈现给用户 confirm。

### Step 2：搭骨架

用户 confirm 后，创建：
- 每个 Group 的文件夹
- 每个 Group 的空 INDEX 页（按 structure.md 中的 INDEX 格式）
- ROOT INDEX 页
- 📥 Inbox 文件夹（无 INDEX，无子结构）
- KB metadata / 简介

### Step 3：输出结构摘要

展示创建好的结构，告知用户下一步：把现有内容丢进 Inbox，走 ingest 流程。

## 注意

- **init 只建结构，不处理已有内容**——已有内容走 ingest
- Inbox 默认内置，不需要用户声明
- 初始 INDEX 页内容为空（只有标题和"由 AI 维护"的说明），等 ingest 填充
- Group 数量初始保守，后续可以通过 regroup 扩展
