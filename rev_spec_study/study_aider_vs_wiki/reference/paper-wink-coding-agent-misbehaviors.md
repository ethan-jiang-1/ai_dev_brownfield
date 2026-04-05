# Wink — Recovering from Misbehaviors in Coding Agents

- **原始 URL**：https://arxiv.org/abs/2602.17037
- **作者 / 机构**：Rahul Nanda 等
- **发布日期**：2026-02-19
- **与本研究的关联**：这是 Phase 2 非常关键的一篇 `2026` 材料，因为它不是泛泛而谈，而是基于 production traffic 提炼 coding agents 的 misbehavior taxonomy。

## 这篇文章最重要的事实

- 作者分析了 production traffic
- 发现三类主要 misbehaviors：
  - Specification Drift
  - Reasoning Problems
  - Tool Call Failures
- 这些 misbehaviors 出现在约 `30%` 的 agent trajectories 中

这个数字对我们很有价值，因为它说明：

- agentic failure 不是边缘情况
- 它是规模化使用时的常态噪音之一

## 为什么这对 durable context 研究很重要

三类 misbehaviors 里，至少两类直接和我们 Phase 2 主线强相关：

### 1. Specification Drift

- 这基本就是我们说的 requirement drift / context drift
- agent 沿着错误解释越走越远

### 2. Tool Call Failures

- 这说明不是“模型知道规则”就够
- 真正的问题也包括：
  - 工具没用对
  - 用错时机
  - workflow 被打断

## Wink 的解决方式

- 做 lightweight, asynchronous self-intervention
- 监控 agent trajectory
- 识别偏航
- 给 targeted course-correction guidance

## 结果

- 在 `10,000+` 真实 agent trajectories 上评估
- 对需要单次 intervention 的 misbehaviors，`90%` 可成功修复
- live A/B test 显示：
  - Tool Call Failures 下降
  - Tokens per Session 下降
  - Engineer Interventions per Session 下降

## 对本研究的意义

- **强支持 `H4`**：
  durable context 失效不是抽象风险，而会具体表现为 drift、reasoning collapse、tool misuse。
- **支持 `H6`**：
  很多问题不是知识层本身缺失，而是 workflow control 和 intervention 设计不足。
- **适合 Phase 2**：
  它可以作为 failure taxonomy 的高价值 research evidence。

## 不能过度解读的边界

- 论文讲的是 agent misbehavior，总体范围比 durable context 更宽。
- 但它对我们很有价值，因为 context drift 恰好是其中一类核心 failure。
