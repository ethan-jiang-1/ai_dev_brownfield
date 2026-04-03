# **AI 时代的棕地工程：破解“屎山代码”的核心技术流派与工程实践**

在棕地项目（Brownfield）中引入 AI，最大的技术挑战不在于“如何让 AI 写出代码”，而在于“如何不让 AI 破坏现有的业务逻辑”。传统的 AI 编程助手（Copilot）往往将遗留代码视为孤立的片段进行语法优化，这在生产环境中是极其危险的。

为了应对这一挑战，业界已经从松散的“提示词工程”演进出了一套严密的工程化实践。以下是目前各大高科技厂商、现代化改造咨询公司以及顶级 KOL 正在使用的五大核心技术流派与实战方法。

## **1\. 行为规约（Behavioral Specification）与“钢线策略”**

**代表企业：Mechanical Orchard**

在对传统的大型机（Mainframe，如 COBOL 系统）进行现代化改造时，最直观的想法是让 AI 进行“语法翻译（Syntactic Translation）”，即逐行将 COBOL 翻译成 Java。然而，这种做法会将遗留系统中的架构缺陷和历史 Bug 完美复制到新系统中 1。

Mechanical Orchard 提供了一种被业界高度认可的反向操作模式：**运行中的系统，才是最好的需求文档。**

* **构建行为双胞胎：** 他们的 Imogen 平台不依赖阅读冗长的遗留代码，而是通过捕获遗留系统组件接口间真实的实时数据流，逆向建立起精确的“行为规约（Behavioral Specification）” 1。AI 生成的现代云原生代码必须在这个闭环系统中接受真实数据流的不断验证，直到完全达到行为等效 1。  
* **钢线策略（Steel Thread）：** 在部署时，他们拒绝“大爆炸”式的整体切换。相反，他们选择系统中的一条核心业务流（即“钢线”），利用 AI 将其现代化后，与遗留环境并排部署在安全的云环境中。只有当这条“钢线”被证明在生产中完全等效且安全后，才会逐步推进其他模块 4。

## **2\. 治理工程（Harness Engineering）与自动化背压**

**代表 KOL/企业：Martin Fowler, OpenAI, Geoffrey Huntley**

架构大师 Martin Fowler 指出，在棕地开发中，“智能体 \= 大模型 \+ 治理约束（Agent \= Model \+ Harness）” 6。AI 是非确定性的，必须用确定性的系统将其“框住”。

* **专为 AI 设计的 Lint 报错信息：** OpenAI 在其内部的 Agent-first 代码库中发现，传统的测试拦截是不够的。他们编写了自定义的 Linter（语法与架构检查器），当 AI 违反架构边界时，Linter 抛出的错误信息中**直接包含专门写给 AI 看的修复指令（Remediation instructions）**。一旦 AI 触发违规，就能根据报错信息立刻进行自我修复，从而消除了人类审查的疲劳 7。  
* **Ralph Wiggum Loop（持续回压循环）：** 这是一个在开源社区极具影响力的自动化模式。它本质上是一个持续运行的 Bash 脚本（读取规范 \-\> 挑选最高优先级的未完成任务 \-\> 实施代码 \-\> 标记完成 \-\> 循环）。它的核心威力在于**背压（Backpressure）**：利用测试、类型检查和安全扫描作为下游阻力，如果 AI 写出的代码不符合现存规范，就会被打回重做，防止智能体在几个小时的自主运行后彻底失控。

## **3\. 规范驱动开发（SDD）与 BMAD 框架的文档切片**

**代表实践：Nortal, BMAD-METHOD 社区**

规范驱动开发（Specification-Driven Development, SDD）的核心是“意图先于实现”。它要求必须先产出机器可读的规范（如 YAML、JSON 或带 Schema 的 Markdown），AI 才能开始写代码 8。

开源社区中针对棕地开发最成熟的框架是 **BMAD（Breakthrough Method for Agile AI-driven Development）**，它提供了专门的“Brownfield”工作流：

* **强迫生成活体文档：** 在介入遗留项目时，BMAD 强制运行 bmad document-project 命令，让 AI 先扫盘并生成 architecture.md 等上下文文件 9。  
* **文档切片（Doc-Sharding）：** 面对动辄数十万行的遗留项目，直接把文档塞给 AI 会导致严重的上下文丢失。BMAD 使用 bmad-shard-doc 工具，将庞大的 PRD（产品需求文档）和架构文档“切片”成小型的、聚焦的文件夹结构，确保 AI 智能体每次只加载它当前任务所需的精确上下文。  
* **多智能体交叉审查（Cross-Review Loop）：** 在 BMAD 工作流中，由一个“产品经理”智能体负责编写重构需求，然后强制由另一个独立的大模型（如 Claude Sonnet）对该需求进行逻辑审查和打回修改，之后再交由“开发者”智能体执行，最后由“QA”智能体验收 10。

## **4\. 遗留系统的防波堤：特征表述测试（Characterization Tests）**

**代表 KOL：Michael Feathers**

Michael Feathers 在其经典著作中提出：“没有测试的代码就是遗留代码。” 在 AI 时代，开发者经常犯的致命错误是：让 AI 直接去“重构这段丑陋的代码”。如果重构破坏了某个因历史事故而加入的隐藏补丁，将会引发灾难。

实战中，高阶工程师在让 AI 碰核心代码前，会强制执行**特征表述测试（Characterization Tests）**。

* **锁定当前行为：** 开发者向 AI 智能体发送指令（例如："Generate minimal pytest characterization tests for \[module\]. Focus on capturing current outputs given realistic inputs."） 11。  
* **不分对错的快照：** 这些测试的目的不是验证系统“应该”做什么，而是像快照一样，死死锁定系统“现在实际上”在做什么（甚至是重现当前的 Bug）。  
* 只有在这层安全网建立，并确保 AI 能够通过所有快照验证后，才允许 AI 智能体对内部逻辑进行清理和重构。

