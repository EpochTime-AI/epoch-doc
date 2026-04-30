[English](README.md)

# Epoch Doc

**AI 原生的知识库维护方法论。**

知识库不是仓库，是团队当前认知状态的外化。团队的思想在持续演化，知识库必须跟着演化。Epoch Doc 的目标是让 AI 承担结构维护工作，人只做两件事：**往里丢新内容，review AI 的变更提案。**

---

## 核心哲学

**知识库是流动的。** 输入不只是添加——它会推翻、修正、重组已有内容。好的结构让未来的调整是局部的，不是全局重构。

**结构是认知的物化。** 分组方式是认识论声明。好的分类轴在内容翻倍后仍然成立；坏的分类轴随内容增长失效。

**依赖关系是骨架。** 一个假设改变，所有依赖它的结论都需要复审。没有显式依赖声明的 KB，随规模增长漏判率会系统性上升。

**INDEX 是理解，不是目录。** AI 导航 KB 永远从 INDEX 开始。INDEX 的质量直接决定系统的整体智能水平。

> 完整哲学见 `references/philosophy.md`，典型场景（学习笔记库/团队战略库/活动组织库）见 `examples/`。

---

## 快速开始

### 第一步（必须）：告诉 AI 你的知识库在哪里

Epoch Doc 是通用方法论，不绑定任何平台。在使用一切之前，先运行 `specialize`，让 AI 和你的具体知识库建立连接：

```
$epochdoc specialize
```

AI 会问你几个问题：用的是什么平台（飞书/Obsidian/Notion/本地文件夹）、知识库大概是做什么的、配置存在哪里。完成后 `$epochdoc:kb` 标识生效，所有操作即可使用。

**没有这一步，方法论作废。**

---

### 然后按你的情况选路

**🗂 已有存量知识库，想让 AI 管起来**

不需要重建任何东西。直接跟 AI 说：

> "帮我看看现在的知识库结构，梳理哪些地方不合理"

AI 读 INDEX 给出结构分析——放错位置的文档、混乱的 Group、未声明的依赖关系。你 review，说哪些建议采纳，AI 执行。

---

**📄 有新内容要存进去**

刚开完产品会议，或者读了一篇很好的竞品分析。把内容给 AI：

> "把今天会议讨论的结论存进 KB"

AI 扫描现有内容找冲突（如果新战略改了北极星指标，它会标出还在用旧指标的文章），然后找最合适的位置放新内容。你确认，AI 处理。

---

**🔍 想基于 KB 做事**

要写产品规划，需要先看竞争格局和用户分层的上下文。直接问：

> "帮我整理一下我们现在对竞争格局的判断"

AI 读 KB 里相关的内容，整合成上下文——当前有效的判断、历史上被推翻的思路、近期新输入有没有改变关键前提。你在这个基础上工作，产出内容再说"存回去"。

---

**🏗 从零搭建新知识库**

运行：

```
$epochdoc init
```

告诉 AI 这个 KB 是做什么的，有没有存量内容。AI 帮你设计初始结构，你 confirm，开始用。

---

### 日常就是正常对话

配置好之后，不需要记任何指令。直接跟 AI 说话：

- "把刚才讨论的结论存进去" → AI 自动调用 `add`
- "帮我找一下增长策略的判断" → AI 自动调用 `retrieve`
- "这个文档我更新了一下" → AI 自动调用 `modify`，检查依赖
- "产品策略这块越来越乱了，帮我整理一下" → AI 自动调用 `regroup`

AI 识别到意图后，**会先确认它打算做什么，再动手。**

`$epochdoc <指令>` 格式仅在需要精确控制时使用，跳过意图推断直接路由。

---

## 架构

```
kb-maintain/
├── SKILL.md                        ← 主 agent 唯一入口，操作路由
├── agents/                         ← Subagent 系统提示（主 agent 不可读）
│   ├── retrieve-agent.md           ← 检索、整合、历史追溯
│   ├── diff-agent.md               ← 语义 diff，置信度分析
│   ├── group-agent.md              ← 分组分析，金字塔原理 + MECE
│   └── graph-agent.md              ← 依赖图遍历，传播影响
├── references/
│   ├── structure.md                ← KB 结构定义
│   ├── relations.md                ← 关系系统规范
│   ├── philosophy.md               ← 认识论基础
│   └── ops/
│       ├── ingestion/              ← add · modify
│       ├── retrieval/              ← retrieve
│       ├── structure/              ← init · replace · move · regroup · extract
│       ├── relations/              ← link · impact
│       ├── maintenance/            ← validate · align
│       ├── atomic/                 ← diff · merge
│       └── meta/                   ← specialize
└── examples/                       ← 典型场景的结构设计参考
```

### Agent 架构

Epoch Doc 采用主 agent + subagent 两层架构。主 agent 读 `SKILL.md` 和操作定义，负责编排和与用户交互，**不可读取 `agents/` 目录**。Subagent 在干净上下文里执行专项任务，由对应原子 ops 派发。

| Subagent | 职责 | 由哪些 op 派发 |
|----------|------|--------------|
| retrieve-agent | 检索、整合上下文，支持历史演化追溯 | `retrieve` |
| diff-agent | 语义 diff，含置信度和上下文补齐 | `diff` |
| group-agent | 多方案分组分析，金字塔原理 + MECE | `regroup` |
| graph-agent | 依赖图遍历，传播影响分析 | `impact` |

---

## 操作全览

**入库** · `add` 存入新内容（自动冲突检测）· `modify` 文档实质性变更

**检索** · `retrieve` 支持现状 / 历史演化 / 范围 / 依赖四种意图

**结构** · `init` 建立骨架 · `replace` 找最优位置 · `move` 迁移文档 · `regroup` 调整 Group 结构 · `extract` 抽离独立文档

**关系** · `link` 声明/修改/移除依赖关系 · `impact` 查看传播范围

**维护** · `validate` 快速校验结构完整性（每次写入后自动触发）· `align` 深度语义对齐（周期性运行）

**底层原子** · `diff` 绝对或语义对比 · `merge` 执行变更

**元操作** · `specialize` 具体化到某平台，建立 `$epochdoc:kb` 标识

---

## 关于 `$epochdoc:kb`

每个 Epoch Doc 知识库都需要一个 `$epochdoc:kb <名称>` 标识，放在 AI 一定会读到的位置：

- **skill 文件** → 写入 `description` 字段
- **AGENTS.md** → 写在文件最顶部
- **系统提示** → 写在开头段落

没有这个标识，AI 不知道该操作哪个 KB，方法论无法运作。一个 agent 可以同时持有多个有效知识库。`specialize` 会自动完成这个配置。
