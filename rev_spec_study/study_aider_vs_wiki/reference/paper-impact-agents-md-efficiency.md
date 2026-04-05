# Lulla et al. — On the Impact of AGENTS.md Files on the Efficiency of AI Coding Agents

- **原始 URL**：https://arxiv.org/abs/2601.20404
- **作者 / 机构**：Jai Lal Lulla, Seyedmoein Mohsenimofidi, Matthias Galster, Jie M. Zhang, Sebastian Baltes, Christoph Treude
- **发布日期**：2026-01-28（2026-03-30 修订版）
- **与本研究的关联**：这张卡很重要，因为它为 `Phase 2` 提供了一个必要的反向约束。并不是所有 `AGENTS.md` 都会伤人；在某些仓库和任务设置下，它确实会提升效率。但论文也只测了效率，不测 correctness，这个边界正好能帮我们避免把正向信号解读过头。

## 研究设置

论文研究的是：

- `10` 个仓库
- `124` 个 GitHub pull requests
- 两种条件：
  - 有 `AGENTS.md`
  - 无 `AGENTS.md`

观察指标主要是：

- wall-clock execution time
- token usage

## 摘要里的核心结果

### 1. 带 `AGENTS.md` 的运行更快、更省 token

摘要给出的量化结果是：

- 中位 runtime 下降 `28.64%`
- output token consumption 下降 `16.58%`

如果只看这一张卡，会很容易得出：

- `AGENTS.md` 是明显正资产

但这正是为什么它必须和 `ETH Zurich` 那张卡一起读。

### 2. 论文强调的是“可比较的任务完成行为”，不是 correctness 提升

摘要里的表述很克制：

- lower runtime
- reduced token consumption
- comparable task completion behavior

它没有说：

- 代码更正确
- 缺陷更少
- 长期维护更稳

所以这张卡最适合支撑的是：

- 在某些场景，repo-level instructions 可以帮助 agent 更快进入工作状态

而不是：

- 它一定让 durable context 更可靠

## 这张卡对 Phase 2 的真正价值

### 1. 它阻止我们把 `AGENTS.md` 一概打成负资产

如果没有这张卡，`Phase 2` 很容易滑向：

- 坏案例很多
- 所以 context file 本身就是错的

但这篇论文提醒我们：

- repo-level instructions 的确可能带来效率收益
- 所以问题不是“有没有”
- 而是“什么形态、在什么任务、代价是什么”

### 2. 它把 `H4` 的边界压得更清楚

我们现在更适合写成：

- 坏形态的 durable context 很危险
- 好形态的 repo-level instructions 可能节省时间和 token

这会让 `round3` 的结论更硬，而不是更极端。

## 不能过度解读的边界

- 这篇论文看的是 efficiency，不是 correctness。
- 当前摘要级信息不足以说明它在大仓、长会话、跨 session handoff、陈旧文档等条件下的表现。
- 对 `brownfield` 来说，它更像一张“保留正向可能性”的边界卡，而不是直接反驳 `F1-F6` 的证据卡。
