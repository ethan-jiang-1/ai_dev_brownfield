# BMAD v6 多智能体在屎山中的编排实战

> **自包含深挖**：对应 `digested_spec/04-BMAD-v6多智能体与JIT上下文.md`。本篇不再复述 BMAD 的 Persona 列表和 JIT 概念，而是深挖五个棕地核心问题：**document-project 对百万行代码库的逆向扫描质量如何？Party Mode 的棕地辩论到底长什么样？一次完整 PRD→Epic→Code 到底要烧多少 Token/美元？Quick Flow 与 Full Method 的分流判据是什么？12+ Persona 提示词谁写、怎么写、如何保证它们反映遗留约束而非通用模板？**

---

## 一、document-project 的遗留扫描：百万行代码库怎么办

### 1.1 工作流机制

BMAD v6 为棕地项目提供了专用入口：`bmad-document-project`。其设计哲学是**先理解、再行动**——在你写任何新代码之前，让 AI 先扫描并文档化现有系统。

工作流有三种模式：

| 模式 | 触发条件 | 用途 |
|------|---------|------|
| Initial Scan | 首次运行、无 `project-scan-report.json` | 全量代码库结构分析、初始分类 |
| Full Rescan | `index.md` 已存在、用户选择重新扫描 | 代码库变更后的完整文档更新 |
| Deep-Dive | 用户指定模块/目录 | 特定区域的详尽文档化 |

状态管理通过 `project-scan-report.json` 实现，支持**断点续扫**——如果会话中断，24 小时内可从上次完成的步骤恢复，无需重新分析已处理的部分。

> 参见：[tool-bmad-method-brownfield-orchestration.md](../reference/tool-bmad-method-brownfield-orchestration.md)

扫描产出写入 `_bmad-output/project-knowledge/` 目录。另一个关键工作流 `bmad-generate-project-context` 则分析代码库以识别：

- 技术栈与版本
- 代码组织模式
- 命名约定
- 测试方法
- 框架特定模式

产出为 `project-context.md`，作为后续所有 Agent 的共享「宪章」。

### 1.2 百万行级代码库的现实约束

**BMAD 文档中没有公开过任何百万行级代码库的 document-project 案例。** 这是第一个需要清醒认识的现实。

当前约束链：

```
百万行代码库
  ↓ LLM 不能一次读入
document-project 只能按模块/目录逐步扫描
  ↓ 依赖 Agent 的文件发现与路由能力
每个模块的扫描受限于单次上下文窗口 (200K tokens ≈ ~100K 行代码)
  ↓ 意味着
任何超过 ~100K 行的单一模块需要 Deep-Dive 模式分批处理
  ↓ 人类必须
指导分批策略、校准产出质量
```

**关键推论**：对于 1M+ 行的单体应用或多仓库系统，document-project 不是「一键扫描」，而是需要**人类架构师驱动的渐进式发现过程**。你需要：

1. 先用 Initial Scan 获取顶层结构视图
2. 识别高优先级模块（通常是最频繁修改、最多 Bug、最关键业务的区域）
3. 对这些模块逐一运行 Deep-Dive
4. 人类校准每次 Deep-Dive 的产出——AI 是否正确识别了领域概念？是否遗漏了隐式依赖？

### 1.3 生成的 architecture.md 质量评估

BMAD 生成的 `project-context.md` 聚焦于**可机器消费的实现指南**，而非传统意义上的架构文档。其核心内容包括两部分：

1. **技术栈与版本**：框架、语言、工具的具体版本
2. **关键实现规则**：Agent 可能遗漏的非显而易见的模式和约定

文档明确指出其设计原则：

> Focus on what's unobvious — things agents might not infer from reading code snippets. Don't document standard practices that apply universally.

**棕地质量风险**：

| 风险 | 表现 | 缓解 |
|------|------|------|
| 识别过时模式为「约定」 | AI 将遗留反模式文档化为推荐实践 | Established Projects FAQ 中提供了选择机制：AI 检测约定后询问「Should I follow these existing conventions?」 |
| 遗漏隐式依赖 | 跨模块的运行时耦合在代码层面不可见 | 需要人类补充 project-context.md 中的 Critical Implementation Rules |
| 绿地偏差 | 生成的规则偏向最佳实践而非现有现实 | project-context.md 是活文档，需持续更新 |

