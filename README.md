[简体中文](README_zh.md)

# Epoch Doc

**An AI-native knowledge base maintenance methodology.**

A knowledge base is not a storage warehouse — it is the externalization of a team's current understanding. As thinking evolves, the knowledge base must evolve with it. Epoch Doc's goal is to let AI handle structural maintenance, leaving humans to do just two things: **put new content in, and review AI's change proposals.**

---

## Core Philosophy

**A knowledge base is fluid, not static.** Input doesn't just add — it pushes back, corrects, and reorganizes existing content. Good structure makes future adjustments local, not global rebuilds.

**Structure is the materialization of cognition.** How you group things is an epistemological statement. A good classification axis holds as content doubles; a bad one fails as it grows.

**Dependencies are the skeleton.** When one assumption changes, every conclusion that depends on it needs review. A KB without explicit dependency declarations will see its miss rate rise systematically with scale.

**INDEX is understanding, not a table of contents.** AI navigates the KB starting from INDEX, always. The quality of INDEX directly determines the system's overall intelligence.

> Full philosophy: `references/philosophy.md` · Scenario references: `examples/`

---

## Quick Start

### Step One (Required): Connect to Your Knowledge Base

Epoch Doc is platform-agnostic. Before anything else, run `specialize` to map Epoch Doc's concepts to your specific platform:

```
$epochdoc specialize
```

AI will ask which platform you use (Feishu / Obsidian / Notion / local folder), what the KB is for, and where you'd like the mapping config stored. After setup, the `$epochdoc:kb` identifier becomes active and all operations are ready to use.

**Without this step, nothing works.**

---

### Then Pick Your Path

**🗂 Already have an existing knowledge base you want AI to manage**

You don't need to rebuild anything. Just tell AI:

> "Help me look at the current KB structure and identify what's off"

AI reads the INDEXes, gives you a structural analysis — misplaced documents, confused Groups, undeclared dependencies. You review, say which to apply, AI executes.

---

**📄 Have new content to store**

You just finished a product meeting, or read a great competitive analysis. Just give AI the content:

> "Store today's meeting conclusions in the KB"

AI scans for conflicts (if the new strategy changes your north star metric, it'll flag the articles still based on the old one), then finds the best place for the new content. You confirm, AI handles the rest.

---

**🔍 Want to work based on KB content**

Writing a product plan and need context on competitive landscape and user segmentation. Just ask:

> "Summarize our current view on the competitive landscape"

AI synthesizes relevant KB content into context — current valid judgments, overturned historical thinking, whether recent inputs have changed key premises. You work on top of that, tell AI to store whatever you produce.

---

**🏗 Starting from scratch**

Run:

```
$epochdoc init
```

Tell AI what the KB is for and whether there's any existing content. AI designs an initial structure, you confirm, and you start dropping content into the Inbox.

---

### Day-to-Day: Just Talk Normally

Once configured, you don't need to remember any commands. Just talk to AI:

- "Store what we just discussed" → AI calls `add`
- "Find our thinking on growth strategy" → AI calls `retrieve`
- "I updated this document" → AI calls `modify` and checks dependencies
- "This Group is getting messy, help me reorganize" → AI calls `regroup`

After identifying your intent, AI will **confirm what it's about to do before touching the KB.**

`$epochdoc <command>` is only for precise control, bypassing AI's intent inference.

---

## Architecture

```
kb-maintain/
├── SKILL.md                        ← Main agent entry point, operation routing
├── agents/                         ← Subagent system prompts (main agent cannot read)
│   ├── retrieve-agent.md           ← Retrieval, synthesis, history tracing
│   ├── diff-agent.md               ← Semantic diff with confidence analysis
│   ├── group-agent.md              ← Grouping analysis, Pyramid Principle + MECE
│   └── graph-agent.md              ← Dependency graph traversal, propagation analysis
├── references/
│   ├── structure.md                ← KB structure definitions
│   ├── relations.md                ← Relation system specification
│   ├── philosophy.md               ← Epistemological foundations
│   └── ops/
│       ├── ingestion/              ← add · modify
│       ├── retrieval/              ← retrieve
│       ├── structure/              ← init · replace · move · regroup · extract
│       ├── relations/              ← link · impact
│       ├── maintenance/            ← validate · align
│       ├── atomic/                 ← diff · merge
│       └── meta/                   ← specialize
└── examples/                       ← Scenario-specific structure design references
```

### Agent Architecture

Epoch Doc uses a two-layer main agent + subagent architecture. The main agent reads `SKILL.md` and op definitions, handling orchestration and user interaction. It **cannot read the `agents/` directory** — those files are reserved for subagents operating in clean contexts.

| Subagent | Role | Dispatched by |
|----------|------|---------------|
| retrieve-agent | Retrieval, synthesis, history tracing | `retrieve` |
| diff-agent | Semantic diff with confidence scoring | `diff` |
| group-agent | Multi-scheme grouping analysis, Pyramid + MECE | `regroup` |
| graph-agent | Dependency graph traversal, propagation analysis | `impact` |

For larger tasks, multiple read-only subagents can be dispatched in parallel, with the main agent synthesizing results.

---

## Operations Reference

**Ingestion**
| Op | Description |
|----|-------------|
| `add` | Store new content. Auto-detects conflicts: no conflict → place via `replace`; conflict → `diff` → `merge` |
| `modify` | Triggered on substantive document changes. Lightweight (local edits) or full path (`impact` + `diff`) |

**Retrieval**
| Op | Description |
|----|-------------|
| `retrieve` | Retrieve context. Supports four intent types: current state / history & evolution / range / dependency |

**Structure**
| Op | Description |
|----|-------------|
| `init` | Build initial skeleton. With existing content: `retrieve` to understand first, then `regroup` to design |
| `replace` | Find optimal position for a document. Evaluates topic fit, peer-level match, MECE, stability |
| `move` | Migrate document to new position. Handles ref updates, INDEX sync, empty Group cleanup |
| `regroup` | Restructure Groups. Large-scale regroups use plan-review dual group-agent mode |
| `extract` | Extract a section into a standalone document, leaving a reference in the original |

**Relations**
| Op | Description |
|----|-------------|
| `link` | Declare / modify / remove `depends_on` / `extracted_from` / `supersedes` relations |
| `impact` | View a document's full dependency graph and propagation scope |

**Maintenance**
| Op | Description |
|----|-------------|
| `validate` | Fast structural integrity check (dead refs / orphans / empty Groups / relation mismatches). Auto-runs after every write |
| `align` | Deep semantic alignment check (INDEX summaries vs document content). Run periodically |

**Atomic** *(called by higher-level ops; can also be triggered directly)*
| Op | Description |
|----|-------------|
| `diff` | Absolute diff (shell) or semantic diff (diff-agent). Propagation analysis appended automatically |
| `merge` | Execute changes from a human-confirmed diff report |

**Meta**
| Op | Description |
|----|-------------|
| `specialize` | Concretize Epoch Doc for a specific platform. Generates mapping context + KB entry, establishes `$epochdoc:kb` identifier |

---

## About `$epochdoc:kb`

Every Epoch Doc knowledge base needs a `$epochdoc:kb <name>` identifier placed somewhere AI will definitely read:

- **Skill file** → in the `description` field
- **AGENTS.md** → at the very top of the file
- **System prompt** → in the opening paragraph

Without this identifier, AI has no idea which KB to operate on — the methodology cannot function. One agent can hold multiple valid knowledge bases simultaneously. `specialize` handles this configuration automatically.
