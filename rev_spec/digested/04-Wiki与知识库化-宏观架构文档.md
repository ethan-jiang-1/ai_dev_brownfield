# Wiki 与知识库化：宏观架构文档

> **自包含摘要**：把大仓变成 **可浏览、可问答、带图表** 的 Wiki 的几条开源路线；与 **CodeWiki** 学术/工程框架的关系。  
> **来源**：合并 `raw/代码逆向工程与文档恢复研究-语义.md` §3.1 与 `raw/代码逆向工程与文档恢复研究.md` §3.1。

---

## 1. 问题

在 AST/依赖可用后，需把 **百万行泥潭** 降解为 **人类可读的架构说明、交互式 Wiki、可检索知识库**（语义篇 §3）。

## 2. 开源方案速览（语义篇）

- **OpenDeepWiki**：.NET 9 + Semantic Kernel；GitHub/GitLab → 知识库；**Mermaid**、Next.js 站点、多模型、多 DB（语义篇 §3.1）。  
- **open-repo-wiki**：Serverless（AWS Fargate/Lambda）；**DeepSeek v3** 低成本全仓摘要；Wiki 内代码块链回 GitHub（语义篇 §3.1）。  
- **CodeWiki（FSoft-AI4Code）**：DP 启发的 **递归分割** + 多 Agent 叶子模块抽取 + **自底向上** RAG Wiki（语义篇 §3.1）。

## 3. CodeWiki 三阶段（长文 §3.1 更细）

1. **层次化分解**：高内聚低耦合模块切割。  
2. **递归多智能体**：分工解释逻辑、映射文件、推演意图。  
3. **多模态综合**：Mermaid 架构/数据流/依赖/序列图；可部署 GitHub Pages；集成聊天助手。

长文称规模实证约 **8.6 万–140 万 LOC**、**8 种语言**（注 21；以 GitHub 项目为准）。

## 4. 与 spec-gen / OpenSpec（语义篇 §3.2）

**spec-gen**：静态分析 + LLM 流水线，产出 **OpenSpec 格式 + RFC 2119 关键词 + drift 检测** —— 属「行为规范逆向」支路，详见 [07](./07-规范驱动-SDD框架对比与OpenSpec-spec-gen.md)。

## 5. Google 官方叙事

长文引用 **Google Developers Blog — Introducing Code Wiki**（注 2）：与「代码理解加速」产品线相关，deep research 时可与 FSoft CodeWiki **区分品牌**。

## 6. Deep research 补充：这一层至少有四种不同产品形态

- **Google Code Wiki** 的官方叙事是“持续更新的结构化 wiki + 集成聊天 + 自动图表 + 代码跳转”。它强调的是产品化、持续更新、交互式理解，而不是单次文档导出。[`../reference/official-google-code-wiki-launch.md`](../reference/official-google-code-wiki-launch.md)
- **FSoft CodeWiki** 的公开主页则更像“仓库级文档生成研究框架 + benchmark + demo”，其卖点是分层分解、递归 agent 处理和多模态综合，并给出 `86K–1.4M LOC` 量级与多语言测试范围。[`../reference/oss-fsoft-codewiki-overview.md`](../reference/oss-fsoft-codewiki-overview.md)
- **OpenDeepWiki** 明显偏“平台型知识库应用”：支持多仓来源、对话、Mermaid、MCP 暴露、增量更新、多模型与多数据库，更接近可运行系统，而不是只生成一套 docs 文件。[`../reference/oss-opendeepwiki-readme.md`](../reference/oss-opendeepwiki-readme.md)
- **OpenRepoWiki** 则更像一个务实但成本敏感的自动 wiki 生成工具，README 直接提醒单仓可能消耗百万级 token。这提醒我们：repo-to-doc 并不自动绕开上下文工程和成本问题。[`../reference/oss-openrepowiki-readme.md`](../reference/oss-openrepowiki-readme.md)
- 因而本主题后续不该再问“哪个 CodeWiki 更好”，而应改问：
  - 它是 **持续更新产品**、**研究框架**、**平台型知识库**，还是 **一次性 wiki 生成器**
  - 它的主要产物是 **静态文档**、**交互式知识库**、**聊天上下文层**，还是 **可被 agent 调用的 MCP 接口**
  - 它的主要瓶颈是 **分解质量**、**更新机制**、**成本控制**，还是 **工程部署复杂度**

---

## 参考文献

FSoft-AI4Code/CodeWiki GitHub/主页、Google Code Wiki 博文、OpenDeepWiki、OpenRepoWiki —— 见 [09](./09-参考文献合并索引.md)；本轮新增本地证据见 `../reference/official-google-code-wiki-launch.md`、`../reference/oss-fsoft-codewiki-overview.md`、`../reference/oss-opendeepwiki-readme.md`、`../reference/oss-openrepowiki-readme.md`。
