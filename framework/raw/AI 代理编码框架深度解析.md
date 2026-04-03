# **意图的架构：AI 工程中规范驱动开发（SDD）框架的深度解析**

## **引言：从概率生成到确定性意图的范式演进**

在大型语言模型（LLM）与软件工程深度融合的早期阶段，整个行业迅速接纳了一种被称为“自由编码（Vibe Coding）”的非结构化开发模式。在这种模式下，开发者通过自然语言提示与 AI 交互，依赖模型的概率推理能力直接生成代码实现 1。虽然这种极其扁平的交互方式在从零开始的绿地项目（Greenfield）或早期原型设计中展现出了惊人的开发速度，但当其被应用于企业级、多服务架构的棕地项目（Brownfield）时，其结构性的脆弱便暴露无遗。随着项目复杂度的提升，非结构化提示迅速引发了严重的上下文窗口污染、架构决策的丢失、API 契约的幻觉，以及状态管理的一致性崩塌 3。在面对数百万行规模的遗留代码时，这种“先编码，后修复”的方法往往导致系统在维护的重压下迅速崩溃 5。

非结构化提示在复杂环境中的系统性失效，直接催生了规范驱动开发（Spec-Driven Development, 简称 SDD）的崛起。SDD 代表了一种根本性的软件工程范式转变，它将规范（Specification）而非源代码，重新定位为软件开发生命周期中的核心与首要产物 4。通过将规范确立为不可篡改的“真相源（Source of Truth）”，SDD 强制实施了一种严格的、多阶段门控的工作流：业务意图转化为规范，规范推导出技术架构，架构被拆解为拓扑排序的任务图，最后才由 AI 代理进行代码的物理生成 4。这种方法论的核心洞察在于：当 AI 代理在明确的架构契约和边界约束下执行高度细分、具备依赖顺序的任务时，其表现出的可靠性与准确度远超于让其解决开放式的宏大目标 4。

通过对现有架构的深度剖析，我们可以发现 SDD 生态系统并非单一维度的产物。根据对规范的依赖程度和生命周期管理策略，现代 SDD 框架的实施可以被划分为三个截然不同的成熟度层级 6：

| SDD 成熟度层级 | 核心特征与操作模式 | 架构内涵与系统影响 |
| :---- | :---- | :---- |
| **规范优先 (Spec-first)** | 规范作为高维度的前置文档被创建，用于指导 AI 完成初始功能的生成。 | 规范是开发起点的脚手架。功能完成后，规范可能面临与代码实现脱节的风险（文档漂移）。 |
| **规范锚定 (Spec-anchored)** | 规范作为持久的上下文参数被保留。框架在系统演进过程中，持续将后续的代码变更与原始规范进行比对校验。 | 规范不仅是起点，更是演进的基准线。框架强制实施防漂移检测，确保架构意图的长期一致性。 |
| **规范即源码 (Spec-as-source)** | 规范是人类工程师唯一直接编辑的构件。源代码被降级为瞬态的、可随时丢弃的编译渲染物。 | 彻底颠覆了代码的主导地位。只要业务逻辑在规范中发生变更，底层代码即被自动化重构，从根本上消除了文档与代码的不一致性。 |

本报告旨在对当前定义 SDD 领域边界的四类代表性框架进行详尽的结构与机制分析：代表宪章与全局阶段控制的 **Spec Kit**、主打轻量增量与变更隔离的 **OpenSpec**、推动工业化多智能体流水线的 **BMAD-METHOD (v6)**，以及代表外循环架构师与规范原生演进的 **Traycer** 与 **Tessl**。通过深度解构这些框架的上下文管理策略、防幻觉机制、棕地适应性以及底层哲学，本研究将为企业级 AI 原生软件工程的选型与落地提供全景式的理论与实践指南。

## ---

**1\. Spec Kit：宪章治理与全局阶段门控的重工业范式**

由 GitHub 开源的 Spec Kit 是一个主要通过命令行接口（CLI）驱动的开发工具包，其核心目标是对 AI 编码助手施加极其严格的、阶段式的控制 10。在 Spec Kit 的哲学语境中，AI 不应被视为拥有无限自由度的“黑客”，而应被严格定位为一名需要无歧义、字面指令的“结对程序员（Pair Programmer）” 10。这种定位决定了其重工业、高确定性的架构风格。

### **1.1 宪章（Constitution）机制：全局约束与防线阻断**

Spec Kit 架构的基石是位于 .specify/memory/ 目录下的 constitution.md 文件 11。该文件充当了整个项目的最高宪法与全局治理层，确立了不可谈判的非功能性原则、编码标准以及技术栈偏好 12。宪章机制的存在，为所有后续的代理行为提供了持久的锚点，并在根本上阻止了 AI 代理在生成代码时由于其预训练数据的泛化性而产生的架构幻觉。

在高度成熟的棕地系统中，这种全局约束显得尤为关键。以 EPAM Systems 在其拥有 28 万行生产代码的 AI 生产力门户项目中的应用为例，宪章被用来显式地制定**代码复用策略**与**架构阻断**规则 13。通过在宪章中强制规定“在创建新组件之前必须搜索现有内部库”，以及明确禁止“按通用模式强塞不需要的服务层”，开发团队成功压制了 LLM 倾向于过度工程和重复造轮子的本能 13。这种机制将 AI 从一个概率性的文本生成器，转化为一个在模型驱动工程（MDE）范式下受到严格边界约束的执行器 14。

### **1.2 瀑布式的多阶段编排流水线**

为了在复杂工程中防止上下文的混乱，Spec Kit 强制实施了一个类似于传统瀑布模型的四阶段（Specify/Plan/Tasks/Implement）编排流水线。这种阶段门控（Stage-gated）设计在结构上剥离了需求分析、架构设计与代码生成，确保每一步都有人类的监督与审批 15：

| 阶段命令 | 核心功能与产出 | 对 AI 行为的约束机制 |
| :---- | :---- | :---- |
| /specify | 从人类输入或 Jira 等工单系统中提取意图，产出明确的 spec.md。专注于“是什么”和“为什么”。 | 限制 AI 仅处理业务逻辑与边缘场景，严禁在此阶段引入任何技术栈、API 路由或数据库设计的讨论 12。 |
| /plan | 注入人类架构师的约束，产出 plan.md。详细规划 API 契约、数据模型、目录树和技术决策。 | 迫使 AI 解决技术歧义。AI 必须在生成代码前，证明其理解了现有系统的依赖关系与接口定义 12。 |
| /tasks | 将技术计划拆解为极小粒度的任务，产出带有依赖顺序的 tasks.md 检查表。 | 建立拓扑排序。确保 AI 代理在后续编码中遵循底层到高层的依赖顺序（例如先写数据库模型，再写控制器），防止因乱序导致的编译失败 16。 |
| /implement | 读取已批准的规范、计划与任务，按顺序执行代码生成，并生成相对应的测试用例。 | 隔离生成环境。AI 代理只能严格按照 tasks.md 的步骤执行，任何偏离计划的即兴发挥都会被阶段审查机制拦截 12。 |