## **5\. 跨越上下文墙：代码知识图谱（GraphRAG）**

**代表企业：Thoughtworks**

当遗留系统极其庞大时，传统的向量 RAG（检索增强生成）会遭遇“迷失在中间（Lost in the Middle）”的问题——AI 无法理解横跨几十个文件的传递依赖关系 12。

Thoughtworks 等咨询公司采用了基于知识图谱的代码解析方案：

* **将代码拓扑化：** 利用抽象语法树（ASTs），将函数的调用、变量的继承关系存储到图数据库（如 Neo4j）中，把遗留代码从线性的文本变成一个可查询的实体关系网络 12。  
* **多跳推理（Multi-hop Queries）：** AI 智能体利用工具进行多跳检索，顺着调用链路跨越实体，能够精准识别出修改某一行代码会带来的全局“爆炸半径（Blast-radius）” 13。  
* 借助这种 GraphRAG 模式，Thoughtworks 在实际的遗留系统改造中，将梳理反向工程的时间从原本预估的 6 周大幅压缩至 2 周，效率提升了 66% 12。

---

**总结：**

在 AI 时代的棕地开发中，真正拉开差距的不再是哪家公司使用了更聪明的底层模型，而是谁构建了更坚固的工程基础设施。通过实施钢线策略、基于知识图谱的上下文管理、BMAD 的严密规划工作流以及带有 AI 专用报错指令的 Linter，企业才能真正驯服 AI，在不破坏现有业务底座的前提下，安全地消化历史的技术债务。

#### **Works cited**

1. Mechanical Orchard, accessed on April 3, 2026, [https://www.mechanical-orchard.com/](https://www.mechanical-orchard.com/)  
2. Study on Aspect Extraction and Program Analysis for Effective Software Development, accessed on April 3, 2026, [https://sel.ist.osaka-u.ac.jp/lab-db/Dthesis/archive/16/16.pdf](https://sel.ist.osaka-u.ac.jp/lab-db/Dthesis/archive/16/16.pdf)  
3. “Verify, then trust”: A closed-loop method for AI-powered legacy modernization, accessed on April 3, 2026, [https://www.mechanical-orchard.com/insights/verify-then-trust-a-closed-loop-method-for-ai-powered-legacy-modernization](https://www.mechanical-orchard.com/insights/verify-then-trust-a-closed-loop-method-for-ai-powered-legacy-modernization)  
4. Insurance System Modernization Without Risk | Mechanical Orchard, accessed on April 3, 2026, [https://www.mechanical-orchard.com/insurance](https://www.mechanical-orchard.com/insurance)  
5. Rewrite Mainframe Automotive Systems Safely \- Mechanical Orchard, accessed on April 3, 2026, [https://www.mechanical-orchard.com/automotive](https://www.mechanical-orchard.com/automotive)  
6. Harness engineering for coding agent users \- Martin Fowler, accessed on April 3, 2026, [https://martinfowler.com/articles/harness-engineering.html](https://martinfowler.com/articles/harness-engineering.html)  
7. Harness Engineering: What It Means for QA \- Test Collab, accessed on April 3, 2026, [https://testcollab.com/blog/harness-engineering](https://testcollab.com/blog/harness-engineering)  
8. Specification Driven Development (SDD) \- AI First Coding Practice | by Sudhakar Punniyakotti | AI@Pace | Medium, accessed on April 3, 2026, [https://medium.com/ai-pace/specification-driven-development-sdd-ai-first-coding-practice-e8f4cc3c2fc4](https://medium.com/ai-pace/specification-driven-development-sdd-ai-first-coding-practice-e8f4cc3c2fc4)  
9. Managing AI context in brownfield projects using BMAD : r/vibecoding \- Reddit, accessed on April 3, 2026, [https://www.reddit.com/r/vibecoding/comments/1pvaj4x/managing\_ai\_context\_in\_brownfield\_projects\_using/](https://www.reddit.com/r/vibecoding/comments/1pvaj4x/managing_ai_context_in_brownfield_projects_using/)  
10. walkinglabs/learn-harness-engineering: Minimal harness ... \- GitHub, accessed on April 3, 2026, [https://github.com/walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering)  
11. How to refactor 50k lines of legacy code without breaking prod using claude code \- Reddit, accessed on April 3, 2026, [https://www.reddit.com/r/ClaudeCode/comments/1qobg1g/how\_to\_refactor\_50k\_lines\_of\_legacy\_code\_without/](https://www.reddit.com/r/ClaudeCode/comments/1qobg1g/how_to_refactor_50k_lines_of_legacy_code_without/)  
12. How AI Knowledge Graphs Turn Legacy Code into Structured Intelligence \- SoftwareSeni, accessed on April 3, 2026, [https://www.softwareseni.com/how-ai-knowledge-graphs-turn-legacy-code-into-structured-intelligence/](https://www.softwareseni.com/how-ai-knowledge-graphs-turn-legacy-code-into-structured-intelligence/)  
13. AI-Powered Legacy Code Refactoring: Implementation Guide, accessed on April 3, 2026, [https://www.augmentcode.com/learn/ai-powered-legacy-code-refactoring](https://www.augmentcode.com/learn/ai-powered-legacy-code-refactoring)  
14. Building Self-Evolving Knowledge Graphs Using Agentic Systems | by Modern Data 101, accessed on April 3, 2026, [https://medium.com/@community\_md101/building-self-evolving-knowledge-graphs-using-agentic-systems-48183533592c](https://medium.com/@community_md101/building-self-evolving-knowledge-graphs-using-agentic-systems-48183533592c)