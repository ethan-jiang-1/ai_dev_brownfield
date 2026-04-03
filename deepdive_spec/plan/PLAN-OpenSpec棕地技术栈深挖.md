# OpenSpec 棕地落地：技术栈协同深挖计划

> **状态**：**执行中** — 固化 **2026-04-03**；**正文产出** `deepdive_spec/digested/`（首轮；**第二轮**：openspec-mcp、OPSX v1、#863/#770、verify、openspec-flow；**第三轮**：按「取证先行」标准加厚 **01 / 04 / 05** + 计划增补 Hub/轻 OpenSpec 与成文门槛）；执行默认见 **§六**。  
> **主线**：你已选定 **OpenSpec** 作为棕地 SDD 的核心（依据 `deepdive/digested_spec_deepdive/07-deepdive-选型决策与路线图.md` 中八维矩阵与「日常迭代 → OpenSpec」的映射，以及对变更隔离理念的熟悉）。  
> **扩展锚点**：在 `deepdive/digested_spec_deepdive/03-deepdive-OpenSpec混沌库实战.md` 基础上，向外辐射**与 OpenSpec 易配合**的框架、工程能力与 Agent Skills——仍统一锚定在 `00-deepdive-棕地工程溯源与屎山现实.md` 的棕地命题（隐式耦合、无测试、机构记忆丧失、AI 绿地偏差等）。  
> **方法**：与上一轮 SDD 棕地深挖一致——**深度 Web 检索 + 一手链接归档 + 本地 `reference/` 可复查**，深挖文中论断须能指回 reference 文件。  
> **执行范围**：正文与专题证据落在 **`deepdive_spec/digested/`**（执行修正案：用户指定目录名）与 **`deepdive_spec/reference/`**；与首轮大全库交叉处**互链** `deepdive/digested_spec_deepdive/` 与 `deepdive/reference/`，**不复制** 03/07 已写结论。  
> **架构立场（Hub + 轻 OpenSpec）**：OpenSpec 刻意 **轻量、变更级**；棕地难点（**让 AI 真看懂旧系统**、切片、上下文）常需 **外环工具** 补强。**主线 SoT** 仍锁在 `openspec/`；外环仅采纳 **理念兼容**（变更级、可审查、不另立全库 spec 为唯一真相）的组件。  
> **深挖成文标准（取证先行，2026-04-03 起适用）**：**禁止**无材料的修辞扩写。流程必须是：**外网检索 → 筛选高信号源（官方 / KOL / 可核验仓库·Issue）→ 摘录入 `deepdive_spec/reference/`（URL、作者/机构、日期、原文要点）→ 再在 `digested` 中写 **有引用支撑的** 段落。背书优先级：**权威/KOL** 优于 **纯感想**；无大佬时 **带步骤、可复现的实战** 亦可作为 solid grounding。**本轮指定强化**：**01 / 04 / 05**；**02 / 03 / 06 / 07** 已在第二轮补充 openspec-mcp、#863、verify 等锚点，**本轮不强制同深度重挖**（除非后续单列）。

---

## 信息源优先级（OpenSpec 主线 + 协同栈）

本节对齐 [deepdive/plan/PLAN-SDD棕地深挖.md](../../deepdive/plan/PLAN-SDD棕地深挖.md) 的写法，但**向 OpenSpec 及与其易配合的工具链倾斜**。执行深挖时：先覆盖 **OpenSpec 一手源（官方 / YC / Issue）**，再按层补 **Harness / 验证 / 规划上游 / Agent 契约** 的 KOL 与实证；**经典软件工程权威**仍作为棕地语义底座（与 `00-deepdive` 一致）。已有归档见 [deepdive/reference/](../../deepdive/reference/)，本阶段新增建议文件名前缀 `openspec-stack-` 或 `companion-`。

### 一线 KOL / 技术大佬（OpenSpec 核心 + 经典底座 + 新兴传播）

**OpenSpec / Fission 核心（优先跟踪）**

