# 演进与背景：三代能力迁移与关注度错位

> 版本：完整报告版
> 用途：理解为什么 repo map 先火、为什么 wiki 没跟上、以及为什么真正增长的是更宽的 `repository-scoped durable context for coding agents`

---

## 先给结论

如果只看这一篇，最值得先记住的是：

> **repo map 先火，不是因为知识层没价值；而是因为公开注意力先奖励了更即时、更可见的导航能力和 agent 执行能力。**

再往后，真正持续增长的也不是某个独立 wiki 产品，而是更宽的 `repository-scoped durable context for coding agents`。

本文件后面只做一件事：把这条判断背后的时间线和机制拆开讲清。

---

## 一、三代能力演进

### 阶段 A：压缩/导航优先时代（2023 — 2024 年中）

**主约束**：上下文稀缺，模型长程一致性有限，整仓喂给模型很贵很不稳。

**最优方法**：压缩 → 选择 → 导航 → 局部精修。

**代表**：Aider Repo Map——不让模型看完所有实现，先告诉模型"仓库里有什么、该先去哪看"。

**这不是过时做法**，而是对那个能力边界的高质量响应。在大仓、高精度改动、成本敏感场景、局部精修中，它仍然是高价值底座。

### 阶段 B：长上下文/全仓可摄取时代（2024 年中开始加速）

**关键能力变化**：
- 2024-02：Google Gemini 1.5 — 1M token context
- 2024-05：Gemini 1.5 Pro 广泛可用
- Google 继续推 2M token

**改变了什么**：社区开始相信"整仓级理解"在工程上可尝试。pack / ingest / summarize / repo-to-doc 路线更有吸引力。

**代表**：repomix、gitingest、open-repo-wiki 这波工具的出现是能力边界扩张的自然结果。

### 阶段 C：推理 + agentic coding + 持久知识层时代（2025 开始成形）

**关键能力变化时间线**：

| 时间 | 事件 | 意义 |
|---|---|---|
| 2025-02-24 | Anthropic Claude 3.7 Sonnet + Claude Code | Extended thinking + agentic coding 进入主流 |
| 2025-03-25 | Google Gemini 2.5 | 强调 reasoning + advanced coding + agentic |
| 2025-05-16 | OpenAI Codex 预览 | 并行多任务 cloud coding agent |
| 2025-11-13 | Google Code Wiki | 持续更新的结构化知识层 + 聊天 + 自动图表 |
| 2026-02-02 | OpenAI Codex app | 编排、监督、协作 |
| 2026-02-11 | OpenAI Harness engineering | Agent-readable systems，多 agent 协同，长周期任务 |

**社区主问题升级**：
- 不再只是"怎么把仓库塞进上下文"
- 而是"怎么让强模型/agent 持续工作"、"怎么给 agent 稳定环境"、"怎么让仓库知识变成可复用的系统级资产"

---

## 二、注意力没有从 repo map 直接跳到 wiki

这是最容易误判的点。按时间轴看，社区重心的迁移更像：

```
1. 怎么压缩仓库给模型（repo map 时代）
        ↓
2. 怎么让模型/agent 真正能在仓库里工作（agentic coding 热度爆发）
        ↓
3. 怎么给 agent 长期知识层和系统级可读性（durable context 逐步升温）
```

**中间隔着一层更吸睛的东西**：agent 会真的干活。Agent 执行更可见、更即时、更"wow"。

知识层的价值是：
- 稳态收益
- 长期复用
- 团队协作效率
- brownfield 冷启动成本下降

这些不如 agent 现场干活那样容易在社媒和 demo 中爆发。

---

## 三、机制图：为什么热度没线性转移

```mermaid
flowchart TD
  A["模型能力上升"] --> B["长上下文 / 更强推理 / 更强 tool use"]
  B --> C["旧约束部分缓解，但没完全消失"]
  C --> D["方法分化"]
  D --> D1["继续优化精确导航与局部控制"]
  D --> D2["开始建设 durable context / knowledge layer"]
  D1 --> E["公开注意力先流向更可见的能力跃迁"]
  D2 --> F["知识层价值同步上升，但热度转化滞后"]
  E --> G["agentic execution / multi-agent / harness"]
  G --> H["brownfield 最优栈从单一入口策略演化为分层组合"]
  F --> H
```