### **1.3 扩展生态：AIDE 的全生命周期与 DocGuard 的合规防御**

Spec Kit 的架构具备高度的可扩展性，允许企业将定制化的工作流注入其 SDD 管道中。其中，**人工智能驱动工程（AIDE）** 扩展将基础的四步流程扩展为包含愿景、路线图、进度跟踪等在内的七步完整产品生命周期 16。AIDE 特别引入了**迁移目标**与**行为等效性网关**。在进行系统重构（如从技术 X 迁移到技术 Y）时，这些网关强制要求 AI 证明重构后的代码在输出行为上与旧系统绝对一致，这为企业级系统的安全演进提供了数学级别的保障 16。

另一方面，**DocGuard** 扩展则专注于实施规范驱动开发（CDD）的合规性审查 16。作为一个零 NPM 运行时依赖的代码审查关卡，DocGuard 能够自动解析 AI 生成的代码，并结合 OWASP（开放 Web 应用程序安全项目）等行业安全标准，对代码库进行深度扫描 16。它确保每一次代码提交不仅满足业务需求，还必须包含正确格式的架构决策记录（ADR）和公共 API 文档字符串，从而在代码合并前阻断潜在的逻辑缺陷和安全漏洞 16。

### **1.4 棕地探索：局部上下文与架构感知**

SDD 在绿地项目中易于推行，但在拥有数十年技术债、数以千计的文件和缺失文档的棕地（Brownfield）代码库中，则面临着巨大的结构性挑战 13。全面逆向工程整个遗留系统的全局规范不仅成本高昂，而且由于系统自身的持续演进而往往徒劳无功 20。

Spec Kit 与 EPAM Systems 的实践案例提供了一种务实的解决方案：**基于变更级别的增量规范生成**。在为一个拥有复杂服务边界的微服务架构添加新功能时，方法论不再试图描述全局，而是利用架构上下文生成器（Architectural Context Generator），仅针对即将被修改的代码邻域进行语义依赖图分析 14。AI 被指示先进行代码库的局部探索，生成一份高压缩比的“研究文档（Research Doc）” 22。这份文档随后作为上下文被喂给 /specify 和 /plan 阶段，从而确保新生成的规范既反映了真实的业务意图，又严格尊重了现有的模块边界和接口契约 14。这种渐进式的架构感知演进，大幅降低了遗留系统现代化的技术债务风险 14。

## ---

**2\. OpenSpec：轻量增量、变更隔离与棕地优先**

如果说 Spec Kit 是通过建立宏大的宪章和瀑布式门控来维持秩序，那么由 Fission AI 开发的 OpenSpec 则采取了截然相反的哲学。深受 Y Combinator (YC) 务实文化的影响，OpenSpec 的核心叙事在于：**不为十几年的遗留代码一次性建立完美的全局规范，而是要在混乱的现实中实现渐进的有序** 3。它被设计为一个轻量级的、高度流畅的 CLI 工具，专注于解决系统从 "1" 到 "n" 的演化问题。

### **2.1 变更隔离：从源头斩断上下文污染**

在传统的 AI 辅助编程中，最大的痛点之一就是“上下文污染”。当开发者要求 AI 代理在一个庞大的代码库中修改某个功能时，代理往往会将不相关的代码卷入上下文窗口，导致其在修复一个 Bug 的同时破坏了另外三个正常的功能（即所谓的 "AI Gaslighting" 现象） 24。

OpenSpec 通过在文件系统层面物理隔离“真实状态”与“拟议变更”，从架构底层彻底消除了这一风险 3。

| 物理目录结构 | 状态与生命周期定位 | 核心作用机制 |
| :---- | :---- | :---- |
| openspec/specs/ | **唯一真相源 (Source of Truth)**：描述系统当前已在生产环境中部署的真实行为。按业务领域（如 auth/, payments/）进行组织 26。 | 持久态。AI 代理读取此目录以获取系统的基线上下文，但严禁在开发过程中直接修改此目录下的文件 26。 |
| openspec/changes/ | **变更沙箱 (Proposed Changes)**：每个新的需求或 Bug 修复都会生成一个独立命名的子文件夹（如 changes/add-dark-mode/）26。 | 瞬态。包含该特定变更专属的 proposal.md（提案）、design.md（设计）、tasks.md（任务）以及专属的 specs/ 增量规范 25。 |

这种物理隔离允许开发者进行安全的、异步的并行开发。由于工作区被严格限制在 openspec/changes/\<feature-name\>/ 文件夹内，AI 代理被迫专注于当前的局部任务，从而屏蔽了全局代码库的干扰 27。开发者可以在等待长耗时重构的同时，快速启动一个 /opsx:new 流程来处理紧急的生产缺陷，而无需担心两者之间的上下文发生交叉污染 27。

### **2.2 Spec Delta（规范增量）：显式化的意图约束**

OpenSpec 的另一项重大架构创新是 **Spec Delta（规范增量）** 机制。当面对修改请求时，AI 不能直接去堆砌代码，而是必须首先生成一份专门的增量规范文档，显式地声明它打算如何改变系统的行为 2。

增量规范强制 AI 使用 **ADDED（新增）**、**MODIFIED（修改）** 或 **REMOVED（移除）** 这三个严格的标记来分类其行为意图 2。例如，在修改现有的身份验证系统时，增量规范必须清晰地使用“给定 (GIVEN)/当 (WHEN)/那么 (THEN)” (G/W/T) 格式的场景描述，指出哪些既有流程将被保留（基线），哪些验证节点将被 MODIFIED，以及哪些额外的二次验证逻辑将被 ADDED 25。

这种机制的优势在于，它迫使隐性的假设被显式化。人类开发者可以在 AI 触碰任何业务代码之前，审查这份增量规范，及时纠正 AI 对复杂业务规则的误解，从而以极低的验证成本避免了大规模的返工 25。

### **2.3 Propose → Apply → Archive 的微循环**

