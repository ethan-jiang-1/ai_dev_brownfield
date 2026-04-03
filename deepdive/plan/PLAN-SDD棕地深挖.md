# SDD 框架棕地深挖计划

> **状态**：已完成（8/8 篇深挖 + 51 个参考文件）
> **产出目录**：`framework/digested_spec_deepdive/`
> **深挖篇数**：8 篇（00 基础篇 + 01–07 对应 `digested_spec/` 各篇）

## 核心原则：一切以「已有老系统」为前提

本系列深挖**不是**框架介绍，而是回答：**对于已经有 10-30 年历史、可能是屎山的遗留系统，这些工具/流派在落地时会碰到什么、怎么办**。

---

## 信息源优先级

### 一线 KOL / 技术大佬（经典 + 新兴）

**经典权威**（软件工程与遗留系统的根基性声音）：

- **Martin Fowler** — Harness Engineering、演进式架构、重构理论；2026 年专文定义 Agent = Model + Harness
- **Michael Feathers** — *Working Effectively with Legacy Code* 作者；「没有测试的代码就是遗留代码」是棕地工程的基石命题
- **Kent Beck** — TDD/XP 创始人；对 AI 时代测试策略的演进观点
- **Ward Cunningham** — 「技术债」隐喻的发明者；理解屎山的思想源头

**AI Coding 新势力**（2024–2026 年冒出、社区跟随度高、**有棕地/遗留实战证据**）：

- **Geoffrey Huntley** — Ralph Wiggum Loop 发明者；用 14 小时自主会话做 React v16→v19 迁移等大规模遗留升级；harness + backpressure 实战标杆
- **Steve Yegge** — 提出 Eight Levels of Coder Evolution、Gas Town 多代理编排器、「Vibe Maintainer」模式（日处理 50+ AI PR）；与 Gene Kim 合著 *Vibe Coding*；2026 文章挑战 Joel Spolsky 经典「永远别重写」
- **Addy Osmani** — Google Chrome 工程负责人；2026 年 O'Reilly CodeCon 演讲「Orchestrating Coding Agents」；AGENTS.md 最佳实践（反对 /init 自动生成）；Spec-before-Code 工作流
- **Brian Madison（BMad）** — BMAD-METHOD 创始人（37K+ GitHub stars）；24 年工程经验 + Senior Engineering Manager；BMAD 有专门的 Brownfield FAQ 与 TEA（Test Engineer Agent）遗留测试工作流
- **Tanveer Gill** — Traycer 创始人/CEO；10+ 年 SRE/DevOps + FluxNinja CTO 背景；Traycer 专为复杂代码库的 drift 检测与外循环验证设计
- **Tabish Bidiwale** — OpenSpec 创始人（YC W26）；明确定位 brownfield-first（「unlike tools optimized for new projects, OpenSpec excels at adding SDD to legacy code」）
- **Vishal Mysore** — SDD 生态系统的「地图绘制者」；30+ 框架横评文章被广泛引用；ZeeSpec（基于 Zachman Framework 的六维约束）
- **Rob Mee** — Mechanical Orchard CEO、前 Pivotal Labs 高管；「运行中的系统是比源码更好的规范」哲学的企业级实践者

**其他值得追踪**：Mitchell Hashimoto（HashiCorp 创始人、AI 采纳旅程博文）、Charity Majors（Honeycomb CTO、可观测性与 AI 运维）、Gergely Orosz（The Pragmatic Engineer、工程管理视角）

### 标杆企业实践

- **Mechanical Orchard**：Rob Mee 领导；COBOL/大型机现代化；行为规约 + Steel Thread；Imogen 平台；$31M 融资
- **Thoughtworks**：AI/works + 演进式架构 + 黑盒逆向；Technology Radar 持续追踪 SDD
- **EPAM Systems**：Spec Kit 棕地探索（28 万行生产门户案例）；宪章 + Research Doc 实战
- **Microsoft**：dotnet/runtime CCA（2963 PR、68.6% 合并率）；数据科学团队 AI 原生工程流
- **OpenAI**：Agent-first 代码库、AI 专用 Lint + 修复指令、高吞吐 PR 文化
- **AWS**：Transform / 大型机现代化工具链
- **GitHub**：Spec Kit 开源（72K+ stars）；Copilot Coding Agent

### 学术/行业报告

arXiv（Constitutional SDD、SDD From Code to Contract）、METR 研究（246 任务实证）、LegacyCodeBench、BCG/McKinsey/Bain 咨询报告、Thoughtworks Technology Radar

### 社区实战

