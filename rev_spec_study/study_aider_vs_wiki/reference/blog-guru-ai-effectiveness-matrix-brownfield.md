# Guru Prasad — AI Effectiveness Matrix 与 Brownfield 差异

- **原始 URL**：https://medium.com/%40guruprasad.kb/the-ai-effectiveness-matrix-understanding-performance-variance-across-codebases-a02efa8f882a
- **作者 / 机构**：Guru Prasad
- **发布日期**：2025-10-09
- **与本研究的关联**：这是少见把 same-tool / different-codebase 差异讲得很具体的 `2025-10` 样本，对 `H1/H2/H3/H5/H6` 都有直接帮助。

## 核心框架

- 作者基于 `40+` 开发者、`3` 个月内部实践，拆出四象限：
  - greenfield simple
  - greenfield complex
  - brownfield simple
  - brownfield complex

这个框架最大的价值是，它不再问“AI coding 有没有用”，而改问：

- 在什么代码库上
- 做什么类型任务
- 缺什么上下文
- 投哪种上下文最划算

这正好适合我们后续做任务矩阵。

## 与 brownfield 最相关的内容

### 1. 没上下文时，simple brownfield 收益也可能很差

- 作者给出的区间是 `0–30%`
- 有时甚至会出现负收益

这里的隐含判断很关键：

- 问题并不是 AI 不会写简单代码
- 而是 brownfield 的“简单任务”里其实藏着很多 repo-specific 约束
- 如果缺这些约束，AI 给出的往往是教材正确、系统错误的答案

### 2. 上下文补齐后，收益会陡增

- `copilot-instructions.md`
- pattern docs
- incident context
- integration requirements

这些补齐后，作者报告过 `150–250%` 的提升。

文章还给了一个很可操作的投入模型：

- 初始投资：`12–20` 小时
- 持续维护：每月 `2–3` 小时

以及一个更轻量的落地路线：

- 第 1–2 周，先记录 Quadrant 3 的高频 brownfield 任务
- 先写 `copilot-instructions.md`
- 先整理 `5` 个最常见 pattern
- 再做 `3` 个 prompt templates

这部分很适合后面压成“最小 stack 的建设路线”。

### 3. complex brownfield 仍然是 architect-led

- AI 可以协助实现
- 但不能自己做迁移策略或架构决策

作者给出的例子是 monolith payment system 向 microservices 迁移：

- 数据库迁移策略
- 服务边界
- 数据一致性
- 回滚
- 渐进迁移路径
- 测试策略

他认为这些 trade-off 仍然超出 AI 的独立能力边界，必须先由 architect 定 approach。

## 典型例子

- checkout API 的 rate limiting 场景
- 如果没有租户级限流、Redis backend、特定 header、bypass logic、degradation policy 这些隐藏上下文，AI 会给出教材化错误方案
- 一旦这些上下文进入 instructions / docs，任务就能从数小时压到几十分钟

更细一点说，文中把需要补进上下文的内容写得非常像我们要的 durable context 本体：

- tenant tier limits
- config 文件位置
- Redis backend 约定
- key format
- response headers
- internal bypass rule
- Redis unavailable 时的 fallback behavior

这正好说明：brownfield 里最值钱的上下文，往往是“模型不可能从语言常识瞬时推出来”的 repo-specific rules。

## 对本研究的意义

- **强支持 `H1`**：brownfield 的贵，不只是找文件，而是补隐性约束。
- **强支持 `H2/H3`**：instructions + docs + incident context + requirements 组合起来才有效。
- **强支持 `H5`**：complex brownfield 仍需架构师定边界。
- **强支持 `H6`**：收益是上下文与人类架构判断一起产生的。

## 不能过度解读的边界

- 数据来自内部观察，不是对外审计。
- 这更像经验矩阵，而不是严格实验。
- 但它对任务型差异的拆分很适合后续进 `Phase 3`。

另外，这篇文章虽然写的是 Copilot，但它实际讨论的是更宽的一层 `repository-scoped durable context for coding agents`，因此跨工具复用价值很高。
