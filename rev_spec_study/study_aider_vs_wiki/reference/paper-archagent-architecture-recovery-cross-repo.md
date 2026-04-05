# ArchAgent — 跨仓遗留架构恢复

- **原始 URL**：https://arxiv.org/abs/2601.13007
- **作者 / 机构**：Rusheng Pan 等
- **发布日期**：2026-01-19
- **与本研究的关联**：这是一篇 `2026` 的 agent-based architecture recovery 论文，适合支撑 “cross-repository brownfield 里，仅靠全文搜索不够，需要结构化依赖上下文” 这条判断。

## 核心问题

论文摘要开头直接点出三类障碍：

- architectural drift
- missing relations
- LLM context limitation

这三个问题都很像 brownfield 的真实痛点，尤其在 multi-repo / multi-module 系统里更明显。

## ArchAgent 的方案

- static analysis
- adaptive code segmentation
- dependency context
- LLM-powered synthesis
- multiview, business-aligned architecture recovery

摘要里还有一个很关键的词：

- `cross-repository codebases`

这意味着它不是只在单仓里恢复 symbol graph，而是在处理跨仓业务架构恢复。

## 论文声称的主要发现

- 在典型 large-scale GitHub projects 上优于现有 benchmark
- ablation study 说明 dependency context 能提高 production-level repositories 的架构恢复准确性
- real-world case study 显示可以恢复 legacy projects 的 critical business logics

## 对本研究的意义

- **支持 `H1`**：
  大型遗留系统里，理解成本不只是找文件，而是恢复缺失关系和业务逻辑。
- **支持 `H2`**：
  有效单元更像 static analysis + segmentation + dependency context + synthesis 的组合。
- **支持 `H5`**：
  对 cross-repo brownfield，显式结构恢复层很可能是增强栈的一部分。

## 不能过度解读的边界

- 当前公开可见信息主要还是摘要层。
- 更适合作为机制 / research evidence，而不是一张重实操案例卡。
- 但它对 “为什么 cross-repo 架构恢复需要结构化上下文” 这件事很有帮助。