OpenSpec 不强制要求死板的阶段门控，而是提供了一个名为 Propose（提案）、Apply（应用）、Archive（归档） 的流畅闭环 23：

1. **/opsx:propose**：AI 根据提示生成位于变更文件夹内的提案、设计、任务和增量规范。这是人类审查的关键节点 28。  
2. **/opsx:apply**：AI 严格按照变更文件夹内的 tasks.md 逐条执行代码实现，并在完成后进行标记 28。  
3. **/opsx:archive**：这是 OpenSpec 状态机中最核心的动作。当功能被验证无误后，Archive 命令会将变更文件夹中的增量规范（Spec Deltas）智能地\*\*合并（Merge）\*\*回全局的 openspec/specs/ 真相源目录，并将整个变更文件夹移入历史档案中 23。

通过这种方式，系统的全局规范并不是在一开始就被完美定义出来的，而是随着每一次迭代和归档，逐渐积累和丰满。系统历史通过档案文件夹得到了完整的追溯，完美契合了棕地项目在混乱中渐进走向有序的演进需求 3。为了进一步增强这种棕地适应性，开发团队经常结合 Repomix 等模型上下文协议 (MCP) 工具，在探索阶段精确地将遗留代码库的特定切片打包喂给模型，从而生成极度接地气的增量规范 29。

## ---

**3\. BMAD-METHOD (v6)：工业化多智能体与 JIT 极限优化**

Breakthrough Method for Agile AI-Driven Development (BMAD) v6 代表了 SDD 从“工匠作坊”向“工业化生产线”的跨越 15。它不再是一个简单的单代理前端包装，而是一个深度模拟现代敏捷软件工程部门的、具备规模领域自适应（Scale-Domain-Adaptive）能力的多智能体生态系统 30。

### **3.1 12+ Persona（角色）架构：专业分工的极致**

BMAD 的底层哲学认为，单一的 AI 模型在处理全栈开发任务时，必然会陷入“角色混淆”。让同一个上下文窗口同时处理宏观的商业价值评估、微观的数据库索引优化以及前端组件的状态渲染，会导致模型注意力机制的灾难性分散 15。

为此，BMAD v6 引入了基于 agent-manifest.csv 注册表注册的超过 12 种高度特化的专家角色（Persona）30。这其中包括专注于商业回报的产品经理（PM）代理、负责全局契约的系统架构师（Architect）代理、专注于测试驱动开发（TDD）的质量保证（QA）代理，以及流程的润滑剂敏捷教练（Scrum Master）代理 30。每一个代理都拥有独立定制的系统提示词（System Prompt）、专属的内存记忆和沟通风格，确保它们在各自的领域内展现出极高的专业性与聚焦度 31。

### **3.2 派对模式（Party Mode）：从线性交接到并发博弈**

在传统的单体 SDD 或早期的多智能体框架中，工作流通常是线性的：产品经理代理写完需求，移交给架构师代理，再移交给开发代理 32。这种线性交接往往导致信息在传递过程中的衰减，并容易产生“局部最优解”——架构师设计了一个完美的底层架构，但开发代理在实现时才发现该架构完全无法适配特定的前端需求。

BMAD v6 革命性地推出了**派对模式（Party Mode）** 30。这一模式打破了线性的束缚，允许将多个不同领域的专家代理同时拉入同一个会话窗口中进行并发协作与辩论 30。

例如，在进行 Sprint 架构决议时，协调器会动态加载架构师代理、测试代理和开发者代理。架构师代理可能会提出一个基于微服务的复杂数据流转方案；此时，测试代理会立即从可测试性的角度进行诘问，指出该方案缺乏清晰的断言边界；而开发者代理则可能基于当前的栈偏好提出更轻量级的 Serverless 替代方案 31。

这种多代理并发辩论的机制，在 LLM 层面触发了一种高度模拟人类审议的**对抗性审查（Adversarial Review）** 34。它有效地抑制了单一代理的“盲目自信（Overconfidence）”，迫使模型在执行物理编码前，通过内部的交叉验证和共识构建（Consensus Building），合成出一条最为坚固的工程路径 31。

### **3.3 Token 经济学：步进文件与 JIT 上下文加载**

在多智能体生态系统中，最致命的瓶颈并非模型的推理能力，而是 Token 消耗。在实际应用中，BMAD 的多代理交互常常会导致上下文窗口（Context Window）的迅速膨胀。一份诊断报告显示，仅测试工程师代理（TEA）在激活时加载其完整的知识库，就消耗了 172,750 个 Token（占据了 200K 上下文窗口的 86%），这直接导致了上下文溢出和模型性能的灾难性降级 35。

为解决这一生死攸关的问题，BMAD v6 实施了严苛的四层上下文极限优化策略，其核心即为**即时（Just-In-Time, JIT）上下文加载** 35：

| 上下文优化机制 | 技术实现细节 | 解决的痛点 |
| :---- | :---- | :---- |
| **步进文件架构 (Step-file architecture)** | 工作流被物理切割为高度细分的连续步骤文件。在任何时刻，内存中只加载当前正在执行的那一步的约束指令，摒弃了将整个庞大工作流全量塞入 Prompt 的做法 31。 | 彻底消除了因指令冗长而导致的模型注意力涣散和上下文膨胀 31。 |
| **YAML 前置元数据状态跟踪** | 各个工件（如 PRD、Story）的顶部嵌有 YAML 元数据（如 stepsCompleted: \[step-01-init\]）。代理通过读取这些元数据即可精确获知当前进度，而无需保留整个对话历史 31。 | 实现了会话的无状态化。即使发生中断，代理也能瞬间找回执行锚点。 |
| **按需懒加载 (Lazy-loading) 知识库** | 专家代理的庞大知识库被切分为特定领域的模块，只有在工作流明确需要时（如前端代理只加载前端指南，绝不加载后端逻辑）才会被调用入栈 35。 | 释放了超过 60% 的上下文窗口，将代理的激活 Token 占用率压低至 10% 以下，根除了上下文溢出错误 35。 |
| **project-context.md 锚点** | 系统生成一个高压缩比的全局上下文文件，其中规定了最为关键的硬性约束（如“禁止使用 TypeScript 的 any 类型”、“API 必须返回统一的 JSON 结构”等）36。所有代理在执行动作前均默认挂载此文件 36。 | 在不增加冗余信息的前提下，确保了 12+ 个不同代理在生成代码时的风格一致性和架构连续性 36。 |

