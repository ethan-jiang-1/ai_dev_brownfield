# Codemem README

- 原始链接：https://raw.githubusercontent.com/cogniplex/codemem/main/README.md
- 来源类型：oss
- 作者或机构：cogniplex / Codemem
- 发布时间：README 当前版本，未单列发布日期
- 适用主轴：02-AST、语义锚点与类型解析；08-智能体编排与工具分工

## 核心摘录

> "A standalone Rust memory engine for AI coding assistants."

> "Codemem stores what your AI assistant discovers -- files read, symbols searched, edits made -- so repositories don't need re-exploring across sessions."

> "The assistant needs a knowledge graph -- not more text."

> "`codemem analyze` ... indexes your codebase with tree-sitter, enriches the graph with SCIP cross-references."

## 这份材料说明了什么

- Codemem 的核心主张不是“再做一次 repo packing”，而是把代码库理解沉淀成可查询知识图谱。
- 它把 tree-sitter 当底座，再叠加 SCIP 交叉引用、时序记忆、blast radius 分析等能力。
- 这代表了从“上下文快照”走向“跨会话结构记忆”的一条更深路线。

## 为什么可信

- 官方 README 对项目目标、架构、命令和能力边界有直接说明。
- 虽然它带有一定宣传色彩，但足以作为项目自我定位的一手依据。

## 对 `rev_spec` 的帮助

- 可以丰富 `02`，说明 AST 之后还有“图谱化记忆”这一层，不只是解析树本身。
- 也能辅助 `08`，说明为什么某些 agent 工具链开始强调跨会话记忆与 blast radius。

## 需要继续核实的点

- 32 个 MCP tools 的稳定性与真实使用门槛。
- tree-sitter + SCIP 融合后的精度、覆盖率与性能数据。
