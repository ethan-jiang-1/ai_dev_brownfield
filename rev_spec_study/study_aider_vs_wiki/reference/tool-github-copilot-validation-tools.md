# GitHub — Copilot Coding Agent 的 Validation Tools

- **原始 URL**：https://github.blog/changelog/2026-03-18-configure-copilot-coding-agents-validation-tools/
- **作者 / 机构**：GitHub
- **发布日期**：2026-03-18
- **与本研究的关联**：这是个很短的 changelog，但对我们的研究非常关键，因为它把 validation 明确写成 coding agent 的默认基础设施，而不是附加玩法。

## 核心内容

GitHub 这里说得非常直接：

- Copilot coding agent 写代码时，会自动运行项目的 tests 和 linter
- 还会运行 GitHub 的 security / quality validation：
  - CodeQL
  - GitHub Advisory Database
  - secret scanning
  - Copilot code review

如果发现问题，Copilot 会先尝试自己修，再停下来请求 review。

## 为什么这张短卡重要

它等于把一个趋势写死了：

- agentic execution 默认就要接 validation loop
- validation 已经不是“成熟团队的额外增强项”
- 而是在主流产品里变成开箱即有、默认开启的层

## 对本研究的意义

- **强支持 `H2`**：durable context stack 不只是 instructions/docs/memory，也包括 validation。
- **强支持 `H5`**：真实大仓的最佳路径更像分层 stack，而不是“只投上下文”。
- **强支持 `H6`**：很多所谓 agent 的收益，本来就和 validation layer 混合出现，不能错归因为知识层。

## 不能过度解读的边界

- 这不是 brownfield 任务复盘。
- 但它非常适合作为结构性证据，说明 2026 年主流平台默认把 validation 视为 agent 工作流的组成部分。
