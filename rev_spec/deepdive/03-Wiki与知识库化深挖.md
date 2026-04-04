# Wiki 与知识库化深挖

> **自包含深挖**：对应 `digested/04-Wiki与知识库化-宏观架构文档.md`。本篇聚焦：**如何把遗留仓库变成人类可读、可问答的知识库**——不是比较哪个工具更好，而是厘清四种不同产品形态的本质差异、各自的适用场景和局限，以及在遗留系统文档化中哪个环节是真正的工程瓶颈。
>
> 配套阅读：如果你此刻已经在问“**持续更新平台、自托管知识库、一次性单仓 Wiki 到底怎么选**”，直接跳 [`09-选型对照表与决策矩阵.md` 的 3.2 小节](./09-选型对照表与决策矩阵.md#wiki-and-knowledge)。如果你想先认工具名，再回来看论证，配合读 [`10-工具画像与输入输出速览.md`](./10-工具画像与输入输出速览.md#google-code-wiki)。

---

## 一、问题定义：文档化是为了谁

### 1.1 为什么需要 Wiki 化这一步

在 AST 和依赖图建立之后（02 篇），团队拥有了结构化的代码表示。但这些结构对三类受众几乎没有直接用处：

- **新加入的工程师**：需要用自然语言理解"这个系统是做什么的"，而不是读代码图谱
- **业务分析师/产品经理**：需要理解哪些模块对应哪些业务功能，AST 图对他们是黑盒
- **LLM 本身**：在每次新会话时，需要"读懂系统背景"，但重新分析仓库太慢——有 Wiki 作为知识背景可以减少冷启动

Wiki 化是把"机器可读的结构"翻译成"人类可读的知识"的必要一步。

### 1.2 这一步不解决的问题

Wiki 化产出的是文档，不是验证机制。它回答"系统是什么"，不回答"系统行为是否正确"（那是测试的职责）。混淆这两点会导致：用文档质量代替测试覆盖率——遗留系统中一个常见的错误优化目标。

---

## 二、四种产品形态：必须区分，不能混写

这一层最常见的错误是把四种本质不同的产品写成一类"CodeWiki 工具"。它们解决的问题不同，成熟度不同，部署门槛也不同。

### 2.1 持续更新产品型：Google Code Wiki

**定位**：持续维护的结构化交互式 Wiki 平台，不是一次性文档生成器。

**官方发布（2025-11-13）**：
> "Code Wiki scans the full codebase and regenerates the documentation after each change."
> "The entire, always-current wiki serves as the knowledge base for an integrated chat."
> "Code Wiki automatically generates always-current architecture, class, and sequence diagrams."

**关键特征**：
- **持续更新**：代码变更后自动重新扫描和生成文档——不是部署一次就完
- **集成聊天**：Wiki 不只是静态页面，还作为 LLM 对话的知识背景
- **自动图表**：架构图、类图、序列图随 Wiki 一起更新
- **与 Gemini 工具链深度集成**

> 参见：[official-google-code-wiki-launch.md](../reference/official-google-code-wiki-launch.md)

**适合场景**：正在积极迭代的仓库，团队需要持续最新的文档；有 Google 工具链依赖

**局限**：私有仓支持和 Gemini CLI 扩展的生产稳定性需要继续核实；对离线/自托管需求不适合

### 2.2 研究框架型：FSoft CodeWiki

**定位**：仓库级结构化文档生成的**研究框架**，强调方法论和 benchmark，不是轻量可部署产品。

**官方发布**：
> "The first open-source framework for holistic, structured repository-level documentation across multilingual codebases"
> "Hierarchical decomposition, recursive agentic processing, and multi-modal synthesis."
> "Handles codebases from 86K to 1.4M lines of code."

**三阶段架构**：
1. **层次化分解**：按高内聚低耦合原则切割模块
2. **递归多 Agent 处理**：不同 agent 分工——解释逻辑、映射文件、推演意图
3. **多模态综合**：Mermaid 架构图、数据流图、依赖图、序列图；可部署 GitHub Pages；集成问答助手

**规模范围**：实证测试在 8.6 万至 140 万行代码、8 种编程语言

> 参见：[oss-fsoft-codewiki-overview.md](../reference/oss-fsoft-codewiki-overview.md)

**适合场景**：愿意深入研究框架并定制化部署；需要多语言、大规模仓库文档生成；注重方法论和评估基准

**局限**：部署复杂度高于轻量工具；框架性强意味着需要理解内部机制才能有效使用；论文评价方法需要原文核实

### 2.3 平台型知识库：OpenDeepWiki

**定位**：可自托管的**交互式代码知识库平台**，强调多仓支持、持续运行、MCP 暴露。

**官方 README**：
> "Supports converting all GitHub, GitLab, AtomGit, Gitee, Gitea and other code repositories into knowledge bases within minutes."
> "Support MCP (Model Context Protocol)."
> "Automatically generates Mermaid diagrams to help understand code structure."

**关键特征**：
- **多仓来源**：不限于 GitHub，支持 GitLab、Gitee 等
- **MCP 暴露**：Wiki 不只是人类阅读的，还可以作为外部 agent 的知识接口
- **增量更新**：不需要每次全量重跑
- **多模型 / 多数据库**：可替换底层 LLM 和存储后端

> 参见：[oss-opendeepwiki-readme.md](../reference/oss-opendeepwiki-readme.md)

**适合场景**：需要自托管（不依赖 Google 生态）；需要 MCP 接口供 agent 调用；多团队共享代码知识库

**局限**：基于 .NET 9 和 Semantic Kernel，技术栈有偏好限制；多外部服务依赖（模型 API、向量数据库）增加运维复杂度；MCP 和增量更新的实际效果需要自行评估

### 2.4 一次性生成器型：OpenRepoWiki

**定位**：实用的**单仓自动 Wiki 生成工具**，不强调持续更新和平台能力。

**官方 README（高价值警示）**：
> "Before using this, it can easily use 1 million input / output tokens per Repository."

**关键特征**：
- 目标单一：把一个 GitHub 仓库转成一个 wiki 页面
- 低门槛：轻量设计，快速上手
- 成本直白：官方主动提醒 token 成本

> 参见：[oss-openrepowiki-readme.md](../reference/oss-openrepowiki-readme.md)

**适合场景**：一次性理解新仓库；快速上手一个外部开源项目；不需要持续更新的分析任务

**局限**：百万级 token 消耗对很多仓库来说不可持续；无增量更新机制；更适合探索而非生产级知识库

---

## 三、四种形态对比

| 维度 | Google Code Wiki | FSoft CodeWiki | OpenDeepWiki | OpenRepoWiki |
|------|-----------------|----------------|--------------|--------------|
| **定位** | 持续更新产品 | 研究框架 | 平台型知识库 | 一次性生成器 |
| **主要产物** | 持续更新 Wiki + 聊天 | 多模态文档 + 评估 | 知识库 + MCP | 单次 wiki 页面 |
| **更新机制** | 代码变更自动触发 | 框架级流水线 | 增量（待核实） | 无持续更新 |
| **部署门槛** | 高（Google 工具链） | 高（框架理解） | 中（自托管） | 低 |
| **Agent 集成** | 有（聊天接口） | 有（多 Agent 内部） | 有（MCP 暴露） | 无 |
| **规模支持** | 未明确公开 | 86K–1.4M LOC | 未明确公开 | 单仓，成本高 |
| **是否可自托管** | 否（Google 平台） | 是 | 是 | 是 |
| **适合的主要场景** | 持续迭代仓库 | 研究/大规模批量 | 团队知识共享 | 一次性探索 |

### 3.1 按 `09/10` 回看：这里不只是“生成文档”，还是生态约束选择

`09/10` 补完以后，这一层最值得反向同步的不是更多产品名，而是下面这几个约束维度：

| 方案 | 开源 / 闭源 | 自托管 | 模型 / 平台约束 | 当前采用提醒 |
|------|-------------|--------|-----------------|--------------|
| `Google Code Wiki` | 闭源平台产品 | 否 | 明显偏 Google / Gemini 生态 | 适合持续更新平台，不适合弱外部依赖团队 |
| `FSoft CodeWiki` | 开源研究框架 | 是 | 公开材料显示可替换模型，但细节仍需继续核实 | 更适合研究 / 批量恢复，不是轻量开箱工具 |
| `OpenDeepWiki` | 开源 | 是 | 多模型 / 多数据库路线更灵活 | 适合团队知识层和 agent 背景层 |
| `OpenRepoWiki` | 开源 | 是，但更像单次工具 | 依赖外部模型 API，灵活度中等 | 适合速览，不适合长期平台化 |

这会直接改变阅读前文时的理解：

- 这里不是单纯比较“谁生成的 Wiki 更漂亮”
- 更重要的是比较**持续 vs 一次性**、**平台绑定 vs 自托管**、**团队知识层 vs 单仓速览**
- 所以 `Google Code Wiki` 和 `OpenDeepWiki` 不能简单归为同类；它们一个更像平台产品，一个更像自托管知识库

如果读者已经开始有“我到底该选哪一类知识层”的问题，建议直接回看 [`09-选型对照表与决策矩阵.md`](./09-选型对照表与决策矩阵.md#wiki-and-knowledge)。

---

## 四、遗留系统文档化的特殊挑战

### 4.1 文档生成 ≠ 绕开上下文工程

一个常见误解：以为用 LLM 生成文档就能避开上下文工程的复杂性。OpenRepoWiki 的成本提示直接打破这个误解：**单仓 wiki 生成可能消耗百万级 token**。

对遗留系统来说，问题更严重：
- 遗留仓库往往有大量历史积累（多年提交、冗余文件、废弃代码）
- 不加过滤地把所有内容送给 wiki 生成系统，会导致文档里充满过时信息
- 需要先做摄取层的清理（01 篇），再做文档生成

### 4.2 文档准确率的遗留系统陷阱

LLM 在生成绿地代码文档时表现还不错，但遗留系统有特有的陷阱：

1. **隐性约定**：某个方法名虽然看起来是通用工具，但实际上只能被特定业务路径调用——LLM 无法从代码文本推断这个约束
2. **被注释掉的逻辑**：遗留代码里常有大段被注释掉的"备用方案"，LLM 可能把注释里的旧逻辑写进文档
3. **已死代码的幻觉**：`TODO`、`FIXME`、弃置方法——这些在文档里可能被描述为"功能"，实际上根本没被调用

### 4.3 Wiki 与规范的边界

Wiki 回答"系统是什么样的"，规范（spec）回答"系统应该是什么样的"。遗留系统里这两个问题的答案可能不同——因为遗留系统的实际行为可能已经偏离了最初的设计意图。

**重要原则**：Wiki 要如实描述**当前代码的实际行为**，不是描述文档作者认为代码"应该做"的事。这与 Feathers 的 Characterization Tests 原则一致：先记录事实，再讨论对错。

---

## 五、工程接入：三层决策

### 5.1 第一层：明确文档目的

```
谁需要这份文档？
      │
      ├─ 新工程师快速上手 ──→ Wiki（人类可读）
      │
      ├─ AI agent 需要背景知识 ──→ MCP 暴露的知识库（OpenDeepWiki）
      │
      ├─ 管理层/业务侧理解系统 ──→ 架构图（见 04 篇）
      │
      └─ 研究/大规模批量文档 ──→ 研究框架（FSoft CodeWiki）
```

### 5.2 第二层：评估持续性需求

```
文档需要持续更新吗？
      │
      ├─ 是（仓库频繁迭代）──→ 持续更新产品（Google Code Wiki 或 OpenDeepWiki）
      │
      └─ 否（一次性或低频）──→ 一次性生成器（OpenRepoWiki）
                                或 手动 + 工具辅助
```

### 5.3 第三层：评估部署约束

```
有哪些部署约束？
      │
      ├─ 只能用 Google 工具链 ──→ Google Code Wiki
      │
      ├─ 需要自托管 ──→ OpenDeepWiki 或 FSoft CodeWiki
      │
      ├─ 不需要平台，快速分析 ──→ OpenRepoWiki
      │
      └─ 需要深度定制 ──→ FSoft CodeWiki 框架（最高灵活度，最高复杂度）
```

### 5.4 人工校准点

无论选择哪种路线，这些环节需要人工判断：

1. **文档范围定义**：哪些模块优先文档化？核心业务路径 vs 周边工具？这需要人工业务知识
2. **文档准确率抽查**：生成后抽取 5-10 个已知正确的系统行为，验证 Wiki 描述是否准确
3. **过时内容清理**：特别是遗留系统，生成后需要人工检查是否包含了废弃模块的描述

---

## 六、适用边界

**适合 Wiki 化路线的场景**：
- 团队规模较大，新人上手成本高
- 跨职能协作（开发 + 产品 + 业务），需要共同语言
- 系统稳定性要求高，需要文档支撑变更评估

**不适合或需要降低期望的场景**：
- 代码质量极低的系统（变量名无意义、无注释、大量 magic number）——LLM 生成的文档质量同样会很低
- 核心语言是 COBOL 或汇编——LLM 对这些语言的理解能力显著弱于主流语言
- 完全没有测试的系统——文档描述的"行为"可能与实际行为不符，没有测试无法验证

---

## 七、与整体流水线的关系

```
AST / 语义锚点（02篇）——提供结构化的代码表示
      ↓ 数据来源
Wiki 与知识库化（本篇）——把结构翻译成人类可读知识
      ↓ 互相补充
架构恢复与可视化（04篇）——把结构转化为架构图（特殊的文档形态）
      ↓
测试安全网（05篇）——Wiki 描述的行为需要测试来验证准确性
```

Wiki 和架构可视化（04 篇）是同一层的两种产物：前者面向语言描述，后者面向图形化表达。两者都依赖 AST/依赖图作为底层数据，都需要测试来验证描述是否准确。

---

## 八、开放问题

1. **文档准确率的量化空缺**：目前没有公开的 benchmark 对比"用 LLM 生成的 Wiki 描述有多少百分比准确描述了遗留代码的实际行为"。这是整个 Wiki 化路线最大的证据空缺。

2. **持续更新的成本可控性**：Google Code Wiki 的"代码变更后自动重新扫描"在大型仓库上的计算成本是多少？每次 PR 都重新生成文档是否经济可行？

3. **MCP 暴露的 Wiki 效果**：OpenDeepWiki 的 MCP 接口让 agent 可以查询 Wiki，但 agent 查询 Wiki 得到的回答质量如何？相比直接读代码，Wiki 的存在对 agent 任务成功率有何影响？目前没有公开数据。

4. **遗留语言的文档质量下限**：COBOL 系统的 LLM 文档生成质量有多低？是否存在任何公开的评估数据？

---

## 引用

| # | 来源 | 类型 | 本地参考 |
|---|------|------|---------|
| 1 | Google Code Wiki 官方发布博文（2025-11-13）| 官方 | [official-google-code-wiki-launch.md](../reference/official-google-code-wiki-launch.md) |
| 2 | FSoft CodeWiki 项目概览 | OSS | [oss-fsoft-codewiki-overview.md](../reference/oss-fsoft-codewiki-overview.md) |
| 3 | OpenDeepWiki README | OSS | [oss-opendeepwiki-readme.md](../reference/oss-opendeepwiki-readme.md) |
| 4 | OpenRepoWiki README（含 token 成本警示）| OSS | [oss-openrepowiki-readme.md](../reference/oss-openrepowiki-readme.md) |
