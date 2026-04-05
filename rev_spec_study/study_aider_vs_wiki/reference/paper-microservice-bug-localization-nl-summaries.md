# Natural Language Summarization Enables Multi-Repository Bug Localization by LLMs in Microservice Architectures

- **原始 URL**：https://arxiv.org/abs/2512.05908
- **作者 / 机构**：Amirkia Rafiei Oskooei, S. Selcan Yukcu, Mehmet Cevheri Bozoglan, Mehmet S. Aktas
- **发布日期**：2025-12-05
- **与本研究的关联**：这张卡非常适合补 `round3/24` 的 `T2/T3`，尤其是 `B2` 多仓 / 多服务系统。它直接研究多仓微服务里的 bug localization，并且给出一个和我们研究非常同向的结论：把代码库先转成 hierarchical NL summaries，再做 `NL -> NL` 搜索，比 raw code 检索和 agentic RAG 更有效。

## 论文抓住的问题

论文把 multi-repository microservice bug localization 的三个核心难点写得很清楚：

- bug report 是自然语言，代码是另一种表示，存在语义鸿沟
- LLM 上下文有限，不可能直接吞下多仓系统
- 真正难的第一步往往不是“在哪个文件”，而是“先找对哪个仓”

这和 `round3` 对 `B2/T2/T3` 的理解高度一致：

- 在多仓系统里，导航层仍重要
- 但如果没有更好的中间表示，raw-code-first 的路径很容易卡死

## 方法上最值钱的地方

作者的方法不是直接改更强 agent，而是改表示层：

- 先把代码库转成 file / directory / repository 三级 NL summaries
- 再做两阶段搜索：
  - 先把 bug report 路由到相关仓库
  - 再在仓内自顶向下做定位

这很适合压进 `round3`，因为它给了我们一个很具体的信号：

- 对 `B2` 系统，真正高价值的 durable context 未必是大而全 wiki
- 更可能是可路由、可分层、可解释的 summaries

## 结果

论文在一个工业系统 `DNext` 上评估：

- `46` 个 repositories
- 约 `1.1M` 行代码

结果上：

- `Pass@10 = 0.82`
- `MRR = 0.50`
- 显著优于 retrieval baselines
- 也优于 agentic RAG systems，例如 GitHub Copilot 和 Cursor

更关键的是，论文强调：

- 这种方法能给出 `repository -> directory -> file` 的可解释搜索路径
- 这对企业 AI 工具的 trust 很关键

## 对本研究的意义

- **强支持 `B2/T2/T3`**：多仓 bug localization 的关键不是“把更多代码塞进来”，而是先把系统转成更可路由的自然语言表示。  
- **支持 `H1`**：导航仍是底座，但在多仓系统里，单纯 symbol/search 不足以直接桥接 bug report 和代码结构。  
- **支持 `H3/H6`**：真正有效的是 engineered summaries 和 top-down routing，而不是泛化“更多上下文”。  
- **支持 `T5` 的一条旁证**：可解释的 `repository -> directory -> file` 路径，也有 onboarding / trust 价值。  

## 不能过度解读的边界

- 这是工业系统上的研究论文，不是通用企业对照实验。
- 它支撑的是 `B2` 场景下分层 summaries 的价值，不直接证明完整 wiki / graph 平台的 ROI。
- 由于它聚焦 bug localization，所以更适合补 `T2/T3`，不宜直接外推到所有 brownfield 任务。
