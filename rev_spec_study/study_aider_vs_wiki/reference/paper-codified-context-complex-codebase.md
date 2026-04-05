# Codified Context — Infrastructure for AI Agents in a Complex Codebase

- **原始 URL**：https://arxiv.org/abs/2602.20478
- **作者 / 机构**：Aristidis Vasilopoulos
- **发布日期**：2026-02-24
- **与本研究的关联**：这篇材料虽然更像“成功设计”而不是失败复盘，但它的价值在于，它明确把“如果不做 codified context，会发生什么”写得很清楚。

## 核心背景

摘要开头直接列了三个问题：

- agents lack persistent memory
- lose coherence across sessions
- forget project conventions
- repeat known mistakes

这几句话几乎就是我们在 Phase 2 想验证的风险摘要。

## 它提出的三组件基础设施

- hot-memory constitution
  - conventions
  - retrieval hooks
  - orchestration protocols
- `19` specialized domain-expert agents
- cold-memory knowledge base
  - `34` on-demand specification documents

## 为什么这篇文章对失败条件有帮助

它没有直接写“失败案例”，但它间接说明：

- 如果没有 hot/cold memory 分层
- 如果没有 retrieval hooks
- 如果没有 orchestration protocols

那么在一个 `108,000` 行 C# distributed system 中，agent 很容易：

- 跨 session 失去一致性
- 忘记 conventions
- 重复已知错误

## 结果形式

- 基于 `283` development sessions
- 给出 infrastructure growth metrics 和 interaction patterns
- 还有四个 observational case studies

## 对本研究的意义

- **支持 `H3`**：
  durable context 若要在复杂代码库里成立，需要显式分层、按需加载和 orchestration。
- **支持 `H4`**：
  这篇文章其实是在间接证明：没有这些基础设施时，coherence loss 和 repeated mistakes 会持续发生。
- **支持 `H5`**：
  对大仓/多 agent 项目，增强栈是现实需要，不是过度建设。

## 不能过度解读的边界

- 这不是失败复盘，也不是第三方对照实验。
- 更适合做 Phase 2 的结构性支撑卡，而不是独立反例。
