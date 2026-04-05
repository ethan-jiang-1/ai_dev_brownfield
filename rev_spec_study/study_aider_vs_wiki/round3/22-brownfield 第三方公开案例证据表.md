# brownfield 第三方公开案例证据表

> 状态：已产出
> 轮次：第三轮
> Phase：1
> 目的：按 `21-round3 验证假设-样本分层与证据评分.md` 的统一口径，收集第三方公开 `brownfield` 案例，并明确哪些证据真正支持或削弱 `H1-H6`
> 时间窗口：核心证据默认只取 `2025-06-01` 之后，且优先 `2026`

## 一、先说当前收束判断

Phase 1 到当前为止，最重要的新发现不是“第三方案例已经很多”，而是：

- 真正高质量、可公开引用的 `brownfield` 第三方复盘，依然偏少
- 已公开的材料明显偏向：
  - 咨询公司 / 系统集成商的项目复盘
  - 工程实践型博客
  - `2026` 年开始出现的研究型 / experience-report 材料
  - 自身团队的经验总结
- 纯粹、强对照、长期追踪的第三方公开证据仍然稀缺

但和 Phase 1 刚起步时相比，现在有一个变化已经值得记：

- 证据层不再只由 vendor blog 和 team write-up 构成
- 现在已经开始混入：
  - `arXiv` modernization papers
  - 经验报告式 industrial migration 材料
  - repository-specific knowledge / validation 的机制型文章

这让 Phase 1 的证据密度明显比刚启动时更硬一些，但还没有硬到可以跳过 Phase 2。

但即使在这种稀缺条件下，已经出现了三条相对稳定的同向信号：

1. 对冷启动理解、逆向工程、中等复杂度 modernization，`durable context + guardrails + validation` 的组合，确实能显著压缩时间。
2. 一旦任务升级到跨系统、高不确定性、高架构权衡，AI 更像“执行与整理助手”，而不是“替代架构判断者”。
3. 很多可见收益并不能直接归因给知识层本身，而是和 planning、tests、review、governance、human expertise 紧密缠在一起，这使 `H6` 变成 Phase 1 的核心判读轴。

## 二、快速总表

| # | 案例 | 日期 | `brownfield` 分层 | 结果标签 | 假设映射 | 评分 |
|---|------|------|-------------------|----------|----------|------|
| 1 | Thoughtworks / Angular v2.2 仪表盘重写 | `2026-01-15` | `B1 + B4` | 正向，但明显依赖 guardrails 与人工专家 | `H1 H3 H5 H6` | `8/10, B` |
| 2 | EPAM / Spec Kit 探索 28 万行 brownfield 门户 | `2026-03-11` | `B1 + B2` | 正向，但“协作”明显强于“自治” | `H2 H3 H4 H5 H6` | `9/10, B` |
| 3 | LegacyTranslate / 金融机构 PL-SQL -> Java 现代化 | `2026-03-14` | `B2 + B4` | 正向，显示 grounding 与 compiler feedback 有增益 | `H2 H3 H5 H6` | `8/10, B` |
| 4 | Model-Driven Legacy Modernization at Scale | `2026-02-04` | `B1 + B2` | 正向，显式中间模型对大规模迁移有价值 | `H2 H3 H5 H6` | `8/10, B` |
| 5 | First Line / Behavior-First 遗留系统现代化 | `2026` | `B1 + B3 + B4` | 正向，但强依赖 behavior contracts 与 human QA | `H3 H5 H6` | `8/10, B` |
| 6 | REI / 联邦奖项管理遗留系统升级 | `2025-11-20` | `B1 + B2 + B3` | 混合，收益明显但主要和治理/验证一同出现 | `H1 H5 H6` | `7/10, B` |
| 7 | Guru Prasad / Brownfield 效率矩阵 | `2025-10-09` | `B4` | 强支持“上下文有用”，但复杂任务仍需架构师 | `H1 H2 H3 H5 H6` | `7/10, B` |
| 8 | SalesRabbit / 并购后多语言遗留代码库 | `2025-06-05` | `B2 + B4` | 主要由 validation / review 驱动，不是知识层单独胜出 | `H4 H6` | `7/10, B` |
| 9 | Oteemo / Energy Utility 现代化 | `2026-02-25` | `B1 + B3` | 正向，但 vendor-defined 指标较重 | `H3 H5 H6` | `7/10, B` |
| 10 | LACY / 遗留金融系统 onboarding code tours | `2026-03-26` | `B1 + B4` | 强正向，expert-guided tours 明显优于 AI-only | `H1 H3 H6` | `9/10, B` |
| 11 | HackAfterDark / 旧单体到 Go 重构 | `2026-02-28` | `B1 + B2` | 正向，但证据偏实践型、定量较弱 | `H2 H3 H5 H6` | `6/10, B` |