Reddit（r/ClaudeCode, r/vibecoding, r/ExperiencedDevs, r/cursor）、Hacker News、DEV.to 深度帖子；重点关注**有真实遗留项目经验**的帖子而非绿地 demo

---

## 现状与差距

`framework/digested_spec/` 现有 7 篇偏**分类学与定位叙事**，对棕地场景覆盖停留在：

- **概念层**：三档成熟度、框架对比表、命名机制
- **叙事层**：EPAM 280K 行案例仅定性、Token 数字只引述 Issue
- **缺口**：无棕地工程术语考证、无可执行 Playbook、无遗留端到端流程、管理/运维几乎空白、缺高影响力信息源的系统引用

---

## 深挖方向（每篇三维：实现 / 管理 / 运维）

### 00-deepdive: 棕地工程溯源与 AI 时代的「屎山」现实（新增基础篇）

**目的**：为整个系列建立「为什么棕地/屎山如此不同于绿地」的深度根基

研究问题：

- **术语考古**：Brownfield 从城市规划/环境治理 → Hopkins & Jenkins 2008 软件工程引入 → 当代 AI 时代再定义的**完整脉络**；与 Greenfield / Bluefield / Strangler Fig Pattern 等的关系谱系
- **屎山的工程学定义**：Michael Feathers「没有测试的代码就是遗留代码」、Ward Cunningham 的「技术债」隐喻如何演变为今天的「屎山」；Big Ball of Mud（Foote & Yoder 1997）与遗留系统的结构性退化
- **真实企业的「科学怪人」式架构**：西门子 OT + IT、多 ERP 并存、古董中间件、机构记忆丧失——来自 Forbes/Siemens/标杆企业的一手叙事
- **AI 时代的新矛盾**：为什么传统的「靠人堆」和「大爆炸重写」在 AI 时代都行不通？AI 给棕地带来的**特有风险**（幻觉摧毁防御代码、复制训练集漏洞、上下文窗口 vs 百万行库等）
- **KOL 立场图谱**：Martin Fowler 的 Harness Engineering 定位、Mechanical Orchard 的「运行时行为 > 源码」哲学、Feathers 的 Characterization Tests、Thoughtworks 演进式架构——各流派如何看待同一个问题

### 01-deepdive: SDD 在棕地的落地现实

**对应原篇**：`01-SDD范式演进与三阶成熟度.md`

研究问题：

- Vibe Coding 在遗留系统上的**具体灾难案例**（非泛泛叙事）——Context Drift 如何在百万行库中表现？回归率的实证数据？
- 三档成熟度在棕地中**如何渐进**——从零开始的团队应走 Spec-first 还是直接 Spec-anchored？有无实际迁移路径？
- **管理决策点**：什么规模/风险的遗留项目值得引入 SDD 而非轻量 Harness？团队规模与技能门槛？
- **运维视角**：SDD 引入后，规范与代码同步的**长期成本**如何？团队如何避免规范腐化？

### 02-deepdive: Spec Kit 宪章在遗留系统中的实操

**对应原篇**：`02-Spec-Kit宪章与阶段流水线.md`

研究问题：

- **Constitution 实战**：针对遗留代码库（如混合 Java/COBOL/Python 的微服务群），宪章应包含哪些**棕地特有条目**？具体写法示例？
- **四阶段在已有 CI/CD 上的嫁接**：对有 Jenkins/GitLab CI 的团队，`/specify → /plan → /tasks → /implement` 如何融入既有流水线而不另起炉灶？
- **AIDE 行为等效性网关**：在没有完整测试覆盖的遗留系统上，如何建立等效基线？与 Characterization Tests 的关系？
- **DocGuard 合规**：在金融/医疗等强监管棕地中，CWE/OWASP 约束如何落到 constitution.md 里？有无公开的模板或最佳实践？
- **管理**：宪章的所有权归谁？架构师、Tech Lead、还是安全团队？变更审批流程？

### 03-deepdive: OpenSpec 增量隔离在混沌遗留库中的实战

**对应原篇**：`03-OpenSpec变更隔离与Spec-Delta.md`

研究问题：

- **从零 Spec 到渐进覆盖**：一个完全没有规范的遗留库，OpenSpec 的 `specs/` 目录如何**冷启动**？是手写还是 AI 逆向生成初始规范？
- **Spec Delta 冲突处理**：两个并行 `changes/` 修改同一业务域时，Archive 合并的**具体语义**和冲突解决策略？
- **与版本控制集成**：`openspec/` 目录在 Git 分支策略中的位置——feature branch 时 specs 如何隔离？PR 审查时如何同时审 Delta？
- **大规模遗留上的 Repomix/MCP 切片策略**：如何决定切多大？如何防止关键依赖被切掉？
- **运维**：Archive 后的历史追溯在事后排障中如何使用？当生产故障需要回查「这个行为是什么时候加的」？