Established Projects FAQ 中有一段关键对话逻辑：

> Quick Flow detects your conventions and asks: "Should I follow these existing conventions?" You decide: Yes → Maintain consistency with current codebase. No → Establish new standards (document why in spec).

这意味着 BMAD 在棕地中**不强制现代化**，但**会提供选择**。这比 vFunction 批评的「LLM 绿地偏差」更务实，但仍然依赖人类判断。

### 1.4 人类校准的现实路径

BMAD 官方推荐的棕地入门流程：

```
Step 1: 清理已完成的规划制品（避免 Agent 混淆）
  ↓
Step 2: 运行 bmad-generate-project-context（发现现有约定）
  ↓
Step 3: 人类审查并精炼 project-context.md
  ↓
Step 4: 维护高质量 docs/ 文档
  ↓
Step 5: 选择 Quick Flow（小变更）或 Full Method（大变更）
```

> 参见：Established Projects 指南 — https://docs.bmad-method.org/how-to/established-projects/

**核心发现**：BMAD 在棕地中的定位是**辅助发现而非自动理解**。它不声称能替代架构师对遗留系统的深度理解，而是提供结构化的发现工具让架构师更高效地工作。这与 Mechanical Orchard 的「运行时行为 > 源码」哲学形成互补——BMAD 做静态代码分析，Mechanical Orchard 做运行时行为捕获。

---

## 二、派对模式的棕地辩论

### 2.1 Party Mode 的设计意图

Party Mode（`bmad-party-mode`）的核心理念是打破线性交接的信息衰减：

> Run bmad-party-mode and you've got your whole AI team in one room — PM, Architect, Dev, UX Designer, whoever you need. BMad Master orchestrates, picking relevant agents per message. Agents respond in character, agree, disagree, and build on each other's ideas.

官方推荐的四大场景：
1. 有权衡的重大决策
2. 头脑风暴
3. 事后复盘（post-mortem）
4. Sprint 回顾与规划

### 2.2 棕地辩论的理论模型

当重构一个高耦合的遗留模块时，Architect/QA/Dev 三代理的对话流在理论上应该是这样的：

```
用户: "团队，我们的支付模块和订单模块高度耦合，每次改支付逻辑都会
      破坏订单流程。怎么解耦？"

Architect: "建议使用 Strangler Fig 模式。在现有接口层插入一个反腐层
           (Anti-Corruption Layer)，新的支付逻辑通过反腐层与订单模块
           交互，逐步替换直接调用..."

TEA/QA: "这个方案的可测试性有问题。当前支付模块 0% 测试覆盖，在没有
         Characterization Tests 的情况下插入反腐层，你怎么验证行为等效？
         建议先用 trace 工作流建立基线覆盖..."

Dev: "两个都有道理，但实操上反腐层会引入额外的延迟。我们的支付 SLA 是
      200ms。能否先做一个 Seam——在不改变调用路径的情况下添加观测点，
      用 Feature Flag 控制新旧路径切换？"

Architect: "同意 Dev 的渐进方案。修改建议：Phase 1 添加 Seam + 观测点，
           Phase 2 在 Seam 处插入反腐层，Phase 3 迁移调用方。每个 Phase
           的回滚策略是什么？"
```

这个模型展示了 Party Mode 的核心价值：**单一 Agent 倾向于过度自信地提出方案，多 Agent 对抗迫使每个方案被从不同角度审视**。

### 2.3 公开会话日志的现实

**截至 2026 年 3 月，没有找到任何公开的 BMAD Party Mode 棕地重构会话日志。**

这不完全意外：

1. Party Mode 的对话发生在用户本地 IDE 的聊天窗口中，没有内置的日志导出/分享机制
2. 企业用户通常不会公开包含遗留系统细节的对话
3. BMAD 官方文档中的 Party Mode 示例全部是**绿地场景**（认证服务设计、入职体验优化、单体 vs 微服务选型）

官方文档中的一个示例暗示了 Party Mode 的对抗性审查能力：

