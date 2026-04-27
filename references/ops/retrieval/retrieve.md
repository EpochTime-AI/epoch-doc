# 操作：retrieve

从 KB 中检索相关内容，用于后续工作（讨论、规划、分析等）的上下文基础。

retrieve 涉及大量上下文读取，由专职 retrieve-agent 在干净上下文中执行。

支持四种检索意图：现状检索、历史/演化检索、范围检索、依赖检索。retrieve-agent 会根据问题自动判断意图，无需用户显式说明。

---

## 主 agent 的职责

### Step 1：收集导航材料

读取 ROOT INDEX 和语义相关的 Group INDEX，作为 retrieve-agent 的导航入口。不需要预先判断要读哪些具体文档——这是 retrieve-agent 的职责。

### Step 2：派发 retrieve-agent

**必须要求 subagent 先读 `agents/retrieve-agent.md`。**

```
请先阅读 agents/retrieve-agent.md，将其作为你的工作指引。
执行以下检索任务：

用户问题：[原始问题或任务描述]

ROOT INDEX：
[ROOT INDEX 内容]

相关 Group INDEX（初步判断相关的 Group）：
[Group INDEX 内容，含关系图谱区]
```

如果 retrieve-agent 在导航中发现需要读入更多 Group 的 INDEX（用户问题的范围比初步判断更广），主 agent 补充提供，不要求 retrieve-agent 自行访问文件系统。

### Step 3：回收并呈现结果

retrieve-agent 的输出直接呈现给用户。如果 retrieve-agent 标注了"INDEX 明显过时"，提示用户考虑运行 align。

---

## 注意

- retrieve 是只读操作，不触发任何写入
- 检索结果作为后续工作（讨论、规划等）的上下文，不自动存回 KB
- 若用户在检索后产出了新内容，走 add 流程存入
