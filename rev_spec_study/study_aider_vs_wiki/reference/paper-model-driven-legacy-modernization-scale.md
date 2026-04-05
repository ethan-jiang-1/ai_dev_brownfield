# Model-Driven Legacy System Modernization at Scale

- **原始 URL**：https://arxiv.org/abs/2602.04341
- **作者 / 机构**：Tobias Böhm 等；Trier University of Applied Sciences / Euroports / Siemens AG
- **发布日期**：2026-02-04
- **与本研究的关联**：这是一篇 `2026` 的 experience report，最大价值在于它把 modernization 变成“enriched intermediate model”的问题，而不是直接 code-to-code 重写。

## 核心思路

论文提出：

- 在 legacy codebase 和 modern target platform 之间
- 插入一个 enriched, technology-agnostic intermediate model

然后再按四阶段推进：

1. analysis
2. enrichment
3. synthesis
4. transition

这对我们的研究非常 relevant，因为它等于在说：

- 对大规模 brownfield，直接让 agent 面对代码并不是唯一选择
- 先把架构知识抽到中间模型，可能更稳

## 应用对象

- 大型工业应用
- 基于 legacy `.NET Framework` 和 `ASP.NET MVC`
- 目标是迁到 modern web stack

## 论文强调的价值

- intermediate model 会捕捉：
  - structure
  - dependencies
  - semantic metadata
- transformation rules 用来保：
  - functional behavior
  - essential non-functional qualities

摘要还特别提到：

- 对标准模式，自动化很有效
- 但 bespoke layout composites 仍然难，需要 targeted manual adaptation

这一句特别有用，因为它不像营销文那样一味乐观。

## 对本研究的意义

- **支持 `H2`**：
  有效单位可以是 explicit model，不一定非是 wiki 或 instructions 文件。
- **支持 `H3`**：
  intermediate model 的价值正在于它是显式、可追踪、可持续 enrich 的知识层。
- **支持 `H5`**：
  对大型 industrial modernization，平台化增强栈很合理。
- **支持 `H6`**：
  自动化有效，但 bespoke parts 仍需人工，这再次说明不能把收益简单归到知识层或模型本身。

## 不能过度解读的边界

- 当前可见信息主要来自摘要。
- 它更像 modernization pipeline 证据，不是日常维护型 brownfield 证据。
- 但对 Phase 1 很有价值，因为它说明“显式中间模型”也是 knowledge layer 的一种强形态。