### 04-deepdive: BMAD v6 多智能体在屎山中的编排实战

**对应原篇**：`04-BMAD-v6多智能体与JIT上下文.md`

研究问题：

- **`document-project` 遗留扫描**：在百万行+ 的单体/多仓上如何运作？生成的 `architecture.md` 质量如何？人类如何校准？
- **派对模式的棕地辩论**：重构一个耦合度极高的遗留模块时，架构师/QA/开发三代理的**具体对话流**是什么样的？有无公开的会话日志或案例？
- **Token 经济的真实账本**：在实际棕地项目中，一次完整的 PRD→Epic→代码 流程消耗**多少 Token/多少美元**？JIT 优化的实际节省？
- **分流决策**：什么样的遗留 Bug 该走 Quick Flow？什么算 Level 4 企业级方案？判断标准是什么？
- **管理**：12+ Persona 的提示词和行为文件谁来写？如何确保它们**反映**当前遗留系统的真实约束而非通用模板？

### 05-deepdive: 外循环验证在遗留系统中的实践

**对应原篇**：`05-Traycer与Tessl外循环与规范原生.md`

研究问题：

- **Traycer 在棕地的 Drift 检测**：遗留系统中有大量**未文档化的隐式耦合**，Traycer 的语义 diff 能检测到这些吗？局限在哪？
- **多模型矩阵的成本/延迟**：在实际遗留重构中同时调用多模型做验证的**成本结构**和**延迟影响**？
- **Tessl Spec-as-Source 在棕地的可行性边界**：「代码可丢弃」叙事在有 20 年历史、数百外部集成的系统上**现实吗**？什么层级的遗留系统适合 Tessl 路线？
- **Spec Registry 与遗留依赖**：遗留系统可能用的是不在 Registry 中的过时库（如 Struts 1、jQuery 1.x 等），如何补救？
- **运维**：Traycer 检测到 Critical Drift 后的**升级流程**——自动回滚、人工介入、还是阻断合并？与 CI/CD 门禁的集成？

### 06-deepdive: 棕地 SDD 的真实代价与务实策略

**对应原篇**：`06-SDD批评维护税与敏捷之辩.md`

研究问题：

- **维护税的量化**：有没有团队公开过「引入 SDD 后规范维护占总工时百分之几」的数据？
- **规范腐化的检测与自愈**：如何自动发现代码已偏离规范（不靠 Traycer，而是在 CI 中做）？有无开源工具或模式？
- **并行试错 vs 严格门控**：在棕地中这两种路线有没有**对照实验**或 A/B 叙事？各适合什么条件？
- **混合策略**：有没有团队在同一个遗留项目中**分层使用**不同 SDD 强度（核心模块重 Spec Kit / 边缘模块轻 OpenSpec）的实践？
- **管理**：如何向非技术高管解释 SDD 的额外投入？ROI 叙事如何构建？

### 07-deepdive: 棕地选型决策框架与综合路线图

**对应原篇**：`07-结论与框架总表.md`

研究问题：

- **决策矩阵细化**：除了「库成熟度、合规、工程纪律」，还需考虑哪些因素？（如团队 AI 成熟度、现有测试覆盖率、部署频率等）
- **组合打法**：实际棕地项目中是否有**混用多框架**的案例？比如 BMAD 做规划 + OpenSpec 做局部变更 + Traycer 做验证？
- **Roadmap 视角**：一个典型的「屎山」项目从引入 AI 到稳态运营的**阶段路线图**是什么？3 个月/6 个月/12 个月各应达到什么里程碑？
- **与 Harness Engineering 的整合**：`intro/digested_technology/` 中的 Harness/AGENTS.md/GraphRAG 等如何与 SDD 框架**互补**？
- **全生命周期**：从「发现遗留系统需要改」→「选框架」→「冷启动」→「日常运营」→「度量与调整」的完整流程图

---

## 研究方法

每篇深挖按以下流程：

