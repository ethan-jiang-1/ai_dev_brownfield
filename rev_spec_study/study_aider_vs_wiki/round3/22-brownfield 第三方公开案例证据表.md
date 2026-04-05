# brownfield 第三方公开案例证据表

> 状态：已产出
> 轮次：第三轮
> Phase：1
> 时间窗口：核心证据主要来自 2025-06-01 之后，优先 2026 年材料

## 这份文稿是做什么的

收集 11 个公开的真实老系统（brownfield）案例，看看"在老系统里使用 AI 工具 + 知识沉淀"在现实中效果如何。

**重要前提**：这些案例不是用来证明"知识沉淀一定有效"的——而是用来回答"它在什么条件下有效、什么时候不是知识层本身的功劳"。

---

## 一、先说结论：三条最稳定的发现

在看具体案例之前，先把这批证据的整体结论说清楚：

### 发现 1：在老系统里，"文件组合"比"单个知识产品"更管用

11 个案例里，几乎没有哪个成功案例是"只买了一个 wiki 工具"或"只写了一个说明文件"。
真正有效的，都是某种组合：规则文件 + 任务计划 + 模块文档 + 测试验证 + 人工审核。

### 发现 2：中等复杂度的老系统改造，确实能从知识沉淀里获益——但通常不是"全自动"

好消息是：让 AI 理解旧系统结构、生成中间整理材料、按计划分步执行，确实能把工时压缩到原来的 20%-25%。
坏消息是：最终质量边界，仍然依赖人工审阅、测试和验证。不是"给 AI 一份说明文件它就能自己搞定"。

### 发现 3：很多"看起来是知识层的功劳"，实际上是计划、测试和人的功劳

这是这批案例最重要的警示。几乎所有成功案例都伴随着：更细的计划管理、更强的测试覆盖、更明确的代码审核机制。
如果不把这些因素拆开，很容易高估"有了知识文档"本身的作用。

---

## 二、11 个案例快速总览

> 评分说明：满分 10 分，A=强证据（8-10分且无强混淆因素），B=中证据（5-7分，或有混淆因素未拆开），C=弱证据

| # | 案例 | 日期 | 系统类型 | 结果 | 最关键的一句话 | 评分 |
|---|---|---|---|---|---|---|
| 1 | Thoughtworks / Angular 老仪表盘重写 | 2026-01 | 老单体+业务知识弱 | 正向，但强依赖专家兜底 | 六个月估算的项目六周上线，但离不开资深专家持续审阅 | 8/10, B |
| 2 | EPAM / 28万行老门户探索 | 2026-03 | 老单体+多服务 | 正向，协作强于自治 | spec/plan/tasks 组合有效，但无中间验证会导致质量崩塌 | 9/10, B |
| 3 | LegacyTranslate / 金融 PL-SQL→Java | 2026-03 | 多服务+业务知识弱 | 正向，grounding 有增益 | API 知识库 + 编译器反馈组合比单纯翻译好很多 | 8/10, B |
| 4 | 模型驱动遗留系统大规模迁移 | 2026-02 | 老单体+多服务 | 正向，中间模型有价值 | 显式中间模型让迁移可控，但不能直接算成"知识层的功劳" | 8/10, B |
| 5 | First Line / VB6金融系统现代化 | 2026 | 老单体+低测试+业务知识弱 | 正向，强依赖行为合约 | 先用 Gherkin 固定行为边界，再改写——人工 QA 不可缺 | 8/10, B |
| 6 | REI / 联邦奖项管理系统升级 | 2025-11 | 老单体+多服务+低测试 | 混合，收益与治理绑定 | 收益主要和合规治理、严格审核一起出现，知识层单独贡献不清楚 | 7/10, B |
| 7 | Guru / Brownfield 效率矩阵 | 2025-10 | 业务知识外化弱 | 正向，但复杂任务仍需架构师 | 有上下文 vs 无上下文：效率提升差异可达 150-250% | 7/10, B |
| 8 | SalesRabbit / 并购后多语言遗留库 | 2025-06 | 多服务+业务知识弱 | 主要是验证层的功劳 | 真正压低缺陷率的是 AI 代码审核，不是知识层 | 7/10, B |
| 9 | Oteemo / 能源行业 .NET 现代化 | 2026-02 | 老单体+低测试 | 正向，但指标偏 vendor 自述 | 2个月完成8个月估算，但测试和安全修复同时发生 | 7/10, B |
| 10 | LACY / 遗留金融系统 onboarding | 2026-03 | 老单体+业务知识弱 | 强正向，专家引导明显优于纯 AI | 专家引导的代码导览：83% 理解测试通过 vs 纯AI的57% | 9/10, B |
| 11 | HackAfterDark / 旧单体→Go 重构 | 2026-02 | 老单体+多服务 | 正向，但强依赖架构能力 | 分层 AGENTS.md 有效，大单文件会失败，人工架构能力是前提 | 6/10, B |