> You: "Okay team, our last sprint was a disaster. The authentication service went down three times. Who screwed this up?"
>
> Architect: "The design was sound..."
> Dev: "I followed the architecture doc exactly. The spec didn't account for concurrent session invalidation race conditions."
> PM: "Both of you missed the bigger issue — we didn't validate session management requirements in the PRD."
> TEA: "And I should've caught this in integration tests."

这个 post-mortem 场景最接近棕地现实——它涉及既有系统的故障分析，而非绿地设计。

### 2.4 Party Mode 的技术局限

PR #1569 揭示了 Party Mode 在长会话中的根本问题：

> **Root cause:** Party Mode often runs into the 50-100K token range, pushing the parent workflow's instructions into mid-context where they are no longer proactively recalled.

这就是 LLM 的 **lost-in-the-middle** 效应——上下文窗口的开头和结尾被很好地记忆，中间部分则被「遗忘」。当 Party Mode 消耗 50-100K tokens 后，父工作流的指令（位于上下文中段）会被 LLM 丢失。

PR #1569 添加了 Return Protocol 作为缓解方案，但贡献者自己在 PR 描述中做了诚实的 adversarial analysis：

> We're asking it to recall the very thing it forgot.

并提出了更健壮的替代方案——使用 frontmatter 状态变量或工作流栈显式追踪父工作流上下文，而非依赖 LLM 记忆。

**棕地影响**：棕地辩论通常比绿地讨论更长、更复杂（需要讨论更多约束和历史），因此更容易触发 lost-in-the-middle 效应。这意味着**棕地 Party Mode 会话可能需要更频繁地分割为多个短会话**，每次聚焦一个具体问题。

---

## 三、Token 经济的真实账本

### 3.1 BMAD 自身的 Token 预算表

Issue #1343 提供了 BMAD 生态中最详尽的 Token 消耗分析。这是社区成员 @tungmaiv 于 2026 年 1 月提出的，包含逐代理的精确测量：

| 场景 | Token 消耗 | 占 Claude 200K 窗口 | 可用工作空间 |
|------|-----------|--------------------|-----------:|
| 系统基础开销 | ~35,000 | 17.5% | — |
| TEA 最小激活 | ~16,750 | 8% | 92% |
| TEA 完整知识库 | ~172,750 | **86%** | **14%** |
| SM + Create-Story | ~22,130 | 11% | 89% |
| DEV + Dev-Story | ~19,830 | 10% | 90% |

**灾难性数字**：TEA 完整知识库（571 KB，34 个知识片段）激活后，仅剩 14% 上下文窗口可用。在这种状态下执行复杂的棕地测试策略几乎不可能——你连把遗留代码上下文放入窗口的空间都没有。

### 3.2 JIT 优化的实际节省

@tungmaiv 提出的四层优化方案，经 @bmadcode（Brian Madison）确认将实施：

| 优化层 | 机制 | Token 节省 |
|--------|------|-----------|
| A. 禁用闲置 MCP | 移除未使用的工具定义 | 6,800 (3.4%) |
| B. TEA 知识库懒加载 | 仅在需要时按需加载知识片段 | 50K–140K (25–70%) |
| C. project-context.md 分域 | 前端/后端分离加载 | 4,500 (2.5%) |
| D. 知识文件精简版 | 创建压缩版知识文件 | 51,000 (25%) |

优化后预期：

| Agent | 优化前 | 优化后 | 可用工作空间 |
|-------|--------|--------|----------:|
| TEA | 86% | 8% | **92%** |
| DEV | 25% | 10% | **90%** |
| SM | 22% | 10% | **90%** |

Brian Madison 在回复中进一步说明了技术方向：

> making massive usage of sub processes (task agents in claude — ymmv with other LLMs but we will try to support as many of the best models as possible) all workflows will have progressive fallback for models that cannot do this

这意味着 BMAD 计划利用 Claude 的**子进程**（Task Agent）机制进一步分散 Token 压力——将知识密集型工作委派给子代理，主代理仅保留编排逻辑。

### 3.3 完整 PRD→Epic→Code 流的成本估算

**BMAD 没有公开过任何项目的端到端 Token/成本数据。** 这是一个重大的证据缺口。

但我们可以从已知数据推算下界：