此外，BMAD 通过其规模分流机制，支持根据任务复杂度智能路由：简单的 Bug 走极简的 Quick Flow 流水线；标准重构走完整的 PRD 到 Epic 的多智能体流水线；而在应对极其复杂的遗留剥离时，则可通过实验性的“自动驾驶（Autopilot）”模块，将其深度集成至 DevOps 的 CI/CD 流程中，实现自动化测试驱动开发的循环执行 38。

## ---

**4\. Traycer 与 Tessl：外循环架构师与规范原生演进**

如果说前述框架试图在 IDE 内部提供全包围的解决方案，那么 Traycer 和 Tessl 则代表了更为前沿的系统思考。它们将 SDD 提升到了更高的抽象层级，分别探索了内外循环分离的治理模式，以及彻底颠覆代码核心地位的规范原生（Spec-Native）范式。

### **4.1 Traycer：外循环架构师与全局漂移检测**

在现代 AI 开发中，代码生成的行为——包括自动补全、检索仓库、微调逻辑——构成了极速运转的“内循环（Inner Loop）” 41。以 Cursor、Claude Code 为代表的工具在这个领域已经做到了极致 42。然而，灾难往往并不发生在敲击代码的那一刻，而是源于“外循环（Outer Loop）”的缺失：模糊的需求、隐藏的边界条件、以及数周后才爆发的深层架构冲突 43。

**Traycer 的核心定位是：成为一个专门坐镇外循环的架构师。** 它并不直接编写业务代码，而是专注于高维度的规划、任务分解与持续的验证 41。

**意图的双向捕获与 Epic 模式** Traycer 认为，庞大而僵化的单一规范文档最终注定会失效，因为它们将太多的决策挤压在一起，一旦现实发生改变，整个文档就会面临坍塌 44。因此，Traycer 采用了 Epic 模式，将意图拆解为一系列动态的、松耦合的“微规范（Mini-specs）”（如独立的 PRD、技术计划、接口契约）44。通过与开发者的双向问答机制，Traycer 的 AI 主动挖掘那些隐含在人类脑海中的约束条件（例如，“这个模块必须向后兼容”、“暂时不需要高并发限流”），并将这些模糊的念头固化为结构化的票据（Tickets）44。

**多模型（Multi-Model）交响乐与漂移检测** 为了在复杂的验证中保持清醒的判断力，Traycer 摒弃了单点模型，构建了一个多模型协作矩阵 41：

* 使用 **Claude 3.5 Sonnet** 承担骨干的规划与架构分解工作。  
* 调动 **xAI Grok-4.1** 作为高速的“侦察兵”，并发扫描庞大的代码库，快速收集上下文。  
* 利用 **GPT-5.1-mini** 压缩和总结冗长的日志输出。  
* 最重要的是，引入 **OpenAI GPT-5.1** 作为独立于生成阶段的无情“验证者（Verifier）” 41。

**验证：补齐 AI 工作流的另一半** 当内循环的 AI 代理（如 Cursor）基于 Traycer 提供的详尽上下文完成代码修改后，Traycer 的验证引擎会被触发 41。它会执行一次深度的语义差异对比（Semantic Diffing），并依靠预设的硬性和软性断路器阈值，检查代理生成的代码是否发生了“意图漂移（Drift）” 47。例如，它会扫描全局，核实内循环代理在修改计费模块时，是否意外破坏了原本稳定的网关限流配置或鉴权机制 44。

如果发现违背了架构意图，Traycer 不会默默容忍，而是将其按照严重程度（Critical/Major/Minor）进行分级，并强制内循环代理进行纠偏 45。这种将“规划、执行、验证”解耦的内外循环架构，极大地降低了模型幻觉和局部最优解带来的系统性风险 24。

### **4.2 Tessl：规范即源码（Spec-as-Source）与 CI 沙箱验证**

Tessl 代表了 SDD 方法论在概念上最极端的延伸。它彻底颠覆了“代码即系统本质”的传统认知。在 Tessl 的叙事中，规范（Spec）升格为**持久的系统状态和唯一的真相源**，而通过各种编程语言生成的代码，仅仅是规范的一种“可丢弃的编译渲染物（Disposable Rendering）” 3。

**规范原生的深度集成** 在 Tessl 的架构中，开发者完全放弃了对底层源代码的手动修补。Tessl 规范由三部分紧密咬合的内容构成：描述软件组件的自然语言、带有严格边界测试用例的能力清单（如 \[@test\](../tests/add.test.ts)），以及定义输入输出契约的 API 签名 49。通过使用形如 \[@generate\](./src/index.ts) 的直接指令，系统建立了一种从规范到代码的刚性映射 49。一旦业务需求发生变更，开发者只需修改 Markdown 规范，AI 代理便会重新生成和渲染底层代码，从机制上彻底消除了文档和代码之间产生分歧的可能性。

**Tessl Spec Registry：作为依赖引入上下文** AI 代理常常会遭遇“版本模糊（Version Blur）”，即由于训练数据的时效性，模型会虚构出不存在的 API 或混淆不同版本的库用法 49。为了解决这个问题，Tessl 推出了 Tessl Spec Registry。这是一个类似于 NPM 的包管理器，但它分发的不是代码，而是上下文 50。

该注册表中包含了超过 10,000 个主流开源库（如 Express、LangChain）的“用法规范” 49。开发者可以通过命令行（如 tessl install tessl/npm-langchain）将这些规范导入项目 51。在代码生成阶段，代理会强制读取这些精确的用法指南，从而完全阻断了因缺乏库级上下文而导致的 API 幻觉，极大地提升了外部集成的健壮性 49。

**CI 沙箱：真实流量的淬炼** 为了确保生成的代码不仅在语法上正确，在工程上也能扛住压力，Tessl 引入了深度集成的 CI 沙箱机制。利用基于 LXD 容器的 lincubate 等基础设施，Tessl 为 AI 编码代理构建了一个完全隔离的执行与评估环境 52。在这个沙箱中，由规范新生成的代码会被持续编译，并通过 Snyk 提供的安全规则进行漏洞扫描 52。同时，系统会将真实流量模型导入沙箱，验证生成的代码是否符合规范中定义的性能与响应指标 49。这种“规范设计 → 隔离渲染 → 流量验证 → 持续重构”的闭环，在叙事层面上彻底降低了系统重构和“推倒重来”的成本。

## ---

**5\. 敏捷的代价与官僚主义之辩：对 SDD 的反思与批评**

