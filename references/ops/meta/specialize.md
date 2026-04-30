# 操作：specialize

将 Epoch Doc 方法论具体化到某个目标知识库平台，生成最小化的映射上下文，并建立知识库标识。

---

## 触发时机

- 用户想把 Epoch Doc 用于某个具体平台（飞书、Obsidian、Notion、本地文件夹等）
- 用户说"帮我把这个用到 xxx 上"、"我想在 xxx 建一个 KB"

---

## 过程

### Step 1：搞清楚目标

向用户确认：
- **目标平台是什么**（飞书知识库 / Obsidian vault / Notion / 本地 markdown 文件夹 / 其他）
- **知识库的用途**（一句话，用于后续命名和结构建议）
- **现有内容**（从零开始，还是已有内容需要迁移）

---

### Step 2：穷尽 Epoch Doc 的结构单元

列出所有需要被映射的 Epoch Doc 原语：

| 原语 | 说明 |
|------|------|
| KB | 整个知识库的根容器 |
| ROOT INDEX | 整个 KB 的认知地图文档 |
| Group | 文档的容器，可嵌套 |
| Sub-Group | 嵌套的 Group |
| INDEX 页 | 每个 Group 的认知地图（非必须） |
| Document | 内容单元 |
| frontmatter | 文档元数据（depends_on / extracted_from / supersedes） |
| INDEX 关系图谱区 | INDEX 页内记录入向依赖关系的部分 |
| Archive | 每个 Group 局部的归档区 |
| Inbox | 全局暂存区 |
| $epochdoc:kb 标识 | KB 的身份声明 |

---

### Step 3：搞清楚目标平台的组织方式

分析目标平台的基本组织单元：
- 最基本的**容器**是什么（文件夹、数据库、页面层级...）
- 最基本的**内容单元**是什么（页面、.md 文件、卡片...）
- 是否原生支持 frontmatter / metadata
- 是否支持嵌套层级，支持几层
- 有哪些**固有约束**（飞书：文档名不支持某些字符；Obsidian：文件名即文档名...）

---

### Step 4：构建映射

将两边的单元一一对应，注意：
- 如果目标平台没有对应原语，需要**建立约定**（比如"INDEX 页"在不支持 frontmatter 的平台上用特定命名约定实现）
- 如果某个映射有多种可行方案，列出并说明取舍

**常见平台的参考映射：**

飞书知识库：
```
KB            = 一个 wiki
Group         = 文件夹
INDEX 页      = 文件夹下第一个页面，命名为「INDEX」
Document      = 普通页面
frontmatter   = 页面顶部的 callout 块（飞书不支持原生 frontmatter）
关系图谱区    = INDEX 页内的一个固定表格区块
Archive       = 每个文件夹下的「归档」子文件夹
Inbox         = 根目录下的「📥 Inbox」文件夹
```

Obsidian：
```
KB            = vault 或其中一个顶层文件夹
Group         = 文件夹
INDEX 页      = 与文件夹同名的 .md 文件（如 ProductStrategy/ProductStrategy.md）
Document      = .md 文件
frontmatter   = 原生 YAML frontmatter（完整支持）
关系图谱区    = INDEX.md 内的固定 section
Archive       = 每个文件夹下的 _archive/ 子文件夹
Inbox         = 根目录下的 _inbox/ 文件夹
```

---

### Step 5：生成映射草案，询问用户

输出一个最小映射草案，并提出三个问题：

**1. 知识库命名：** 这个 KB 叫什么名字？（用于 $epochdoc:kb 标识）

**2. 上下文存放位置：** 映射上下文应该放在哪里？

| 选项 | 适用场景 |
|------|---------|
| 作为一个独立的 skill 文件 | 使用 Claude 的 skill 系统 |
| 写入 AGENTS.md | 使用 Claude Code 或类似 agent 环境 |
| 写入系统提示 | 固定的 API/应用场景 |
| 其他（用户指定） | 用户有特殊需求 |

**3. 知识库入口：** 目标 KB 的具体入口在哪里？（URL、路径等，用于上下文中的入口声明）

---

### Step 6：生成最终上下文

根据用户回答，生成**最精简**的映射上下文。只包含两件事：映射关系 + 知识库入口。不写任何操作说明（那是 SKILL.md 的职责）。

**输出格式：**

```markdown
# Epoch Doc × [平台名] × [KB 名称]

$epochdoc:kb [KB 名称]

## 知识库入口
[具体 URL 或路径]

## 映射关系
| Epoch Doc | [平台名] 实现 |
|-----------|-------------|
| KB | [具体描述] |
| Group | [具体描述] |
| INDEX 页 | [具体描述] |
| Document | [具体描述] |
| frontmatter | [具体描述] |
| 关系图谱区 | [具体描述] |
| Archive | [具体描述] |
| Inbox | [具体描述] |
```

**精简原则：** 每个映射描述控制在一句话以内。AI 读这个上下文只需要 30 秒就能理解"在这个平台上 X 对应 Y"。

---

### Step 7：apply 上下文

按用户选择的位置存放上下文，并确保 `$epochdoc:kb [名称]` 出现在 AI **绝对会读到**的位置：

- skill 文件 → 写入 skill 的 `description` 字段
- AGENTS.md → 写在文件最顶部
- 系统提示 → 写在开头段落

**验证：** 上下文 apply 完成后，执行一次 `validate`，确认 KB 结构符合 Epoch Doc 要求（或列出需要初始化的内容）。

---

## 注意

- 映射上下文必须是最精简的，不是教程，不是说明书。它的唯一职责是让 AI 知道"这个平台上的 X 对应 Epoch Doc 的 Y"
- 如果目标平台有根本性的限制（比如不支持任何形式的 metadata），需要在映射草案里明确说明折中方案，并提示用户该折中的代价
- specialize 完成后，KB 的日常维护完全走标准 Epoch Doc ops，映射上下文只是让 AI 知道如何把操作"翻译"到具体平台