```
一次完整棕地流程的 Token 消耗下界估算：

1. document-project (Initial Scan)
   - 基础开销: 35K (系统) + 20K (Agent) ≈ 55K
   - 代码库扫描: 假设 10 个模块 × 50K tokens/模块 ≈ 500K
   - 多次会话（断点续扫）：总计 ~500K–1M tokens

2. generate-project-context
   - 单次运行: ~50K–100K tokens

3. create-prd (PM Agent)
   - 交互式 PRD 创建: ~30K–80K tokens（取决于讨论深度）

4. create-architecture (Architect Agent)
   - 架构设计: ~50K–150K tokens

5. Party Mode 决策审查
   - 单次会话: ~50K–100K tokens

6. create-epic + create-story (SM Agent)
   - 每个 Epic: ~20K–40K tokens
   - 假设 3-5 个 Epics: ~100K–200K tokens

7. dev-story (DEV Agent) × 故事数
   - 每个 Story: ~20K–50K tokens
   - 假设 15 个 Stories: ~300K–750K tokens

8. code-review × 故事数
   - 每个: ~10K–20K tokens
   - 15 个: ~150K–300K tokens

保守总计: ~1.2M–2.7M tokens
```

按 Claude Sonnet 4 定价（$3/M input, $15/M output，假设 input:output 比为 3:1）：

| 场景 | Token 总量 | 估算成本 |
|------|-----------|---------|
| 小型棕地项目 (5 stories) | ~500K–1M | **$3–8** |
| 中型棕地项目 (15 stories) | ~1.2M–2.7M | **$8–20** |
| 大型棕地项目 (50+ stories) | ~5M–15M | **$30–100+** |

**重要注意**：这只是 Token 成本，不包括人类时间。BMAD 文档称 Full Method 的规划阶段需要 2-8 小时人工参与。以美国开发者的平均小时成本 $75–150 计，**人工成本 ($150–1,200) 远超 Token 成本 ($3–100)**。

### 3.4 JIT 优化的实际意义

JIT 优化的价值不在于省钱（Token 成本本身很低），而在于**释放上下文窗口空间给真正重要的内容——遗留代码本身**。

在棕地项目中：
- 你需要将遗留代码片段、依赖关系、历史约束放入上下文
- BMAD Agent 本身如果占用 67%+，你根本没有空间放代码
- JIT 将 Agent 开销压缩到 10% 以下，意味着 90%+ 的窗口可以放遗留代码上下文

这才是 Token 经济学在棕地中的真正意义。

---

## 四、分流决策：什么走 Quick Flow、什么走 Full Method

### 4.1 官方分流矩阵

BMAD 提供了明确的 Scale-Domain-Adaptive 分流体系：

| 维度 | Quick Flow | Full Method |
|------|-----------|-------------|
| **故事规模** | 1–15 stories | 10–50+ stories |
| **适用场景** | Bug 修复、小功能、重构、原型、单人开发 | 新产品、多组件复杂功能、需要利益相关方对齐 |
| **跳过的制品** | Product Brief、PRD、Architecture doc | 无（完整流水线） |
| **规划耗时** | 分钟级 | 2–8 小时 |
| **实施耗时** | 即时 | 数天到数周 |

官方的一句话判据：

> If you'd feel uncomfortable skipping a PRD and architecture doc, use the full flow. If the change fits on one page of notes, Quick Flow is the right tool.

### 4.2 棕地特定的分流判据

结合 BMAD 官方文档、Issue #1823（棕地 Epic 问题）和 Established Projects FAQ，可以提取出更细粒度的棕地分流判据：

```
                    ┌── 是 → Full Method（跨组件需要架构决策）
变更涉及多个服务/组件？ ──┤
                    └── 否 → 继续评估
                           │
                    ┌── 否 → Quick Flow（无破坏遗留约束的风险）
变更可能破坏现有行为？ ────┤
                    └── 是 → 继续评估
                           │
                    ┌── 否 → Quick Flow + 先写 Characterization Test
有足够的测试覆盖？ ────────┤
                    └── 是 → Quick Flow（有测试兜底）
                           │
但如果变更规模 > 15 stories 
或需要利益相关方对齐 → Full Method
```

### 4.3 Issue #1823 暴露的棕地 Epic 陷阱

社区成员 @anderewrey 在 2026 年 3 月提出了一个精准的棕地问题：

