# Joe Toppe — Surviving a Growing Agentic Codebase

- **原始 URL**：https://medium.com/%40joe_toppe/surviving-a-growing-agentic-codebase-39ec1adec0fc
- **作者 / 机构**：Joe Toppe
- **发布日期**：2026-03
- **与本研究的关联**：这是一篇很适合支撑 Phase 2 的失败机制卡。它不是 brownfield 复盘，但它把 context drift、ghost context、requirement drift 和 session hygiene 说得非常具体。

## 核心判断

作者认为 agentic codebase 真正的失败方式有两种：

1. 明显失败：项目起势很大，但没有可辩护产出，最后 quietly defunded。
2. 更危险的失败：项目能持续产出代码，但随着 months of decisions and changes 累积，系统逐渐变得 incoherent。

第二种失败正是我们在 round3 Phase 2 最该盯的。

## 最值钱的概念

### 1. Ghost Context

- 模型因为没有足够真实上下文，于是“发明”出看起来合理的项目状态假设。
- 这些假设通常 plausible，但通常 wrong。

作者给的解决法很简单但很硬：

- session 一开始先读 `CLAUDE.md -> PRD.md -> PLAN.md -> MEMORY.md`
- 先总结当前状态和下一任务
- 先提澄清问题，再写代码

这对我们很有用，因为它说明：

- durable context 的缺失，不一定表现成“看不懂代码”
- 更常见的是“带着假的理解开始写”

### 2. Requirement Drift

作者把 drift 定义成：

- 不是一次大的偏航
- 而是许多局部合理、全局致命的小偏离积累

他给的三道防线分别是：

- `PLAN.md` 里的 scope gates
- `PRD.md` 里的 change control
- acceptance criteria 作为 test specs

这几乎可以直接映射到我们的 `H3/H4`。

### 3. Ambiguity must surface before code

作者最贵的一类失败不是“模型无视需求”，而是：

- 模型遇到不明确的需求
- 默默替你做了架构决策
- 你几周后才发现它解决了错误的问题

这类 failure 对 brownfield 很典型，因为老系统里未明说的约束太多。

### 4. Context Hygiene

作者把长 session 的风险写得很准：

- 两小时的复杂 session 里会堆满中间推理、废弃思路和过时脚手架
- 这些噪音会逐步降低输出质量

他的建议是：

- 同一逻辑工作单元内可 `/compact`
- 跨 feature 边界要开新 session
- 出现意外 bug 时也要开新 session

## 对本研究的意义

- **强支持 `H4`**：
  durable context 如果没有 session hygiene 和 drift control，会慢慢变成污染层。
- **支持 `H6`**：
  很多收益来自 planning discipline 和 requirement discipline，而不是文件本身。
- **适合 Phase 2**：
  这张卡非常适合支撑“失败模式不是 abstract risk，而是具体工程失控路径”。

## 不能过度解读的边界

- 这是实践性文章，不是正式实验。
- 更适合做 failure taxonomy 支撑，而不是当独立效果证据。
