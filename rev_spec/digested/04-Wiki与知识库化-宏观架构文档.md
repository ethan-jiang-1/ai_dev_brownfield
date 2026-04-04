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

---

## 参考文献

FSoft-AI4Code/CodeWiki GitHub、Google Code Wiki 博文、OpenDeepWiki/open-repo-wiki 项目页 —— 见 [09](./09-参考文献合并索引.md)。