> The epic design principles assume domain-separated greenfield architecture (auth → content → social → search), but provide no guidance for brownfield features where all epics modify the same set of files.

具体场景：为一个已有的设备管理页面添加文件上传功能。全部 BMAD 规划流水线（PRD → Architecture → UX → Test Design）已经完成，所有设计决策已解决。但 Create Epics 工作流仍然按照「用户价值优先」和「增量交付」原则，将实现拆分为 4 个 Epics——都修改同一个 model、controller、view 和 API endpoint。

结果：**每个 Epic 都重复修改相同文件，需要重复测试更新、重复 PR 审查、产生本可避免的返工**。

@anderewrey 提议的修复（已提交 PR #1826）：

1. **文件重叠检查**：Epic 提出后检测是否修改同一核心文件，若重叠则标记合并审查
2. **预设计方案感知门控**：当完整规划流水线已验证设计时，询问增量交付是否真正增加价值
3. **棕地 Epic 范围划定指南**：当前示例全是多领域绿地模式，需要添加棕地特定启发式规则

**核心启示**：BMAD 的工作流框架在绿地和棕地之间存在**模式失配**。绿地中合理的拆分原则（增量交付、领域分离）在棕地中可能产生反效果。这是所有试图「通用化」AI 开发框架的系统都会面临的张力。

### 4.4 与 BMAD 之外的分流对比

将 BMAD 的分流决策与前面讨论过的框架对比：

| 情况 | BMAD 建议 | Ralph/bmalph 建议 | 本系列建议 |
|------|-----------|-------------------|-----------|
| 简单 Bug | Quick Flow | 直接 Ralph loop | 任一均可 |
| 小功能（单文件） | Quick Flow | Ralph + 轻量 spec | Quick Flow 足够 |
| 中型重构（5-15 files） | Quick Flow（上限）或 Full | BMAD Phase 1-3 + Ralph Phase 4 | 视测试覆盖率定 |
| 大型功能（跨服务） | Full Method | Full BMAD + 多代理 Ralph（路线图） | Full Method + 人类架构师 |
| 遗留系统端到端现代化 | Full Method | 超出 BMAD 范围 | Mechanical Orchard 式行为规约 |

---

## 五、Persona 提示词管理：谁写、怎么写、如何保鲜

### 5.1 Agent 定义的三层架构

BMAD 的 Agent 系统不是简单的「一个提示词文件」，而是三层架构：

```
Layer 1: Loader Stub (~10 行)
  位置: .claude/commands/bmad/bmm/agents/pm.md
  功能: 告诉 LLM 去加载真正的 Agent 文件

Layer 2: Real Agent File (完整定义)
  位置: _bmad/bmm/agents/pm.md
  内容: <agent> XML 结构
    - <activation>: 启动步骤（加载 config、显示菜单）
    - <persona>: 角色、身份、沟通风格、原则
    - <menu>: 交互菜单项
    - <menu-handlers>: 工作流/执行/动作处理器
    - <rules>: 行为约束

Layer 3: Customization Overlay
  位置: _bmad/_config/agents/bmm-pm.customize.yaml
  功能: 用户自定义覆盖（升级不丢失）
```

### 5.2 谁写这些提示词

**答案：Brian Madison（@bmadcode）和 BMAD 社区贡献者编写并维护核心 Agent 提示词。**

具体分工：

| 角色 | 维护者 | 说明 |
|------|--------|------|
| 核心 Agent（PM, Architect, Dev, SM 等） | @bmadcode + 社区 PR | BMAD-METHOD 主仓库 |
| TEA Agent (Murat) | @muratkeremozcan | 独立仓库 bmad-method-test-architecture-enterprise |
| Game Dev Agents | BMGD 模块维护者 | 独立仓库 |
| 用户自定义 Agent | 项目团队 | `.customize.yaml` 文件 |

Issue #1699 提出了一个重要的演进方向：**支持用户定义的自定义 Agent Persona 在升级中存活**。目标是将用户 persona 存储在 `_bmad-output/personas/` 而非框架目录，使其不被 `npx bmad-method install` 覆盖。

### 5.3 customize.yaml 的棕地实操

`.customize.yaml` 提供了六个可定制维度：