## 三、案例细表

### Case 1：Thoughtworks / Angular v2.2 仪表盘重写

- 来源：
  [Legacy modernization in the age of AI](https://www.thoughtworks.com/en-us/insights/blog/legacy-modernization/legacy-modernization-in-the-age-of-ai)
- 日期：
  `2026-01-15`
- 系统类型 / 分层：
  老旧 Angular `v2.2` 仪表盘，`B1 + B4`
- `brownfield` 痛点：
  - 原团队不可联系
  - 无低环境
  - 文档少、历史上下文丢失
  - 原估算至少 `6` 个月
- durable context / workflow：
  - 用 Claude Code 快速理解代码与业务能力
  - 让模型先生成静态 HTML 以重建系统外观
  - 使用文档、现有代码、自动化测试与显式 clean-code 指南作为 guardrails
- 观察到的收益：
  - 两天内交付 demo
  - 六周内生产上线
  - 全部工作量约为最初六个月估算的 `20%`
- 未解决 / 限制：
  - Claude “for the most part” 才遵守规则
  - 仍需专家持续审阅、手工测试、迭代修改 guardrails
- 可能 confounders：
  - 有资深前端专家 Nick 强力兜底
  - 业务买入、团队扩编、测试补全都在同时发生
- 支持 / 削弱：
  - 强支持 `H3`：显式和隐式 guardrails 都重要
  - 支持 `H5`：最佳路线不是纯探索，而是上下文 + 指南 + 测试 + 人工
  - 强提醒 `H6`：收益并不来自知识层单独存在，而是来自持续工程反馈回路
- 证据评分：
  `S1=2 S2=1 S3=2 S4=1 S5=2 => 8/10, B`

### Case 2：EPAM / Spec Kit 探索 28 万行 brownfield 门户

- 来源：
  [How to Use Spec-Driven Development to Explore Legacy Codebases](https://www.epam.com/insights/ai/blogs/using-spec-kit-for-brownfield-codebase)
- 日期：
  `2026-03-11`
- 系统类型 / 分层：
  `280,000` 行代码、`10` 名活跃开发者的企业门户，`B1 + B2`
- `brownfield` 痛点：
  - 已有架构、模式、质量标准
  - 新功能要接入存量结构，不只是生成新代码
- durable context / workflow：
  - `constitution / spec / plan / tasks` 等文件化工件
  - 把架构图转成文本技术描述后送入 planning
  - task-by-task review 与中间验证
- 观察到的收益：
  - 文中称 across phases 约 `80%` 结构化工作可自动完成
  - 文件化 spec/plan 在探索旧系统与组织实现步骤上很有效
- 未解决 / 限制：
  - 生成结果通常仍需 `20%–40%` refinement
  - 若缺少中间检查，累计质量会掉到约 `33%`
  - agent 仍会偏向新写代码而不是复用旧模块
- 可能 confounders：
  - 作者团队本身方法纪律高
  - 使用了相对成熟的 spec workflow
  - 证据来自自家实践，不是第三方审计
- 支持 / 削弱：
  - 强支持 `H2/H3`：真正起作用的是 spec/plan/tasks/review 的 stack
  - 强支持 `H4`：无中间验证会发生累计质量塌陷
  - 强支持 `H6`：价值来自“协作式 AI-assisted engineering”，不是完全自治
- 证据评分：
  `S1=2 S2=1 S3=2 S4=2 S5=2 => 9/10, B`

### Case 3：LegacyTranslate / 金融机构 PL-SQL -> Java 现代化

- 来源：
  [LegacyTranslate: LLM-based Multi-Agent Method for Legacy Code Translation](https://arxiv.org/abs/2603.14054)
- 日期：
  `2026-03-14`
- 系统类型 / 分层：
  金融机构约 `2.5M` 行 `PL/SQL -> Java` modernization，`B2 + B4`
- `brownfield` 痛点：
  - 迁移必须保住 domain-specific logic
  - 还要遵守内部 architectural frameworks 和 shared APIs
- durable context / workflow：
  - Initial Translation Agent
  - API Grounding Agent
  - Refinement Agent
  - API knowledge base
  - compiler feedback
- 观察到的收益：
  - 初始翻译代理单独有 `45.6%` compilable outputs、`30.9%` test-pass rate
  - 加上 API grounding 和 refinement 后，编译率再升约 `8%`，测试通过率再升约 `3%`
- 未解决 / 限制：
  - 当前公开层面仍主要是摘要信息
  - modernization 仍在进行中
- 可能 confounders：
  - shared API 库质量
  - compiler feedback 的贡献和 agent 分工贡献交织
- 支持 / 削弱：
  - 强支持 `H2/H3`
  - 支持 `H5`
  - 强提醒 `H6`：收益显然不只是模型更强，而是 grounding + feedback loop 起作用
- 证据评分：
  `S1=2 S2=2 S3=2 S4=0 S5=2 => 8/10, B`

### Case 4：Model-Driven Legacy Modernization at Scale

- 来源：
  [Model-Driven Legacy System Modernization at Scale](https://arxiv.org/abs/2602.04341)
- 日期：
  `2026-02-04`
- 系统类型 / 分层：
  大型工业 `.NET Framework / ASP.NET MVC` 应用现代化，`B1 + B2`
- `brownfield` 痛点：
  - 需要同时保行为与关键非功能特性
  - 直接 code-to-code modernization 风险高
- durable context / workflow：
  - analysis
  - enrichment
  - synthesis
  - transition
  - enriched, technology-agnostic intermediate model
- 观察到的收益：
  - 对核心 UI components 和 page structures 可半自动迁移
  - 显式模型整合了 structure、dependencies、semantic metadata
  - 结果代码库 maintainability / extensibility 更高
- 未解决 / 限制：
  - bespoke layout composites 仍需 targeted manual adaptation
- 可能 confounders：
  - intermediate model 和 transformation rules 同时发挥作用
  - 公开细节仍主要是摘要层
- 支持 / 削弱：
  - 支持 `H2/H3/H5`
  - 提醒 `H6`：成果不能简化成“有文档/有 memory”带来
- 证据评分：
  `S1=2 S2=2 S3=1 S4=1 S5=2 => 8/10, B`

### Case 5：First Line / Behavior-First 遗留系统现代化

- 来源：
  [AI Accelerated Engineering for Legacy Modernization](https://firstlinesoftware.com/case-study/ai-accelerated-engineering-for-legacy-modernization/)
- 日期：
  `2026` 抓取时可见
- 系统类型 / 分层：
  金融服务内部 Peer Review 系统，`VB6 + ADO`，`B1 + B3 + B4`
- `brownfield` 痛点：
  - 文档极少
  - 系统知识主要在员工脑中
  - 单体强耦合
  - 合规约束强，零容忍停机
- durable context / workflow：
  - Gherkin scenarios 作为 behavioral contracts
  - 先保 `1:1` parity，再谈 enhancement
  - component-level decomposition
  - AI-assisted implementation
  - human-in-the-loop QA
- 观察到的收益：
  - `1` 名 full-stack engineer
  - `1` 个月交 MVP
  - `2` 个月交 production-ready 版本
- 未解决 / 限制：
  - repo-local docs / memory 的独立作用没有细拆
- 可能 confounders：
  - domain experts 持续参与
  - strong QA discipline
- 支持 / 削弱：
  - 强支持 `H3`
  - 支持 `H5`
  - 强提醒 `H6`
- 证据评分：
  `S1=2 S2=1 S3=2 S4=1 S5=2 => 8/10, B`

### Case 6：REI / 联邦奖项管理遗留系统升级

- 来源：
  [Coding in the Age of AI: How Developers Work Today, How REI Systems is Adopting It, and What’s Next](https://www.reisystems.com/coding-in-the-age-of-ai-how-developers-work-today-how-rei-systems-is-adopting-it-and-whats-next/)
- 日期：
  `2025-11-20`
- 系统类型 / 分层：
  复杂联邦奖项管理遗留系统，且处于强监管环境，`B1 + B2 + B3`
- `brownfield` 痛点：
  - 重构、测试、文档都很慢
  - 合规、安全、审计要求高
- durable context / workflow：
  - AI 工具介入代码生成、重构、测试与文档
  - 同时强调 audit logs、review、security/compliance gates
  - 明确提到 repository indexing 与 structured workflows 仍是后续重点
- 观察到的收益：
  - `5–7` 额外 story points / sprint / team
  - `40–60%` 更快单测
  - `60–80%` 更少文档工作
- 未解决 / 限制：
  - 材料更偏“AI adoption in regulated delivery”，不是纯 durable context 复盘
  - 文章自己承认 trust 与 context integration 仍是主要障碍
- 可能 confounders：
  - 合规治理与严格 review 可能比知识层本身更关键
  - 收益并未拆出 repo-local context 的独立贡献
- 支持 / 削弱：
  - 支持 `H1`：复杂遗留系统确有持续理解与维护成本
  - 支持 `H6`：这里的主要收益更像 governance + validation + automation 联合作用
  - 暂不强支持 `H2/H3`，因为 durable context stack 本体描述不够具体
- 证据评分：
  `S1=2 S2=1 S3=2 S4=0 S5=2 => 7/10, B`

### Case 7：Guru Prasad / Brownfield 效率矩阵

- 来源：
  [The AI Effectiveness Matrix: Understanding Performance Variance Across Codebases](https://medium.com/@guruprasad.kb/the-ai-effectiveness-matrix-understanding-performance-variance-across-codebases-a02efa8f882a)
- 日期：
  `2025-10-09`
- 系统类型 / 分层：
  典型企业支付平台与 brownfield 代码库，`B4`
- `brownfield` 痛点：
  - 约束散落在 tribal knowledge、历史事故、集成要求里
  - 同一组织、同一工具下收益差异非常大
- durable context / workflow：
  - `copilot-instructions.md`
  - 设计文档模板
  - ADR
  - incident context
  - integration requirements
- 观察到的收益：
  - 无上下文时，简单 brownfield 任务仅 `0–30%` 提升，甚至可能负收益
  - 有上下文后，示例任务可达 `150–250%` 提升，且首次实现即可生产可用
- 未解决 / 限制：
  - 对复杂 brownfield 任务，作者明确说 AI 仍无法设计迁移方案，只能在架构师定好路线后辅助实现
  - 数据来自团队内部观察，缺少外部审计
- 可能 confounders：
  - 设计决策由资深工程师先完成
  - 指令、模板、历史 incident 与 reference implementation 同时介入
- 支持 / 削弱：
  - 强支持 `H1/H2/H3`
  - 强提醒 `H5`：复杂 brownfield 任务仍需架构师定边界
  - 强支持 `H6`：收益来自 context + architecture decision，不是单个 instructions 文件魔法
- 证据评分：
  `S1=1 S2=2 S3=2 S4=1 S5=1 => 7/10, B`

### Case 8：SalesRabbit / 并购后多语言遗留代码库

- 来源：
  [Tackling a legacy codebase and high defect rate after an acquisition](https://www.coderabbit.ai/blog/tackling-a-legacy-codebase-and-high-defect-rate-after-an-acquisition)
- 日期：
  `2025-06-05`
- 系统类型 / 分层：
  并购后的多语言遗留代码库，`PHP + C# + Elixir + Python + C`，`B2 + B4`
- `brownfield` 痛点：
  - 新并购代码难理解
  - review 慢
  - defect escape rate 高
  - AI 写码工具反而引入更多 bug
- durable context / workflow：
  - 这里真正起主要作用的不是知识层，而是 PR-stage AI review / bug detection / style governance
- 观察到的收益：
  - defect escape rate 至少下降 `30%`
  - 部署速度提升 `25%`
  - 团队更快理解继承代码库质量
- 未解决 / 限制：
  - 这不是 durable context 胜出的样本，而更像 validation / governance 胜出的样本
  - 来源是 vendor-hosted customer story
- 可能 confounders：
  - review 自动化与规范统一，很可能比“系统知识沉淀”更关键
  - 结果难以迁移到纯知识层讨论
- 支持 / 削弱：
  - 强支持 `H6`：不能把所有收益都算成知识层收益
  - 支持 `H4`：单纯让 AI 写代码可能恶化质量，必须有 validation 层
- 证据评分：
  `S1=2 S2=0 S3=2 S4=1 S5=2 => 7/10, B`

### Case 9：Oteemo / Energy Utility 现代化

- 来源：
  [Major U.S. Energy Utility: AI-Powered Legacy Modernization](https://oteemo.com/case-studies/energy-utility-ai-powered-legacy-modernization/)
- 日期：
  `2026-02-25`
- 系统类型 / 分层：
  能源行业 mission-critical `.NET 4.8` 系统现代化，`B1 + B3`
- `brownfield` 痛点：
  - framework end-of-life
  - Windows-only dependency
  - hardcoded secrets
  - near-zero test coverage
  - heavy technical debt
- durable context / workflow：
  - AI-powered code analysis and planning
  - stakeholder alignment
  - weekly governance checkpoints
  - white-glove knowledge transfer
- 观察到的收益：
  - `2` 个月完成，文中称比 `8` 个月手工估算快 `75%`
  - Web app coverage `4.5% -> 90%`
  - Mobile coverage `0% -> 75%`
  - 代码质量、cloud readiness、安全 posture 均提升
- 未解决 / 限制：
  - 指标定义偏 vendor 自述
  - 很难单拆 repo-local context 的独立贡献
- 可能 confounders：
  - tests / security / architecture cleanup 同时发生
- 支持 / 削弱：
  - 支持 `H3/H5/H6`
- 证据评分：
  `S1=2 S2=1 S3=2 S4=0 S5=2 => 7/10, B`

### Case 10：LACY / 遗留金融系统 onboarding code tours

- 来源：
  [LACY: Simulating Expert Mentoring for Software Onboarding with Code Tours](https://arxiv.org/abs/2603.25391)
- 日期：
  `2026-03-26`
- 系统类型 / 分层：
  legacy finance system（`30K+ LOC`），`B1 + B4`
- `brownfield` 痛点：
  - 新人进入复杂代码库困难
  - 文档不足
  - live expert walkthrough 很有效但不可扩展
- durable context / workflow：
  - hybrid human-AI onboarding system
  - expert-guided code tours
  - voice-to-tour capture
  - comprehension quizzes
  - dashboard / podcasts
- 观察到的收益：
  - expert-guided tours 组 `83%` quiz score
  - AI-only tours 组 `57%`
  - 学习者更偏好 tours 而非传统 self-study
  - 后续需要更少 expert consultations
  - 专家认为创建 tours 比重复 live walkthrough 更低负担
- 未解决 / 限制：
  - 样本聚焦 onboarding，不是代码修改任务
  - 规模比超大企业 brownfield 小
- 可能 confounders：
  - expert curation 明显是效果核心组成部分
- 支持 / 削弱：
  - 强支持 `H1`
  - 强支持 `H3`
  - 强支持 `H6`：AI-only 不足以替代经过专家整形的 durable context
- 证据评分：
  `S1=2 S2=2 S3=2 S4=1 S5=2 => 9/10, B`

### Case 11：HackAfterDark / 旧单体到 Go 重构

- 来源：
  [Refactoring the Monolith: Using AI Agents for Legacy Modernization](https://www.hackafterdark.com/blog/refactoring-monolith-with-ai/)
- 日期：
  `2026-02-28`
- 系统类型 / 分层：
  高复杂度旧单体、逐步服务化迁移，`B1 + B2`
- `brownfield` 痛点：
  - 重构成本高
  - legacy pattern 容易被 agent 原样继承
  - 大规模重构 token 成本高
- durable context / workflow：
  - reference isolation
  - hierarchical `AGENTS.md`
  - MCP 工具做结构性 guardrails
  - tests + human oversight
- 观察到的收益：
  - 作者称 migration velocity 明显提升，且避免 roadmap freeze
  - 明确给出“大单文件说明会失败，应做分层 `AGENTS.md`”的实践型证据
- 未解决 / 限制：
  - 主要是个人/实验室风格实践总结，定量比较弱
  - 强依赖作者自建 Context Sherpa 与架构 discipline
- 可能 confounders：
  - 人工架构能力非常强
  - tool-assisted guardrails 与语言选择本身都可能贡献大量收益
- 支持 / 削弱：
  - 支持 `H2/H3`：stack 形态是 rules + tools + tests，不是单层 wiki
  - 支持 `H5`：适合大规模迁移，但明显不是低门槛默认配置
  - 强支持 `H6`：没有 human architects 与 tests，这条路线站不住
- 证据评分：
  `S1=1 S2=2 S3=1 S4=1 S5=1 => 6/10, B`

## 四、从这些案例里当前最能踩实什么

### 1. `brownfield` 里的有效单位，确实更像 stack，而不是单产品

当前公开第三方案例里，几乎没有哪个强样本是：

- 单靠 `wiki product`

更常见的是：

- instructions / guardrails
- docs / test-as-docs
- plans / specs / tasks
- review / validation / governance
- human domain expertise

这对 `H2` 是明显正向支持。

### 2. 中等复杂度 modernization 可以明显受益，但通常不是“全自动收益”

Thoughtworks、EPAM、Guru Prasad 的案例都指向同一个模式：

- AI 很擅长压缩探索、整理、结构化生成和中间工件生产
- 但最终质量边界，仍由 human review、tests、validation gates 控住

这使 `H3` 比 `H2` 更硬。

### 3. `H6` 现在是最该持续盯住的假设

当前几乎所有可用样本都在提醒：

- 如果不把 planning、validation、governance、owner expertise 和 knowledge layer 拆开
- 我们就很容易高估 durable context 本身的独立贡献

这意味着 Phase 2 和 Phase 3 的材料，必须持续沿着 `H6` 做反因果检查。

## 五、当前还没补够的地方

Phase 1 现在还没有完全完成，主要还缺三类材料：

1. 真正来自非咨询公司、非 vendor-hosted 的大型企业内部复盘仍然偏少。
2. 明确失败、回滚、放弃 durable context 建设的公开案例还不够，后续应更多压到 Phase 2。
3. 当前案例仍偏“modernization / implementation”，关于跨会话接力、新人接手、长寿命运行维护的公开复盘还要继续补。

## 六、当前下一步

基于这批样本，下一步有两条并行工作最合适：

1. 继续补第三方 `brownfield` 案例，优先找：
   - onboarding 大型老系统
   - 中断恢复 / 接力开发
   - runbook / docs / plan 直接服务日常维护
2. 开始收 Phase 2 的失败模式，尤其是：
   - 文档陈旧化
   - 计划与代码脱节
   - 无验证回路
   - 导航层本可解决、却被过度知识层化的样本

## 七、来源

- Thoughtworks Technology Radar, `Using GenAI to understand legacy codebases`
  https://www.thoughtworks.com/radar/techniques/using-genai-to-understand-legacy-codebases
- Martin Fowler / Thoughtworks, `Legacy Modernization meets GenAI`
  https://martinfowler.com/articles/legacy-modernization-gen-ai.html
- Thoughtworks, `Legacy modernization in the age of AI`
  https://www.thoughtworks.com/en-us/insights/blog/legacy-modernization/legacy-modernization-in-the-age-of-ai
- `LegacyTranslate: LLM-based Multi-Agent Method for Legacy Code Translation`
  https://arxiv.org/abs/2603.14054
- `Model-Driven Legacy System Modernization at Scale`
  https://arxiv.org/abs/2602.04341
- First Line Software, `AI Accelerated Engineering for Legacy Modernization`
  https://firstlinesoftware.com/case-study/ai-accelerated-engineering-for-legacy-modernization/
- EPAM, `How to Use Spec-Driven Development to Explore Legacy Codebases`
  https://www.epam.com/insights/ai/blogs/using-spec-kit-for-brownfield-codebase
- REI Systems, `Coding in the Age of AI: How Developers Work Today, How REI Systems is Adopting It, and What’s Next`
  https://www.reisystems.com/coding-in-the-age-of-ai-how-developers-work-today-how-rei-systems-is-adopting-it-and-whats-next/
- Guru Prasad, `The AI Effectiveness Matrix: Understanding Performance Variance Across Codebases`
  https://medium.com/%40guruprasad.kb/the-ai-effectiveness-matrix-understanding-performance-variance-across-codebases-a02efa8f882a
- CodeRabbit, `Tackling a legacy codebase and high defect rate after an acquisition`
  https://www.coderabbit.ai/blog/tackling-a-legacy-codebase-and-high-defect-rate-after-an-acquisition
- Oteemo, `Major U.S. Energy Utility: AI-Powered Legacy Modernization`
  https://oteemo.com/case-studies/energy-utility-ai-powered-legacy-modernization/
- `LACY: Simulating Expert Mentoring for Software Onboarding with Code Tours`
  https://arxiv.org/abs/2603.25391
- HackAfterDark, `Refactoring the Monolith: Using AI Agents for Legacy Modernization`
  https://www.hackafterdark.com/blog/refactoring-monolith-with-ai/