| 步骤 | 说明 | 对当前判断的意义 |
|---|---|---|
| 能力跃迁 | 模型真的比以前更能持续做任务了 | 问题从"能不能写"变成"怎么长期工作" |
| 旧约束部分缓解 | 上下文稀缺没那么致命，但导航仍重要 | repo map 不会突然失效 |
| 方法分化 | 一部分人优化导航，一部分人补 durable context | 问题从"单工具"变成"多层栈" |
| 热度分化 | 公开市场先奖励更可见的 agent 能力 | 知识层价值升，但不线性映射到 stars |
| 分层收束 | 入口 + 导航 + 知识 + 验证的组合 | brownfield 的合理长期路线 |

---

## 四、公开热度与实际采用价值的五种错位机制

### 1. 一次部署服务多人

- Entry 工具：一人见到 → 试用 → star（1人=1 star 通道）
- Knowledge 工具：一人部署 → 全团队用 → 多用户不会再 star
- **结果**：wiki 采用系统性低估

### 2. 入口层 = 单次 wow，知识层 = 长期复用

- Entry 工具：即时 demo 效果
- Knowledge 工具：第 3 次进同一仓库、onboarding 新人、多人共享理解、跨会话 agent 消费时才显现价值
- **结果**：entry 工具 star 转化更快

### 3. 工程负担 → 沉默采用

- OpenDeepWiki issues：Docker、DB、MCP、OAuth、性能、部署教程
- **结果**：采用了也是内部服务/自托管，不是公开试用 → "沉默采用"

### 4. 品类不稳定 → 发现效率低

- 用户还在问："这是 wiki 还是 docs 还是 knowledge base 还是 code search？"
- Entry 工具有稳定品类："AI coding assistant"
- **结果**：wiki 品类仍在形成中，搜索和传播效率低

### 5. 失败成本更高 → 决策更慢

- Entry 工具失败：影响当前任务
- Knowledge 工具失败：影响多人、多 agent、onboarding、架构判断
- **结果**：更谨慎的预承诺，更低试用率，但"认真部署"率可能更高

---

## 五、热度差异是结构性的，不是质量性的

**核心结论**：
- 热度差距是**结构性**的，不是质量差距
- Entry 层天然匹配公开关注度机制（试了就 star）
- Knowledge 层天然匹配组织部署机制（部署一次，多人用，不 star）

**Aider 更像"你先够到的第一把锤子"**。Wiki 更像"下一代 stack 的基础层"。**市场先加热锤子，后加热地基。**

---

## 六、采用摩擦矩阵

| 维度 | Entry 层（Aider/repomix/gitingest） | Knowledge 层（wiki/知识库） | 对热度的影响 |
|---|---|---|---|
| 首次使用时间 | 短 | 较长 | Entry 更快试用 → 更快 star |
| 首次价值感知时间 | 非常快 | 较慢（配置/生成/浏览后） | Knowledge 转化慢 |
| 和编码流的耦合度 | 非常强 | 中等/辅助 | Entry 更日常相关 |
| 个人开发者使用 | 高 | 中低 | Entry 更易自传播 |
| 部署复杂度 | 低-中 | 中-高 | Knowledge 试用门槛高 |
| 成本感知 | 可控 | 更高可见性 | Knowledge 像"项目"不像"试试" |
| Demo/传播力 | 非常强 | 中 | 市场叙事偏向即时结果 |
| 输出风险感知 | 局部错误 | 分布式错误 | Knowledge 更谨慎评估 |

---

## 七、真正增长的是什么

三层证据汇合后的判断：

> **真正增长的不是"独立 wiki 产品"的热度，而是 `repository-scoped durable context for coding agents` 作为工程基础设施的采用。**

形式是：
- AGENTS.md / CLAUDE.md（共享指令）
- plans/ / tasks/（任务计划和交接）
- docs/（模块文档和 runbook）
- repository-scoped memory / session summaries（跨会话记忆）
- validation（测试、lint、freshness check）

其中 repo-local 文件是最常见的落地子集，但不是全部；真正的对象是一整套仓库范围工件与机制，而不是某个单一产品。

---

## 八、对 brownfield 的意义

| 旧问题 | 新问题 |
|---|---|
| 怎么把仓库压缩给模型 | 怎么让强模型/agent 在老系统上长期稳定工作 |
| Aider 好还是 wiki 好 | 入口 + 导航 + 知识 + 验证该怎么搭配 |
| 选一个工具 | 搭一套分层栈，视条件渐进升级 |

**真正的下一代 brownfield 栈**不是 repo map 被 wiki 替代，而是：

1. **Entry / Navigation**：先把仓库带进来、找到相关区域
2. **Agentic Execution**：让强模型真的能做长程任务
3. **Knowledge Layer**：把探索结果沉淀成持续更新的共享上下文
4. **Validation**：用 tests / spec / drift control 防止错误知识扩散

四层都需要，顺序和投入深度视条件而定。