---

## 三、四个最有代表性的案例故事

> 这四个案例最能说明"在老系统里知识沉淀是怎么运作的"，值得多花一点时间读。

### 故事 A：原本要六个月的项目，六周上线了（Thoughtworks）

Thoughtworks 接手一个老旧的 Angular 2.2 仪表盘项目。原团队已联系不上，几乎没有文档，最保守估算也要六个月。

他们的做法是：先用 Claude Code 快速理解现有代码的结构和业务能力，让 AI 生成静态 HTML 重建系统外观，同时准备好自动化测试和明确的代码规范作为"护栏"。

**结果**：两天内交付了 demo，六周内生产上线，工作量只有最初估算的约 20%。

**但要注意**：全程有资深前端专家 Nick 持续审阅，业务方全程配合，测试同步补全。这个成果是"专家 + AI + 测试 + 规范"组合的结果，不是"给 AI 一份说明文件它就自动搞定"。

---

### 故事 B：28 万行代码，没有中间验证会怎样（EPAM）

EPAM 团队在一个有 28 万行代码、10 名活跃开发者的企业门户上试验 Spec Kit 方法。

做法：先把架构图转成文字描述，输入到计划阶段；再按 constitution/spec/plan/tasks 这套流程一步步推进，每一步都有人工审核。

**结果**：约 80% 的结构化工作可以由 AI 自动完成，但通常还需要 20-40% 的人工调整。

**关键教训**：如果缺少中间检查，质量会累积塌陷到约 33% 的可用率。验证不是可选项，是决定成败的环节。

---

### 故事 C：有上下文 vs 没上下文，效率差距有多大（Guru Prasad）

一位工程师系统分析了同一个 AI 工具在"有业务上下文"和"没有业务上下文"两种条件下的效率差异。

结论很直接：

- **没有上下文**：在复杂老系统里，简单任务只提升 0-30%，复杂任务可能是负收益
- **有上下文**（规则文件 + 设计文档 + 历史故障记录 + 接口要求）：相同任务效率提升 150-250%，且首次实现就可以生产可用

**但**：对真正复杂的老系统任务（如设计迁移方案），AI 仍然无法替代架构师——只能在架构师划定了路线之后辅助实现。

---

### 故事 D：AI 只生成代码，不如"专家引导 AI"（LACY 研究）

研究者对比了两种给新人讲解老金融系统的方式：

- **AI 自动生成的导览**：理解测试通过率 57%
- **专家先讲一遍，再把内容固化成 AI 可用的导览**：通过率 83%

新人更喜欢导览形式而不是传统自学，而且后续需要请教专家的次数明显减少。专家也觉得：录制一遍导览比每次重复讲解负担更低。

**这个故事说明的是**：知识沉淀最有价值的时候，是把原本存在专家脑子里的东西"固化"成可重复使用的形式——而不是让 AI 凭空生成解释。

---

## 四、案例细表

> 以下是每个案例的完整信息，供需要深入了解的读者参考。

### Case 1：Thoughtworks / Angular v2.2 仪表盘重写