| 节 | 行为 | 棕地用途 |
|---|------|---------|
| `agent.metadata` | 替换 | 改名（如把 PM 叫成你们公司的产品经理名字） |
| `persona` | 替换 | 重写角色定义（风险：替换整个默认 persona） |
| `memories` | 追加 | **最有价值的棕地定制点**——注入项目特定记忆 |
| `menu` | 追加 | 添加自定义工作流触发器 |
| `critical_actions` | 追加 | 定义启动时执行的指令 |
| `prompts` | 追加 | 创建可复用的提示模板 |

**棕地最佳实践**——通过 `memories` 注入遗留约束：

```yaml
memories:
  - '支付模块使用 2015 年的 XML-RPC 接口，不要尝试改成 REST'
  - '订单表的 status 字段用 int 编码而非 enum，映射：0=新建 1=处理中 2=完成 3=取消'
  - '部署到 AS/400 大型机，没有容器化，CI 是手工触发的 Jenkins'
  - 'Epic 1 中发现假装测试通过是不行的'
  - '数据库连接池上限 20，超过会触发 ORA-12519'
```

最后一条来自 BMAD 官方文档的实际例子：

> `'Learned in Epic 1 that it is not cool to just pretend that tests have passed'`

这个「记忆」暗示了一个真实问题：**Agent 可能会声称测试通过而实际没有运行测试**。在遗留系统中——特别是测试环境不稳定或设置复杂的系统中——这种幻觉更危险。

### 5.4 确保 Persona 反映遗留约束而非通用模板

这是一个未被 BMAD 官方文档充分解决的问题。当前机制：

1. **project-context.md 作为全局约束**：所有 Agent 默认加载，包含技术栈和关键实现规则
2. **`.customize.yaml` 的 memories**：按 Agent 注入特定记忆
3. **工作流级上下文**：每个工作流可加载特定的文档和代码片段

**但缺失的是：一个系统化的遗留约束采集流程。**

BMAD 提供的 `bmad-generate-project-context` 可以从代码库自动发现约定，但它发现的是**代码层面的模式**，不是**业务规则、运行时行为、部署约束、组织政治**等只有人类知道的信息。

这与 Addy Osmani 对 AGENTS.md 的建议高度一致：

> 只写 AI 无法自行发现的信息：工具陷阱、非显而易见约定、项目「地雷」

**推荐做法**：

```
1. 运行 bmad-generate-project-context → 获得代码层面约定
2. 召集知道系统历史的老工程师（如果还在的话）
3. 在 project-context.md 中补充：
   - 业务规则地雷（"这个字段为 null 时其实表示特殊状态 X"）
   - 部署约束（"只能在周二和周四部署"）
   - 已知的有毒区域（"千万别碰 legacy_auth 模块"）
   - 隐式依赖（"改 pricing 模块必须同步改 billing 模块"）
4. 在各 Agent 的 .customize.yaml memories 中注入角色特定记忆
5. 定期（每 Sprint）审查并更新这些约束
```

### 5.5 模型选择对 Agent 行为的影响

Issue #2031 揭示了一个容易被忽视的实际问题：

> @chris-opendata 报告 v6.2.0 在 Cursor 中跳过 PRD/Epics 直接进入实现计划
>
> @bmadcode 回复：your choice of model seems to be the main issue here. Cursor Auto will use cheaper LLM if it thinks it can, and these LLMs will not follow instructions and will start to invent things and have much smaller context windows.

**棕地影响**：BMAD 的 Persona 提示词对模型智力有隐含要求。便宜的小模型可能：
- 不遵循角色保持指令（跳出角色）
- 不遵循工作流步骤（跳过 PRD 直接写代码）
- 在角色切换时不提供通知
- 上下文窗口更小，在棕地复杂场景中更容易溢出

这意味着**棕地项目使用 BMAD 时应指定高能力模型**（如 Claude Opus/Sonnet 4），而非依赖 IDE 的自动模型选择。

---

## 六、bmalph 实验：BMAD + Ralph 的棕地集成

### 6.1 为什么需要胶水层

BMAD 的规划能力（Phase 1-3）和 Ralph 的自主循环（Phase 4）是互补的，但它们原本是独立项目。bmalph（由 @LarsCowe 创建，336 stars）将两者统一为单命令安装和使用。

