# Dual-Helix Governance for WebGIS Development

- **原始 URL**：https://arxiv.org/abs/2603.04390
- **作者 / 机构**：Boyuan Guan, Wencong Cui, Levente Juhasz
- **发布日期**：2026-03-04
- **与本研究的关联**：这张卡很适合补 `24` 里的 `B4` 和 `T3/T5`。它是比较少见的、明确把 brownfield 类难题写成“结构治理问题”的公开论文，并且非常具体地点出 context constraints、cross-session forgetting、instruction failure 等 failure mode。

## 论文如何定义问题

作者总结 agentic AI 在 WebGIS 这类高约束场景中的五类失败：

- context constraints
- cross-session forgetting
- stochasticity
- instruction failure
- adaptation rigidity

这组问题和 `round3/23` 的 failure taxonomy 高度同向。

## 核心做法

论文提出 dual-helix governance，落到一个 `3-track architecture`：

- Knowledge
- Behavior
- Skills

并用：

- knowledge graph substrate
- externalized domain facts
- executable protocols

来稳定 agent 执行。

这对我们特别重要，因为它说明：

- 当代码之外的 domain rules 很重时
- 光有“结构分析”不够
- 还要把行为约束变成可执行协议

## 结果

在 `FutureShorelines` WebGIS 工具上：

- 把 `2,265` 行 monolith 重构成模块化 ES6 components
- cyclomatic complexity 下降 `51%`
- maintainability index 提升 `7` 点

更重要的是，论文强调：

- operational reliability 的提升来自 externalized governance
- 不只是 model capability

## 对本研究的意义

- **强支持 `B4`**：业务 / domain constraints 重的系统，最怕的是 why 不可见。  
- **支持 `T3/T5`**：跨模块理解和新进入者接手，都需要结构化 externalization + executable protocols。  
- **支持 `H6`**：收益不是“模型更强”或“知识图谱更炫”，而是治理结构更硬。  

## 不能过度解读的边界

- 这是特定领域案例，不能直接代表所有企业 brownfield。
- 但它非常适合支撑 `24` 的一个关键判断：复杂 brownfield 往往需要 governance layer，而不只是更多上下文文本。
