# CogniGent — Improved Bug Localization with AI Agents Leveraging Hypothesis and Dynamic Cognition

- **原始 URL**：https://arxiv.org/abs/2601.12522
- **作者 / 机构**：Asif Mohammed Samir, Mohammad Masudur Rahman
- **发布日期**：2026-01-18（2026-02-13 修订）
- **与本研究的关联**：这张卡很适合补 `24` 的 `T2`。它不是 brownfield 专用研究，但它直接研究“已有代码库里的 bug localization”为什么不能只靠静态可疑度和孤立组件分析，并把 context engineering 放进了 bug 定位主流程。

## 核心问题定义

论文开头就把 bug 修复里最贵的一段说清了：

- 开发者大量时间都花在 bug resolution 上
- 传统 localization 往往把代码组件孤立分析
- 但真实 bug 往往依赖组件之间的连接关系

对 `round3/24` 很重要的一点是：

- 它说明 `T2` 就算是“已知 bug”，也不总是单文件定位题
- 很多时候真正的难点是 causal reasoning 和跨组件关系

## 方法上最值钱的地方

CogniGent 的设计不是“大上下文全塞进去”，而是：

- 多 agent
- hypothesis testing
- call-graph-based root cause analysis
- context engineering

这里的含义很适合反过来约束我们的矩阵：

- `T2` 虽然默认还是导航优先
- 但一旦 bug 涉及跨组件因果链，单纯 grep / map 不一定够

## 结果

论文在 `591` 个 bug reports 上做评估，对比 `6` 个 baseline：

- document / method level 的 `MAP` 提升约 `23.33% - 38.57%`
- `MRR` 提升约 `25.14% - 53.74%`

这说明：

- bug localization 的提升，不只来自更大模型
- 更来自 hypothesis-driven exploration 和更好的 context handling

## 对本研究的意义

- **支持 `T2` 的例外边界**：局部 bug 默认可判为 `N0`，但遇到跨组件因果链时，需要更强的 reasoning/context machinery。  
- **支持 `H1`**：导航层仍然是底座，但在某些 maintenance 任务里，单独导航并不总够。  
- **支持 `H6`**：收益并不来自“更多知识文本”，而更来自探索方式、因果 reasoning 和 context engineering。

## 不能过度解读的边界

- 这是 benchmark 研究，不是企业 brownfield 现场复盘。
- 它更适合支撑 `T2` 的“任务机制”层，而不是直接证明哪种 repo-local durable context 文件最有效。