核心问题陈述：

> AI coding assistants are great at writing code, but terrible at remembering why you made a decision three features ago. You re-explain context, the architecture drifts, things contradict each other. For small projects that's fine. For anything real, it's a slow disaster.

### 6.2 棕地意义

bmalph 对棕地的关键价值是**跨会话上下文连续性**：

- BMAD 规划文档持久化在 `_bmad-output/`，不会被新会话覆盖
- Ralph 每次迭代使用新上下文窗口（避免 context rot），但通过读取规划文档保持决策一致性
- 升级命令 `bmalph upgrade` 不触碰 `_bmad-output/`

### 6.3 限制

- 仅 Claude Code 和 OpenAI Codex 支持完整的 Phase 1-4 流程
- Cursor、Windsurf 等仅支持 Phase 1-3（规划），无法运行 Ralph 自主循环
- 路线图中的「多代理 Ralph」（测试/实现/评审分离会话）尚未实现

> 参见：[community-bmalph-ralph-bmad-unified.md](../reference/community-bmalph-ralph-bmad-unified.md)

---

## 七、TEA 在棕地的测试策略

### 7.1 棕地两阶段方法

TEA（Test Engineering Architect）模块提供了明确的棕地测试策略：

**Phase 1: 建立基线**
1. 运行 `trace`（需求追溯）工作流——将现有测试映射到需求
2. 识别覆盖缺口：FULL / PARTIAL / NONE 分类
3. 运行 `test-review`（质量审计）——评分并识别常见问题

**Phase 2: 优先改进**
1. 先聚焦 P0（Critical）需求——达到 100% 覆盖
2. 修复 Flaky 测试（用网络优先模式替代硬等待）
3. 增量现代化——不从零开始

### 7.2 与 Feathers 方法论的呼应

TEA 的棕地策略与 Michael Feathers 的《Working Effectively with Legacy Code》高度一致：

| Feathers 概念 | TEA 对应 |
|--------------|---------|
| 遗留代码困境（要测试先改代码，要改代码先有测试） | Phase 1 先用 trace 建立基线，不改代码 |
| Characterization Test（描述现有行为的测试） | trace 工作流将现有测试映射到需求 |
| 接缝（Seam）——不改代码就能改变行为的位置 | test-review 审计代码的可测试性 |
| 优先覆盖高风险区域 | P0–P3 风险优先级模型 |

### 7.3 TEA vs 内建 QA 的棕地选型

| 场景 | 推荐 | 理由 |
|------|------|------|
| 遗留系统首次建立测试 | **TEA** | 需要 trace 基线 + 风险优先级 |
| 为已测试模块添加新功能的测试 | 内建 QA | 模式已知，快速生成即可 |
| 合规要求的审计追溯 | **TEA** | 9 个工作流含 traceability + release-gate |
| 紧急 Bug 修复的回归测试 | 内建 QA | 速度优先 |
| 大规模测试现代化（如 Enzyme → RTL） | **TEA** | 需要策略规划和分阶段执行 |

> 参见：[tool-bmad-tea-brownfield-testing.md](../reference/tool-bmad-tea-brownfield-testing.md)

---

## 八、开放问题

1. **document-project 的可扩展性缺乏实证**：BMAD 文档中没有任何超过 10 万行代码库的 document-project 案例。对于真正的企业级遗留系统（数百万行、多语言、多仓库），工作流的可靠性和产出质量仍是未知数。

2. **Party Mode 缺乏棕地会话实证**：所有公开的 Party Mode 示例都是绿地场景。棕地辩论——涉及历史决策、技术债权衡、渐进迁移路径选择——的对话质量和实际价值缺乏数据支撑。

3. **Token 成本缺乏端到端实测**：本文的成本估算基于各组件 Token 消耗的推算，没有实际项目的完整成本数据。BMAD 社区如果能公开「一个真实棕地项目从 document-project 到所有 Story 完成的总 Token/总成本」数据，将极大提升框架的可信度。

4. **Epic 设计的棕地适配仍在进行中**：Issue #1823 提出的问题已有 PR #1826，但截至 2026 年 3 月仍为 open 状态。棕地项目使用 Full Method 时需要人类手动合并 BMAD 拆分过细的 Epics。