- **Tabish Bidiwale** — OpenSpec 创建者；**YC W26**（OpenSpec 以独立公司身份入批）；公开叙事强调「代码生成便宜、**正确性昂贵**」「**underspecification** 是 AI 交付偏离的根因」；此前 Q-CTRL 等平台工程背景。一手源：LinkedIn 官宣、[Y Combinator 公司页](https://www.ycombinator.com/companies/openspec)、[Launch YC: OpenSpec](https://www.ycombinator.com/launches/Pdc-openspec-the-spec-framework-for-coding-agents)。
- **Fission AI / OpenSpec 核心贡献者（GitHub）** — 产品迭代与棕地相关能力以 **Issue / Discussion / PR** 为准（如 `opsx:discover`、schema、验证器与 Markdown 结构讨论）；执行时应对照 **具体 Issue 编号** 写进 reference，而非二次摘要误传。

**经典权威（棕地语义与测试底座；与 OpenSpec「变更级覆盖」论证强相关）**

- **Michael Feathers** — *Working Effectively with Legacy Code*；**先覆盖变更邻域再扩测试** 被 intent-driven 等文明确类比为 OpenSpec **增量 spec 覆盖**策略。
- **Martin Fowler** — **Harness Engineering**（Agent = Model + Harness）、**Strangler Fig**、演进式架构；2026 片段强调 **spec 需与可执行测试对齐** 否则易漂移（与 OpenSpec 的 `specs/` 长期治理同题）。SDD 工具评述见 [Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)（**OpenSpec 常与 Kiro/spec-kit/Tessl 对照阅读**）。
- **Kent Beck**、**Ward Cunningham** — TDD/技术债隐喻；用于解释「为何不能一次性生成全库可信 spec」的管理与叙事层。

**AI 编码与规范实践（与 OpenSpec 工作流高度可组合）**

- **Addy Osmani** — **Spec-before-Code**、**AGENTS.md** 实证（自动生成反效果、分层与「气味清单」）；与 OpenSpec 的 **proposal/design/tasks** 链互补。
- **Geoffrey Huntley** — **Ralph / loop**；HN 与社区常见叙事为 **OpenSpec 管规划与校验、loop 管执行**；与 **bmalph**、**篇 04** 组合打法交叉验证。
- **Steve Yegge** — 多代理维护与 **Vibe Maintainer**；用于讨论「OpenSpec 归档 + 高并发 PR」下的治理与品味边界（非替代 OpenSpec）。

**生态「地图与对照」型 KOL（选型与组合）**

- **Vishal Mysore** — 30+ **agentic / SDD 框架地图**与多文对照 **Spec Kit / OpenSpec / BMAD**，适合 **篇 07 总图** 的引用锚点。
- **Birgitta Böckeler**（与 Fowler 文合作）— **Kiro、spec-kit、Tessl** 实测评述；用于定位 OpenSpec 在「轻量增量 vs 重门控」光谱上的位置。

**执行质量与 Skills 生态（与 OpenSpec 常并列讨论）**

- **obra / Superpowers**（[github.com/obra/superpowers](https://github.com/obra/superpowers)）— 社区描述的强项：**强制 TDD、Git worktree、子代理审查**；与 OpenSpec 的互补/重叠边界见 **BSWEN 对比文**与 **GitHub Issue #780 / #831**（均已摘录入 `deepdive_spec/reference/`）。**注意**：Superpowers 维护者明确表示对 OpenSpec **无官方集成承诺**（#831），治理上须**自划 SoT 与目录边界**。

**新兴一线传播者（偏 OpenSpec 实操；执行深挖时择优入库 reference）**

下列作者**以 OpenSpec 为题**发表过较长实操或架构说明（质量参差，需逐篇用原文摘录入库，避免转载失真）：

- **intent-driven.dev** — OpenSpec **1.0**、**brownfield 增量路径**、Custom Schemas、**Linear MCP + OpenSpec** 工作流；URL 例：[OpenSpec 1.0 Release](https://intent-driven.dev/blog/2026/01/26/openspec-1-0-release/)、[knowledge/openspec](https://intent-driven.dev/knowledge/openspec/)。
- **redreamality** — [OpenSpec Deep Dive](https://redreamality.com/garden/notes/openspec-guide)（架构与实践长文，已进入既有 reference）。
- **recca0120** — [OpenSpec: Make AI Coding Assistants Follow a Spec](https://recca0120.github.io/en/2026/03/08/openspec-sdd/)（工作流与目录结构说明）。
- **BSWEN** — [OpenSpec workflow](https://docs.bswen.com/blog/2026-03-27-openspec-workflow)（分步与工件说明）。
- **Medium / DEV** — 如 Rajan Raj（OpenSpec + Claude Code）、Indrani Kommareddy（spec 与 AI 注意力）、Abhinav Dobhal 等「Stop vibe coding, OpenSpec」类文章；**仅收录有具体仓库或命令级步骤的篇目**。

**其他值得追踪**（与协同栈强相关、非 OpenSpec 专属）：**Brian Madison（BMad）**、**Tanveer Gill（Traycer）**、**Rob Mee（Mechanical Orchard）**、**Charity Majors**、**Gergely Orosz** — 用途见篇 02–04、篇 07。

### 标杆企业与组织实践

- **Y Combinator** — OpenSpec **W26 批次**公司；Launch 文案与 **jobs** 页反映产品与集成叙事（20+ AI 工具、**brownfield** 可渐进接入）。URL：[ycombinator.com/companies/openspec](https://www.ycombinator.com/companies/openspec)。
- **Fission AI + GitHub `Fission-AI/OpenSpec`** — **事实标准源**：README、`openspec` CLI、**Discussions**、**Issues**（棕地冷启动、archive 冲突、schema、CI）；**starts 规模**以仓库实时为准（计划文中不写死数字以免过期）。
- **Augment Code** — [Spec-Driven Development for Brownfield Codebases](https://www.augmentcode.com/guides/spec-driven-development-brownfield-codebases) — **「变更级规范、非全系统规范」** 与 OpenSpec 哲学一致，可作为**非官方但强对齐**的行业背书。
- **GitHub（Spec Kit）**、**AWS（Kiro）**、**Google（Antigravity 等）** — **对照组**与 HN 讨论中的「重门控 / 闭源 / 生态锁」对比，用于回答「为何选 OpenSpec」而非替代 OpenSpec 文档。
- **Thoughtworks** — SDD unpacking、**AI-first delivery**；用于 **管理叙事** 与「规范 + 护栏 + 人」三角，与 OpenSpec **同仓** 实践衔接（篇 02、篇 05）。

### 学术 / 预印本与行业报告

- **arXiv:2602.00180** — *Spec-Driven Development: From Code to Contract in the Age of AI Coding Assistants*（SDD 分层：spec-first / anchored / as-source；用于术语对齐，**非 OpenSpec 专属**）。
- **arXiv:2603.25697** — *The Kitchen Loop*（规范面 + 高频合成用户 + 门禁；**思想对照**「归档后如何防漂移」）。
- **arXiv:2603.08806** — *TDAD*（行为规约 → 可执行测试；与 Fowler「spec 要有测试安全网」、篇 03 **Scenario↔断言** 对齐）。
- **Constitutional / security-oriented SDD 论文**（如既有 `paper-constitutional-sdd-security.md`）— 用于 **篇 04/05** 合规与 **Skills** 设计，**引用时说明与 OpenSpec 目录结构的映射成本**。
- **METR、SWE-CI、SlopCodeBench** 类实证 — 用于 **篇 02/03**「仅规划不够、验证与回归率」的数据锚点（见既有 `deepdive/reference`）。

### 社区实战（优先：棕地 + OpenSpec 关键词）

- **Hacker News** — 例：[item?id=47418296](https://news.ycombinator.com/item?id=47418296)（OpenSpec 可调优、与 Ralph / orchestration 组合）；检索组合词 `OpenSpec`、`spec delta`、`opsx`。
- **GitHub Issues / Discussions（Fission-AI/OpenSpec）** — **最高优先级社区源**；冷启动、**#666**、archive、bulk、MCP 相关线程应 **逐条进 reference**。
- **Reddit** — `r/ClaudeCode`、`r/cursor`、`r/vibecoding`、`r/ExperiencedDevs`；筛选标题含 **OpenSpec**、**spec driven**、**brownfield** 的帖；**删除帖或纯情绪帖不引用**。
- **DEV.to / Medium** — 实操文多，需 **交叉验证** 是否与当前 CLI 命令一致（OpenSpec 迭代快）。

### 研究方法（继承并强调 OpenSpec）

1. **深度 Web 搜索**：`OpenSpec` + `brownfield | legacy | opsx | archive | delta | MCP | worktree`；协同层再加 `harness | characterization test | drift | AGENTS.md`。
2. **KOL / 标杆追踪**：**Tabish Bidiwale / YC / Fission 仓库** 每周 changelog；Fowler/Osmani/Feathers 与 **intent-driven、redreamality** 等 **OpenSpec 专题作者** 并列检索。
3. **Coding agent Skills 专项检索**（服务篇 05）：`Claude Code skills`、`agent skills marketplace`、`find skill`、`SKILL.md` 约定、各平台「规则 vs 技能」边界；**优先一手文档与可复现仓库**，对「技能合集」类资源只摘**可映射到 OpenSpec 阶段**的条目入库。
4. **原文入库**：凡写入深挖正文的重要段落，**对应一篇 `deepdive_spec/reference/{类型}-*.md`**；若与首轮材料强相关可**额外**在 `deepdive/reference/` 追加 `openspec-stack-*` / `companion-*`（沿用首轮摘录规范）。
5. **交叉参照**：必选 `deepdive/digested_spec_deepdive/03-*.md`、`00-*.md`、`07-*.md` 与既有 `tool-openspec-*.md`、`blog-intentdriven-*.md` 等，**避免与已完成证据矛盾**。

---

## 一、与既有产出的关系

| 资产 | 路径 | 本计划如何使用 |
|------|------|----------------|
| 棕地总纲 | `deepdive/digested_spec_deepdive/00-deepdive-棕地工程溯源与屎山现实.md` | 每篇协同深挖的「最小必要棕地语境」与风险清单（不重复展开，只引用） |
| OpenSpec 深挖 | `deepdive/digested_spec_deepdive/03-deepdive-OpenSpec混沌库实战.md` | **基线**：冷启动、Delta、Git、Repomix/MCP、归档排障——本计划在其**外围**补全「和谁搭、怎么搭、证据在哪」 |
| 选型收束 | `deepdive/digested_spec_deepdive/07-deepdive-选型决策与路线图.md` | 组合模式 A/B 中 OpenSpec 的定位；本计划把「组合」落成**可执行技术栈清单** |
| 已有证据库 | `deepdive/reference/` | **继续追加**，新文件建议前缀 `openspec-stack-` 或 `companion-`，避免与首轮材料混淆 |
| **OpenSpec 专题证据库** | `deepdive_spec/reference/` | 本阶段已入库 **Superpowers 对比与 Issue 现状**、**遗留→Spec 工具链（spec-gen / SpecFact / unwind）** 等；执行深挖时优先写此目录，并与 `deepdive/reference/` 互链 |
| 首轮计划 | `deepdive/plan/PLAN-SDD棕地深挖.md` | 方法论继承；本文件为**第二阶段**独立计划 |

**建议产出目录**（执行阶段创建）：

```
deepdive_spec/
  plan/
    PLAN-OpenSpec棕地技术栈深挖.md    ← 本文件
  reference/                          ← OpenSpec 协同专题证据库（可与 deepdive/reference 二选一或双写摘要）
  digested/                           ← 协同深挖正文（执行采用此目录名）
    00-目录与阅读顺序.md
    01-上下文与切片层（MCP-Repomix-图谱）.md
    02-Harness与CI门控（与openspec/同仓）.md
    03-验证与行为锚定（特征测试-影子-外循环）.md
    04-规划上游与宪章借用（轻量SpecKit-BMAD触点）.md
    05-Agent契约与Skills（AGENTS-规则-OWASP技能）.md
    06-Git团队工作流与多变更并行.md
    07-OpenSpec技术栈总图与采纳路线图.md
```

**固化拍板**：本执行周期**采用** `deepdive_spec/` 树（上表路径），**不**并入 `deepdive/digested_spec_deepdive/08-` 编号；若日后合并仓库结构，再修订本计划 §六 即可。

---

## 二、核心原则（继承并收窄）

1. **一切以已有老系统为前提**：协同技术选型须回答「在屎山上，OpenSpec 之后/之外还缺什么」，而不是替代 OpenSpec 做绿地叙事。  
2. **OpenSpec 是变更与规范的枢纽**：`specs/` SoT、`changes/` 沙箱、Delta、Archive 流程不动；其他工具**接入**该流程，而非另起一套 SoT。  
3. **证据优先**：KOL / 官方文档 / Issue & Discussion / 企业博客 / 可复现实验；**禁止**无出处的「最佳实践」断言。  
4. **可组合、可渐进**：每一层协同能力须标注 **MVP（仅 OpenSpec）→ 推荐增强 → 重型可选**，对应不同 D1–D8 评分（见 07-deepdive 八维矩阵）。

---

## 二点五、协同框架与「遗留 → Spec」手段（调研摘要 + 已归档 reference）

本节回应：**与 OpenSpec 理念容易配合的框架 / Skills**、**legacy 如何帮着重建 spec**、以及**治理上必须直面的重叠与 SoT**。下列内容已写入 `deepdive_spec/reference/`，执行深挖时**扩写而非重复造轮子**。

### A. Superpowers（obra）— 质量与执行纪律

| 维度 | 要点 | 证据文件 |
|------|------|----------|
| 定位 | 第三方概括：**OpenSpec = 决策可追溯 / 审计链**；**Superpowers = 执行质量（TDD、worktree、多代理审查）** | [kol-bswen-openspec-vs-superpowers.md](../reference/kol-bswen-openspec-vs-superpowers.md) |
| 项目说明 | Agentic skills 框架 + 方法论；配套 `superpowers-skills` | [tool-obra-superpowers-quality-skill-framework.md](../reference/tool-obra-superpowers-quality-skill-framework.md) |
| **治理现状** | OpenSpec #780：**请求** Superpowers skill pack、讨论 v5 与 OpenSpec **功能收敛/哲学差异**；Superpowers #831：维护者 **不了解 OpenSpec**、建议 Discord，**无官方联用方案** | [community-openspec-superpowers-integration-issues.md](../reference/community-openspec-superpowers-integration-issues.md) |

**计划在篇 02 / 篇 05 深化的研究问题**（新增）：

- 团队规范层：若并用二者，**何者为主 SoT**（`openspec/specs/` vs `docs/` 下 plan）？PR 审查检查项？  
- **自定义 schema**（如社区提出的 `sdd-plus-superpowers`）是否可复现为团队模板？维护成本？

### B. 遗留系统 → 重建 / 引导 Spec（自动化与半自动化谱系）

| 手段 | 与 OpenSpec 关系 | 证据文件 |
|------|------------------|----------|
| **spec-gen**（clay-good） | 静态分析 + LLM 生成 **OpenSpec 格式** + drift + MCP | [tool-spec-gen-openspec-legacy-rebuild.md](../reference/tool-spec-gen-openspec-legacy-rebuild.md) |
| **SpecFact**（code2spec / brownfield 文档） | 偏「从代码抽特征/故事/契约」的商业路径；**与 openspec/ 目录对接需在执行中核对导出格式** | [tool-specfact-code2spec-brownfield.md](../reference/tool-specfact-code2spec-brownfield.md) |
| **unwind**（cliftonc） | Claude **skills**：深度分析/文档化 legacy，供 **explore 前素材**；须约定目录不与 `openspec/` 抢 SoT | [tool-unwind-legacy-skills-cliftonc.md](../reference/tool-unwind-legacy-skills-cliftonc.md) |
| **官方/社区路径** | 增量 spec、`opsx:discover` 提案、Issue **#690/#724/#666** | 仍以 `deepdive/digested_spec_deepdive/03-*.md` 与 `deepdive/reference/community-openspec-brownfield-cold-start-issues.md` 为基线 |

**计划在篇 01 强化的研究问题**（新增）：

- 三条路径的**决策树**：仅人工增量 vs spec-gen 草稿 vs SpecFact 流水线 vs unwind 技能包 —— **各自误信风险与人工签入门槛**？  
- 生成物进入仓库的**门禁**：哪些只能进 `changes/<x>/` 或 `docs/legacy/`，哪些经校验后可 merge 进 `specs/`？

### C. 治理（认真调查项）

必须在深挖中产出**可执行**结论（写入篇 02 / 05 / 07）：

1. **文档单一真相源（SoT）**：OpenSpec、Superpowers v5 产出、第三方逆向工具输出 —— **并行时的冲突解决规则**（RFC / CODEOWNERS / 目录约定）。  
2. **阶段重叠**：propose/brainstorm、plan/design 在两个框架中的**去重**（参考 #780 中 maintainer 与用户的争论）。  
3. **质量闭环**：OpenSpec 不强制 TDD 时，如何用 **Harness（篇 02）** 或 **选择性**引入 Superpowers 子流程补位，而不翻倍 Token/流程。  
4. **证据链**：所有「推荐组合」句式须带 **Issue 号、博客原文或内部实验记录**。

---

## 三、协同分层与研究问题（按深挖篇）

### 篇 01：上下文与切片层（MCP / Repomix / 图谱）

**目的**：让 `/opsx:explore`、proposal、tasks 在百万行级库上**不丢依赖、不幻觉邻域**。

研究问题：

- Repomix、官方/社区 MCP（含 OpenSpec 文档提到的打包切片）的**边界**：什么必须进包、什么必须人工点名？  
- **GraphRAG / 代码图谱 / 语义搜索**产品与 OpenSpec 的对接模式（只读探索 vs 写回 specs）。  
- 与 Issue **#666**（Markdown 结构硬编码）相关的实践：discovery / 非标准输出如何**不污染**可验证的 `specs/`？  
- 增量路径（intent-driven.dev）与自动化逆向（spec-gen）的**组合策略**：何时禁止自动升 SoT？  
- **spec-gen / SpecFact / unwind** 与 `openspec init` 后目录结构的**落位约定**（草稿区 vs 可归档 `specs/`）？  
- **Superpowers** 的 plan/design 输出若与 `openspec/changes/` 并存，**如何避免两套「计划」**？

**优先信息源**：Fission-AI/OpenSpec 官方文档与 Discussions、Repomix 文档、各 MCP 市场说明、Augment/Graph 类产品公开材料、已有 `tool-repomix-mcp-legacy-slicing.md`、`blog-intentdriven-openspec-brownfield-incremental.md`、**`deepdive_spec/reference/tool-spec-gen-openspec-legacy-rebuild.md`**、**`tool-specfact-code2spec-brownfield.md`**、**`tool-unwind-legacy-skills-cliftonc.md`**。

---

### 篇 02：Harness 与 CI 门控（与 `openspec/` 同仓）

**目的**：OpenSpec 管「意图与增量」；**Harness** 管「生成物不越界」——落实 Fowler **Agent = Model + Harness** 在棕地的最低闭集。

研究问题：

- 在 **Propose → Apply → Archive** 各阶段，哪些检查应放在 **pre-commit / PR / merge 后**？  
- **Computational**（lint、type、test、自定义静态规则）与 **Inferential**（LLM review）如何与 OpenSpec 工件（proposal、delta、tasks）对齐？  
- 单仓内如何约定：`openspec/` 变更与代码变更的 **同一 PR 还是分 PR**（与 03 篇 Git 节衔接）？  
- 是否有开源 **spec↔code drift** 工具可专门守护 `openspec/specs/`（承接 06 篇 CI 工具全景，但聚焦 OpenSpec 目录结构）？

**优先信息源**：martinfowler.com harness engineering、OpenSpec CI 相关讨论、Stripe/OpenAI harness 案例（作类比，非绑定）、`kol-fowler-harness-engineering.md`、`tool-drift-detection-ci-landscape.md`。

---

### 篇 03：验证与行为锚定（特征测试 / Golden / 影子 / 外循环）

**目的**：棕地缺测试时，OpenSpec 的「文本真相」必须靠**运行时或近似运行时**证据闭环，避免 AI 自信偏离（vFunction 失败模式 2、3）。

研究问题：

- **Characterization Tests / Golden Master** 如何与 **Spec Delta** 的 Scenario 对齐（一条 Scenario 对应一组可自动化断言？）？  
- **影子双轨 / 金丝雀** 与 Archive 节奏如何配合（先行为等价再合并 specs）？  
- **Traycer** 或同类外循环是否适合作为「仅验证层」接入（不重做规划）？成本与延迟的棕地阈值？  
- **Approved fixtures**（Fowler 文中）在局部模块的适用条件？

**优先信息源**：Feathers 遗留代码、Mechanical Orchard 行为规约叙事、Traycer 博客、intro 系列影子双轨片段、`enterprise-traycer-outer-loop-verification.md`、`kol-feathers-legacy-code-definition.md`。

---

### 篇 04：规划上游与「宪章」借用（轻触 Spec Kit / BMAD）

**目的**：OpenSpec 不擅长从零拍「大迁移愿景」时，**最小化**引入上游规划或全局约束，避免整仓 Spec Kit 化。

研究问题：

- 何种变更仍留在 OpenSpec，何种应 **先** 用 BMAD `document-project` / Quick Flow 产出输入物再进 `changes/`？（与 07 模式 A 对齐）  
- **Spec Kit `constitution.md` 的思想**能否抽成「轻量宪章」片段（例如安全与目录约束）注入 OpenSpec 的 `config.yaml` context 或团队 AGENTS.md，而不跑全套四阶段？  
- **bmalph** 类组合中，能否把 Phase 4 从 Ralph 换成 **OpenSpec Apply**（文件契约如何设计）？证据与反例？

**优先信息源**：bmalph 仓库、BMAD brownfield FAQ、EPAM Spec Kit 棕地文、Vishal Mysore 生态分层、`community-bmalph-ralph-hybrid.md`、`research-redreamality-sdd-framework-comparison.md`。

---

### 篇 05：Agent 契约与 Skills（AGENTS.md / Cursor Rules / OWASP）

**目的**：统一「人写约束、机器可读」层，降低 OpenSpec 代理误读仓库与栈。

**背景（2025–2026 常态）**：各 coding agent 平台普遍支持 **Skill**（或等价物：Claude Code skills、Cursor rules、Codex/Cursor 侧 skill 目录等）。社区侧出现大量**独立、可拷贝**的技能包；同时存在 **「发现/检索技能」本身也是一个 skill** 的模式——目录极大时，**无编排地堆技能**只会放大噪声与冲突，**不能替代** OpenSpec 的 `specs/` + `changes/` SoT。篇 05 须回答：**哪些能力应留在规范链（OpenSpec）**，哪些才适合做成「可调用技能」，以及如何**限集合、分阶段启用**。

研究问题：

- Addy Osmani 的 **AGENTS.md** 研究结论在 **openspec 工作流**下的落地检查表（分层、不写可发现信息、遗留锚定陷阱）？  
- **OWASP Secure Agent Playbook** 与 OpenSpec 任务拆分如何映射（哪些进 constitution 借用、哪些进 Skills）？  
- Fission/OpenSpec 官方 **skills / slash commands** 与团队自定义 skills 的版本治理？  
- **Superpowers skills** 与 OpenSpec `openspec init` 安装的 skills **目录与调用优先级**如何约定？**并用时**如何避免重复 planning skill（见 #780 讨论）？  
- **技能生态泛滥**：独立 skill 与 OpenSpec **谁写「做什么」、谁写「怎么做」**？如何避免「孤儿 skill」（与当前 `changes/<id>/` 无绑定、无法审计）？  
- **find-skill / 技能市场类能力**：当检索空间过大时，团队的 **MVP 技能白名单**（例如：仅 explore 前文档化、仅测试脚手架、仅安全审查）如何与 **Propose → Apply → Archive** 各阶段对齐？是否**禁止**在 proposal 未定稿前加载「泛用发现」类 skill？

**优先信息源**：OpenSpec 官方 skills 文档、OWASP 材料、Osmani 博文、`kol-osmani-spec-before-code-agents-md.md`、`community-owasp-secure-agent-playbook.md`、**`deepdive_spec/reference/tool-obra-superpowers-quality-skill-framework.md`**、**`community-openspec-superpowers-integration-issues.md`**、**`community-csdn-superpowers-openspec-dual-track.md`**（#780 链路上的中文「双语者」叙事）；执行阶段补充检索 **Anthropic / Cursor / Codex** 官方 skill 说明与 GitHub 上 **awesome-agent-skills** 类清单（**择优摘录入 reference**，避免无出处罗列）。

**篇 05 交付物中建议增一节（执行时写进正文）**：**「OpenSpec 阶段 × 允许加载的 skill 类型」对照表**（白名单 + 反例：何种 skill 会与 delta/tasks 重复或抢 SoT）。

---

### 篇 06：Git 与团队工作流（并行变更、冲突、Code Review）

**目的**：把 03 篇中的 Git/Worktree/冲突机制扩展为**可复制的团队规范**。

研究问题：

- Feature branch vs Git worktree 在「多 `changes/` 并行」下的标准操作？  
- Code review：**先审 Delta 再审代码** 的检查清单；与 CODEOWNERS、`specs/` 保护分支策略？  
- Bulk archive 冲突（capability 映射）在**规模化团队**下的流程（RFC、排期、锁能力域）？

**优先信息源**：OpenSpec Issues（#678、#847、#739 等）、`blog-openspec-git-worktrees-parallel.md`、`community-openspec-bulk-archive-conflict-resolution.md`。

---

### 篇 07：OpenSpec 棕地技术栈总图与采纳路线图

**目的**：给你一份「以 OpenSpec 为中心的一张图 + 3/6/12 月路线」，明确每步依赖的 evidence。

交付物：

- **ASCII / Mermaid 技术栈图**：OpenSpec 居中，外围分层（上下文、Harness、验证、规划借用、Agent 契约、Git）。  
- **与八维矩阵的映射**：你方若 D2 升高，哪几条边必须加厚（例如合规 → 宪章借用 + CI 安全门）。  
- **任务清单**：与 `deepdive_spec/plan` 中 TODO 同步（执行阶段用）。

---

## 四、Reference 归档规范（继承）

- 路径：**`deepdive_spec/reference/`**（OpenSpec 专题首选）或 `deepdive/reference/openspec-stack-*.md`（与首轮大全库合并时）  
- 命名：`{类型}-{机构或作者}-{主题}.md`，类型含 `tool` / `kol` / `enterprise` / `community` / `paper`  
- 每个文件必填：**原始 URL**、作者/机构、日期、**原文摘录**、**与 OpenSpec 协同的一句话说明**

**持续归档机制（执行中强制）**：在深挖、检索、对照官方与 Issue 的过程中，一旦遇到 **solid grounding**（可复查的一手链接、可引用的原文段落、可核验的 Issue/PR 号、可复现的命令或目录约定等），**须先（或同步）** 落入 **`deepdive_spec/reference/`** 独立文件，再在 `deepdive_spec/digested/*.md` 中**只写论断并链到该文件**。**禁止**让扎实材料仅停留在正文段落里而不入库——否则后续无法审计、也难与 `deepdive/reference/` 互链。

**本阶段已入库文件一览（`deepdive_spec/reference/`）**：

| 文件 | 主题 |
|------|------|
| `tool-obra-superpowers-quality-skill-framework.md` | Superpowers 定位、与 OpenSpec 互补叙事、Issue 指针 |
| `kol-bswen-openspec-vs-superpowers.md` | BSWEN 一周实测对比（可追溯 vs 质量） |
| `community-openspec-superpowers-integration-issues.md` | OpenSpec #780、Superpowers #831 原文级摘要 |
| `tool-spec-gen-openspec-legacy-rebuild.md` | spec-gen → OpenSpec 格式 + MCP + drift |
| `tool-specfact-code2spec-brownfield.md` | SpecFact 棕地 / code2spec 谱系 |
| `tool-unwind-legacy-skills-cliftonc.md` | unwind 遗留分析与文档化 skills |
| `community-juejin-triple-speckit-openspec-superpowers.md` | 掘金：三剑客对比、棕地 OpenSpec+Superpowers、Claude rules 模板 |
| `community-vocus-openspec-superpowers-five-phase-cli.md` | Vocus：五阶段终端工作流（brainstorm→opsx→worktree→TDD→archive） |
| `community-jiangway-openspec-custom-schema-superpowers.md` | JiangWay：`sdd-plus-superpowers` 自定义 schema 分支指针 |
| `community-csdn-superpowers-openspec-dual-track.md` | CSDN：个体效率 vs 团队一致性、「双语者」与棕地主场叙事 |
| `tool-anthropic-claude-code-skills-overview.md` | Anthropic 官方：Claude Code Skills、`SKILL.md`、发现层级、与 agentskills.io 标准 |
| `enterprise-augment-sdd-brownfield-change-level.md` | Augment：棕地 SDD 变更级规范、失败模式与五步工作流（行业背书，非 OpenSpec 专属） |
| `tool-openspec-mcp-pypi.md` | PyPI `openspec-mcp`：MCP tools 表、Cursor 配置、`OPENSPEC_*` 环境变量 |
| `tool-openspec-github-release-v1-opsx.md` | OpenSpec v1.0.0 OPSX：命令表、breaking、skills 目录策略 |
| `tool-openspec-github-release-v0.20-verify.md` | v0.20.0：`/opsx:verify` 引入说明 |
| `community-github-openspec-issue-863-archive-cli-vs-skill.md` | #863：archive 技能 vs `openspec archive` CLI 分叉 |
| `community-github-openspec-issue-770-schema-in-skills.md` | #770：propose 技能缺 schema 选择、CLI 变通 |
| `tool-openspec-flow-claude-flow-bridge.md` | openspec-flow：OpenSpec×Claude-Flow 桥（早期实验指针） |
| `community-vibesparking-openspec-claude-code-workflow.md` | Vibe Sparking：OpenSpec+Claude Code 实操与 CLI 备忘（pre-v1 需校准 OPSX） |
| `kol-intent-driven-linear-mcp-openspec-workflow.md` | intent-driven：Linear MCP + OpenSpec，What/How 分离与状态同步 |
| `enterprise-github-spec-kit-constitution-and-phases.md` | GitHub spec-kit：constitution 路径、阶段表、棕地 demo 指针 |
| `tool-bmad-established-projects-faq.md` | BMAD 官方：Established Projects FAQ（document-project / Quick Flow） |
| `enterprise-github-blog-copilot-legacy-context-practices.md` | GitHub Blog：Copilot 与遗留代码、#file 等上下文实践 |
| `standard-agentskills-io-open-format.md` | agentskills.io：开放技能格式、Anthropic 起源、互操作 |

---

## 五、执行阶段任务清单（TODO）

| ID | 内容 | 产出 |
|----|------|------|
| os-00 | 目录与阅读顺序（可先搭骨架，收尾时与 07 对齐总图） | `digested/00-目录与阅读顺序.md` |
| os-01 | 深挖 01：上下文与切片层 | `digested/01-*.md` + reference |
| os-02 | 深挖 02：Harness 与 CI 门控 | `digested/02-*.md` + reference |
| os-03 | 深挖 03：验证与行为锚定 | `digested/03-*.md` + reference |
| os-04 | 深挖 04：规划上游与宪章借用 | `digested/04-*.md` + reference |
| os-05 | 深挖 05：Agent 契约与 Skills（含 **OpenSpec 阶段 × skill 白名单**、孤儿 skill / find-skill 过载治理） | `digested/05-*.md` + reference；**至少新增 1–2 条** 一手 skills 文档或择优社区清单的 `deepdive_spec/reference/*.md` |
| os-06 | 深挖 06：Git 团队工作流 | `digested/06-*.md` + reference |
| os-07 | 深挖 07：技术栈总图与路线图 | `digested/07-*.md`；**与 00 最终定稿联动** |

**建议执行顺序**：os-01 → os-02 → os-03 → os-06（Git 与验证、门控可紧耦合）→ os-04 → os-05 → os-07；**os-00** 可与 os-01 同时起稿，**定稿在 os-07 之后**。

---

## 六、执行拍板（已固化）

下列项在执行周期内**视为已定**，无需再开分支讨论；若你日后要改仓库结构或叙事口径，**只改本段**并注明修订日期即可。

| 项 | 固化结论 |
|----|----------|
| **目录** | 新文与专题 reference **全部**在 `deepdive_spec/`（见 §一 树状结构）；**不**使用 `deepdive/digested_spec_deepdive/08-` 续编号。 |
| **语言** | 深挖正文 **中文**；**引用**保留可核对的 **英文原文摘录**（或官方中文若为一手源）。 |
| **验证层 / Traycer** | Traycer 及同类商业外循环：**架构与边界参考为主**；成本与门槛如实写，**主线门控叙事以开源 Harness + 同仓 CI 为主**（与篇 03 研究问题一致）。 |

---

## 七、执行约定与质量门禁

0. **Grounding 先入 reference**：与 §四「持续归档机制」同义——挖掘中每出现一条**够硬**的依据，**默认动作**是新建或增补 `deepdive_spec/reference/*.md`，正文仅作综合与链接；**表格「已入库一览」随执行进度更新**（新文件追加行）。  
1. **证据**：重要结论须 **指向** `deepdive_spec/reference/` 或 `deepdive/reference/` 中具体文件；无链接则标为「待补 reference」**不得**写成定论。  
2. **与基线关系**：涉及 OpenSpec 流程细节时 **以** `deepdive/digested_spec_deepdive/03-*.md` **为事实基线**，本阶段只写 **协同层增量**；冲突时 **以官方仓库 / Issue 为准** 并更新 reference。  
3. **MVP 标注**：每层协同能力在正文中保留 **MVP → 增强 → 重型** 三档（继承 §二 原则 4）。  
4. **Skills**：篇 05 必须包含 **「OpenSpec 阶段 × skill 类型」** 对照表；**禁止**把「技能市场全盘可发现」写成推荐默认。  
5. **废止说明**：原稿「与 Open SPA 的说明」为**语音识别口误**，已从计划中移除；**不要**在执行正文中引入 SPA 专题，除非将来单独立项并有证据。

---

*本计划由上一轮 `PLAN-SDD棕地深挖.md` 的方法论延伸而来，主线收窄为 **OpenSpec + 可协同技术栈**，服务于棕地持续迭代与可审计增量。*
