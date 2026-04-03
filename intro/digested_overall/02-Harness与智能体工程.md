# Harness 与智能体工程

> **本篇自包含**：从「提示词 → 上下文 → Harness」的流派演进讲起；澄清 Harness Engineering **不是** Test Harness；给出 **Agent = Model + Harness** 与阿什比定律的直觉；再收束到智能体工程、从 Vibe Coding 到 Vibe Engineering、监督智能体与数据/集成治理——不必先读其他篇也能建立完整概念框架。

## 术语演进：2023 → 2026

- **提示词工程**：优化单次指令与技巧（零样本、思维链等），让模型完成具体任务。  
- **上下文工程**：动态组装模型可见信息——RAG、系统指令、工具编排等。  
- **Harness Engineering**：不仅「喂上下文」，还在**架构边界**上限制智能体行为、**验证输出**、在失败时形成**闭环自愈**。在脆弱遗留系统里，仅前两者不够。

## Harness ≠ Test Harness

**Test Harness**偏重于代码生成之后的测试驱动与执行。**Harness Engineering**是更广的系统工程：护栏（Guardrails）、反馈回路、机器可读文档、持续熵减等；工程师核心职责可转向**构造可治理的环境**，而非只堆业务代码或单点测试脚本。

## 心智模型：Agent = Model + Harness

模型负责生成与推理；Harness 负责边界、验证与纠错，把大量人工审查（Review Toil）尽量自动化为控制回路。

## 阿什比必要多样性定律（直觉）

监管者要稳定控制被监管对象，其策略多样性需足以应对对方的多样性。遗留系统行为与耦合极多样，LLM 输出又具概率性；若工程上不设**确定性机制**收窄可走分支，监管就跟不上，风险外溢。

## 智能体工程与「氛围」

在 Harness 框架下，**智能体工程（Agent Engineering）**侧重智能体内部结构、多智能体路由与工作流编排。

早期用自然语言随意驱模型快速出原型被称为 **Vibe Coding**——在复杂遗留系统上缺少监管很危险。业界向 **Vibe Engineering** 演进：在工作流里显式纳入合规、排障与事件响应。

实践上，仅提示「请遵循某方法」往往不够；可引入**监督智能体**——不产业务代码，只审计执行智能体是否符合架构规约，并在维护成本过高时评估「继续修补」还是「生成规范化替代方案」。Informatica 等提法还强调把**数据管理、集成底座（如 iPaaS）与智能体治理**绑在一起，避免决策建立在不可信数据上。

## 下一篇

落地机制（前馈/反馈、熵减、AGENTS.md）：`03-Harness落地：护栏熵减与AGENTS.md`。

## 引用

8. Prompt Engineering … Harness Engineering — ResearchGate: https://www.researchgate.net/publication/402371199_Prompt_Engineering_A_Comprehensive_Framework_from_Foundational_Techniques_to_Harness_Engineering_in_the_Age_of_AI_Agents  
9. Harness Engineering: Complete Guide — nxcode: https://www.nxcode.io/resources/news/harness-engineering-complete-guide-ai-agent-codex-2026  
10. What Is Context Engineering? — Medium: https://prajnaaiwisdom.medium.com/what-is-context-engineering-the-missing-layer-between-prompts-and-performance-fe4a729666fe  
11. Harness engineering for coding agent users — Martin Fowler: https://martinfowler.com/articles/harness-engineering.html  
12. Harness Engineering: What It Means for QA — Test Collab: https://testcollab.com/blog/harness-engineering  
6. Vibe coding enterprise — Instinctools: https://www.instinctools.com/blog/vibe-coding-enterprise/  
13. From Vibe Coding To Vibe Engineering — Mia-Platform: https://mia-platform.eu/blog/from-vibe-coding-to-vibe-engineering/  
14. 3-Layer AI Agent Engineering — Informatica (PDF): https://www.informatica.com/content/dam/informatica-com/en/collateral/other/3-layer-ai-agent-engineering-framework_infographic_5301en.pdf  
