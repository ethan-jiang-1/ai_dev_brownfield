# 跨越上下文墙：代码知识图谱（GraphRAG）

> **自包含摘要**：说明超大遗留库上纯**向量 RAG** 为何易出现 **Lost in the Middle**、难以把握跨文件传递依赖；如何用 **AST** 将调用/继承等关系落入图数据库（如 Neo4j）构成可查询拓扑；**多跳检索**如何支撑**爆炸半径（Blast-radius）**分析；并保留文中 Thoughtworks 案例的效率叙事（实施时请独立核实方法与数据）。

## 向量 RAG 的边界

系统极大时，仅靠语义相似检索会把代码当**线性文本**；模型难以稳定拼接**跨数十个文件**的依赖链，易出现 **Lost in the Middle** 类问题。

## 代码拓扑化

基于 **抽象语法树（AST）**，将函数调用、变量/类型继承等关系写入**图数据库**（如 Neo4j），把库变成**实体–关系网络**，供工具查询而非只靠片段相似度。

## 多跳推理与爆炸半径

智能体通过工具做 **Multi-hop** 查询，沿调用链跨越实体，评估「改这一处」的**全局影响面（Blast-radius）**。

## 案例叙述（来自原文）

Thoughtworks 等在遗留改造中采用 GraphRAG 类方案：文中给出将梳理/反向工程时间从约 **6 周** 压缩到约 **2 周**、效率约 **+66%** 的叙述——落地研究时请对照原始案例范围、度口径与可复现性。

## 延伸阅读（同目录）

- RAG 与管理篇知识沉淀（若对照长文）：`intro/digested_overall/04-知识沉淀：RAG局限图谱与ADR.md`  
- 规范与切片：`03-SDD与BMAD文档切片.md`

## 本片段引用

12. How AI Knowledge Graphs Turn Legacy Code into Structured Intelligence — SoftwareSeni: https://www.softwareseni.com/how-ai-knowledge-graphs-turn-legacy-code-into-structured-intelligence/  
13. AI-Powered Legacy Code Refactoring: Implementation Guide — AugmentCode: https://www.augmentcode.com/learn/ai-powered-legacy-code-refactoring  
14. Building Self-Evolving Knowledge Graphs Using Agentic Systems — Medium: https://medium.com/@community_md101/building-self-evolving-knowledge-graphs-using-agentic-systems-48183533592c  

2. Aspect Extraction and Program Analysis（程序分析/方面抽取，与静态分析相关）— Osaka 学位论文 PDF: https://sel.ist.osaka-u.ac.jp/lab-db/Dthesis/archive/16/16.pdf  