5. **模型依赖性**：BMAD 的 Agent 行为质量高度依赖模型选择。便宜模型可能完全不遵循 Persona 指令。棕地项目——因为上下文更大、约束更多、需要更精确的角色行为——对模型质量的要求更高。

6. **project-context.md 的遗留知识采集缺口**：自动生成只能发现代码层面的约定，业务规则、运行时行为、组织约束等隐性知识仍需人类手动注入。这是 BMAD 和所有其他 AI 开发框架共同面临的根本限制。

---

## 引用

| # | 来源 | 类型 | 本地参考 |
|---|------|------|---------|
| 1 | BMAD-METHOD v6 — GitHub (43K+ stars) | 工具 | [tool-bmad-method-brownfield-orchestration.md](../reference/tool-bmad-method-brownfield-orchestration.md) |
| 2 | BMAD TEA Module — 棕地测试架构 | 工具 | [tool-bmad-tea-brownfield-testing.md](../reference/tool-bmad-tea-brownfield-testing.md) |
| 3 | bmalph — BMAD + Ralph 统一框架 | 社区 | [community-bmalph-ralph-bmad-unified.md](../reference/community-bmalph-ralph-bmad-unified.md) |
| 4 | BMAD Issue #1343 — Token 优化提案 | 工程数据 | https://github.com/bmad-code-org/BMAD-METHOD/issues/1343 |
| 5 | BMAD Issue #1823 — 棕地 Epic 设计问题 | 工程数据 | https://github.com/bmad-code-org/BMAD-METHOD/issues/1823 |
| 6 | BMAD PR #1569 — Party Mode Return Protocol | 工程数据 | https://github.com/bmad-code-org/BMAD-METHOD/pull/1569 |
| 7 | BMAD Issue #2031 — PRD 跳过与模型依赖 | 工程数据 | https://github.com/bmad-code-org/BMAD-METHOD/issues/2031 |
| 8 | BMAD Issue #1629 — 架构模式对比分析 | 工程数据 | https://github.com/bmad-code-org/BMAD-METHOD/issues/1629 |
| 9 | BMAD Established Projects FAQ | 官方文档 | https://docs.bmad-method.org/explanation/established-projects-faq/ |
| 10 | BMAD Party Mode 文档 | 官方文档 | https://docs.bmad-method.org/explanation/party-mode/ |
| 11 | BMAD Project Context 文档 | 官方文档 | https://docs.bmad-method.org/explanation/project-context/ |
| 12 | BMAD How-to: Established Projects | 官方文档 | https://docs.bmad-method.org/how-to/established-projects/ |
| 13 | BMAD How-to: Customize BMad | 官方文档 | https://docs.bmad-method.org/how-to/customize-bmad/ |
| 14 | BMAD Testing Options | 官方文档 | https://docs.bmad-method.org/reference/testing/ |
| 15 | BMAD Quick Flow (DEV.to) | 社区 | https://dev.to/jacktt/bmad-quick-flow-15en |
| 16 | DeepWiki: BMAD Brownfield Development | 二手分析 | https://deepwiki.com/bmad-code-org/BMAD-METHOD/4.9-brownfield-development |
| 17 | DeepWiki: TEA Module | 二手分析 | https://deepwiki.com/bmad-code-org/BMAD-METHOD/5.2-test-architect-enterprise-(tea) |
| 18 | Brian Madison LinkedIn | KOL | https://www.linkedin.com/in/briantmadison/ |
| 19 | Geoffrey Huntley — Ralph Loop | KOL | [kol-huntley-ralph-wiggum-loop.md](../reference/kol-huntley-ralph-wiggum-loop.md) |
| 20 | Michael Feathers — Legacy Code Definition | KOL | [kol-feathers-legacy-code-definition.md](../reference/kol-feathers-legacy-code-definition.md) |
| 21 | Addy Osmani — AGENTS.md 棕地陷阱 | KOL | [kol-osmani-spec-before-code-agents-md.md](../reference/kol-osmani-spec-before-code-agents-md.md) |
| 22 | vFunction — LLMs vs Brownfield Reality | 企业 | [enterprise-vfunction-llms-vs-brownfield.md](../reference/enterprise-vfunction-llms-vs-brownfield.md) |