- **来源**：[Legacy modernization in the age of AI](https://www.thoughtworks.com/en-us/insights/blog/legacy-modernization/legacy-modernization-in-the-age-of-ai)
- **日期**：2026-01-15
- **系统类型**：老旧 Angular v2.2 仪表盘（老单体 + 业务知识外化弱）
- **主要痛点**：原团队不可联系、无低环境、文档少、历史上下文丢失、原估算至少 6 个月
- **怎么做的**：
  - 用 Claude Code 快速理解代码与业务能力
  - 让模型先生成静态 HTML 重建系统外观
  - 用文档、现有代码、自动化测试与显式代码规范作为"护栏"
- **观察到的收益**：两天内交付 demo；六周内生产上线；全部工作量约为最初估算的 20%
- **未解决/限制**：模型"大部分时候"才遵守规则；仍需专家持续审阅、手工测试、迭代修改护栏
- **可能的混淆因素**：有资深前端专家 Nick 强力兜底；业务买入、团队扩编、测试补全都在同时发生
- **这个案例说明什么**：
  - 支持：上下文 + 规范 + 测试 + 人工组合有效（问题3）
  - 提醒：收益来自持续工程反馈回路，不是知识层单独存在（问题6）
- **证据评分**：来源2 + 独立性1 + 可观察2 + 混淆控制1 + 相关性2 = **8/10，中证据**

---

### Case 2：EPAM / Spec Kit 探索 28 万行 brownfield 门户

- **来源**：[How to Use Spec-Driven Development to Explore Legacy Codebases](https://www.epam.com/insights/ai/blogs/using-spec-kit-for-brownfield-codebase)
- **日期**：2026-03-11
- **系统类型**：280,000 行代码、10 名活跃开发者的企业门户（老单体 + 多服务仓）
- **主要痛点**：新功能要接入存量结构，不只是生成新代码；既有架构、模式、质量标准都要遵守
- **怎么做的**：
  - constitution / spec / plan / tasks 等文件化工件组合
  - 把架构图转成文本技术描述后送入规划阶段
  - 每个任务节点都有人工 review 与中间验证
- **观察到的收益**：约 80% 结构化工作可自动完成；文件化 spec/plan 在探索旧系统上很有效
- **未解决/限制**：生成结果通常仍需 20-40% 调整；若缺少中间检查，累计质量会掉到约 33%；AI 仍偏向新写代码而不是复用旧模块
- **可能的混淆因素**：作者团队本身方法纪律高；使用了相对成熟的 spec 工作流；来自自家实践
- **这个案例说明什么**：
  - 支持：spec/plan/tasks/review 的组合真正起作用（问题2、问题3）
  - 支持：无中间验证会发生质量塌陷（问题4）
  - 提醒：价值来自"协作式 AI 辅助工程"，不是完全自治（问题6）
- **证据评分**：来源2 + 独立性1 + 可观察2 + 混淆控制2 + 相关性2 = **9/10，中证据**

---

### Case 3：LegacyTranslate / 金融机构 PL-SQL → Java 现代化

- **来源**：[LegacyTranslate: LLM-based Multi-Agent Method for Legacy Code Translation](https://arxiv.org/abs/2603.14054)
- **日期**：2026-03-14
- **系统类型**：金融机构约 250 万行 PL/SQL → Java 迁移（多服务仓 + 业务知识外化弱）
- **主要痛点**：迁移必须保住 domain-specific 业务逻辑；还要遵守内部架构框架和共享 API
- **怎么做的**：多 agent 流水线：初始翻译 → API grounding（基于 API 知识库接地） → 精化；编译器反馈作为验证信号
- **观察到的收益**：API grounding + 精化组合比单纯翻译编译率再升约 8%，测试通过率再升约 3%
- **可能的混淆因素**：共享 API 库质量、编译器反馈和 agent 分工的贡献交织在一起
- **这个案例说明什么**：
  - 支持：接地（grounding）+ 反馈回路组合有实际增益（问题2、问题3）
  - 提醒：收益不只是模型更强，grounding + 反馈loop 是关键（问题6）
- **证据评分**：来源2 + 独立性2 + 可观察2 + 混淆控制0 + 相关性2 = **8/10，中证据**

---

### Case 4：模型驱动遗留系统大规模迁移

- **来源**：[Model-Driven Legacy System Modernization at Scale](https://arxiv.org/abs/2602.04341)
- **日期**：2026-02-04
- **系统类型**：大型工业 .NET Framework / ASP.NET MVC 应用（老单体 + 多服务仓）
- **主要痛点**：需要同时保住行为和非功能特性；直接 code-to-code 迁移风险高
- **怎么做的**：分析 → 丰富化 → 综合 → 过渡，中间构建一个"与技术无关的中间模型"
- **观察到的收益**：核心 UI 组件和页面结构可半自动迁移；代码库可维护性和扩展性提升
- **未解决/限制**：复杂布局组件仍需手工适配
- **这个案例说明什么**：
  - 支持：显式中间模型对大规模迁移有价值（问题2、问题3、问题5）
  - 提醒：成果不能简化成"有文档 / 有记忆"带来的（问题6）
- **证据评分**：来源2 + 独立性2 + 可观察1 + 混淆控制1 + 相关性2 = **8/10，中证据**

---

### Case 5：First Line / 金融 Peer Review 系统现代化（VB6 → 现代栈）

- **来源**：[AI Accelerated Engineering for Legacy Modernization](https://firstlinesoftware.com/case-study/ai-accelerated-engineering-for-legacy-modernization/)
- **日期**：2026 年
- **系统类型**：金融服务内部 Peer Review 系统，VB6 + ADO（老单体 + 低测试 + 业务知识外化弱）
- **主要痛点**：文档极少；系统知识主要在员工脑中；单体强耦合；合规约束强、零容忍停机
- **怎么做的**：
  - 先用 Gherkin 场景固定系统行为合约（behavior contracts）
  - 先保"1:1 行为对等"，再谈功能增强
  - 组件级分解 + AI 辅助实现 + 人工 QA
- **观察到的收益**：1 名 full-stack 工程师，1 个月交 MVP，2 个月交生产版本
- **可能的混淆因素**：领域专家持续参与；强 QA 纪律
- **这个案例说明什么**：
  - 支持：可更新、可验证的行为合约是关键（问题3）
  - 提醒：成功强依赖人工 QA 和领域专家，不是知识层单独胜出（问题6）
- **证据评分**：来源2 + 独立性1 + 可观察2 + 混淆控制1 + 相关性2 = **8/10，中证据**

---

### Case 6：REI / 联邦奖项管理遗留系统升级

- **来源**：[Coding in the Age of AI: How Developers Work Today, How REI Systems is Adopting It, and What's Next](https://www.reisystems.com/coding-in-the-age-of-ai-how-developers-work-today-how-rei-systems-is-adopting-it-and-whats-next/)
- **日期**：2025-11-20
- **系统类型**：复杂联邦奖项管理遗留系统，强监管环境（老单体 + 多服务 + 低测试）
- **主要痛点**：重构、测试、文档都很慢；合规、安全、审计要求高
- **怎么做的**：AI 工具介入代码生成、重构、测试与文档；同时强调审计日志、代码审核、安全合规关卡
- **观察到的收益**：每 sprint 每团队多完成 5-7 个 story points；单测生成快 40-60%；文档工作减少 60-80%
- **可能的混淆因素**：合规治理与严格 review 可能比知识层本身更关键；知识层独立贡献未拆出
- **这个案例说明什么**：
  - 说明老系统确实有持续理解和维护成本（问题1）
  - 但这里的主要收益更像治理 + 验证 + 自动化联合作用，不是知识层单独（问题6）
- **证据评分**：来源2 + 独立性1 + 可观察2 + 混淆控制0 + 相关性2 = **7/10，中证据**

---

### Case 7：Guru Prasad / Brownfield AI 效率矩阵

- **来源**：[The AI Effectiveness Matrix: Understanding Performance Variance Across Codebases](https://medium.com/@guruprasad.kb/the-ai-effectiveness-matrix-understanding-performance-variance-across-codebases-a02efa8f882a)
- **日期**：2025-10-09
- **系统类型**：企业支付平台与典型 brownfield 代码库（业务知识外化弱）
- **主要痛点**：约束散落在经验传承、历史事故、集成要求里；同一组织、同一工具下收益差异非常大
- **怎么做的**：copilot-instructions.md + 设计文档模板 + 架构决策记录（ADR）+ 历史故障上下文 + 接口要求
- **观察到的收益**：无上下文时仅 0-30% 提升甚至负收益；有上下文后可达 150-250% 提升，且首次实现即可生产可用
- **局限**：对复杂 brownfield 任务，AI 仍无法设计迁移方案，只能在架构师定好路线后辅助
- **这个案例说明什么**：
  - 强支持：上下文对效率的影响是量级的（问题1、问题2、问题3）
  - 但复杂任务仍需架构师定边界（问题5）
  - 成功来自"上下文 + 架构决策组合"，不是单个指令文件（问题6）
- **证据评分**：来源1 + 独立性2 + 可观察2 + 混淆控制1 + 相关性1 = **7/10，中证据**

---

### Case 8：SalesRabbit / 并购后多语言遗留代码库

- **来源**：[Tackling a legacy codebase and high defect rate after an acquisition](https://www.coderabbit.ai/blog/tackling-a-legacy-codebase-and-high-defect-rate-after-an-acquisition)
- **日期**：2025-06-05
- **系统类型**：并购后 PHP + C# + Elixir + Python + C 混合遗留库（多服务仓 + 业务知识外化弱）
- **主要痛点**：新并购代码难理解、review 慢、缺陷逃逸率高、AI 写码工具反而引入更多 bug
- **怎么做的**：这里真正起作用的不是知识层，而是 PR 阶段的 AI 代码审核、bug 检测、风格治理
- **观察到的收益**：缺陷逃逸率至少下降 30%；部署速度提升 25%
- **来源注意**：vendor-hosted 客户故事，独立性有限
- **这个案例说明什么**：
  - 提醒：不能把所有收益都算成知识层收益——这里的主角是验证层（问题6）
  - 说明：单靠 AI 写代码可能恶化质量，必须有验证层兜底（问题4）
- **证据评分**：来源2 + 独立性0 + 可观察2 + 混淆控制1 + 相关性2 = **7/10，中证据**

---

### Case 9：Oteemo / 能源行业 .NET 4.8 系统现代化

- **来源**：[Major U.S. Energy Utility: AI-Powered Legacy Modernization](https://oteemo.com/case-studies/energy-utility-ai-powered-legacy-modernization/)
- **日期**：2026-02-25
- **系统类型**：能源行业 mission-critical .NET 4.8 系统（老单体 + 低测试）
- **主要痛点**：框架生命周期终止、Windows-only 依赖、硬编码密钥、几乎零测试覆盖、严重技术债
- **怎么做的**：AI 辅助代码分析和规划；每周治理检查点；知识迁移
- **观察到的收益**：2 个月完成（声称比 8 个月手工估算快 75%）；Web 测试覆盖 4.5% → 90%；移动端 0% → 75%
- **可能的混淆因素**：测试补全 + 安全修复 + 架构清理同时发生；指标定义偏 vendor 自述
- **这个案例说明什么**：
  - 支持：可更新+可验证的方式有效（问题3、问题5、问题6）
- **证据评分**：来源2 + 独立性1 + 可观察2 + 混淆控制0 + 相关性2 = **7/10，中证据**

---

### Case 10：LACY / 遗留金融系统 onboarding 导览

- **来源**：[LACY: Simulating Expert Mentoring for Software Onboarding with Code Tours](https://arxiv.org/abs/2603.25391)
- **日期**：2026-03-26
- **系统类型**：遗留金融系统（30K+ 行代码，老单体 + 业务知识外化弱）
- **主要痛点**：新人进入复杂代码库困难；文档不足；专家 live 讲解有效但无法扩展
- **怎么做的**：专家先讲解 → 录制成代码导览 → AI 辅助引导 + 理解测验 + 后续 dashboard
- **观察到的收益**：
  - 专家引导的导览组：理解测试 83% 通过
  - AI 自动生成的导览组：57% 通过
  - 学习者更偏好导览 vs 传统自学；后续需要请教专家的次数减少
- **这个案例说明什么**：
  - 强支持：代码导航层在 onboarding 场景不够用，需要专家知识外化（问题1）
  - 强支持：内容要有人维护和引导，才能产生复利（问题3）
  - 关键提醒：AI-only 生成的内容明显不如"专家整形后固化"的内容（问题6）
- **证据评分**：来源2 + 独立性2 + 可观察2 + 混淆控制1 + 相关性2 = **9/10，中证据**

---

### Case 11：HackAfterDark / 旧单体向 Go 重构

- **来源**：[Refactoring the Monolith: Using AI Agents for Legacy Modernization](https://www.hackafterdark.com/blog/refactoring-monolith-with-ai/)
- **日期**：2026-02-28
- **系统类型**：高复杂度旧单体、逐步服务化迁移（老单体 + 多服务仓）
- **主要痛点**：重构成本高；legacy 模式容易被 agent 原样继承；大规模重构 token 成本高
- **怎么做的**：参考隔离 + 分层 AGENTS.md（不同路径下的规则文件）+ MCP 工具做结构性护栏 + 测试 + 人工监督
- **观察到的收益**：迁移速度明显提升；给出"大单文件说明会失败，应做分层规则文件"的实践证据
- **可能的混淆因素**：作者架构能力非常强；工具辅助护栏与语言选择本身都可能贡献大量收益
- **这个案例说明什么**：
  - 支持：有效的形态是"规则文件 + 工具护栏 + 测试"的组合，不是单层 wiki（问题2、问题3）
  - 提醒：没有人工架构能力和测试，这条路线无法复制（问题6）
- **证据评分**：来源1 + 独立性2 + 可观察1 + 混淆控制1 + 相关性1 = **6/10，中证据**

---

## 五、这批证据还差什么

诚实说明当前证据的局限：

1. **缺少真正的"失败案例"**：现有 11 个案例几乎都是"有一定收益"的，即使混淆因素多。真正"用了知识沉淀、最后放弃"的公开案例还没找到——这部分在下一份文稿（23）里补。

2. **企业内部大型项目公开复盘很少**：现有案例偏向咨询公司复盘和学术研究，真正的"内部技术团队自己写的"大型老系统多年运营经验还偏少。

3. **案例偏"现代化改造"，缺乏"日常维护"场景**：现有案例大多是"一次性迁移/重写"，关于"在已经上线的老系统里持续维护、多人接力"的案例还不够。

---

## 六、来源列表

- Thoughtworks: [Legacy modernization in the age of AI](https://www.thoughtworks.com/en-us/insights/blog/legacy-modernization/legacy-modernization-in-the-age-of-ai)
- EPAM: [How to Use Spec-Driven Development to Explore Legacy Codebases](https://www.epam.com/insights/ai/blogs/using-spec-kit-for-brownfield-codebase)
- arXiv: [LegacyTranslate: LLM-based Multi-Agent Method for Legacy Code Translation](https://arxiv.org/abs/2603.14054)
- arXiv: [Model-Driven Legacy System Modernization at Scale](https://arxiv.org/abs/2602.04341)
- First Line Software: [AI Accelerated Engineering for Legacy Modernization](https://firstlinesoftware.com/case-study/ai-accelerated-engineering-for-legacy-modernization/)
- REI Systems: [Coding in the Age of AI](https://www.reisystems.com/coding-in-the-age-of-ai-how-developers-work-today-how-rei-systems-is-adopting-it-and-whats-next/)
- Medium / Guru Prasad: [The AI Effectiveness Matrix](https://medium.com/@guruprasad.kb/the-ai-effectiveness-matrix-understanding-performance-variance-across-codebases-a02efa8f882a)
- CodeRabbit: [Tackling a legacy codebase and high defect rate after an acquisition](https://www.coderabbit.ai/blog/tackling-a-legacy-codebase-and-high-defect-rate-after-an-acquisition)
- Oteemo: [Major U.S. Energy Utility: AI-Powered Legacy Modernization](https://oteemo.com/case-studies/energy-utility-ai-powered-legacy-modernization/)
- arXiv: [LACY: Simulating Expert Mentoring for Software Onboarding with Code Tours](https://arxiv.org/abs/2603.25391)
- HackAfterDark: [Refactoring the Monolith: Using AI Agents for Legacy Modernization](https://www.hackafterdark.com/blog/refactoring-monolith-with-ai/)
