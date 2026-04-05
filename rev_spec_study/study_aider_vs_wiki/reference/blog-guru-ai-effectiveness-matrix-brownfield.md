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

## 与 brownfield 最相关的内容

### 1. 没上下文时，simple brownfield 收益也可能很差

- 作者给出的区间是 `0–30%`
- 有时甚至会出现负收益

### 2. 上下文补齐后，收益会陡增

- `copilot-instructions.md`
- pattern docs
- incident context
- integration requirements

这些补齐后，作者报告过 `150–250%` 的提升。

### 3. complex brownfield 仍然是 architect-led

- AI 可以协助实现
- 但不能自己做迁移策略或架构决策

## 典型例子

- checkout API 的 rate limiting 场景
- 如果没有租户级限流、Redis backend、特定 header、bypass logic、degradation policy 这些隐藏上下文，AI 会给出教材化错误方案
- 一旦这些上下文进入 instructions / docs，任务就能从数小时压到几十分钟

## 对本研究的意义

- **强支持 `H1`**：brownfield 的贵，不只是找文件，而是补隐性约束。
- **强支持 `H2/H3`**：instructions + docs + incident context + requirements 组合起来才有效。
- **强支持 `H5`**：complex brownfield 仍需架构师定边界。
- **强支持 `H6`**：收益是上下文与人类架构判断一起产生的。

## 不能过度解读的边界

- 数据来自内部观察，不是对外审计。
- 这更像经验矩阵，而不是严格实验。
- 但它对任务型差异的拆分很适合后续进 `Phase 3`。
