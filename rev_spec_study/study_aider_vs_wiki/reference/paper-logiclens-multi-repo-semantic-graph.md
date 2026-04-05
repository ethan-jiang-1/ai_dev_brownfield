# LogicLens — Leveraging Semantic Code Graph to Explore Multi-Repository Large Systems

- **原始 URL**：https://arxiv.org/abs/2601.10773
- **作者 / 机构**：Niko Usai, Dario Montagnini, Kristian Ilianov Iliev, Raffaele Camanzo
- **发布日期**：2026-01-15
- **与本研究的关联**：这张卡主要补 `round3/24/25` 里的 `S3` 边界。它直接研究 multi-repository large systems，并把 semantic multi-repository graph 做成一个 reactive conversational agent 的底层。它不能证明 `S3` 应该成为默认路线，但很适合支撑：为什么 `graph / visual / shared knowledge service` 对大规模多仓系统有吸引力。

## 论文如何定义问题

Abstract 把 multi-repo 大系统的困难写得很准：

- 代码分散在多个 repositories 和 microservices
- 开发者不仅要理解结构
- 还要理解 domain logic 和 runtime behaviors
- 而这些信息通常是 implicit 且 scattered 的

这和 `round3` 的 `B2/B4` 非常同向：

- 不是“找不到文件”
- 而是系统级事实太分散、太隐含

## 核心做法

LogicLens 的底层是一个 `semantic multi-repository graph`：

- 先用 AST parsing 和 repository traversal 做 syntactic code analysis
- 再用 LLM 做 semantic enrichment
- 图里既有：
  - files / classes / functions
  - 也有：
  - domain entities / operations / workflows

然后：

- 开发者可以自然语言查询
- 动态检索 relevant subgraphs
- 系统回答技术问题或功能问题

这对 `S3` 很有代表性，因为它不是单个文档或单个 memory file，而是：

- shared graph substrate
- runtime subgraph retrieval
- graph-backed exploration

## 论文声称的 emergent capabilities

作者特别点出两类自然涌现的能力：

- impact analysis
- symptom-based debugging

这很适合压回 `round3`，因为它说明：

- `S3` 最有吸引力的地方，不是“知道得更多”
- 而是能在多仓系统里把影响面和症状解释组织成可交互的图结构

## 对本研究的意义

- **支持 `S3` 的吸引力来源**：在 `B2` 多仓大系统里，semantic graph 确实可能提供 `S1/S2` 很难替代的 cross-repo exploration 能力。  
- **支持 `T3/T5`**：impact analysis 和 onboarding / exploration，在 multi-repo large systems 上确实可能从 graph substrate 受益。  
- **也反过来约束 `S3`**：它需要 preprocessing、semantic enrichment 和共享图底座，这天然意味着更高建设与维护成本。  
- **因此它更适合作为条件升级项，而不是默认路径。**  

## 不能过度解读的边界

- 这是研究论文，不是企业长期 ROI 复盘。
- 摘要没有给出像 `S1/S2` 那样贴近团队实践的维护成本证据。
- 它很适合说明“为什么 `S3` 看起来有吸引力”，但还不足以推翻我们当前对 `S3` 的保守边界。
