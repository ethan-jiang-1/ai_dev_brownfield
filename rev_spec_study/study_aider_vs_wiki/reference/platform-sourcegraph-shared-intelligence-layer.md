# Sourcegraph 7.0 — A Shared Intelligence Layer for AI Coding Agents and Developers

- **原始 URL**：https://sourcegraph.com/blog/a-new-era-for-sourcegraph-the-intelligence-layer-for-ai-coding-agents-and-developers
- **作者 / 机构**：Graham McBain / Sourcegraph Blog
- **发布日期**：2026-02-25
- **与本研究的关联**：这张卡主要补 `round3/24/25/26` 里的 `S3` 边界。它不是第三方对照实验，但它很适合回答两个问题：为什么 shared intelligence layer 在 enterprise-scale codebase 上有吸引力；以及为什么这类平台层仍然更像条件升级项，而不是默认起点。

## 文章如何定义问题

文章开头把 enterprise-scale agent context 的问题说得很准：

- AI agents 和开发者一样，会被 large / complex codebase 卡住
- 尤其难在：
  - cross-repository dependencies
  - historical context
  - architectural decisions made years ago

作者直接把结果写成：

- shallow context
- misleading suggestions
- lack of trust in agent output

这和我们 `round3` 里对 `B2/B4` 的定义高度同向。

## 平台层想解决的是什么

Sourcegraph 7.0 把自己的定位明确成：

- shared intelligence layer

不是单个 feature，而是：

- humans and agents 都通过同一底层系统理解代码
- 同一个系统既服务：
  - cross-repo reasoning
  - architectural exploration
  - large-scale changes

文中最关键的一句是：

- agents 应该访问到“your best developers rely on”的 same deep, accurate context

这句话很适合压进 `S3`，因为它说明：

- 平台层真正卖点不是“知识更多”
- 而是“共享、深、可依赖的 enterprise context substrate”

## 具体能力

文章列出的新能力里，最相关的是：

- `Deep Search via MCP`
- semantic / cross-repository / historical / architectural questions
- code navigation directly integrated into deep search
- MCP tool usage analytics

这很像我们在 `round3` 里给 `S3` 的描述：

- shared knowledge service
- graph / visual / search substrate
- agent-facing interface

## 为什么这张卡还有一个反向价值

文章同时明确写了：

- `7.0 Feature Removals`
- 要 double down on things that are working
- 并移除或弃用一些此前探索过的方向

这虽然不是 context-file rollback story，
但它至少说明了一件很现实的事：

- 平台层自己也会做 pruning
- 不是所有探索方向都会保留

这和我们对 `S3` 的保守判断是同向的：

- 平台层不是“做出来就自然稳定”
- 它同样需要取舍、聚焦和持续维护

## 对本研究的意义

- **支持 `S3` 的技术吸引力**：在 `B2` 多仓大系统上，shared intelligence layer 确实是在试图解决 cross-repo context、historical context 和 architecture reasoning。  
- **支持 `T3/T5`**：impact analysis、cross-repo exploration、onboarding 和 architectural Q&A，都很像平台层最自然的价值区间。  
- **也支持我们对 `S3` 的保守边界**：文章讲清了 why，但没有给出足够硬的长期 ROI / maintenance evidence。  
- **补一条现实工程信号**：平台层也会主动移除先前探索但不再聚焦的功能。  

## 不能过度解读的边界

- 这是厂商博客，不是第三方复盘。
- 它适合说明 `S3` 为什么看起来值得做，不适合单独证明 `S3` 的 ROI 已被踩实。
- 它也不能替代更贴近团队实践的企业私有大仓对照材料。