1. **深度 Web 搜索**：针对研究问题搜索 2025–2026 年最新实践、案例、论文、社区讨论；**优先高影响力信息源**（KOL 博客/演讲、标杆企业白皮书、顶级会议/出版物、arXiv）
2. **KOL / 标杆追踪**：主动搜索上述全部 KOL（经典权威 + AI Coding 新势力）对棕地/遗留系统+AI 的最新公开观点；追踪标杆企业案例。包括但不限于：Fowler、Feathers、Beck、Cunningham、Huntley、Yegge、Osmani、BMad、Tanveer Gill、Tabish Bidiwale、Vishal Mysore、Rob Mee 等
3. **参考素材归档（`framework/reference/`）**：搜索过程中发现的**重要原始内容**（KOL 博文、标杆企业白皮书、关键论文摘要、社区深度帖等），逐篇抓取核心内容并存为 `.md` 文件到 `framework/reference/` 目录。命名规范：`{来源类型}-{作者或机构}-{主题简称}.md`，例如 `kol-fowler-harness-engineering.md`、`enterprise-mechanical-orchard-steel-thread.md`、`community-reddit-vibe-coding-failure.md`。每个参考文件须包含：
   - 原始 URL
   - 作者 / 机构
   - 发布日期（如可知）
   - 核心内容摘录（保留关键段落原文，非改写）
   - 与棕地工程的关联说明（一句话）
4. **原始引用深挖**：回查 `digested_spec` 中已有引用的**原文全文**，提取被压缩掉的深度细节
5. **交叉参照**：从 `intro/digested_technology/`、`intro/digested_managment/`、`framework/digested_all/` 中提取互补内容
6. **综合写作**：每篇产出**自包含**的深挖文章，结构为：
   - 棕地语境回顾（最小必要上下文，始终锚定「已有遗留系统」）
   - 实现深挖（技术细节、操作步骤、代码/配置示例，侧重**遗留落地而非理论**）
   - 管理深挖（决策点、团队组织、成本、对上汇报叙事）
   - 运维深挖（持续维护、监控、退化应对）
   - KOL 与标杆引述（标注出处与影响力，**必须指向 `framework/reference/` 中的对应文件**）
   - 开放问题与研究边界
   - 引用（带 URL + 本地参考路径 `framework/reference/xxx.md`，标注来源类型）

> **原则**：深挖文章中的每一个关键论断，都必须能在 `framework/reference/` 中找到原始出处。不臆造、不编造、有据可查。

---

## 产出结构

```
framework/reference/                          ← 证据库（研究过程中持续积累）
  kol-fowler-harness-engineering.md
  kol-huntley-ralph-wiggum-loop.md
  kol-yegge-vibe-maintainer.md
  kol-osmani-agents-md-best-practices.md
  kol-feathers-legacy-code-definition.md
  enterprise-mechanical-orchard-steel-thread.md
  enterprise-epam-spec-kit-portal.md
  community-reddit-vibe-coding-failure.md
  paper-constitutional-sdd.md
  ...（随研究推进持续新增）

framework/digested_spec_deepdive/             ← 深挖产出（引用指向 reference/）
  00-目录与阅读顺序.md
  00-deepdive-棕地工程溯源与屎山现实.md    ← 新增基础篇
  01-deepdive-SDD棕地落地现实.md
  02-deepdive-Spec-Kit遗留实操.md
  03-deepdive-OpenSpec混沌库实战.md
  04-deepdive-BMAD屎山编排实战.md
  05-deepdive-外循环遗留验证.md
  06-deepdive-棕地SDD真实代价.md
  07-deepdive-选型决策与路线图.md
```

---

## 任务清单

| # | 任务 | 状态 |
|---|------|------|
| dd-00 | 棕地工程溯源（术语源流、KOL/标杆、屎山现实、AI 时代挑战总纲） | **done** |
| dd-01 | SDD 棕地落地现实（Vibe 灾难实证、成熟度渐进、管理决策、规范腐化） | **done** |
| dd-02 | Spec Kit 遗留实操（宪章棕地条目、CI 嫁接、行为等效、DocGuard 合规） | **done** |
| dd-03 | OpenSpec 混沌库实战（冷启动、Delta 冲突、Git 集成、MCP 切片、追溯排障） | **done** |
| dd-04 | BMAD 屎山编排实战（document-project、派对辩论案例、Token 账本、分流标准、Persona 管理） | **done** |
| dd-05 | 外循环遗留验证（Drift 隐式耦合、多模型成本、Tessl 可行边界、过时库、升级流程） | **done** |
| dd-06 | 棕地 SDD 真实代价（维护税量化、腐化检测、并行 vs 门控对照、混合分层、管理叙事） | **done** |
| dd-07 | 选型决策与路线图（决策矩阵、组合打法、阶段里程碑、Harness 整合、全生命周期流程图） | **done** |