尽管规范驱动开发在理论上提供了一条构建高可靠性 AI 软件的清晰路径，但在实际的工程社区（如 Reddit、Hacker News）中，SDD 面临着激烈的意识形态冲突和实用主义批评 54。批评者认为，过度形式化的 SDD 流程是软件工程向 20 世纪 90 年代僵化的“瀑布模型”和“预先大设计（Big Design Up Front, BDUF）”的倒退 55。

### **5.1 维护税（Maintenance Tax）与现实的脱节**

针对 SDD 最核心的批评在于其高昂的“维护税”。行业分析指出，无论规范在初始阶段被撰写得多么详尽，“现实的变化总是快于规范” 57。软件开发本质上是一个互动的探索过程；许多边缘条件和架构瓶颈只有在实际敲击代码和系统对接时才会暴露 57。

当开发者或代理在实现阶段发现原有设计不可行并进行了代码层面的调整时，他们必须同步回溯并手动更新所有的规范和架构文档。这种被批评者称为“隐形工作”的负担极大 59。如果更新滞后，规范便会沦为“陈旧的谎言”。在传统的开发中，一份过时的文档只会误导新人；但在 SDD 架构下，过时的规范会毒害 AI 代理的上下文，导致其盲目自信地生成与现实系统严重冲突的错误代码（AI 污染） 59。此外，怀疑论者认为自然语言存在固有的模糊性，远不如经过 TDD（测试驱动开发）和 BDD（行为驱动开发）验证的自动化可执行测试那样具有确定性 60。

### **5.2 敏捷失速与代际成本转移**

从执行效率来看，部分资深工程师指出，为了编写一段中等复杂度的脚本，被迫经历“提案 → 规范 → 设计 → 任务 → 编码”的繁琐流程，极大地破坏了开发的心流（Flow State） 62。在处理涉及海量代码基础的棕地项目时，代理在各个阶段反复扫描、索引全局上下文所消耗的时间，往往远超直接解决问题本身 64。有开发者报告称，执行一次完整的、阶段受控的多智能体构建可能需要耗费数小时，并燃烧数百万甚至上千万 Token 的成本 62。

在 AI 代码生成成本趋近于零的时代，批评者提出了一种更为“敏捷”的暴力破解思路：与其耗费重金打磨完美的前置规范，不如利用低廉的算力，并行启动数十个独立的 AI 代理，让它们基于简单的提示词快速试错，生成各种可能的实现分支，人类只需充当最终的评审者，选择并合并表现最佳的方案 66。

**SDD 阵营的辩护：治理重于生成** 面对这些尖锐的批评，SDD 的支持者们给出了务实的辩护。他们强调，在大型企业的代码库中，虽然生成几百行代码变得轻而易举，但修复由“AI 自由黑客”引入的深层逻辑缺陷、处理毫无章法的库依赖冲突，以及解决跨服务边界的架构违规，其成本是灾难性的 64。因此，SDD 所引入的“官僚主义”恰恰是控制 AI 熵增的必要摩擦力，它是为了确保在数十万行代码的复杂基建中，系统的演进依然保持在人类意图的安全轨道上 64。

## ---

**结论：为智能时代的系统演进选择锚点**

我们正处于软件工程范式演进的历史性转折点。代码不再是人类智慧的唯一表达形式，而正在退化为系统意图的副产品。规范驱动开发（SDD）的出现，本质上是对 AI 时代系统复杂度的防御性架构设计。

通过对这四类代表性框架的深度解析，我们可以得出一个清晰的选型逻辑：企业不应盲目追逐所谓的最先进框架，而必须将自身的代码库成熟度、合规性要求以及团队的工程纪律纳入综合考量。对于拥有严苛安全标准和庞大历史包袱的金融或医疗企业，**Spec Kit** 的宪章阻断与精确的阶段控制是不可或缺的重型护栏。对于需要在混沌中快速迭代初创产品的团队，**OpenSpec** 的轻量级变更隔离能最大限度地保护开发者的心流并防止代码库退化。如果组织期望利用 LLM 取代部分人工进行全链路架构设计与审查，**BMAD-METHOD** 的多智能体并发辩论机制将提供最高质量的技术决策方案。而对于希望将核心精力提升到系统设计层面，追求零架构漂移的远见者而言，**Traycer** 的外循环守护与 **Tessl** 的规范原生乌托邦，则指明了未来软件开发的终极形态。

### **框架总表**

| 框架 | 核心范式 | 棕地特色 | 上下文/状态 | 模型/执行架构 |
| :---- | :---- | :---- | :---- | :---- |
| **Spec Kit** | 宪章 \+ 阶段门控 | 高标成熟系统、模式阻断。利用局部研究文档实现架构感知。 | 文档级联、前期架构契约（constitution.md） | CLI 驱动，瀑布式 4-7 阶段。支持 DocGuard 合规防线。 |
| **OpenSpec** | 轻量增量、变更隔离 | 混乱中渐进有序。高度适应遗留代码库的局部改造。 | 物理隔离真相源（specs/）与活跃增量（changes/），防污染。 | Propose → Apply → Archive 的异步合并循环，依赖 Spec Delta（ADDED/MODIFIED/REMOVED）。 |
| **BMAD-METHOD (v6)** | 工业化多智能体流水线 | 复杂合规。需通过 document-project 进行前期探索与压缩。 | 步进文件 \+ JIT 懒加载。YAML 前置状态跟踪，防止 Token 溢出。 | 12+ 特化角色（Persona）。首创“派对模式（Party Mode）”进行多代理并发对抗性审查。 |
| **Traycer** | 内外循环分离 | 侧重全局波及防御扫描，探索代码库以生成 Epic 级别的微规范。 | 动态微规范。在生成的代码与设计图之间进行持续语义比对。 | 外循环多模型矩阵（Sonnet 用于规划，GPT 用于校验验证，Grok 用于探索）。内循环交给 IDE。 |
| **Tessl** | 规范即源码（Spec-as-Source） | 适配度中等，更适合具备极高重构容忍度的边界服务改造。 | .spec.md 是唯一真相源。外部上下文通过 Tessl Spec Registry 以包形式注入。 | 代码为瞬时生成的丢弃物。通过 CI 沙箱（LXD 容器）模拟真实流量进行自动化检验和重构闭环。 |

#### **Works cited**

