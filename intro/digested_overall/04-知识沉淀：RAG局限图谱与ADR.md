# 知识沉淀：RAG 局限、知识图谱与 ADR

> **本篇自包含**：项目知识为何随人走而碎在代码里；纯向量 RAG 在棕地为何结构性吃亏；用 AST + 图数据库做多跳推理（GraphRAG 路线）在解决什么；以及用 AI 从代码/图/IaC 逆向补写 **ADR** 补「为什么这样写」——一条线讲完「从检索到记忆」。

## 学习悖论与知识碎片化

开发产生大量隐性规则与历史修法，但项目临时性与人员流动阻碍系统沉淀。团队散去后，知识固结在代码与工单碎片里，后人只能考古。

## 向量 RAG 在遗留代码上的典型失效

把代码切块嵌入、按语义相似检索，相当于把库当**线性文本**，丢掉了**调用图、依赖与耦合**。重构场景下上下文被大量孤立片段填满，易出现 **Lost in the Middle**，跨文件链路拼不全，进而漏改校验或全局异常处理等，生产风险上升。

## 知识图谱与多跳检索

用 **AST** 等解析把函数、类、变量等建成**实体**，调用/继承/依赖等建成**边**，落入图数据库（如 Neo4j），得到可查询拓扑。智能体可沿边 **多跳**扩展上下文，适合反向工程与影响分析。业界有 GraphRAG 类实践报告显著缩短分析周期（细节与可比性以原报告为准）。进阶方向包括时序图谱、结合强化学习自动补隐含边等。

## ADR：把「为什么」写回版本库

**架构决策记录（ADR）**用轻量 Markdown 记录决策背景、选项与弃案。棕地最大痛点之一是「没人知道当初为何如此」。智能体在具备结构化理解（图谱、静态分析、文档碎片）时，可交叉 **代码、架构图（如 C4）、IaC**，识别反模式并以 ADR **补全系统记忆**，减少无效翻旧账。

## 引用

19. Project management lessons learned — ResearchGate: https://www.researchgate.net/publication/331804322_Project_management_lessons_learned_The_elephant_in_the_room  
21. AI Knowledge Graphs / legacy — SoftwareSeni: https://www.softwareseni.com/how-ai-knowledge-graphs-turn-legacy-code-into-structured-intelligence/  
22. Temporal Agents with Knowledge Graphs — OpenAI Developers: https://developers.openai.com/cookbook/examples/partners/temporal_agents_with_knowledge_graphs/temporal_agents  
25. "Why does this code look like this?" — Reddit: https://www.reddit.com/r/programming/comments/1s92a6o/why_does_this_code_look_like_this_nobody_knows/  
27. Architecture Decision Records — Agile Alliance: https://agilealliance.org/resources/experience-reports/distribute-design-authority-with-architecture-decision-records/  
28. ADR purpose — InfoQ: https://www.infoq.com/articles/architectural-decision-record-purpose/  