1. What Is AWS Kiro and Why You Need It in Your Development Workflow \- Medium, accessed on April 3, 2026, [https://medium.com/@averageguymedianow/what-is-aws-kiro-and-why-you-need-it-in-your-development-workflow-b31af4fc0659](https://medium.com/@averageguymedianow/what-is-aws-kiro-and-why-you-need-it-in-your-development-workflow-b31af4fc0659)  
2. OpenSpec Deep Dive: Spec-Driven Development Architecture & Practice in AI-Assisted Programming, accessed on April 3, 2026, [https://redreamality.com/garden/notes/openspec-guide/](https://redreamality.com/garden/notes/openspec-guide/)  
3. Spec-Driven Development (SDD): A Technical Deep Dive into the Methodologies Reshaping AI-Assisted Engineering \- Rushi's, accessed on April 3, 2026, [https://www.rushis.com/spec-driven-development-sdd-a-technical-deep-dive-into-the-methodologies-reshaping-ai-assisted-engineering/](https://www.rushis.com/spec-driven-development-sdd-a-technical-deep-dive-into-the-methodologies-reshaping-ai-assisted-engineering/)  
4. Spec-Driven Development Is Eating Software Engineering: A Map of 30+ Agentic Coding Frameworks (2026) | by Vishal Mysore \- Medium, accessed on April 3, 2026, [https://medium.com/@visrow/spec-driven-development-is-eating-software-engineering-a-map-of-30-agentic-coding-frameworks-6ac0b5e2b484](https://medium.com/@visrow/spec-driven-development-is-eating-software-engineering-a-map-of-30-agentic-coding-frameworks-6ac0b5e2b484)  
5. Inside Spec-Driven Development: What GitHub's Spec Kit Makes Possible for AI-assisted Engineering \- EPAM, accessed on April 3, 2026, [https://www.epam.com/insights/ai/blogs/inside-spec-driven-development-what-githubspec-kit-makes-possible-for-ai-engineering](https://www.epam.com/insights/ai/blogs/inside-spec-driven-development-what-githubspec-kit-makes-possible-for-ai-engineering)  
6. Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl \- Martin Fowler, accessed on April 3, 2026, [https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)  
7. Spec-Driven Development: A Deep Dive into the AI-Centered Future of Software Engineering | by Geison | Medium, accessed on April 3, 2026, [https://medium.com/@geisonfgfg/spec-driven-development-a-deep-dive-into-the-ai-centered-future-of-software-engineering-db2d15fa882e](https://medium.com/@geisonfgfg/spec-driven-development-a-deep-dive-into-the-ai-centered-future-of-software-engineering-db2d15fa882e)  
8. Spec-Driven Development:From Code to Contract in the Age of AI Coding Assistants \- arXiv, accessed on April 3, 2026, [https://arxiv.org/abs/2602.00180](https://arxiv.org/abs/2602.00180)  
9. Spec-Driven Development: From Code to Contract in the Age of AI Coding Assistants \- arXiv, accessed on April 3, 2026, [https://arxiv.org/html/2602.00180v1](https://arxiv.org/html/2602.00180v1)  
10. Spec-driven development with AI: Get started with a new open source toolkit \- The GitHub Blog, accessed on April 3, 2026, [https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/)  
11. Spec-Driven Development: How GitHub Spec Kit Transforms AI-Assisted Coding from Chaos to Control | by Mohit Wani | Medium, accessed on April 3, 2026, [https://medium.com/@wanimohit1/spec-driven-development-how-github-spec-kit-transforms-ai-assisted-coding-from-chaos-to-control-11493341a237](https://medium.com/@wanimohit1/spec-driven-development-how-github-spec-kit-transforms-ai-assisted-coding-from-chaos-to-control-11493341a237)  
12. Spec-Driven Development (GitHub Spec-Kit) | by Madhuk Dilhan | Mar, 2026 | Medium, accessed on April 3, 2026, [https://medium.com/@dilsh7/spec-driven-development-github-spec-kit-dd5227b7abe3](https://medium.com/@dilsh7/spec-driven-development-github-spec-kit-dd5227b7abe3)  
13. How to use spec-driven development for brownfield code exploration? \- EPAM, accessed on April 3, 2026, [https://www.epam.com/insights/ai/blogs/using-spec-kit-for-brownfield-codebase](https://www.epam.com/insights/ai/blogs/using-spec-kit-for-brownfield-codebase)  
14. Spec-Grounded Modernization: Leveraging AI Specification Kits for Brownfield Software Systems | by Bhagyesh Chokhawala \- Medium, accessed on April 3, 2026, [https://medium.com/kairi-ai/spec-grounded-modernization-leveraging-ai-specification-kits-for-brownfield-software-systems-e69bdaf04e32](https://medium.com/kairi-ai/spec-grounded-modernization-leveraging-ai-specification-kits-for-brownfield-software-systems-e69bdaf04e32)  
15. GitHub Spec Kit vs BMAD-Method: A Comprehensive Comparison : Part 1 \- Medium, accessed on April 3, 2026, [https://medium.com/@visrow/github-spec-kit-vs-bmad-method-a-comprehensive-comparison-part-1-996956a9c653](https://medium.com/@visrow/github-spec-kit-vs-bmad-method-a-comprehensive-comparison-part-1-996956a9c653)  
16. GitHub \- github/spec-kit: Toolkit to help you get started with Spec-Driven Development, accessed on April 3, 2026, [https://github.com/github/spec-kit](https://github.com/github/spec-kit)  
17. Mastering Spec-Driven Development with Prompted AI Workflows: A Step-by-Step Implementation Guide | Augment Code, accessed on April 3, 2026, [https://www.augmentcode.com/guides/mastering-spec-driven-development-with-prompted-ai-workflows-a-step-by-step-implementation-guide](https://www.augmentcode.com/guides/mastering-spec-driven-development-with-prompted-ai-workflows-a-step-by-step-implementation-guide)  
18. spec-kit/spec-driven.md at main \- GitHub, accessed on April 3, 2026, [https://github.com/github/spec-kit/blob/main/spec-driven.md](https://github.com/github/spec-kit/blob/main/spec-driven.md)  
19. OWASP SecurityRAT, accessed on April 3, 2026, [https://owasp.org/www-project-securityrat/](https://owasp.org/www-project-securityrat/)  
20. Spec-Driven Development for Brownfield Codebases | Augment Code, accessed on April 3, 2026, [https://www.augmentcode.com/guides/spec-driven-development-brownfield-codebases](https://www.augmentcode.com/guides/spec-driven-development-brownfield-codebases)  
21. Spec-Driven Development on Brownfield Projects \- YouTube, accessed on April 3, 2026, [https://www.youtube.com/watch?v=gJvwn-nuSc8](https://www.youtube.com/watch?v=gJvwn-nuSc8)  
22. Recommended approach for brownfield development · github spec-kit · Discussion \#331, accessed on April 3, 2026, [https://github.com/github/spec-kit/discussions/331](https://github.com/github/spec-kit/discussions/331)  
23. Spec-Driven Development: From Vibe Coding to Structured Development | Zarar's blog, accessed on April 3, 2026, [https://zarar.dev/spec-driven-development-from-vibe-coding-to-structured-development/](https://zarar.dev/spec-driven-development-from-vibe-coding-to-structured-development/)  
24. how i stopped the ai gaslighting loop in bigger projects : r/cursor \- Reddit, accessed on April 3, 2026, [https://www.reddit.com/r/cursor/comments/1r4ghx5/how\_i\_stopped\_the\_ai\_gaslighting\_loop\_in\_bigger/](https://www.reddit.com/r/cursor/comments/1r4ghx5/how_i_stopped_the_ai_gaslighting_loop_in_bigger/)  
25. 6 Best Spec-Driven Development Tools for AI Coding in 2026, accessed on April 3, 2026, [https://www.augmentcode.com/tools/best-spec-driven-development-tools](https://www.augmentcode.com/tools/best-spec-driven-development-tools)  
26. OpenSpec/docs/getting-started.md at main \- GitHub, accessed on April 3, 2026, [https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md)  
27. Stop Vibe Coding. Start Building with OpenSpec. | by Abhinav Dobhal | Feb, 2026 \- Medium, accessed on April 3, 2026, [https://medium.com/@abhinav.dobhal/stop-vibe-coding-start-building-with-openspec-b713cc6bb475](https://medium.com/@abhinav.dobhal/stop-vibe-coding-start-building-with-openspec-b713cc6bb475)  
28. OpenSpec: Make AI Coding Assistants Follow a Spec, Not Just Guess, accessed on April 3, 2026, [https://recca0120.github.io/en/2026/03/08/openspec-sdd/](https://recca0120.github.io/en/2026/03/08/openspec-sdd/)  
29. Spec-Driven Development with Brownfield Projects, accessed on April 3, 2026, [https://intent-driven.dev/blog/2026/03/10/spec-driven-development-brownfield/](https://intent-driven.dev/blog/2026/03/10/spec-driven-development-brownfield/)  
30. bmad-code-org/BMAD-METHOD: Breakthrough Method for Agile Ai Driven Development \- GitHub, accessed on April 3, 2026, [https://github.com/bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD)  
31. \[DOCS\] expose and compare BMAD pattern and architecture Vs. native plugin; show benefits of BMAD \#1629 \- GitHub, accessed on April 3, 2026, [https://github.com/bmad-code-org/BMAD-METHOD/issues/1629](https://github.com/bmad-code-org/BMAD-METHOD/issues/1629)  
32. Party Mode \- BMad Method \- Mintlify, accessed on April 3, 2026, [https://mintlify.com/bmad-code-org/BMAD-METHOD/concepts/party-mode](https://mintlify.com/bmad-code-org/BMAD-METHOD/concepts/party-mode)  
33. Building Your First Project \- BMad Method \- Mintlify, accessed on April 3, 2026, [https://www.mintlify.com/bmad-code-org/BMAD-METHOD/tutorials/first-project](https://www.mintlify.com/bmad-code-org/BMAD-METHOD/tutorials/first-project)  
34. Llms Full | PDF | Expert | Artificial Intelligence \- Scribd, accessed on April 3, 2026, [https://www.scribd.com/document/988456248/llms-full](https://www.scribd.com/document/988456248/llms-full)  
35. Idea: Reduce BMAD Agent Context Window Usage · Issue \#1343 \- GitHub, accessed on April 3, 2026, [https://github.com/bmad-code-org/BMAD-METHOD/issues/1343](https://github.com/bmad-code-org/BMAD-METHOD/issues/1343)  
36. Project Context | BMAD Method, accessed on April 3, 2026, [https://docs.bmad-method.org/explanation/project-context/](https://docs.bmad-method.org/explanation/project-context/)  
37. Framework Overview \- BMad Method \- Mintlify, accessed on April 3, 2026, [https://mintlify.com/bmad-code-org/BMAD-METHOD/concepts/framework-overview](https://mintlify.com/bmad-code-org/BMAD-METHOD/concepts/framework-overview)  
38. BMAD Quick Flow \- DEV Community, accessed on April 3, 2026, [https://dev.to/jacktt/bmad-quick-flow-15en](https://dev.to/jacktt/bmad-quick-flow-15en)  
39. LarsCowe/bmalph: Unified AI Development Framework \- BMAD phases with Ralph execution loop · GitHub, accessed on April 3, 2026, [https://github.com/LarsCowe/bmalph](https://github.com/LarsCowe/bmalph)  
40. Managing AI context in brownfield projects using BMAD : r/vibecoding \- Reddit, accessed on April 3, 2026, [https://www.reddit.com/r/vibecoding/comments/1pvaj4x/managing\_ai\_context\_in\_brownfield\_projects\_using/](https://www.reddit.com/r/vibecoding/comments/1pvaj4x/managing_ai_context_in_brownfield_projects_using/)  
41. The Sum Is Greater Than the Parts: Inside Traycer's Multi‑Model Architecture, accessed on April 3, 2026, [https://traycer.ai/blog/multi-model-architecture](https://traycer.ai/blog/multi-model-architecture)  
42. Traycer AI, accessed on April 3, 2026, [https://traycer.ai/](https://traycer.ai/)  
43. Build With Intent, Ship With Confidence \- Traycer, accessed on April 3, 2026, [https://traycer.ai/blog/build-with-intent-ship-with-confidence](https://traycer.ai/blog/build-with-intent-ship-with-confidence)  
44. The Ultimate Spec-Driven Development Approach \- Traycer, accessed on April 3, 2026, [https://traycer.ai/blog/epic-mode-turning-intent-to-code](https://traycer.ai/blog/epic-mode-turning-intent-to-code)  
45. Traycer \+ Claude Code: This is WHAT YOU NEED TO DO REAL AI Coding\! \- YouTube, accessed on April 3, 2026, [https://www.youtube.com/watch?v=twg5G8cxe-A](https://www.youtube.com/watch?v=twg5G8cxe-A)  
46. Traycer: Spec-Driven Development \- Orchestrate Your Coding Agents, accessed on April 3, 2026, [https://docs.traycer.ai/](https://docs.traycer.ai/)  
47. how we prevent ai agent's drift & code slop generation \- DEV Community, accessed on April 3, 2026, [https://dev.to/singhdevhub/how-we-prevent-ai-agents-drift-code-slop-generation-2eb7](https://dev.to/singhdevhub/how-we-prevent-ai-agents-drift-code-slop-generation-2eb7)  
48. Spec-Driven Development: From Code to Contract in the Age of AI Coding Assistants \- OpenReview, accessed on April 3, 2026, [https://openreview.net/attachment?id=bw5mNj75h9\&name=pdf](https://openreview.net/attachment?id=bw5mNj75h9&name=pdf)  
49. Tessl launches spec-driven development tools for reliable AI coding agents, accessed on April 3, 2026, [https://tessl.io/blog/tessl-launches-spec-driven-framework-and-registry/](https://tessl.io/blog/tessl-launches-spec-driven-framework-and-registry/)  
50. Introducing Tessl Spec Registry \- YouTube, accessed on April 3, 2026, [https://www.youtube.com/watch?v=PAy2c4r\_UEM](https://www.youtube.com/watch?v=PAy2c4r_UEM)  
51. Spec-Driven Development with Tessl, accessed on April 3, 2026, [https://docs.tessl.io/use/spec-driven-development-with-tessl](https://docs.tessl.io/use/spec-driven-development-with-tessl)  
52. Blog \- Tessl, accessed on April 3, 2026, [https://tessl.io/blog/](https://tessl.io/blog/)  
53. 2.0.1 • spec-driven-development • tessl-labs • Registry, accessed on April 3, 2026, [https://tessl.io/registry/tessl-labs/spec-driven-development](https://tessl.io/registry/tessl-labs/spec-driven-development)  
54. Spec-driven development: Unpacking one of 2025's key new AI-assisted engineering practices | Thoughtworks United States, accessed on April 3, 2026, [https://www.thoughtworks.com/en-us/insights/blog/agile-engineering-practices/spec-driven-development-unpacking-2025-new-engineering-practices](https://www.thoughtworks.com/en-us/insights/blog/agile-engineering-practices/spec-driven-development-unpacking-2025-new-engineering-practices)  
55. Spec-driven development, Back to the Future?\! \- Jérôme Van Der Linden \- Medium, accessed on April 3, 2026, [https://jeromevdl.medium.com/spec-driven-development-back-to-the-future-d71fde8d47cf](https://jeromevdl.medium.com/spec-driven-development-back-to-the-future-d71fde8d47cf)  
56. Understanding Spec-Driven-Development: Kiro, Spec-Kit, and Tessl | Hacker News, accessed on April 3, 2026, [https://news.ycombinator.com/item?id=45610996](https://news.ycombinator.com/item?id=45610996)  
57. The Limits of Spec-Driven Development \- Isoform, accessed on April 3, 2026, [https://isoform.ai/blog/the-limits-of-spec-driven-development](https://isoform.ai/blog/the-limits-of-spec-driven-development)  
58. Spec-driven development for AI is a form of technical masturbation and frameworks like Spec-kit , bmad, Openspec are BS : r/ChatGPTCoding \- Reddit, accessed on April 3, 2026, [https://www.reddit.com/r/ChatGPTCoding/comments/1o6j1yr/specdriven\_development\_for\_ai\_is\_a\_form\_of/](https://www.reddit.com/r/ChatGPTCoding/comments/1o6j1yr/specdriven_development_for_ai_is_a_form_of/)  
59. What spec-driven development gets wrong | Augment Code, accessed on April 3, 2026, [https://www.augmentcode.com/blog/what-spec-driven-development-gets-wrong](https://www.augmentcode.com/blog/what-spec-driven-development-gets-wrong)  
60. In my view, Spec-Driven systems are doomed to fail. There's nothing that couples... | Hacker News, accessed on April 3, 2026, [https://news.ycombinator.com/item?id=47422065](https://news.ycombinator.com/item?id=47422065)  
61. What do you think about doing SDD (Spec Driven Development)? : r/devsarg \- Reddit, accessed on April 3, 2026, [https://www.reddit.com/r/devsarg/comments/1rlbakm/que\_opinan\_de\_hacer\_sdd\_spec\_driven\_development/?tl=en](https://www.reddit.com/r/devsarg/comments/1rlbakm/que_opinan_de_hacer_sdd_spec_driven_development/?tl=en)  
62. Do Spec Driven Development frameworks like Github Spec Kit actually have benefits? I have doubts : r/ClaudeCode \- Reddit, accessed on April 3, 2026, [https://www.reddit.com/r/ClaudeCode/comments/1ok1qxf/do\_spec\_driven\_development\_frameworks\_like\_github/](https://www.reddit.com/r/ClaudeCode/comments/1ok1qxf/do_spec_driven_development_frameworks_like_github/)  
63. Spec Driven Development and other shitty stuff : r/ExperiencedDevs \- Reddit, accessed on April 3, 2026, [https://www.reddit.com/r/ExperiencedDevs/comments/1reiro1/spec\_driven\_development\_and\_other\_shitty\_stuff/](https://www.reddit.com/r/ExperiencedDevs/comments/1reiro1/spec_driven_development_and_other_shitty_stuff/)  
64. Spec-Driven Development is the only way to scale. : r/vibecoding \- Reddit, accessed on April 3, 2026, [https://www.reddit.com/r/vibecoding/comments/1rkh6r7/specdriven\_development\_is\_the\_only\_way\_to\_scale/](https://www.reddit.com/r/vibecoding/comments/1rkh6r7/specdriven_development_is_the_only_way_to_scale/)  
65. BMAD v6 vs Plan Mode: The Honest Comparison Nobody Asked For \- YouTube, accessed on April 3, 2026, [https://www.youtube.com/watch?v=OdR7HKYFb1s](https://www.youtube.com/watch?v=OdR7HKYFb1s)  
66. Verified Spec-Driven Development (VSDD) \- Hacker News, accessed on April 3, 2026, [https://news.ycombinator.com/item?id=47197595](https://news.ycombinator.com/item?id=47197595)  
67. Using spec-driven development with Claude Code | by Heeki Park | Feb, 2026 \- Medium, accessed on April 3, 2026, [https://heeki.medium.com/using-spec-driven-development-with-claude-code-4a1ebe5d9f29](https://heeki.medium.com/using-spec-driven-development-with-claude-code-4a1ebe5d9f29)